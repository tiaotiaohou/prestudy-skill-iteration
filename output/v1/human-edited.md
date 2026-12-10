# Linux内核课程预习作业

## 预习范围

教材为孟宁、娄嘉鹏编著的《庖丁解牛Linux操作系统分析》。正文均引用书内页码。

- 第10章《KVM及虚拟机技术》，第291至308页。
- 第11章《Linux容器技术》，第309至353页。[修改原因 预习作业只需保留书内页码，删去AI读取PDF时留下的PDF页码偏移信息]

## 学习理解

### 第10章《KVM及虚拟机技术》

在QEMU启用KVM加速的情况下，QEMU作为宿主用户态的虚拟机监控程序，负责组织客户机内存、配置虚拟CPU（vCPU）和提供用户态设备模型。KVM是Linux内核中的虚拟化设施，借助硬件运行vCPU并支持客户机的内存虚拟化。以教材的x86环境为例，运行前要确认VT-x或AMD-V可用、KVM模块已加载，且当前用户能读写`/dev/kvm`。如果Linux宿主本身运行在虚拟机里，还要由外层虚拟机监控程序提供嵌套虚拟化支持。（第291至297页、第300至302页）[QEMU虚拟化加速文档](https://www.qemu.org/docs/master/system/introduction.html#virtualisation-accelerators)

1. **创建虚拟机。** 打开`/dev/kvm`得到系统描述符，查询API版本及所需能力，再用`KVM_CREATE_VM`得到`vmfd`。
2. **注册客户机内存。** 用户态先准备一段宿主虚拟内存，再用`KVM_SET_USER_MEMORY_REGION`在该虚拟机中登记一个内存槽。教材把宿主用户态缓冲区对应到客户机物理地址`0x1000`起始的区间。客户机页表完成客户机虚拟地址到客户机物理地址的转换，启用EPT或NPT时再由第二级地址转换得到宿主物理地址。登记内存槽为第二步转换提供后备内存信息。
3. **运行vCPU。** 在`vmfd`上创建vCPU，取得`vcpufd`并映射共享的`struct kvm_run`。设置初始寄存器后，vCPU线程发出`KVM_RUN`。出现需要用户态处理的退出时，调用返回，用户态读取`exit_reason`。例如，教材的最小示例处理一次串口输出后再次调用`KVM_RUN`。在QEMU中，相应的用户态设备模型负责处理这类退出。

这一流程见第297至300页，地址转换见第293页和第302页。第302至308页又以StratoVirt说明，用户态监控程序可以复用KVM，作为独立进程包含主线程、vCPU线程和I/O线程三类线程，同时按场景选择MicroVM或标准机型。[修改原因 核对教材第302至303页，补上StratoVirt的三类线程模型与机型区分，呼应后文的线程调度理解]

### 第11章《Linux容器技术》

第309至311页把容器放在操作系统级虚拟化这一层。容器中的程序使用宿主Linux内核，进程的文件系统视图、进程编号和资源预算由不同机制决定。以第11.3节的OCI运行时包为例，可以按下面的顺序理解一个容器的准备和启动。（第311至334页）[OCI Runtime Specification的Filesystem Bundle节](https://github.com/opencontainers/runtime-spec/blob/main/bundle.md)

1. **准备根文件系统与启动配置。** 第333至334页的例子先解包Alpine的根文件系统，用`runc spec`生成`config.json`，得到可交给运行时的包。配置给出根文件系统路径和要启动的程序。镜像可以由多层内容组成，解包后供运行时使用的是准备好的根文件系统。
2. **建立进程视图。** `chroot`改变绝对路径查找的根，Mount namespace决定能看到哪些挂载。PID namespace决定进程编号和进程可见范围。在新的PID namespace中挂载procfs后，进程工具才能按该命名空间的视图列出进程。IPC、UTS、Network、User和Cgroup namespace分别涉及进程间通信对象、主机名等标识、网络资源、用户身份映射和cgroup根视图。[修改原因 核对教材第315页与第331页，补全遗漏的Cgroup namespace]
3. **应用资源限制并启动。** 运行时将进程放入相应的cgroup，为这组任务配置CPU时间、内存等资源，进程和线程仍由宿主Linux内核调度。第334页用`runc run test`演示从配置和根文件系统启动一个容器。第334至353页进一步介绍Docker（客户端、守护进程/镜像/容器、仓库的架构及Dockerfile构建）和iSulad（以容器和镜像业务模块为核心的生命周期管理与运行时对接）。[修改原因 核对教材第336页与第346页，补充后半章Docker与iSulad的关键结构，避免近20页内容仅一笔带过]

## 阅读中的问题及解答

### 1. `KVM_SET_USER_MEMORY_REGION`应该传哪个描述符？三类描述符分别能做什么？

传创建虚拟机后返回的**`vmfd`**。核对教材第300页第10.2.4节的伪代码，实际写的是`ioctl(vmfd, KVM_SET_USER_MEMORY_REGION, &memory);`（该段伪代码仅省略了`open`的标志位以及`KVM_CREATE_VM`、`KVM_CREATE_VCPU`、`KVM_RUN`等调用的末尾参数，并未误传`/dev/kvm`的`kvm`描述符；之前手写阶段误记成了`kvm`）。第297至299页第10.2.3节的分段代码示例同样在`vmfd`上调用，写为`int ret = ioctl(vmfd, KVM_SET_USER_MEMORY_REGION, &region);`。内核把内存槽登记到这台虚拟机上，所以这个请求归类为VM ioctl。[修改原因 核对教材第298页与第300页原文后，确认两处ioctl第一个参数均为vmfd，明确纠正手写阶段对第300页的误记；同时将“第298页给出的完整示例”修正为“第297至299页的分段代码示例”，并说明第300页伪代码实际省略的是其他参数]

| 描述符 | 怎样取得 | 针对的对象和代表性操作 |
| --- | --- | --- |
| 系统描述符`kvm` | 打开`/dev/kvm` | 操作KVM子系统。用`KVM_GET_API_VERSION`查版本，用`KVM_CHECK_EXTENSION`查能力，用`KVM_GET_VCPU_MMAP_SIZE`查共享区大小，用`KVM_CREATE_VM`创建虚拟机。 |
| 虚拟机描述符`vmfd` | 在`kvm`上调用`KVM_CREATE_VM` | 操作一台虚拟机。用`KVM_SET_USER_MEMORY_REGION`登记内存槽，用`KVM_CREATE_VCPU`创建属于该虚拟机的vCPU。 |
| 虚拟CPU描述符`vcpufd` | 在`vmfd`上调用`KVM_CREATE_VCPU` | 操作一个vCPU。教材第299页的x86示例先用`KVM_GET_SREGS`读取特殊寄存器，再用`KVM_SET_SREGS`和`KVM_SET_REGS`初始化寄存器，最后用`KVM_RUN`运行。共享区也从这个描述符映射。[修改原因 核对教材第299页代码，补上初始化特殊寄存器前先调用KVM_GET_SREGS的步骤] |

**查证依据**

- 教材第298至300页的示例与内核文档一致。内核文档第1节说明描述符的创建关系，第4.35节将`KVM_SET_USER_MEMORY_REGION`标为VM ioctl，能力项为`KVM_CAP_USER_MEMORY`，并要求由创建虚拟机的同一进程发出VM ioctl。第4.4节还说明，支持`KVM_CAP_CHECK_EXTENSION_VM`时也可以在`vmfd`上查询扩展能力。[Linux内核KVM API文档](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region)

### 2. 为什么`chroot`后`ps`没有进程条目？`/proc`和PID namespace各有什么影响？

第312至313页第11.2节先解包Alpine minirootfs到`container`目录，再执行`sudo chroot /home/mengning/container /bin/sh -l`，把`/home/mengning/container`设为Shell的新根。此时Shell打开`/proc`，路径解析落到原来的`/home/mengning/container/proc`。教材第313页正文直接写明：此时在Shell下使用`ps`命令查看进程列表，“结果显示为空，因为当前系统目录下的`/dev`和`/proc`都是空目录，没有挂载主机系统的`/dev`和`/proc`文件系统”，但未贴出该次`ps`的终端回显。缺少进程条目的直接原因是`/proc`没有挂载。单独执行`chroot`时，Shell的PID namespace保持原样。[修改原因 核对教材第312至313页，补上实际执行的chroot命令与正文“结果显示为空”的文字依据，并明确教材未贴出该处终端回显]

设同一个容器Shell进程P已作为新PID namespace的首进程启动。它在容器里的PID为`1`，在宿主初始PID namespace里的编号假设为`24860`。在P的根目录和PID namespace固定的情况下，可以比较三种`/proc`状态。

| 容器里的`/proc`状态 | `ps`能读到的进程视图 |
| --- | --- |
| 空目录，未挂载procfs | 没有可供枚举的PID目录，即使P正在运行。 |
| 挂载的是宿主初始PID namespace对应的procfs | 按宿主视图枚举，P的条目编号为`24860`。能列出哪些条目还受权限和`ps`筛选条件影响。 |
| 挂载的是在P所属PID namespace中创建的procfs | 按容器视图枚举，P的条目编号为`1`，只有该命名空间及其后代命名空间中可见的进程能成为候选条目。 |

第319页的`sudo unshare --pid --fork --mount-proc /bin/bash`同时准备新的PID namespace和挂载视图，教材此处贴出了终端回显，`ps`列出了PID为`1`的`bash`和PID为`9`的`ps`。[修改原因 核对教材第319页终端回显，补上实际列出的bash与ps条目，与第313页未贴回显的情况对照]有独立的Mount namespace并正确设置挂载传播时，容器可在自己的`/proc`上挂载这份procfs。

**查证依据**

- 教材第313至315页描述`chroot`改根和路径查找，第319页给出重新挂载procfs的例子。手册分别说明根目录如何参与绝对路径查找、procfs如何按挂载时的PID namespace选取进程，以及`--mount-proc`何时挂载procfs。[chroot(2)](https://man7.org/linux/man-pages/man2/chroot.2.html#DESCRIPTION) · [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) · [unshare(1)](https://man7.org/linux/man-pages/man1/unshare.1.html#EXAMPLES) · [mount_namespaces(7)](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html#SHARED_SUBTREES)
- 教材第312至313页使用的是Alpine minirootfs，正文已记录`chroot`后执行`ps`“结果显示为空”，但未附终端原始输出。BusyBox的`ps`调用进程扫描函数读取`/proc`，procps-ng版`ps`的手册也说明它读取`/proc`。因此，“进程列表为空”本身有教材正文依据；真正待核实的仅是该环境下`ps`的原始终端细节（例如空`/proc`时是否仍输出表头`PID USER TIME COMMAND`或输出错误提示），这需要在相同Alpine minirootfs下实测标准输出和标准错误。[修改原因 核对教材第313页后缩小“待核实”范围：区分教材已给出的文字依据与缺失的原始终端回显细节][BusyBox的ps实现](https://raw.githubusercontent.com/mirror/busybox/1_34_1/procps/ps.c) · [BusyBox的进程扫描实现](https://raw.githubusercontent.com/mirror/busybox/master/libbb/procps.c) · [ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html#NOTES)

### 3. 容器里PID为1的进程，为什么在宿主机上可以有另一个PID？

沿用Shell进程P。内核在创建P时为它分配各层可见的PID。新PID namespace把第一个进程编号为`1`，P是该命名空间的init进程。宿主所在的初始PID namespace也给P分配编号，在这个例子里是`24860`。因此，在容器内P调用`getpid()`得到`1`，从宿主的procfs则可以通过`/proc/24860`找到P。同一个进程在每一层可见的PID namespace中各有一个编号，嵌套超过一层时还会有中间层编号。

如果宿主的`/proc`对应初始PID namespace，并且有权限读取P的状态，可用下面的命令核对编号。

```sh
grep '^NStgid:' /proc/24860/status
```

在只有这一层嵌套的设定中，预期读到`NStgid: 24860 1`。这个字段记录各层的线程组ID，也就是这里比较的进程PID。对P的主线程，`NSpid`中的线程ID也会给出同样的两个值。

**查证依据**

- 教材第319至320页第11.2.4节给出了PID为`1`的Shell和命名空间嵌套关系。手册说明进程在自身及各级祖先命名空间中的编号，以及`unshare(CLONE_NEWPID)`不会改变调用进程自身的PID namespace、而是让随后创建的子进程进入新命名空间的规则；这也限定了教材第315页和第331至332页关于“`unshare`使当前进程加入新namespace”的笼统概括。[修改原因 核对教材第315页与第331至332页，补全两处位置并明示CLONE_NEWPID的例外规则]用于核对的`NStgid`和`NSpid`字段自Linux 4.1起提供，最左一项以挂载该procfs的PID namespace为准。[pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) · [proc_pid_status(5)](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html#DESCRIPTION)

### 4. 怎样识别教材的cgroups版本，又该在哪里查CPU和内存限额？

教材第11.2.9节的命令示例是**cgroups v1**。第329页列出的文件系统类型为`cgroup`，其中`cpu,cpuacct`和`memory`挂载在不同的层级。第330页的清单同时列出`tasks`、`cgroup.procs`和`cpu.cfs_quota_us`。在v1中，写`tasks`按线程移动，写`cgroup.procs`可整体移动一个进程的线程。v2的普通进程组同样用`cgroup.procs`移动进程，版本应结合挂载类型和控制器归属判断。

在宿主机上，可以先检查文件系统类型，再查看进程P所在的cgroup路径。下面命令中的`24860`为推演假设的宿主PID（教材第330页写入`tasks`的原例使用的是`2358`），实操时需替换为实际宿主PID。[修改原因 就地标明24860为推演假设值并补充教材第330页原例，避免与实测或教材示例混淆]

```sh
findmnt -t cgroup,cgroup2 -o TARGET,FSTYPE,OPTIONS
cat /proc/24860/cgroup
```

`cgroup`表示v1，按`/proc/24860/cgroup`中含`cpu`和`memory`的条目，分别在对应挂载点下找P所在的组。`cgroup2`表示v2，`0::/…`这一行给出P在统一层级中的组路径。混合部署可同时出现两种挂载，应对CPU和内存分别找对层级。

假设要给P所在的组设置同一项CPU时间上限，每`100000`微秒的周期内，组内普通调度任务共享`50000`微秒的CPU时间。下表的文件都相对于相应的目标cgroup目录。

| 要查的配置 | v1 | v2 |
| --- | --- | --- |
| CPU周期和配额 | 在CPU控制器层级中读取`cpu.cfs_period_us`和`cpu.cfs_quota_us`。设置时分别写入`100000`和`50000`。 | 在统一层级中读取`cpu.max`。设置时写入`50000 100000`，顺序为配额、周期。 |
| 内存用量上限 | 在memory控制器层级中读取`memory.limit_in_bytes`。 | 在统一层级中读取`memory.max`，数值以字节计，`max`表示本组未设该上限。 |

按未启用突发额度计算，这相当于持续满负载时半个逻辑CPU的时间。组内线程可以在允许的多个CPU上消耗同一份预算。第330页的`cpuset.cpus`写入`0-1`，指定的是可运行的CPU编号集合。实际配置要求目标是非根cgroup、控制器已启用且对目标文件有写权限。v2可到父组查`cgroup.controllers`和`cgroup.subtree_control`，确认控制器已向子组启用。判断有效上限时还应查看祖先组，CPU配额用尽后的节流可以结合`cpu.stat`核对。

**查证依据**

- 教材第329至331页的挂载输出和文件清单可与v1接口文档对照。第330页关于删除目录后进程自动迁到父组的描述与内核文档第2.1节有出入。按文档，在仍有任务或子组时直接`rmdir`会失败，需先迁走任务并移除子组。[Linux内核cgroups v1文档](https://docs.kernel.org/admin-guide/cgroup-v1/cgroups.html#usage-examples-and-syntax) · [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html) · [findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html)
- v1的CPU时间预算见CFS带宽控制文档的Management节，CPU编号集合见CPUSETS文档。v1内存上限对应Memory Resource Controller的User Interface节，适用于启用了v1内存控制器且提供该接口的系统。[CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html#management) · [CPUSETS](https://docs.kernel.org/admin-guide/cgroup-v1/cpusets.html) · [v1 Memory Resource Controller](https://docs.kernel.org/admin-guide/cgroup-v1/memory.html#user-interface)
- v2文档在Controlling Controllers节说明控制器启用条件，并在CPU和内存接口小节分别定义`cpu.max`和`memory.max`。上述CPU示例按普通公平调度任务的带宽控制解释。[Linux内核cgroups v2文档](https://docs.kernel.org/admin-guide/cgroup-v2.html#controlling-controllers)

## 学习体会

联系上周的进程调度实验，我可以先问“哪一层的内核在调度哪个任务”。在QEMU-KVM中，宿主Linux调度承载vCPU的线程，客户机内核再把自己的任务调度到vCPU上。在容器里，宿主Linux直接调度容器进程的线程。以容器中的PID为`1`的Shell为例，宿主用自己的PID查看这个任务，调度的仍是这个Shell。cgroup的CPU配额则限制这组任务在一个周期里合计能运行多久。

复习时我会把进程可见性和CPU预算分别验证。先在独立的PID和Mount namespace中比较`ps`的视图，再从宿主侧核对同一Shell的`NStgid`。测试CPU配额时，让受控组内有持续可运行的普通任务，比较设置限额前后的`cpu.stat`节流计数，并一并记录父组的配置。文中的PID和CPU配额是用于推演的示例值，实验结果有待实测。
