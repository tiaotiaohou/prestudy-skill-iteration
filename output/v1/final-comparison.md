# Linux操作系统分析预习作业

## 一、预习范围

教材《庖丁解牛Linux操作系统分析》。

- 第10章《KVM及虚拟机技术》，书内第291至308页。重点是KVM API创建虚拟机的步骤，以及QEMU与KVM的分工。
- 第11章《Linux容器技术》，书内第309至353页。重点是`chroot`、挂载视图、PID namespace与cgroups。

## 二、学习理解

### 第10章《KVM及虚拟机技术》

VMM是运行在宿主机用户态的虚拟机监控程序。用户态程序通过`/dev/kvm`进入KVM API，创建一个VM，在VM上登记客户机内存并创建vCPU，然后配置和运行各个vCPU。内核KVM利用硬件虚拟化能力执行客户机代码，QEMU这样的用户态程序负责虚拟机管理和设备模拟。教材第299页用`KVM_EXIT_IO`演示vCPU运行返回后由用户态检查退出原因，第300至302页的QEMU-KVM示例进一步说明了这项分工。第303至308页用StratoVirt展示了另一种VMM的部署与运行。

### 第11章《Linux容器技术》

容器中的进程共享宿主机内核。`chroot`决定绝对路径从哪个根目录开始查找，mount namespace管理进程看到的挂载树，PID namespace决定进程编号和可见范围。cgroups把进程归入受控制的资源层级，由CPU、内存等控制器分别统计和限制资源。教材先讲这些内核机制（第311至331页），再用OCI运行时、Docker和iSula说明根文件系统、运行配置与容器启动之间的关系（第331至353页）。

## 三、阅读中的问题及解答

### 1. `KVM_SET_USER_MEMORY_REGION`应该传哪个描述符？三类描述符分别能做什么？

传**VM描述符`vmfd`**，调用形如`ioctl(vmfd, KVM_SET_USER_MEMORY_REGION, &region)`。教材第298页的示例和第300页的伪代码都在VM上执行这一步。第298页先用`mmap()`在宿主用户态准备内存，再用`struct kvm_userspace_memory_region`登记内存槽。示例的`slot`为0，`guest_phys_addr`为`0x1000`，`memory_size`为`0x1000`字节，`userspace_addr`为宿主VMM的用户态地址`mem`。这让该VM的客户机物理地址区间`[0x1000, 0x2000)`有对应的宿主内存作为后备。该请求需要KVM支持`KVM_CAP_USER_MEMORY`，由创建VM的进程地址空间发出。

| 描述符 | 从哪里获得 | 控制范围与教材实例 |
| --- | --- | --- |
| 系统描述符`kvm` | `open("/dev/kvm", ...)` | 操作KVM子系统。用`KVM_GET_API_VERSION`查API版本，用`KVM_CHECK_EXTENSION`查扩展能力，用`KVM_CREATE_VM`创建VM（第297至298页）。 |
| VM描述符`vmfd` | `ioctl(kvm, KVM_CREATE_VM, ...)` | 操作一台VM。用`KVM_SET_USER_MEMORY_REGION`管理其内存槽，用`KVM_CREATE_VCPU`在这台VM内创建vCPU（第298、300页）。 |
| vCPU描述符`vcpufd` | `ioctl(vmfd, KVM_CREATE_VCPU, ...)` | 操作某一个vCPU。教材的x86示例设置该vCPU的寄存器并对它发出`KVM_RUN`。用它作`mmap()`的描述符，还能访问共享的`struct kvm_run`（第298至299页）。 |

第298页有一处容易混用的接口。`KVM_GET_VCPU_MMAP_SIZE`查询共享区大小，走系统描述符`kvm`。随后实际映射共享区时，`mmap()`使用`vcpufd`。

**查证依据。** 书内第297至300页。KVM API文档§1说明描述符分工和VM ioctl的地址空间条件，§4.35将该请求列为VM ioctl并列明结构体各字段。§4.5及§5说明共享区大小查询与映射。寄存器示例按教材的x86场景理解。 [Linux KVM API §1](https://docs.kernel.org/virt/kvm/api.html#general-description) · [§4.35内存槽](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region) · [§4.5共享区大小](https://docs.kernel.org/virt/kvm/api.html#kvm-get-vcpu-mmap-size) · [§5共享的kvm_run](https://docs.kernel.org/virt/kvm/api.html#the-kvm-run-structure)

### 2. 为什么`chroot`后`ps`没有进程条目？`/proc`和PID namespace各有什么影响？

教材第313页的Alpine根文件系统里已有`proc`目录，但进入新根后它仍是空目录，尚未挂载procfs。教材同时提到`/dev`也是空目录。对`ps`枚举进程而言，直接缺少的数据来自`/proc/<pid>/`，所以在该例中进程表没有条目。此时shell已经在运行，仍由原PID namespace编号。`chroot()`修改的是绝对路径查找的根（第313至315页）。

| 同一个shell场景 | `ps`能从`/proc`读到什么 |
| --- | --- |
| 只切换根，新根的`/proc`是空目录 | 缺少procfs提供的数字进程目录，因此读不到进程条目。 |
| 只切换根，新根使用宿主机的procfs视图 | 进程目录仍按宿主机的PID namespace解释。`ps`可列出该视图下可见且符合自身筛选条件的宿主机进程。 |
| 建立子PID namespace，并从其中挂载新的procfs | 新`/proc`只呈现该PID namespace中可见的进程，显示这一层的编号。教材第319页用`unshare --pid --fork --mount-proc`演示。 |

PID namespace决定内核怎样解释PID以及哪些进程可见，procfs把某个挂载视图的进程信息交给用户态。procfs展示的PID范围由执行该挂载的进程所在的PID namespace决定。若进入子PID namespace后继续使用原先的宿主procfs，`ps`仍会依原挂载的视图读数。

**查证依据。** 书内第313至315页、第319页。`chroot(2)`说明根目录如何影响绝对路径，`pid_namespaces(7)`的“/proc and PID namespaces”说明进程视图与procfs挂载的关系。`ps(1)`的NOTES针对procps-ng，BusyBox 1.34分支的进程扫描代码也从`/proc`读取。教材对空表作了文字描述，教材环境里`ps`的具体构建选项和完整回显**待核实**，需原环境的程序版本及命令输出。 [chroot(2)](https://man7.org/linux/man-pages/man2/chroot.2.html#DESCRIPTION) · [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html#DESCRIPTION) · [ps(1) NOTES](https://man7.org/linux/man-pages/man1/ps.1.html#NOTES) · [BusyBox的procps_scan](https://raw.githubusercontent.com/mirror/busybox/1_34_stable/libbb/procps.c)

### 3. 容器里PID为1的进程，为什么在宿主机上可以有另一个PID？

同一进程在自身及各层祖先PID namespace中分别有一个编号。新PID namespace里的第一个进程取得PID 1，并承担该namespace的init角色。宿主机如果位于祖先PID namespace，就能看到同一个进程在宿主这一层的编号。普通的宿主机PID 1已经由宿主自己的init占用。

教材第319至320页的§11.2.4给出`sudo unshare --pid --fork --mount-proc /bin/bash`。这里`--pid`创建供后续子进程进入的PID namespace，`--fork`让启动`bash`的子进程成为其中第一个进程，`--mount-proc`为其建立相应的`/proc`视图。因此教材的`ps`回显把`bash`列为PID 1。第315页对`unshare`“当前进程加入”的概括在PID namespace场景要结合这一例理解，调用者的后续子进程才进入新的PID namespace。

可从宿主机读取目标进程的`/proc/<宿主PID>/status`，用`NStgid`对照每层的进程编号，`NSpid`可核对线程编号。若直接从宿主挂载的procfs读取，且只有宿主和子namespace两层，假设宿主PID为24560，`NStgid`会依次给出`24560 1`。24560仅是示例值，教材未给出的宿主侧对应PID**待核实**，需同一次实验的宿主`status`记录。

**查证依据。** 书内第315页、第319至320页。`pid_namespaces(7)`的“Nesting PID namespaces”及“setns(2) and unshare(2) semantics”说明祖先可见性、编号与子进程加入条件。Linux 4.1及以上可用`NStgid`和`NSpid`核对。 [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html#DESCRIPTION) · [unshare(1)示例](https://man7.org/linux/man-pages/man1/unshare.1.html#EXAMPLES) · [proc_pid_status(5)](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html#DESCRIPTION)

### 4. 怎样识别教材的cgroups版本，又该在哪里查CPU和内存限额？

**书内第329至330页的挂载和控制文件示例采用cgroups v1。** 第326页同时介绍了v1和v2，版本判断以实际接口为准。第329页的`mount -t cgroup`输出显示文件系统类型是`cgroup`，CPU相关控制器合挂于`/sys/fs/cgroup/cpu,cpuacct`，`memory`有单独挂载。第330页又列出`tasks`、`cpu.cfs_quota_us`和`cpu.cfs_period_us`。这些都能辨认出v1。第329页的命令按`cgroup`类型过滤，若要判断该环境是否还挂载了v2，应另查`cgroup2`。

在实际机器上先用`findmnt -t cgroup,cgroup2 -o TARGET,FSTYPE,OPTIONS`查挂载与控制器，再查看宿主机上目标进程的`/proc/<PID>/cgroup`。v1按行列出层级编号、控制器和组路径。v2的成员记录形如`0::/组路径`。用相应挂载点和进程所属组路径定位控制文件。若挂载的是层级子树，则用`/proc/self/mountinfo`的挂载根和挂载点换算；从宿主侧查时，应使用同一视图下的挂载和组路径。

| 层级 | CPU限额 | 内存限额 |
| --- | --- | --- |
| v1，文件系统类型`cgroup` | 在挂载了`cpu`控制器的目标组中读`cpu.cfs_quota_us`和`cpu.cfs_period_us`，单位均为微秒，分别表示CFS带宽配额与周期。配额为`-1`表示本组未设带宽上限。 | 在挂载了`memory`控制器的目标组中读`memory.limit_in_bytes`，单位是字节。 |
| v2，文件系统类型`cgroup2` | 在启用了CPU控制器的目标组中读`cpu.max`，格式是`配额 周期`，单位均为微秒，首项`max`表示本组未设带宽上限。 | 在启用了内存控制器的目标组中读`memory.max`，它给出以字节计的内存上限，`max`表示本组未设此上限。 |

以教材的挂载点为例，若目标进程的CPU和内存组路径都为`/mycgroup`，且都是从层级的根挂载，就在`/sys/fs/cgroup/cpu,cpuacct/mycgroup/`读CPU配额和周期，在`/sys/fs/cgroup/memory/mycgroup/memory.limit_in_bytes`读内存上限。第330页说限制“CPU核数”，若用所列的CFS文件，实际限制的是CPU时间带宽。例如配额`50000`除以周期`100000`，相当于半个CPU的平均时间预算。允许在哪些CPU上运行由`cpuset`负责。第330页的`cpu.shares`另表示竞争时的相对权重。要判断实际约束，还要考虑上级组的限额。教材示例的实际限额数值**待核实**，需要对应控制文件的读数。

**查证依据。** 书内第326页、第329至331页。`cgroups(7)`说明两种层级和`/proc/<PID>/cgroup`字段。内核文档给出v1的CFS配额和内存接口，以及v2的`cpu.max`和`memory.max`。控制文件的存在取决于控制器是否可用并启用。 [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html) · [findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html#OPTIONS) · [proc_pid_mountinfo(5)](https://man7.org/linux/man-pages/man5/proc_pid_mountinfo.5.html#DESCRIPTION) · [v1 CFS带宽控制](https://www.kernel.org/doc/html/v5.4/scheduler/sched-bwc.html#management) · [v1内存控制器](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v1/memory.html) · [v2 CPU与内存接口](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v2.html#controllers)

## 四、学习体会

- 复习KVM API时先追描述符的来源，再看该请求要修改哪一层对象。用第298页的例子练习区分共享区大小查询、共享区映射和客户机内存登记。
- 复习容器时可以对照第313页和第319页，分别追问shell正在用哪个根目录、`/proc`对应哪次挂载、同一个进程在内外层怎样编号。
- 查看资源约束时，从目标进程的cgroup成员记录找到控制文件，再读上限值。文件名、成员列表和实际读数回答的是三个不同的问题。
