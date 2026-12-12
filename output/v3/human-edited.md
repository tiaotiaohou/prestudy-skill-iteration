# Linux内核课程预习作业[修改原因 继v2出现“（Phase 4）”后本轮再次带出“（Phase 5）”，删去迭代阶段元信息]

## 预习范围

教材为孟宁、娄嘉鹏的《庖丁解牛Linux操作系统分析》。下文引用书内页码。

- 第5章《进程的描述和创建》，第154至197页。第5.1节是进程描述符、状态和亲缘关系，第5.2节是地址空间和大页，第5.3节是进程创建及子进程的初始现场。
- 第6章《可执行程序工作原理》，第198至233页。第6.1节是ELF格式，第6.2节是构建过程，第6.3节是链接与库，第6.4至6.5节是ELF加载以及系统调用、`fork()`和`execve()`的联系。

## 学习理解

### 第5章《进程的描述和创建》

以Shell通过`fork()`启动外部程序前的准备为例。创建成功时，执行链是**Shell进入内核 → 建立子任务和初始现场 → 子任务入队 → 首次被调度时从`ret_from_fork`返回用户态**。父任务走原来的系统调用返回路径，两条路径随后都能继续执行`fork()`调用之后的代码。（第177至197页）

- **第5.1节，第154至162页。** `task_struct`关联每个任务的调度状态、父子关系、地址空间及文件等信息。调度时，架构相关的`thread`成员和内核栈共同保存切换所需的现场。第155页图5-1适合用来区分这些字段各自指向的对象。
- **第5.2节，第163至172页。** `mm_struct`描述用户地址空间，虚拟内存区域（VMA）记录地址区间、权限及映射对象等属性，页表负责地址转换。第169至172页的显式大页示例需要内核支持和可用的大页池。一个大页转换项可以覆盖更多地址，性能变化还取决于访存模式和分配条件。[HugeTLB Pages的Overview节](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html#overview)
- **第5.3节，第172至197页。** 启动阶段以静态定义的`init_task`表示0号任务，`rest_init()`创建`kernel_init`和`kthreadd`。普通`fork()`在已有的用户任务中发起，内核为子任务分配描述符和内核栈，再按创建参数初始化资源。x86-64和ARM64的首次内核执行位置都是`ret_from_fork`，具体保存位置由各自的上下文结构决定。

### 第6章《可执行程序工作原理》

沿用Shell的例子，子进程成功执行动态链接的外部程序时，控制权沿**`execve()`装载主程序和解释器 → 解释器入口 → 主程序ELF入口 → C运行库调用`main()`**交接。对书中不带解释器的静态`hello`，内核直接设置主程序入口。（第218至230页）

- **第6.1节，第198至204页。** 可重定位文件、可执行文件和共享目标文件用到ELF的不同视图。ELF头记录类型和表的位置，节头表描述用于链接和分析的内容，程序头表提供构造运行映像所需的范围和属性。
- **第6.2节，第204至208页。** 教材从`hello.c`出发，依次经过预处理、编译、汇编、链接。汇编得到的`hello.o`已有数据与指令的节，还可含有供链接器处理的符号及重定位信息，链接后才确定输出文件的整体布局。
- **第6.3节，第208至217页。** 符号解析确定引用对应哪个定义，重定位据此修正引用。静态链接在构建时纳入所需库代码。动态链接保留供运行时处理的依赖和重定位信息。程序也可运行到需要某功能时，用`dlopen()`打开共享库，再用`dlsym()`查找符号。
- **第6.4至6.5节，第218至233页。** 在原进程内执行`execve()`时，内核装载新映像、布置用户栈并改写保存的指令指针和栈指针。成功后返回用户态的目标取决于有没有`PT_INTERP`。教材用这个返回现场的变化和`fork()`的两路返回作比较。[execve(2)的DESCRIPTION](https://man7.org/linux/man-pages/man2/execve.2.html#DESCRIPTION)

## 阅读中的问题及解答

### 1. `task_struct`通过哪些字段表示进程状态和父子关系？

第154至155页第5.1.1节摘录了`struct task_struct`，图5-1标出了状态和父任务指针。第156至157页第5.1.2节补充了状态常量，第158页第5.1.3节给出了父指针与子进程链表的结构。

| 内容 | 字段 | 结合教材怎样读 |
| --- | --- | --- |
| 可运行性和等待状态 | `state` | 第156页图5-2的就绪与正在运行都对应`TASK_RUNNING`（`0x0000`）。两者按任务此时是否在CPU上执行区分。第177页谈新任务入队时，将Linux的“运行队列（runqueue）”与操作系统原理的“就绪队列”对应。[修改原因 补出第156页的状态区分与第177页的队列术语对照]第157页的`TASK_INTERRUPTIBLE`（`0x0001`）、`TASK_UNINTERRUPTIBLE`（`0x0002`）分别表示两种等待状态。 |
| 退出阶段 | `exit_state` | 第156页正文提到退出状态字段，第157页给出`EXIT_ZOMBIE`（`0x0020`）和`EXIT_DEAD`（`0x0010`）。前者用于已退出而等待回收的任务，后者用于最终回收阶段。它们是独立于`state`的状态位。 |
| 父任务 | `real_parent`和`parent` | 按第158页的结构注释，`real_parent`指向亲缘关系上的父任务，`parent`关联`SIGCHLD`通知和`wait4()`报告对象。普通未被跟踪的子进程通常两者相同，被`ptrace`跟踪时`parent`可指向跟踪者。 |
| 子任务和兄弟任务 | `children`和`sibling` | `children`是本任务的直接子进程链表表头。子任务通过自己的`sibling`节点加入父任务的双向链表，兄弟关系可沿这条链表遍历。 |

例如，第159页图5-3中，遍历P₀的`children`能找到P₁、P₂和P₃的`sibling`节点。查找P₄时需要沿P₃的`children`继续遍历。第158页另外列出的`tasks`用于全局进程链表，与这里的子进程链表有各自的节点。

**查证依据。** 以Linux 5.4.34为准。第154页结构中的简短注释把正值概括为停止态，第157页的完整宏定义还给出了等待等状态。内核创建子进程时将其`sibling`接入`real_parent->children`，也用单独一条语句接入全局`tasks`链表。[state和exit_state的状态位](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L64-L92) · [real_parent、parent、children和sibling的定义](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L801-L811) · [copy_process()插入子进程链表](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2189-L2194) · [__ptrace_link()更新parent](https://github.com/gregkh/linux/blob/v5.4.34/kernel/ptrace.c#L62-L75)

### 2. 从`fork()`到子进程第一次运行，内核做了哪些准备？父、子进程怎样取到返回值？

普通用户进程创建成功时，第197页图5-7可读为两条路径。

- **父进程**　`fork()` → `_do_fork()` → `copy_process()`准备子任务 → `wake_up_new_task()`使子任务可运行 → 通过系统调用返回子进程PID。
- **子进程**　首次被调度 → 切换至子任务的内核栈 → `ret_from_fork` → 恢复复制自父进程的用户寄存器现场（普通`fork()`中保留原用户态指令指针`rip`/`pc`和用户栈`sp`，并把返回值寄存器设为`0`）→ 在`fork()`调用的下一条指令处继续执行并得到`0`。[修改原因 补明子进程链路保留了父进程的用户态rip/pc与sp，让读者只看开头链路即可明白为何从fork()之后续行]

这里采用教材第5.3节及Linux 5.4.34的实现。使用glibc NPTL时，用户态`fork()`包装函数可通过具有等效语义的`clone`进入内核，此版本的两个系统调用入口都走`_do_fork()`。[fork系统调用入口](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2446-L2458) · [clone系统调用入口](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2492-L2512)[修改原因 原锚点#L2497从函数左花括号开始，前移至#L2492以包含SYSCALL_DEFINE5(clone, ...)声明] · [fork(2)的VERSIONS](https://man7.org/linux/man-pages/man2/fork.2.html#VERSIONS)

1. **建立子任务并处理资源。** 第185至189页的`copy_process()`把父任务当作模板，调用`dup_task_struct()`分配和初始化任务描述符，为子任务另配内核栈，再准备调度状态、文件表、信号和地址空间，构造子任务现场并分配PID。普通`fork()`没有`CLONE_VM`，子进程有独立的地址空间，私有可写页可先共享物理页，写入时触发写时复制。继承的文件描述符仍可引用相同的打开文件描述。[dup_task_struct()分配描述符和内核栈](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L856-L887) · [copy_process()准备资源、现场和PID](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1977-L2028) · [copy_mm()按CLONE_VM选择共享或复制](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1399-L1417) · [fork(2)的DESCRIPTION和NOTES](https://man7.org/linux/man-pages/man2/fork.2.html#DESCRIPTION)
2. **构造首次调度现场。** 第191至192页的x86-64代码通过`*childregs = *current_pt_regs()`把父任务陷入内核时保存的用户寄存器快照（含用户态返回地址`rip`和用户栈`sp`）复制到子任务的`pt_regs`，再令`childregs->ax = 0`；由此既保证了子进程返回用户态后恰好从`fork()`之后继续，又使`ax`成为子进程看到的返回值`0`。子任务的`thread.sp`指向`fork_frame`，其中的`ret_addr`指向`ret_from_fork`（教材第191至192页对照了两个版本和架构均不同的示例。Linux 3.18.6的32位x86 `copy_thread()`把`ret_from_fork`存入`thread.ip`，Linux 5.4.34的x86-64 `copy_thread_tls()`把它存入内核栈`fork_frame`的`frame->ret_addr`）。切换时装入这个栈指针，子任务从预设地址开始运行，完成`schedule_tail()`后走用户态恢复路径。教材第196至197页的ARM64摘录同样先复制`*current_pt_regs()`，将`cpu_context.pc`设为`ret_from_fork`、`cpu_context.sp`设为`childregs`，并令`childregs->regs[0] = 0`将用户态返回寄存器X0清零。摘录把函数写作`copy_thread()`，核对的5.4.34稳定版中为`copy_thread_tls()`。[修改原因 补出复制current_pt_regs()保留rip/pc的因果说明、教材第191至192页的thread.ip/fork_frame对照及两处示例各自的版本和架构、ARM64具体赋值，并将copy_thread_tls锚点前移至#L374包含函数签名][copy_thread_tls()设置栈帧和ax](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L374-L410) · [__switch_to_asm切换内核栈](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L282-L329) · [ret_from_fork恢复路径](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L333-L346) · [ARM64初始化子进程X0](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L363-L383) · [ARM64初始化内核PC和SP](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L414-L421)
3. **入队并分别返回。** 第184页的`_do_fork()`用`pid_vnr()`取得子进程PID并保存为`nr`，唤醒子任务后在父进程路径`return nr`。原生x86-64的系统调用分派把这个结果写入父任务的`pt_regs.ax`。第156页图5-2从就绪态开始画，补看调度源码可知，初始化时的`TASK_NEW`在`wake_up_new_task()`中改为`TASK_RUNNING`，子任务才入队。入队后父子谁先继续由调度决定。[_do_fork()取得PID、唤醒并返回](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2356-L2392) · [do_syscall_64()写入父任务ax](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/common.c#L278-L294) · [sched_fork()置TASK_NEW](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2840-L2850) · [wake_up_new_task()置TASK_RUNNING并入队](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2944-L2969)

第177至179页第5.3.2节用`pid = fork()`分支示例展示了用户态结果。父任务用正PID进入父分支，子任务用`0`进入子分支。教材第178页图5-5画的是两条代码路径，第179页正文说明执行先后不固定。在该示例中，父进程成功执行`wait(NULL)`后才打印完成提示。创建失败时，调用方得到`-1`，并由库设置`errno`。[fork(2)的RETURN VALUE](https://man7.org/linux/man-pages/man2/fork.2.html#RETURN_VALUE)

### 3. 对同一个ELF文件，节表和程序头表各描述什么？

以第6.1.2节的32位x86静态`hello`为例。第199页给出的构建命令是`gcc -o hello hello.c -static -m32`，需要支持32位x86的工具链和相应的静态库、启动文件。下列命令检查同一份产物。检查其他ELF时，把`hello`换成实际文件路径。

```sh
readelf -S hello
readelf -l hello
```

| 视图 | 表中的对象 | 可核对的字段 |
| --- | --- | --- |
| 节头表（链接视图，`-S`） | `.text`、`.data`、`.bss`、符号表等节（Section），供编译器和链接器使用，可重定位文件必备 | 节名、`Type`、`Addr`、`Off`、`Size`和`Flg`。`Addr`是节的虚拟地址字段，`Off`是从文件开头算起的字节偏移。 |
| 程序头表（执行视图，`-l`） | `LOAD`等段（Segment）及其他装载信息，链接器按布局组织段并生成程序头，装载器按`PT_LOAD`映射。 [GNU ld程序头布局](https://sourceware.org/binutils/docs/ld/PHDRS.html) | `Type`、`Offset`、`VirtAddr`、`FileSiz`、`MemSiz`、`Flg`、`Align`。用`Section to Segment mapping`核对多节与段的对应关系。[修改原因 补上教材第199、201至202页区分的“链接视图（Section）”与“执行视图（Segment）”核心术语及适用对象] |

以第201至203页的实际回显交叉核对。

- **`.text`怎样落入第一个`LOAD`。** 第201页的`.text`行是`PROGBITS`，`Addr=0x080482d0`，`Off=0x2d0`，`Size=0x733d4`字节，标志`AX`表示分配到内存且含有可执行指令。第202页第一个`LOAD`的`Offset=0`、`VirtAddr=0x08048000`，权限为`RE`。节起点相对段起点的虚拟地址差为`0x080482d0 - 0x08048000 = 0x2d0`字节，文件偏移差同样为`0x2d0 - 0 = 0x2d0`字节，与第202页底部段号`00`包含`.text`一致。第202页用`.text`说明`PROGBITS`，同一份节表的`.data`也使用这一类型，可结合节名和标志判断用途。
- **第二个`LOAD`为什么需要零填充，以及为何不能把`3620`字节直接等同于`.bss`大小。** 第202页该段为`RW`，`Offset=0x0a1f5c`、`VirtAddr=0x080eaf5c`、`FileSiz=0x01024`、`MemSiz=0x01e48`，两者的单位都是字节。按`PT_LOAD`规则，内存末尾多出的`0x01e48 - 0x01024 = 0xe24`字节（3620字节）填零；且该段文件数据止于`0x0a1f5c + 0x01024 = 0x0a2f80`（对应虚址`0x080ebf80`，正好与第201页`.bss`的`Off=0a2f80`、`Addr=080ebf80`衔接）。但仅凭教材回显**不足以确定`.bss`本身的大小**，原因有二：一是第201页的`.bss`行只刊到`Off`，缺印了`Size`（`sh_size`）与后续列，无法从节头表直接读出`.bss`长度；二是第203页顶部段号`01`的节段映射列出了`.tdata .init_array .fini_array .jcr .data.rel.ro .got.plt .data .bss __libc_freeres_ptrs`，其中在`.bss`之后还列出`__libc_freeres_ptrs`。确定各节和可能的对齐填充占用的范围，需要完整节头中的地址、大小、类型和对齐信息。`3620`字节表示整个第`01`号`LOAD`段末尾的零填充总量。**待核实**的是这份文件的`.bss`节大小，需要原始`hello`或完整的`readelf -SW hello`回显才能读出`sh_size`。[修改原因 对照教材第201至203页，补出01号段末尾与.bss起点的偏移衔接、第203页排在.bss之后的__libc_freeres_ptrs节，讲透为何3620字节不能等同于.bss本身大小]

**查证依据。** 第203页给出选项说明，第202页程序头回显共6条，其中2条为`LOAD`。需要注意教材第203页第6.1.3节将`-s`、`-r`表述为“符号表段”“可重定位段”，此处口语中的“段”实际指节头表中的**节（section）**，并非程序头表中的**段（segment）**。[修改原因 标明教材第203页“节/段”术语混用之处，避免读者将节表项与程序头段混淆]GNU Binutils手册确认大写`-S`查节头、小写`-l`查程序头，小写`-s`用于查符号。规范的节类型、节标志与`PT_LOAD`条目说明了回显各字段的含义。[GNU readelf的-l选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-program-header-information) · [GNU readelf的-S选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-section-information) · [ELF gABI第3.2节Section Header Table Entry](https://gabi.xinuos.com/elf/03-sheader.html#section-header-table-entry) · [ELF gABI第7.2节Segment Types](https://gabi.xinuos.com/elf/08-pheader.html#segment-types)

### 4. `execve()`怎样装载ELF并设置执行起点？两个入口分别何时使用？

下面对照含`PT_INTERP`的动态示例和无`PT_INTERP`的静态`hello`。`PT_INTERP`是记录程序解释器路径的程序头项。[修改原因 开头并列列出动态与静态两条路径，并标出静态链接同样经_start和__libc_start_main进入main()，避免静态路径藏在后文句末]

- **动态链接程序（含`PT_INTERP`，且解释器可执行、依赖满足）**：**内核映射主程序和解释器 → 首次回到用户态，执行解释器入口 → 动态链接器加载依赖并完成重定位，按`AT_ENTRY`跳转 → 主程序ELF入口（常规glibc为`_start`）→ C运行库`__libc_start_main()`调用`main()`**。
- **静态链接程序（无`PT_INTERP`，如第220页静态`hello`）**：**内核映射主程序 → 首次回到用户态，直接执行主程序ELF入口（第220页为`0x804887f`，常规glibc为`_start`）→ C运行库`__libc_start_main()`调用`main()`**。

以Linux 5.4.34的ELF装载路径核对第6.4节，以glibc 2.31的i386启动代码说明与教材32位`hello.dynamic`相同架构下的控制权交接。

1. **识别文件并建立新映像。** 第223至227页的调用链从`execve()`经过`search_binary_handler()`，由已注册的`load_elf_binary()`检查ELF魔数、文件类型、架构并读取程序头。遇到`PT_INTERP`时，从其`p_offset`开始按`p_filesz`读解释器路径并打开相应文件。装载器提交新地址空间后，以主程序的`PT_LOAD`为依据建立映射、处理需要补零的内存，再用`load_elf_interp()`映射解释器。第227至228页节选跳过了中间的映射循环，下列源码补足这一步。[search_binary_handler()尝试注册的装载器](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1636-L1665) · [load_elf_binary()识别ELF并读取PT_INTERP](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L701-L756) · [flush_old_exec()和用户栈设置](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L845-L868) · [elf_map()按LOAD段映射主程序](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L977-L1002) · [零填充和装载解释器](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1035-L1070)
2. **设置首次用户态取指位置和用户栈。** 第228页代码选定`elf_entry`。有解释器时，这个值是**解释器ELF头的`e_entry`加上解释器的装载偏移**。辅助向量中的`AT_ENTRY`则保存**主程序ELF头的`e_entry`加上主程序的装载偏移**，同时用`AT_BASE`传递解释器的装载基址。内核把辅助向量同`argc`、`argv`、`envp`放到新用户栈（注意：教材第228页摘录用省略号跳过了`loc->elf_ex.e_entry += load_bias`与`create_elf_tables()`，需按下列`binfmt_elf.c`源码复核）。`start_thread`将选定的入口和栈顶写入返回用户态时恢复的寄存器：第229页展示x86-64的`regs->ip`、`regs->sp`（同版x86-64内核的32位兼容路径也经`start_thread_common`设置这两个字段），第230页展示ARM64的`regs->pc`、`regs->sp`。对于第220页没有`PT_INTERP`的静态`hello`，首次用户态执行用的是主程序入口`0x804887f`。[修改原因 补明第228页省略了load_bias调整与create_elf_tables()、补出第230页ARM64的start_thread与第220页入口0x804887f，并将process_64.c锚点前移至#L449以包含start_thread_common签名][校正主程序e_entry](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1035-L1036) · [选择返回用户态的elf_entry](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1056-L1085) · [create_elf_tables()设置AT_BASE和AT_ENTRY](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L247-L254) · [create_elf_tables()布置参数和辅助向量](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L305-L341) · [以elf_entry和bprm->p调用start_thread](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1153-L1155) · [兼容ELF装载器选用compat_start_thread](https://github.com/gregkh/linux/blob/v5.4.34/fs/compat_binfmt_elf.c#L104-L107) · [start_thread_common/start_thread/compat_start_thread设置IP与SP](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L449-L490)
3. **动态链接器把控制权交给主程序。** 内核返回用户态时，先在解释器入口取指。以glibc为例，解释器读取`AT_ENTRY`，装入依赖并完成启动所需的重定位，之后跳到主程序入口。常规C程序的ELF入口是启动例程`_start`，它将`main`交给`__libc_start_main`，运行库完成启动工作后调用`main()`。第222页把`load_elf_interp()`称作动态链接器起点，第228页源码显示该函数在内核中计算装载调整量，解释器入口由后面的加法得到。第222至223页和第228页把程序入口写成`main`，glibc的启动代码显示还要经过`_start`与运行库。[_dl_sysdep_start()读取AT_ENTRY](https://github.com/bminor/glibc/blob/glibc-2.31/elf/dl-sysdep.c#L129-L137) · [dl_main()加载共享库依赖](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L1799-L1806) · [dl_main()处理重定位](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L2255-L2267) · [i386解释器初始化并跳到程序入口](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/dl-machine.h#L160-L212) · [_start传入main并调用__libc_start_main](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/start.S#L95-L114) · [__libc_start_main调用main](https://github.com/bminor/glibc/blob/glibc-2.31/csu/libc-start.c#L334-L342)

**按教材回显复核。** 第213页使用已生成的32位`hello.o`，以`gcc hello.o -o hello.dynamic -m32`链接。第221页的`readelf -l hello.dynamic`回显显示`DYN (Shared object file)`、入口虚拟地址`e_entry=0x420`和`PT_INTERP`。这个样例作为主程序执行，Linux 5.4.34对带解释器的`ET_DYN`主程序使用PIE装载路径。`ET_DYN`也是共享对象可用的ELF文件类型。若要确定教材构建时的默认PIE选项，还需要当时的工具链配置。内核将主程序的`e_entry`加上本次`load_bias`，把调整后的入口写入`AT_ENTRY`。第220页的静态`hello`为`ET_EXEC`，ELF头记录的入口虚拟地址为`0x804887f`。[修改原因 对照教材第220与221页的ELF类型、解释器和入口值，写明本例的装载条件] [ELF gABI文件头](https://gabi.xinuos.com/elf/02-eheader.html) · [带解释器的ET_DYN装载分支](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L927-L965)

教材同页的`INTERP`的文件偏移是`0x154`、长度是`0x13`字节，与同页`readelf -S hello.dynamic`中的`.interp`行一致。`readelf -p .interp hello.dynamic`同页回显的路径是`/lib/ld-linux.so.2`。这些值取自书中的32位产物，复查其他程序时应换成实际文件名，并以该程序的`PT_INTERP`路径为准。[GNU readelf的-p选项](https://sourceware.org/binutils/docs/binutils/readelf.html#readelf) · [ELF gABI第8.1节Program Interpreter](https://gabi.xinuos.com/elf/09-dynamic.html#program-interpreter)

第221页标明共有9条程序头，只展示了`PHDR`和`INTERP`两行，具体`LOAD`布局需用原文件的完整`readelf -l`回显核对。**待核实**的是书中样例某次执行的两个实际入口地址。需要支持32位x86 ELF且安装对应解释器的Linux环境，读取实际解释器文件的`readelf -h`入口值，并取得同一次执行的`AT_BASE`、`AT_ENTRY`或调试器的首条用户态指令地址。书中的`0x420`是主程序文件记录的值，运行时主程序入口还要计入本次装载偏移。[getauxval(3)中的AT_BASE和AT_ENTRY](https://man7.org/linux/man-pages/man3/getauxval.3.html#DESCRIPTION)

## 学习体会

复习这两章可以沿着Shell创建子进程再加载程序的路线走一遍。看到`fork()`的两个返回值时，分别追到父任务正常返回时写入的寄存器和子任务预先准备好的寄存器。看到`execve()`成功时，则检查哪一个地址被写成了返回用户态的指令指针。两个例子都要读寄存器现场，变化的原因各有对应的代码。

实验时可先用同一份静态`hello`验证`.text`的节偏移和段偏移关系，再在能运行对应ELF的Linux环境里查看动态程序的第一条用户态指令及其辅助向量。前者可以用文件字段计算，后者要以实际映射和调试记录为依据。
