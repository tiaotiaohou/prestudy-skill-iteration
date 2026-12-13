# Linux操作系统分析预习作业

## 预习范围

教材《庖丁解牛Linux操作系统分析》。

| 章节 | 书内页码 | 阅读重点 |
| --- | --- | --- |
| 第10章《KVM及虚拟机技术》 | 291至308页 | CPU、内存和I/O虚拟化，KVM API的对象与调用顺序，QEMU-KVM和StratoVirt |
| 第11章《Linux容器技术》 | 309至353页 | 根目录与挂载视图，PID namespace，cgroups，OCI容器的创建与运行 |

下文以内核Linux 5.4.34为源码补证基准。教材回显按书内页码定位，推算值在对应题中说明。

## 学习理解

**第10章。** §10.1分别讨论vCPU调度、客户机访存和I/O虚拟化。§10.2把创建一台虚拟机拆成创建VM、登记客户机内存、创建并运行vCPU。§10.3用QEMU-KVM说明用户态VMM与内核的分工。内核借助硬件虚拟化运行客户机代码，遇到需用户态模拟的I/O，VMM根据退出原因处理设备操作。§10.4用StratoVirt补充VMM的构建和运行实例。（书内第291至308页）

**第11章。** §11.2从三个问题理解容器。路径从哪里找由根目录和挂载树决定，PID如何编号及可见由PID namespace决定，进程组可用多少CPU时间和内存由cgroups控制。§11.3用根文件系统和`config.json`说明OCI运行时的输入，§11.4和§11.5再介绍Docker和iSula。（书内第311至353页）

## 阅读中的问题及解答

### 1. `KVM_SET_USER_MEMORY_REGION`应该传哪个描述符？三类描述符分别能做什么？

**传`vmfd`。** `ioctl(vmfd, KVM_SET_USER_MEMORY_REGION, &region)`把宿主用户态内存登记到这台虚拟机的客户机物理地址空间。接口成功时返回0。教材第298页的示例和第300页的伪代码都使用`vmfd`（第298页实参为`&region`，第300页伪代码写作`&memory`并省略了部分调用的末尾参数），且该请求须由创建VM的同一进程地址空间发出。[修改原因 核对教材第298页与第300页原文，补全两处实参变量名差异并就地标明同一地址空间调用前提]下表按教材的x86示例整理，内存槽接口适用于支持`KVM_CAP_USER_MEMORY`的KVM。 [KVM API §4.35的请求类型和参数](https://github.com/gregkh/linux/blob/v5.4.34/Documentation/virt/kvm/api.txt#L1093-L1117)

| 阶段 | 执行者 | 交接点与操作范围 | 依据 |
| --- | --- | --- | --- |
| 打开KVM并创建VM | 用户态VMM、KVM系统接口 | `open("/dev/kvm", ...)`给VMM系统描述符`kvm`。用它查API版本和扩展，再用`KVM_CREATE_VM`取得`vmfd`。 | 第297至298页给出调用。 |
| 配置整台VM | VMM、KVM的VM接口 | 在`vmfd`上提交`&region`登记内存，再用`KVM_CREATE_VCPU`取得`vcpufd`。 | 第298、300页给出两次调用，第298页未展开内核分派。 |
| 配置并运行一个vCPU | VMM的vCPU线程、KVM的vCPU接口 | VMM用`vcpufd`配置x86寄存器、映射`struct kvm_run`并发出`KVM_RUN`。返回后，VMM从共享区读`exit_reason`。 | 第298至300页。 |

1. **系统接口交出VM。** `KVM_CREATE_VM`的调用对象是第297页打开的`kvm`，返回的新描述符才标识单台VM。第298页还在系统描述符上调用`KVM_GET_VCPU_MMAP_SIZE`取得共享区长度，这是之后映射`kvm_run`要用的输入。教材列出用户态调用，内核对这两个请求的分派可在同一处核对。 [`kvm_dev_ioctl()`分派系统请求](https://github.com/gregkh/linux/blob/v5.4.34/virt/kvm/kvm_main.c#L3625-L3647)
2. **VM接口接收地址范围。** 第298页用`mmap()`取得宿主用户态起始地址`mem`。内存槽`slot=0`的`guest_phys_addr=0x1000`，`memory_size=0x1000`字节。因此客户机物理区间为`[0x1000, 0x1000 + 0x1000) = [0x1000, 0x2000)`，其后备内存从`userspace_addr=(uint64_t)mem`开始。第298页未刊出的内核分派从`vmfd`的`private_data`取VM，检查`kvm->mm != current->mm`（不一致返回`-EIO`），复制`region`后交给`kvm_vm_ioctl_set_memory_region()`。`KVM_CREATE_VCPU`也由该VM接口处理。 [`kvm_vm_ioctl()`取得VM并分派内存和vCPU请求](https://github.com/gregkh/linux/blob/v5.4.34/virt/kvm/kvm_main.c#L3342-L3374)
3. **vCPU接口把退出状态交回VMM。** 第298页在实际`mmap()`时使用`vcpufd`，长度沿用第一步的查询值。第299页在同一个`vcpufd`上先以`KVM_GET_SREGS`/`KVM_SET_SREGS`配置特殊寄存器，再以`KVM_SET_REGS`设置`rip=0x1000`等通用寄存器，随后执行`KVM_RUN`。[修改原因 核对kvm_main.c#L3349-L3350与教材第299页代码，补出地址空间校验条件和寄存器初始化的三个具体ioctl及顺序]示例中的`KVM_EXIT_IO`由VMM读出并进行用户态处理。 [KVM API §5的`kvm_run`共享区](https://github.com/gregkh/linux/blob/v5.4.34/Documentation/virt/kvm/api.txt#L4130-L4137) · [`kvm_run.exit_reason`的交付条件](https://github.com/gregkh/linux/blob/v5.4.34/Documentation/virt/kvm/api.txt#L4159-L4164)

### 2. 为什么`chroot`后`ps`没有进程条目？`/proc`和PID namespace各有什么影响？

**第313页的直接原因是新根的`/proc`为空目录，尚未挂载procfs。** 该页还提到`/dev`为空。进程枚举所需的数字目录来自`/proc`。只切换根目录时进程沿用原PID namespace。若新根里使用宿主procfs，`ps`按该挂载看到宿主编号。若在子PID namespace内挂载新的procfs，`ps`按子namespace的可见范围和编号展示。 [`pid_namespaces(7)`的“/proc and PID namespaces”](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html#DESCRIPTION)

| 阶段 | 执行者 | 交接点 | 依据 |
| --- | --- | --- | --- |
| 选择路径查找的根 | `chroot()`、内核VFS | 将新根路径保存到`current->fs`，之后绝对路径`/proc`从该根查找。 | 第313至315页说明根目录变化。 |
| 决定`/proc`提供的目录 | 挂载者、内核procfs | 有procfs时，由挂载关联的PID namespace提供进程目录。空目录场景沿普通目录路径读取。 | 第313页给出空目录，第319页给出新挂载的对照。 |
| 将目录项变成进程表 | 用户态`ps` | 扫描找到进程记录才打印一行。目录耗尽后结束并把退出状态交回shell。 | 第313页只描述了空表，下面用固定版BusyBox补证。 |

1. **切换根已经成功。** 第313页执行`sudo chroot /home/mengning/container /bin/sh -l`，shell已从新根启动。[修改原因 核对教材第313页，补出原例执行的chroot命令，方便与第319页unshare命令直接对照]第314至315页的`set_fs_root(current->fs, &path)`是根目录状态改变的位置。之后对`/proc`的绝对路径查找随新根进行，已有进程仍处于原来的PID namespace。 [`ksys_chroot()`设置进程根目录](https://github.com/gregkh/linux/blob/v5.4.34/fs/open.c#L520-L536)
2. **分界点是该路径上的procfs挂载。** 第319页只给出新挂载命令及回显，未展开内核怎样选PID namespace。Linux 5.4.34在初始化procfs上下文时取挂载者的`task_active_pid_ns(current)`。枚举时从该procfs取得`ns`，遍历并输出该视图下的数字进程目录。宿主已有的procfs保留它的关联，因此在子namespace里复用它，进程表仍来自那个宿主视图。 [`proc_init_fs_context()`保存挂载者的PID namespace](https://github.com/gregkh/linux/blob/v5.4.34/fs/proc/root.c#L178-L191) · [`proc_pid_readdir()`取得procfs的PID namespace](https://github.com/gregkh/linux/blob/v5.4.34/fs/proc/base.c#L3314-L3318) · [`proc_pid_readdir()`枚举并输出进程目录](https://github.com/gregkh/linux/blob/v5.4.34/fs/proc/base.c#L3335-L3356)
3. **空目录交回扫描结束。** 第313页未给`ps`的实现和退出值。用BusyBox 1.34.1的`ps`补证，假设`/proc`存在、可读且没有数字进程目录。扫描打开目录，跳过非数字项，读到末尾后关闭扫描目录、释放扫描状态并返回`NULL`，`ps`随即结束。其启用`DESKTOP`的分支先打印表头，每取到一条进程记录才打印进程行，最终返回`EXIT_SUCCESS`；未启用`DESKTOP`的分支（`ps.c#L640`之后）同样扫描`/proc`并在无进程目录时正常退出。[修改原因 核对BusyBox 1.34.1 procps/ps.c#L640，补充非DESKTOP分支同样扫描/proc且无条目时正常退出，与下文CONFIG_DESKTOP待核实项呼应]原shell可以继续执行后续命令，根目录切换继续生效。 [`alloc_procps_scan()`和`free_procps_scan()`打开与清理](https://github.com/mirror/busybox/blob/1_34_1/libbb/procps.c#L84-L109) · [`procps_scan()`跳过非数字项及读完时返回](https://github.com/mirror/busybox/blob/1_34_1/libbb/procps.c#L305-L313) · [`ps_main()`打印进程行及成功返回](https://github.com/mirror/busybox/blob/1_34_1/procps/ps.c#L628-L636)

**待核实。** 教材未给出第313页的完整标准输出、错误输出和`ps`构建选项。复验时在第313页的原shell运行`ls -a /proc`看是否存在数字目录，并运行`stat -f -c '%T' /proc`确认其文件系统类型不是`proc`（而是宿主底层普通文件系统，以此证实未挂载procfs）。[修改原因 仅靠ls -a /proc无法区分“未挂载的空目录”与“已挂载但不可见的procfs”，补上stat -f检查文件系统类型]再运行`ls -l "$(command -v ps)"`和`busybox | head -n 1`核对程序来源及BusyBox版本。若要确认`CONFIG_DESKTOP`，还需该BusyBox包的构建配置。最后执行`ps; printf 'exit=%s\n' "$?"`记录进程行和退出码。

### 3. 容器里PID为1的进程，为什么在宿主机上可以有另一个PID？

**同一进程在子PID namespace和每层祖先PID namespace分别有编号。** 书内第319页的`ps`回显里，`CMD`为`bash`的行显示`PID=1`，`CMD`为`ps`的行显示`PID=9`。这是新挂载的`/proc`提供的子namespace视图。宿主机处于祖先PID namespace时，用宿主层的编号指向同一个`bash`。 [`pid_namespaces(7)`的“Nesting PID namespaces”](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html#DESCRIPTION)

| 阶段 | 执行者 | 交接点 | 依据 |
| --- | --- | --- | --- |
| 准备新PID namespace | `unshare --pid`、内核namespace代码 | 为随后创建的子进程准备`pid_ns_for_children`。 | 第315页的通用说明和第319页的命令，字段由5.4.34补证。 |
| 创建进程并编号 | `--fork`创建的子进程、内核PID分配器 | 按子namespace及祖先逐层分配，并把同一进程的各层编号保存在`struct pid`。 | 第319至320页给出进程号和嵌套概念，分配语句由5.4.34补证。 |
| 观察同一进程 | 子namespace和宿主侧的procfs、`ps`与`status`读者 | 子视图的`PID`列显示1。宿主视图可通过`NStgid`读取这两层的编号。 | 第319页给出子视图，第320页未刊出宿主视图和`status`字段。 |

1. **准备给子进程的namespace。** 第315页与第331至332页对`unshare`的一般说明要结合PID特例理解。[修改原因 核对教材第315页及第331至332页，两处均概括unshare使当前进程加入新namespace，补全定位避免漏页]执行`unshare --pid`的调用者继续使用原PID namespace。第319页的`--fork`使随后执行`/bin/bash`的子进程进入新namespace，它是这一层的第一个进程，得到PID 1。`--mount-proc`还为这个执行环境挂载相应的procfs。 [namespace复制逻辑写入`pid_ns_for_children`](https://github.com/gregkh/linux/blob/v5.4.34/kernel/nsproxy.c#L89-L94) · [`unshare(1)`的PID namespace示例](https://man7.org/linux/man-pages/man1/unshare.1.html#EXAMPLES)
2. **同一个PID对象保存不同视图的编号。** 第320页用`parent`和`level`说明嵌套，未展示编号记录。`copy_process()`把`pid_ns_for_children`传给`alloc_pid()`。`alloc_pid()`从目标层往祖先遍历，从各层自己的编号表分配`nr`，写入`pid->numbers[i].nr`和`pid->numbers[i].ns`。因此同一个`bash`在子层是1号，在宿主层使用另外分配的编号。 [`copy_process()`选择分配PID的namespace](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2024-L2030) · [`alloc_pid()`为目标层和祖先记录PID](https://github.com/gregkh/linux/blob/v5.4.34/kernel/pid.c#L173-L206)
3. **在宿主侧核对两层编号。** 第320页未列出`/proc/<PID>/status`字段。Linux 5.4.34启用`CONFIG_PID_NS`时，`NStgid`显示各层的线程组ID，即通常所说的进程PID。`NSpid`显示各层的线程ID（单线程主线程中两列数值相同，多线程进程的子线程两者不同）。输出从当前procfs关联的层级（`ns->level`）开始，依次向内：假设只有宿主和容器两层，宿主PID为`43210`，从宿主procfs读到的`NStgid`应为`43210 1`；若改从子namespace自己的procfs读取，则因`ns->level == pid->level`只输出`1`，不暴露外层编号。[修改原因 对照fs/proc/array.c#L214的ns->level起点，补明内层procfs只输出1以及主线程与子线程下NStgid、NSpid的异同]这里的43210是推演值。 [proc status逐层输出`NStgid`和`NSpid`](https://github.com/gregkh/linux/blob/v5.4.34/fs/proc/array.c#L212-L218) · [`proc_pid_status(5)`的字段定义](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html#DESCRIPTION)

**待核实。** 第319页未给出同一次实验中`bash`的宿主PID。从宿主机把`host_pid`设为这次运行中`bash`的外层PID，用`grep -E '^(Tgid|NStgid|NSpid):' "/proc/$host_pid/status"`读映射。再从这次启动的子namespace的`bash`里对`"/proc/$$/status"`运行相同检查，核对内层`Tgid`为1。

### 4. 怎样识别教材的cgroups版本，又该在哪里查CPU和内存限额？

**第329至330页展示的是cgroups v1。** 第326页介绍了两版，第327页的`/proc/cgroups`回显也显示`cpu`与`cpuacct`同属`hierarchy=3`、`memory`位于`hierarchy=9`。[修改原因 核对教材第327页/proc/cgroups回显，补入cpu与memory分属不同hierarchy编号的直接教材依据]判断本例时看第329页的文件系统类型，`mount -t cgroup`回显显示`type cgroup`。选项里`cpu,cpuacct`共用一棵层级，`memory`另有挂载。第330页又列出`tasks`、`cpu.cfs_quota_us`和`cpu.cfs_period_us`。该回显是按`cgroup`过滤的，检查完整环境时应同时查询`cgroup2`。 [`cgroups(7)`的v1、v2层级说明](https://man7.org/linux/man-pages/man7/cgroups.7.html#CGROUPS_VERSION_1)

| 比较项 | v1 | v2 |
| --- | --- | --- |
| 挂载和成员字段 | 类型`cgroup`。成员行形如`层级ID:控制器列表:组路径`，CPU和内存可以分属不同层级。 | 类型`cgroup2`。统一层级的成员行形如`0::组路径`。 |
| CPU带宽上限 | 在目标组的CPU控制器目录读`cpu.cfs_quota_us`和`cpu.cfs_period_us`。单位为微秒，分别是配额和周期，配额为`-1`表示该组未设CFS带宽上限。 | 在目标组读`cpu.max`，两列依次为配额、周期，单位均为微秒。第一列`max`表示该组未设带宽上限。 |
| 内存用量上限 | 在目标组的内存控制器目录读`memory.limit_in_bytes`，按字节解释。未设上限时为默认按页对齐的极大值（写入`-1`可清除限制）。 | 在目标组读`memory.max`，按字节解释。`max`表示该组未设该上限。 |

[修改原因 补齐v1 memory.limit_in_bytes未设上限时的默认大值及-1清限语义，与v2的max对称]

第330页列出了v1的CPU文件名，未刊出限额读数，也未列出内存限额文件和v2对应接口。表中的值和单位适用于Linux 5.4文档所述接口。CPU配额讨论CFS带宽，所需的CPU和内存控制器应已启用。 [v1 CFS配额和周期](https://www.kernel.org/doc/html/v5.4/scheduler/sched-bwc.html#management) · [v1内存文件及限额读法](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v1/memory.html) · [v2控制器及其接口文件](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v2.html#controllers)

1. **先查挂载，再定位目标组。** 从宿主的初始cgroup namespace运行`findmnt -t cgroup,cgroup2 -o TARGET,FSTYPE,OPTIONS`，读挂载点、类型和控制器选项。`host_pid`取目标进程的宿主PID，对同一宿主视图执行`cat "/proc/$host_pid/cgroup"`。v1分别找包含`cpu`、`memory`的行，v2找`0::`行并核对相应的控制器可用性。混合布局按每个控制器实际所属的层级选目录。 [`findmnt(8)`的文件系统类型筛选](https://man7.org/linux/man-pages/man8/findmnt.8.html#OPTIONS) · [`cgroups(7)`的成员记录字段](https://man7.org/linux/man-pages/man7/cgroups.7.html#NOTES)
2. **把组路径映射为目录。** 若控制器从层级根挂载，把成员行的组路径接在挂载点后。若只挂载了子树，读`/proc/self/mountinfo`，用第4字段的挂载根从组路径去掉相应前缀，再接到第5字段的挂载点。以第329页的挂载点作推演，假定挂载根为`/`，CPU和内存成员行的组路径都是`/mycgroup`，CPU目录就是`/sys/fs/cgroup/cpu,cpuacct/mycgroup`，内存目录就是`/sys/fs/cgroup/memory/mycgroup`。实际目录按上一步的回显代入。 [`proc_pid_mountinfo(5)`的挂载根与挂载点](https://man7.org/linux/man-pages/man5/proc_pid_mountinfo.5.html#DESCRIPTION)
3. **读文件内容并解释约束。** 第330页在“限制CPU核数”处给出的命令实际是向`cpuset.cpus`写入`0-1`（限制可运行的CPU编号集合），而同页上方清单中的`cpu.cfs_quota_us`和`cpu.cfs_period_us`控制的是CFS平均CPU时间带宽。假设配额`50000`微秒、周期`100000`微秒，`50000 / 100000 = 0.5`，表示平均半个逻辑CPU的时间预算。`cpu.shares`则描述竞争时的相对分配。判断进程实际可用资源还要向上检查各级祖先组是否有更紧的约束：v1 CPU遵循CFS层级约束，v1内存的层级生效受`memory.use_hierarchy`控制并需核对祖先组`memory.limit_in_bytes`；v2统一层级需检查父组`cgroup.subtree_control`是否已向下启用`cpu`/`memory`控制器，并沿祖先目录逐级核对`cpu.max`和`memory.max`。[修改原因 核对教材第330页原文澄清cpuset.cpus与CFS配额的对应关系，并补全v1内存层级开关及v2祖先组/subtree_control约束] [CFS层级约束](https://www.kernel.org/doc/html/v5.4/scheduler/sched-bwc.html#hierarchical-considerations) · [v1 cpuset控制器](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v1/cpusets.html) · [v2控制器启用与层级规则](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v2.html#controlling-controllers)

**待核实。** 第330页的列表提供了控制文件名，本次实验的实际限额读数需要读文件内容。用前两步定位目标组，把`cpu_dir`和`mem_dir`设为实际v1目录，分别执行`cat "$cpu_dir/cpu.cfs_quota_us" "$cpu_dir/cpu.cfs_period_us"`和`cat "$mem_dir/memory.limit_in_bytes" "$mem_dir/memory.use_hierarchy"`，并沿各自父目录向上核对祖先组的同类限额文件。完整v2布局中，把`group_dir`设为目标组目录、`parent_dir`设为父组目录，执行`cat "$parent_dir/cgroup.controllers" "$parent_dir/cgroup.subtree_control"`确认控制器已向子组启用，再执行`cat "$group_dir/cpu.max" "$group_dir/memory.max"`并向上逐级核对祖先组的`cpu.max`与`memory.max`。[修改原因 待核实命令原仅读取目标组自身，补上祖先组限额与v2父组subtree_control核查，使有效上限验证闭环]读取这几个文件可以区分CPU时间配额、周期、内存上限及各级有效约束。

## 学习体会

- 复习第298页时画出`kvm → vmfd → vcpufd`的交付顺序，再标出客户机物理地址与VMM用户态地址分别填写在哪个字段。
- 复习第313、319至320页时分别记录根路径、procfs视图和PID namespace。用内外两侧的`NStgid`核对同一个进程，可把显示机制与编号机制联系起来。
- 复习第329至330页时，沿“挂载类型 → 目标进程所属组 → 控制文件内容”查CPU和内存。限额、使用量和竞争权重各有相应字段。
