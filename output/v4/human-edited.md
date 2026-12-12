# Linux内核课程预习作业

## 预习范围

教材为孟宁、娄嘉鹏的《庖丁解牛Linux操作系统分析》。下文页码均为书内页码。

- 第5章《进程的描述和创建》，第154至197页。第5.1节讲进程描述、状态和亲缘关系，第5.2节讲进程地址空间与大页，第5.3节讲启动阶段的任务初始化和普通进程创建。
- 第6章《可执行程序工作原理》，第198至233页。第6.1节讲ELF格式，第6.2节讲程序编译，第6.3节讲链接与库，第6.4节讲可执行程序装载，第6.5节总结系统调用、`fork()`和`execve()`。

## 学习理解

### 第5章《进程的描述和创建》

- **第5.1节，第154至162页。** 教材把`task_struct`称为进程描述符，对应操作系统原理里的进程控制块。在Linux实现中，它记录一个可调度任务，线程也有自己的描述符。第156页图5-2分开画出原理上的“就绪”和“运行”，分别指等待分配CPU和已在CPU上执行。在Linux 5.4.34中，这两种情况共用`TASK_RUNNING`。进程切换所用的CPU现场另由内核栈及架构相关的`thread`成员保存。
- **第5.2节，第163至172页。** `mm_struct`描述进程的用户地址空间，VMA描述其中各区间的范围、权限和映射对象，页表用于把虚拟地址转换为物理地址。第169至172页讲的显式大页需要内核支持及可用的大页池。大页让同一个TLB条目覆盖更大范围，实际效果还受工作集和访存方式影响。[Linux内核HugeTLB Pages的Overview节](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html#overview)
- **第5.3节，第172至197页。** 内核启动使用预设的`init_task`，再经`rest_init()`创建`kernel_init`和`kthreadd`。普通用户进程创建时，内核以父任务为模板准备子任务的资源和寄存器现场。“就绪队列”是图5-2的原理术语，源码对应调度器的运行队列。子任务入队后，还要等调度器选中它，才能从预设的内核入口开始执行。

### 第6章《可执行程序工作原理》

- **第6.1节，第198至204页。** ELF的“节”（section）按用途组织指令、数据、符号或重定位信息，供链接器和分析工具使用。ELF的“段”（segment）由程序头描述，内核装载器按其中的`PT_LOAD`建立映射。第206页沿用“代码段”“数据段”等传统叫法，在`readelf -S`的上下文中，`.text`、`.data`和`.bss`都指节。一个`LOAD`段可包含多个这样的节。[ELF gABI第3.2节节头结构](https://gabi.xinuos.com/elf/03-sheader.html#section-header-table-entry) · [ELF gABI第7.5节段内容](https://gabi.xinuos.com/elf/08-pheader.html#segment-contents)
- **第6.2节，第204至208页。** `hello.c`经过预处理、编译和汇编成为可重定位目标文件`hello.o`。链接器解析符号、处理重定位、组织输出的节和装载布局，再生成可执行文件。节所在的最终虚拟地址要结合链接结果看。
- **第6.3节，第208至217页。** 静态链接在构建时把所需库代码纳入输出文件。使用共享库的程序保留动态链接信息，由用户态动态链接器按需处理依赖和符号。教材还用`dlopen()`及`dlsym()`演示在程序运行过程中主动打开库和查找符号。
- **第6.4至6.5节，第218至233页。** 以Shell执行外部程序为例，`fork()`先创建子进程，子进程再调用`execve()`替换自己的程序映像。内核安排新用户栈和指令指针。若ELF带`PT_INTERP`，内核先把控制权交给该程序头指定的解释器，解释器完成启动所需的动态链接后再进入主程序。[execve(2)的DESCRIPTION](https://man7.org/linux/man-pages/man2/execve.2.html#DESCRIPTION) · [ELF gABI第8.1节Program Interpreter](https://gabi.xinuos.com/elf/09-dynamic.html#program-interpreter)

## 阅读中的问题及解答

### 1. `task_struct`通过哪些字段表示进程状态和父子关系？

**状态用`state`和`exit_state`表示。** 第154至155页的结构摘录和图5-1给出`state`。第156至157页将可运行性的状态位和退出阶段的状态位分开。Linux 5.4.34的`TASK_RUNNING=0x0000`涵盖就绪和正在运行，两者按进程此时是否正在CPU上执行区分（第156页；教材第157、177页亦注明内核中的“运行队列”对应OS原理里的“就绪队列”）。[修改原因 在第1题内就地补出第156页区分就绪与运行的条件，以及第157、177页运行队列与就绪队列的术语对应，避免只看本题时漏掉判据]`TASK_INTERRUPTIBLE=0x0001`和`TASK_UNINTERRUPTIBLE=0x0002`用于两类睡眠等待。第154页结构旁的注释把正值概括为停止态，具体含义应按第157页的状态位判断。`exit_state`中的`EXIT_ZOMBIE=0x0020`表示已退出、还等着回收，`EXIT_DEAD=0x0010`用于最终回收阶段。[state与exit_state的状态位](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L64-L92) · [task_struct中的state](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L621-L634) · [task_struct中的exit_state](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L733-L739)

**父子关系用`real_parent`、`parent`、`children`和`sibling`表示。** 第158页第5.1.3节的结构注释把`real_parent`用于亲缘关系，把`parent`关联到退出通知和`wait4()`报告。正常`fork()`且未被跟踪时，两者通常指向同一个父任务。被`ptrace`跟踪时，`parent`可指向跟踪者。[父指针和子进程链表字段](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L801-L811) · [__ptrace_link()设置parent](https://github.com/gregkh/linux/blob/v5.4.34/kernel/ptrace.c#L67-L75)

第159页图5-3中，P₀的`children`是其直接子进程链表表头，P₁、P₂和P₃各用自己的`sibling`节点接入。P₄的节点在P₃的`children`链表中。内核还用另一个节点`tasks`接入全局进程链表。第158页所说的“进程链表”和“子进程链表”分别用这两种节点来遍历。[copy_process()插入sibling和tasks](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2189-L2194)[修改原因 删去仅展示函数参数列表、不含论据逻辑的“copy_process()签名”冗余链接；另注：v2/v3本题采用字段对照表比纯文字段落更易快速检索字段]

### 2. 从`fork()`到子进程第一次运行，内核做了哪些准备？返回值怎样交给父、子进程？

以Linux 5.4.34上的普通用户进程成功创建子进程为例，第197页图5-7可以从两边读。

- **父进程**　从`fork()`进内核 → `_do_fork()`调用`copy_process()`创建子任务，经`pid_vnr()`取得子PID并通过`wake_up_new_task()`使子任务可运行 → `_do_fork()`返回子PID，系统调用分派（如x86-64 `do_syscall_64()`）写入父任务`pt_regs.ax` → 从原系统调用返回用户态，取得子进程PID。[修改原因 原父进程链路未写出子PID在哪里取得并写入返回寄存器，补齐返回值来源，使读者只看开头链路即可读清]
- **子进程**　在`copy_thread_tls()`中复制父任务`pt_regs`（保留原用户态续行地址`rip`/`pc`与栈`sp`）并将返回值寄存器预置为`0`（x86-64为`childregs->ax`，ARM64为`childregs->regs[0]`）→ 入队后首次被调度，切到子任务内核栈并运行`ret_from_fork` → 恢复子任务的用户寄存器 → 用户态在`fork()`之后继续并取得`0`。[修改原因 原开头链路未写出返回值0在哪里预置以及续行地址从哪来，补全后直接满足“从开头读出返回值来源”]

glibc的NPTL实现可以用具有`fork()`语义的`clone`发起创建。在这个内核版本中，`fork`和`clone`的系统调用入口都汇入`_do_fork()`。[fork系统调用入口](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2446-L2458) · [clone系统调用入口](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2492-L2512) · [fork(2)的VERSIONS](https://man7.org/linux/man-pages/man2/fork.2.html#VERSIONS)

**1. 分配并初始化子任务。** 第185至189页的`copy_process()`用`dup_task_struct()`分配描述符和独立的内核栈，然后处理调度信息、文件、信号、地址空间和子任务现场，分配PID并登记亲缘关系。[dup_task_struct()分配描述符和内核栈](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L856-L887) · [copy_process()初始化资源并分配PID](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1977-L2028)[修改原因 恢复阶段编号以理清阅读层次，并删去与第1题重复的纯“copy_process()签名”冗余链接]

普通`fork()`建立各自的地址空间，私有可写页可以先共用物理页，发生写入时按写时复制处理。父、子各自的文件描述符表可引用同一打开文件描述。教材第197页的“复制”在这些资源上有不同含义。[copy_mm()按CLONE_VM处理地址空间](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1379-L1419) · [fork(2)的资源继承规则](https://man7.org/linux/man-pages/man2/fork.2.html#DESCRIPTION) · [fork(2)的写时复制说明](https://man7.org/linux/man-pages/man2/fork.2.html#NOTES)

**2. 分别准备内核入口和用户态续行位置。** 在Linux 5.4.34原生x86-64上，系统调用入口把用户态续行地址保存在`pt_regs.ip`。第191至192页的`copy_thread_tls()`复制父任务的`pt_regs`，因此子任务也有同一用户态续行地址，并将自己的`childregs->ax`置为`0`。同一函数把子任务的`thread.sp`指到新内核栈上的`fork_frame`，把栈帧的`ret_addr`设为`ret_from_fork`。前者的`pt_regs.ip`用于恢复用户态，后者的`ret_addr`用于第一次在内核里开始执行。[entry_SYSCALL_64保存pt_regs.ip](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L145-L173) · [copy_thread_tls()构造栈帧并复制用户态现场](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L374-L412)

- 第192至193页的另一份示例是**Linux 3.18.6的32位x86**。这里的`copy_thread()`用`thread.sp`保存指向`childregs`的内核栈指针，用`thread.ip = ret_from_fork`保存首次内核执行位置，`childregs->ax = 0`则准备了用户态的EAX。教材对照的是版本和架构都不同的两份实现。[32位x86的copy_thread()](https://github.com/gregkh/linux/blob/v3.18.6/arch/x86/kernel/process_32.c#L132-L165)
- 第196至197页的**ARM64**摘录把函数写作`copy_thread()`。核对Linux 5.4.34稳定版ARM64代码，函数名为`copy_thread_tls()`，首次内核执行位置和栈指针仍按摘录写入`cpu_context.pc = ret_from_fork`、`cpu_context.sp = childregs`。子进程用户态的返回值由`childregs->regs[0] = 0`准备，恢复时进入X0。[修改原因 直接写出ARM64的cpu_context.pc与sp具体赋值（ret_from_fork和childregs），不必再翻书核对][ARM64的copy_thread_tls()和X0](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L363-L383) · [ARM64的内核PC与SP赋值](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L414-L421)

**3. 调度和返回。** 第156页的图从就绪阶段画起。补看Linux 5.4.34调度代码，`sched_fork()`先设置`TASK_NEW`，`wake_up_new_task()`再设置`TASK_RUNNING`并入队。父、子两边谁先在用户态继续，取决于调度时机。[sched_fork()设置TASK_NEW](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2840-L2851) · [wake_up_new_task()设置TASK_RUNNING并入队](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2944-L2969)

第184页展示父进程路径用`pid_vnr()`取得子PID，保存为`nr`，唤醒子进程后执行`return nr`。原生x86-64的`do_syscall_64()`将系统调用结果写入父任务的`pt_regs.ax`，随后经通常的系统调用返回路径交给用户态。[_do_fork()获取PID、唤醒并返回](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2368-L2392) · [do_syscall_64()写入ax](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/common.c#L278-L294)[修改原因 删去不含实质逻辑的纯“_do_fork()签名”链接，减少链接噪音]

第192页指出子任务从`ret_from_fork`开始，具体切换过程留到后续章节。补看该版x86-64汇编，`__switch_to_asm`切换内核栈，子任务随后从预置的`ret_from_fork`做调度收尾并走用户寄存器恢复路径，恢复的`ax`就是先前写好的`0`。[__switch_to_asm切换内核栈](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L282-L297) · [ret_from_fork进入恢复路径](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L333-L346)

第177至179页的`pid = fork()`示例据此进入两条分支。父进程拿到正PID，子进程拿到`0`。第178页图5-5画的是代码路径，第179页正文说明输出顺序受调度影响。创建失败时，用户态调用返回`-1`并设置`errno`，此时只有调用方的错误处理路径。[fork(2)的RETURN VALUE](https://man7.org/linux/man-pages/man2/fork.2.html#RETURN_VALUE)

### 3. 同一个ELF的节表和程序头表各描述什么？怎样用`readelf`核对？

第199页的例子用`gcc -o hello hello.c -static -m32`得到32位x86静态`hello`，构建需要支持该目标的工具链、启动文件和静态库。以下两条命令读同一个文件，复查时把`hello`换成实际产物路径。

```sh
readelf -S hello
readelf -l hello
```

| 命令 | 表中的对象与视图 | 可核对的信息 |
| --- | --- | --- |
| `readelf -S` | 节头表（**链接视图**），按节（Section）记录文件内容的组织，可重定位文件必备 | `Name`、`Type`、虚拟地址`Addr`、文件字节偏移`Off`、字节大小`Size`、属性`Flg`和对齐`Al`。 |
| `readelf -l` | 程序头表（**执行/装载视图**），按段（Segment）和其他装载条目描述进程映像，可执行文件必备 | `Type`、`Offset`、`VirtAddr`、文件长度`FileSiz`、内存长度`MemSiz`、权限`Flg`和对齐`Align`，以及该例中展示的节与段的归属。 |

前者对应第201页的节头结构和回显，后者对应第202至203页的程序头结构和回显。第202页回显有6条程序头，其中2条为`LOAD`。内核映射时采用的是`PT_LOAD`给出的文件范围和内存范围。另注意第203页6.1.3节将`-s`、`-r`表述为“符号表段”“可重定位段”，此处口语“段”实际指节头表中的节（Section），与`-l`查看的程序头段（Segment）不同。[修改原因 表格补出教材第199、201至202页“链接视图 vs 执行视图”的术语分工，并就地补充第203页口语“段”指节的提醒][GNU readelf的-S选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-section-information) · [GNU readelf的-l选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-program-header-information) · [ELF gABI第7.2节PT_LOAD](https://gabi.xinuos.com/elf/08-pheader.html#segment-types)

**用`.text`核对节和段的地址。** 第201页`.text`是`PROGBITS`，文件偏移`0x2d0`、虚拟地址`0x080482d0`、大小`0x733d4`字节。第202页的第一个`LOAD`从文件偏移`0`、虚拟地址`0x08048000`开始，文件大小为`0xa165f`字节。`.text`在文件和虚拟地址中相对该段起点的距离同为`0x2d0`字节，虚拟地址计算是`0x080482d0 - 0x08048000 = 0x2d0`。`.text`的文件区间终点是`0x2d0 + 0x733d4 = 0x736a4`，落在该段文件范围内。第202页段号`00`的归属表也列出了`.text`。

第202页以`.text`举例说明`PROGBITS`，判读用途还要看节名和标志。第201页的`.text`有`AX`，即分配到内存且含可执行指令，同为`PROGBITS`的`.data`则为可写、分配到内存的`WA`。第一个`LOAD`的`RE`是段的读、执行权限。[ELF gABI第3.3节SHT_PROGBITS](https://gabi.xinuos.com/elf/03-sheader.html#section-type) · [ELF gABI第3.4节节标志](https://gabi.xinuos.com/elf/03-sheader.html#section-flags) · [ELF gABI第7.4节段权限](https://gabi.xinuos.com/elf/08-pheader.html#segment-permissions)

**用第二个`LOAD`核对零填充的边界。** 第202页第二个`LOAD`的`Offset=0x0a1f5c`、`VirtAddr=0x080eaf5c`、`FileSiz=0x01024`、`MemSiz=0x01e48`。文件字节映射结束于文件偏移`0x0a1f5c + 0x01024 = 0x0a2f80`（与第201页`.bss`的`Off=0a2f80`一致）及虚拟地址`0x080eaf5c + 0x01024 = 0x080ebf80`，内存范围结束于`0x080eaf5c + 0x01e48 = 0x080ecda4`，两处都是不含终点的边界。[修改原因 补出Offset=0x0a1f5c与文件终点0x0a2f80，使文件偏移与虚拟地址双线闭环对齐第201页.bss行]按`PT_LOAD`规则，尾部零填充总量为`0x01e48 - 0x01024 = 0xe24`，即3620字节。[ELF gABI第7.2节PT_LOAD的零填充规则](https://gabi.xinuos.com/elf/08-pheader.html#segment-types)

第201页`.data`的末尾是`0x080eb060 + 0x0f20 = 0x080ebf80`，与该页`.bss`的起始地址相同。该页把`.bss`标成`NOBITS`，这类节在文件中没有对应的数据字节。但第203页段号`01`在`.bss`之后还列出`__libc_freeres_ptrs`，第201页又省去了`.bss`的`Size`及对齐列，也没有后续节的边界，无法把尾部空间中的各节和可能的对齐填充逐一核对。**待核实**的是教材样例中`.bss`的确切大小以及各子项怎样占用尾部，需要原始`hello`或完整的`readelf -SW hello`回显读取各节的`Addr`、`Size`、`Al`。上面算出的3620字节是段级总量。[ELF gABI第3.2节sh_size和sh_addralign](https://gabi.xinuos.com/elf/03-sheader.html#section-header-table-entry) · [ELF gABI第3.3节SHT_NOBITS](https://gabi.xinuos.com/elf/03-sheader.html#section-type)

### 4. `execve()`怎样装载ELF并设置两个执行入口？

在Linux上成功执行本节的两种ELF时，先看程序头中有没有`PT_INTERP`。

- **带`PT_INTERP`，解释器和库可用。** `execve()`映射主程序和解释器 → 内核返回用户态时从解释器入口取指 → 动态链接器完成启动所需的链接工作 → 跳到主程序ELF入口 → 常规C启动代码（`_start` → `__libc_start_main()`）进入`main()`。
- **不带`PT_INTERP`，如第220页的静态`hello`。** `execve()`映射主程序 → 内核返回用户态时直接从主程序ELF入口取指（第220页为`0x804887f`）→ 常规C启动代码（`_start` → `__libc_start_main()`）进入`main()`。[修改原因 补全静态路径的入口值0x804887f及_start→__libc_start_main()→main()，与动态路径对称]

**1. 找到装载器并建立映像。** 第223至227页的调用链从`execve()`进入`search_binary_handler()`。后者尝试注册的格式处理器，ELF由`load_elf_binary()`核对魔数、类型和架构，并读取程序头。教材第221页用`.interp`节展示路径字符串，内核打开解释器时依照的是`PT_INTERP`记录的`p_offset`和`p_filesz`。以下内核源码均为Linux 5.4.34。[search_binary_handler()调用处理器](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1636-L1665) · [load_elf_binary()检查ELF及读取PT_INTERP](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L673-L756)[修改原因 恢复阶段编号，合并相邻的L673-723与L725-756为一个锚点减少链接碎片]

第227至228页的装载源码摘录跳过了映射循环。完整代码提交新地址空间后，按主程序的`PT_LOAD`建立映射，处理文件数据之后的零填充，再通过`load_elf_interp()`处理解释器自己的可加载段。[flush_old_exec()和初始栈设置](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L845-L868) · [elf_map()映射主程序段](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L977-L1002) · [补零并调用load_elf_interp()](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1035-L1070)

**2. 为两个入口分别传值并写入返回现场。** 第228页的`load_elf_interp()`返回解释器的装载调整量，内核加上解释器ELF头的`e_entry`，得到供`start_thread`使用的`elf_entry`。没有解释器时，此变量取主程序的运行入口。第222页将`load_elf_interp()`写成动态链接器的起点，第228页的代码明确了它用于映射和计算地址，首次用户态取指由算出的`elf_entry`决定。[load_elf_interp()返回装载调整量](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L659-L665) · [load_elf_binary()选择elf_entry](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1056-L1085)[修改原因 删去纯“load_elf_interp()签名”冗余链接]

接着，内核调用`start_thread(regs, elf_entry, bprm->p)`将选出的入口和新用户栈顶写入恢复现场（第228至230页）：第229页摘录的是x86-64原生实现，`regs->ip`、`regs->sp`分别决定返回用户态时的取指地址和栈顶；第230页摘录的ARM64实现设置`regs->pc`、`regs->sp`。执行教材的32位x86 ELF时，需要支持i386 ABI；若从支持32位兼容的x86-64内核运行，兼容装载入口也会调用共用的`start_thread_common()`。[向start_thread传入elf_entry和栈顶](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1153-L1155) · [start_thread_common()写入ip和sp](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L449-L490) · [兼容装载器选择compat_start_thread](https://github.com/gregkh/linux/blob/v5.4.34/fs/compat_binfmt_elf.c#L104-L107)[修改原因 将start_thread紧接在计算elf_entry之后，缩短查找“首次返回用户态用哪个入口”的跳转步数；同时补出第230页ARM64的start_thread，并将锚点前移至L449包含static void]

与此同时，在调用`start_thread()`之前，内核先通过`loc->elf_ex.e_entry += load_bias`校正主程序入口，再调用`create_elf_tables()`将`argc`、`argv`、`envp`和辅助向量写入新用户栈——其中`AT_ENTRY`保存校正后的主程序入口，`AT_BASE`传递解释器的装载基址（注意：教材第220页仅概述参数和环境就位，第228页代码摘录在此处用省略号跳过了`load_bias`调整与`create_elf_tables()`，需对照下列源码复核）。[主程序e_entry加装载偏移](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1035-L1037) · [create_elf_tables()设置AT_BASE和AT_ENTRY](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L247-L254) · [create_elf_tables()填写初始栈](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L305-L341)[修改原因 合并原L98和L100两段同属create_elf_tables()的碎片段落、删去纯“create_elf_tables()签名”链接，并补标教材第228页省略号跳过了load_bias与create_elf_tables()]

**3. 从解释器入口交接到程序入口。** 以glibc 2.31的i386实现为例，解释器启动后读取辅助向量的`AT_ENTRY`，装入依赖库，完成启动所需的重定位。启用延迟绑定时，部分函数符号可以等到首次调用时再解析。[_dl_sysdep_start()读取AT_ENTRY](https://github.com/bminor/glibc/blob/glibc-2.31/elf/dl-sysdep.c#L86-L139) · [dl_main()装入依赖库](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L1799-L1806) · [dl_main()处理重定位](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L2255-L2267)

解释器启动汇编在初始化后跳到主程序入口。第222至223页和第228页把程序的ELF入口说成`main`。以这里核对的glibc启动代码为例，程序入口通常是`_start`，`_start`把`main`传给`__libc_start_main`，由C运行库完成启动后调用。[解释器启动汇编的最终跳转](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/dl-machine.h#L160-L212) · [_start把main交给运行库](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/start.S#L95-L114) · [运行库调用main](https://github.com/bminor/glibc/blob/glibc-2.31/csu/libc-start.c#L334-L342)

**4. 用第221页的`hello.dynamic`回显核对路径。** 回显类型为`DYN`（`ET_DYN`），主程序文件入口为`0x420`。`INTERP`的`Offset=0x154`、`FileSiz=0x13`字节，与`readelf -S`的`.interp`行对应。第221页的`readelf -p .interp hello.dynamic`显示`/lib/ld-linux.so.2`。结合第213页将该文件构建为动态链接主程序的用途、`ET_DYN`类型和`PT_INTERP`，可按Linux 5.4.34中PIE（位置无关可执行文件）的分支理解装载。在该分支中，主程序计算自己的装载偏移，启用地址随机化时该偏移还受到随机化影响。[ELF gABI第2.1节e_type与e_entry](https://gabi.xinuos.com/elf/02-eheader.html#contents-of-the-elf-header) · [load_elf_binary()选择ET_DYN的PIE装载位置](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L927-L974)

第213页展示的命令是`gcc hello.o -o hello.dynamic -m32`。**待核实**的是原构建中生效的PIE链接选项。要区分工具链默认配置和实际传参，需要原构建记录，或在原工具链下用`gcc -### hello.o -o hello.dynamic -m32`查看驱动准备执行的命令。复查其他构建时，替换为实际输入文件、输出名及目标架构选项。[GCC Link Options中的-pie](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html#index-pie) · [GCC Overall Options中的-###](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html#index-_0023_0023_0023)

第221页称有9条程序头，刊出的`readelf -l`只有`PHDR`和`INTERP`两行，样例的完整`LOAD`布局须读取原文件。**待核实**的还有该样例某次执行的两个实际入口地址。给定主程序在该次执行的装载偏移，主程序运行入口是`0x420`加这个偏移。解释器入口可用实际解释器文件的`e_entry`加该次的`AT_BASE`核对。复现需要支持对应ELF架构的Linux、实际解释器及依赖，并记录同一次执行的辅助向量或调试器看到的首条用户态指令。[getauxval(3)的AT_BASE和AT_ENTRY](https://man7.org/linux/man-pages/man3/getauxval.3.html#DESCRIPTION)

## 学习体会

把两章连起来复习时，我会从Shell创建子进程再换入程序的过程入手。`fork()`这一步重点追两个任务的返回现场，尤其是父进程在哪里写入子PID，子进程的`0`在哪里预置。`execve()`这一步重点看当前任务的指令指针和用户栈被设成什么值，再检查控制权有没有经过动态链接器。

以后做实验，可以先使用同一份静态`hello`核对节和段的两种文件视图，再在支持相应架构的环境中调试动态程序。前者可以从文件字段复算偏移与段大小，后者需要同时记录程序头、辅助向量和首条用户态指令，才能把磁盘上的入口值与运行地址对上。
