# Linux内核预习作业

## 预习范围

教材为孟宁、娄嘉鹏的《庖丁解牛Linux操作系统分析》。下文均用书内页码。

- 第5章《进程的描述和创建》，第154至197页。第5.1节讲进程描述、状态与亲缘关系，第5.2节讲地址空间与大页，第5.3节讲进程创建和子进程的首次运行。
- 第6章《可执行程序工作原理》，第198至233页。第6.1节讲ELF格式，第6.2节讲程序构建，第6.3节讲链接与库，第6.4节讲程序装载，第6.5节梳理系统调用、`fork()`和`execve()`的联系。

## 学习理解

### 第5章《进程的描述和创建》

- **进程描述与调度（第154至162页）。** 教材的“进程描述符”是Linux的`task_struct`，记录一个任务的状态、父子关系和资源引用。图5-2把原理上的就绪和运行分开，判据是任务是否正在CPU上执行。Linux 5.4.34用`TASK_RUNNING`表示这两种情况，任务切换时还要使用内核栈和架构相关的`thread`字段。
- **进程地址空间（第163至172页）。** `mm_struct`描述用户地址空间，VMA记录各区间的范围、权限及映射信息，页表用于地址转换。书中的显式大页示例要求系统支持大页且池中有可分配的大页。页变大后，同样多的TLB条目可以覆盖更多地址。
- **创建进程（第172至197页）。** 内核启动时已有预先定义的`init_task`，之后由`rest_init()`启动`kernel_init`和`kthreadd`。普通`fork()`从已有任务出发，准备子任务的资源、内核栈和寄存器，再把它放入调度器的运行队列。图5-2所称“就绪队列”对应这里的可调度阶段，入队后由调度器决定何时执行。

### 第6章《可执行程序工作原理》

- **文件格式与程序构建（第198至208页）。** 预处理、编译、汇编把`hello.c`变成可重定位的`hello.o`，链接器解析符号、处理重定位并确定输出布局。第206页的“代码段”“数据段”等是传统叫法，在该页的ELF节头语境下，`.text`、`.data`、`.bss`是节（section）。第202页的`LOAD`属于程序头所描述的段（segment），一个段能覆盖多个节。链接器组织输出节和段，内核装载器用程序头建立映射。
- **链接与库（第208至217页）。** 静态链接在构建时纳入所需库代码。动态链接保留依赖和重定位信息，由用户态动态链接器处理启动所需的依赖和符号。程序运行期间也可用`dlopen()`和`dlsym()`主动打开共享库和查找符号。
- **装载与控制权交接（第218至233页）。** 以Shell运行外部程序为例，先用`fork()`创建子进程，再由子进程调用`execve()`。成功时，内核在调用进程内换入新程序映像，设置初始用户栈和返回用户态的取指地址。带`PT_INTERP`的程序先从解释器入口执行，再由解释器把控制权交给主程序。

## 阅读中的问题及解答

### 1. `task_struct`通过哪些字段表示进程状态和父子关系？

以第5.1节和Linux 5.4.34的结构为准。判读时先区分记录任务可运行性的`state`和记录退出阶段的`exit_state`，再沿父指针或子进程链表查亲缘关系。

| 字段 | 含义 | 教材位置 |
| --- | --- | --- |
| `state` | `TASK_RUNNING=0x0000`涵盖就绪和正在CPU上运行（按是否占用CPU区分；内核“运行队列”对应OS原理“就绪队列”）。等待事件时可能设为`TASK_INTERRUPTIBLE`或`TASK_UNINTERRUPTIBLE`。 | 第154至157页，结构、图5-2及状态位（队列术语另见第157、177页） |
| `exit_state` | `EXIT_ZOMBIE`表示任务已退出并等待回收，`EXIT_DEAD`用于最终回收阶段。 | 第156至157页，退出状态说明和宏 |
| `real_parent`、`parent` | 前者指向亲缘关系上的父任务，后者关联`SIGCHLD`和`wait4()`报告对象。普通未被跟踪的子进程中两者通常相同。 | 第158页，父指针的声明和注释 |
| `children`、`sibling` | 前者是本任务的直接子进程链表表头，后者是本任务接入父任务子链表的节点。兄弟任务在同一条链上。 | 第158至159页，结构和图5-3 |

[修改原因 在第1题表格内补全第156页区分就绪与运行的判据及第157、177页运行队列与就绪队列的术语对应，保证单题自足]

第154页结构旁的简短注释把正值概括为停止态，第157页列出的状态位还包括等待等状态。`parent`与`real_parent`可以在跟踪时分开，例如`__ptrace_link()`会把`parent`设为跟踪者。[state和exit_state的状态位](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L64-L99) · [父指针与子链表字段](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h#L801-L811) · [__ptrace_link()设置parent](https://github.com/gregkh/linux/blob/v5.4.34/kernel/ptrace.c#L67-L75)

在图5-3中，可以从P₀的`children`找到P₁、P₂和P₃的`sibling`，再从P₃的`children`找到P₄。第158页还列了全局进程链表的`tasks`节点，源码分别插入这两条链表。[copy_process()插入sibling和tasks](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2189-L2194)

### 2. 从`fork()`到子进程第一次运行，内核做了哪些准备？返回值怎样交给父、子进程？

从普通用户进程发起`fork()`看，第197页图5-7和第184至185页摘录涉及三条路径。

| 条件 | 从申请到返回 |
| --- | --- |
| 创建成功，父进程 | `_do_fork()`调用`copy_process()`、经`pid_vnr()`取子PID并唤醒子任务 → `_do_fork()`返回子PID，系统调用分派写入父任务`pt_regs.ax` → 原系统调用返回，父进程得到子PID。 |
| 创建成功，子进程首次被选中 | `copy_thread_tls()`已复制父任务`pt_regs`（保留续行地址）并预置`childregs->ax = 0`（ARM64为`regs[0] = 0`）→ 切到新内核栈并运行`ret_from_fork` → 恢复用户态现场 → 子进程从`fork()`之后继续并得到`0`。 |
| 创建失败，本题选择内核栈分配失败 | `dup_task_struct()`在分配内核栈时失败并释放描述符 → `copy_process()`早于`wake_up_new_task()`返回`ERR_PTR(-ENOMEM)` → 只有原调用方返回用户态，得到`-1`，`errno=ENOMEM`。 |

[修改原因 补齐开头概要表中两个返回值的设置位置、子进程续行地址来源及失败路径早于wake_up_new_task()的临界位置，让读者只看表就能读清三条路径]

1. **分配任务和资源。** 第184至189页中，`_do_fork()`调用`copy_process()`。其中`dup_task_struct()`为子任务分配描述符和内核栈，随后初始化调度信息、文件、地址空间等资源，准备寄存器现场并分配PID。普通`fork()`的父子各有用户地址空间，私有可写页可以先共用物理页，写入时再按写时复制处理。[dup_task_struct()分配描述符和内核栈](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L856-L887) · [copy_process()准备资源、现场及PID](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1977-L2028) · [fork(2)的NOTES中写时复制](https://man7.org/linux/man-pages/man2/fork.2.html#NOTES)
2. **设置首次内核入口和用户态续行地址。** 第191至192页的Linux 5.4.34原生x86-64示例里，系统调用进入时把用户态续行地址保存到`pt_regs.ip`。`copy_thread_tls()`把这份寄存器现场复制到子任务的`pt_regs`，把返回值字段`childregs->ax`设为`0`，并让`thread.sp`指向新栈上的`fork_frame`，其中`ret_addr`指向`ret_from_fork`。因此首次被调度的内核入口由`ret_addr`决定，恢复后的用户态续行位置由复制来的`pt_regs.ip`决定。[entry_SYSCALL_64保存用户续行地址](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L145-L173) · [copy_thread_tls()设置栈帧、复制现场并清零ax](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L374-L412)
3. **入队并交付返回值。** 教材第156页从任务就绪后画起。Linux 5.4.34的`sched_fork()`先设`TASK_NEW`，`_do_fork()`在子任务准备好后调用`wake_up_new_task()`，后者设`TASK_RUNNING`并入队。父、子何时各自继续由调度决定。[sched_fork()设置TASK_NEW](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2840-L2851) · [wake_up_new_task()设置TASK_RUNNING并入队](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c#L2944-L2969)

   - **父进程。** 第184页的`_do_fork()`用`pid_vnr()`取得子进程PID，唤醒子任务后`return nr`。原生x86-64的`do_syscall_64()`把系统调用结果写入父任务的`pt_regs.ax`，父任务沿原系统调用的续行位置返回用户态。[_do_fork()取得子PID、唤醒并返回](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2368-L2392) · [do_syscall_64()交付系统调用结果](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/common.c#L278-L294)
   - **子进程。** 第192页说明子任务从`ret_from_fork`开始，切换细节留到后章。该版x86-64汇编在切换时装入子任务的内核栈，`ret_from_fork`做调度收尾并进入用户态恢复路径。恢复的`ax`使子进程中的`fork()`得到`0`，用户态执行回到保存的续行位置。[__switch_to_asm切换内核栈](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L282-L297) · [ret_from_fork进入用户态恢复路径](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L326-L346)

**架构对照。** 第192至193页的Linux 3.18.6是32位x86示例，`copy_thread()`把`ret_from_fork`放在`thread.ip`，通过`childregs->ax = 0`准备EAX。第196至197页的ARM64摘录称设置函数为`copy_thread()`。Linux 5.4.34的ARM64稳定版代码中该函数为`copy_thread_tls()`，将`cpu_context.pc`设为`ret_from_fork`、`cpu_context.sp`设为`childregs`以准备内核上下文，并复制`*current_pt_regs()`且用`childregs->regs[0] = 0`准备用户态返回寄存器X0。[修改原因 直接补出ARM64的cpu_context.pc与sp具体赋值（ret_from_fork和childregs）及复制pt_regs，避免翻书复核][Linux 3.18.6 x86-32的copy_thread()](https://github.com/gregkh/linux/blob/v3.18.6/arch/x86/kernel/process_32.c#L132-L165) · [Linux 5.4.34 ARM64的copy_thread_tls()设置X0](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L363-L383) · [ARM64设置子任务PC及SP](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L414-L421)

#### 追问　子进程内核栈分配失败

**触发点与回滚。** 假设描述符已经分配，但第189页的`alloc_thread_stack_node()`返回`NULL`。`dup_task_struct()`跳到`free_tsk`，调用`free_task_struct(tsk)`释放刚分配的描述符，再返回`NULL`。教材第189页摘录省略了该清理标签的函数尾部。[dup_task_struct()的栈分配失败分支](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L856-L873) · [free_tsk释放描述符并返回NULL](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L949-L954)

**错误交付。** 第185页显示`copy_process()`收到空指针后跳到`fork_out`，省略了调用前的`retval = -ENOMEM`及该标签的清理和返回语句。源码在`fork_out`先摘除挂入的`delayed.node`再返回`ERR_PTR(retval)`；第184页的`_do_fork()`在`IS_ERR(p)`成立时立刻用`PTR_ERR(p)`还原`-ENOMEM`并返回，早于后方的`get_task_pid()`和`wake_up_new_task(p)`。[修改原因 统一失败路径小标题结构，补出fork_out清理delayed.node的细节，并与第4题追问对齐][copy_process()预置-ENOMEM并跳转](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L1842-L1849) · [fork_out返回ERR_PTR(retval)](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2283-L2288) · [_do_fork()在唤醒前返回错误](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2356-L2380)

**临界分界与谁能继续。** 以`_do_fork()`调用`wake_up_new_task(p)`作为子任务可被调度运行的临界分界：本路径在`dup_task_struct()`阶段即回滚返回（即便是在`copy_process()`更靠后的`copy_creds()`或`nr_threads >= max_threads`处失败，见第185页，也都在`wake_up_new_task()`之前按`bad_fork_*`链逆序回滚）。用户态库把内核负错误码转换成`fork() == -1`且`errno == ENOMEM`，调用方可进入第177页`pid < 0`分支继续执行。此时子任务临时描述符已释放，无子任务入队，也不会出现`ret_from_fork`或返回值`0`。[修改原因 补明以wake_up_new_task()为临界分界，并顺带点出教材第185页后续失败同样在唤醒前回滚，提升边界分析的通用性][fork(2)的RETURN VALUE](https://man7.org/linux/man-pages/man2/fork.2.html#RETURN_VALUE) · [fork(2)的ENOMEM](https://man7.org/linux/man-pages/man2/fork.2.html#ERRORS)

### 3. 同一个ELF的节表和程序头表各描述什么？怎样用`readelf`核对？

判据是表项描述的对象与视图：节头表服务于**链接视图**（描述组成文件的节，可重定位文件必备），程序头表服务于**执行/装载视图**（描述构造进程映像所需的段和其他装载信息，可执行文件必备）。[修改原因 在第3题开头就地补出教材第199、201至202页“链接视图 vs 执行视图”的术语判据]第199页用`gcc -o hello hello.c -static -m32`构建32位x86静态可执行文件，需要相应的32位启动文件和静态库。以下两条命令检查同一产物，复查其他文件时替换`hello`。

```sh
readelf -S hello
readelf -l hello
```

| 命令 | 查看对象 | 核对字段 |
| --- | --- | --- |
| `readelf -S` | 节头（链接视图），如`.text`、`.data`、`.bss` | 节名、类型、虚拟地址`Addr`、文件偏移`Off`、大小`Size`、标志`Flg`和对齐`Al`。 |
| `readelf -l` | 程序头（执行视图），如`LOAD`、`TLS`、`NOTE` | 类型、文件偏移`Offset`、虚拟地址`VirtAddr`、文件与内存大小`FileSiz`和`MemSiz`、权限和对齐。在本例中还可看节到段的对应表。 |

教材第201页展示节头回显，第202至203页展示程序头和节到段的对应关系。第202页的6条程序头中有2条`LOAD`。两条命令的选项见第203页第6.1.3节；另需注意第203页将`-s`、`-r`表述为“符号表段”“可重定位段”，此处口语“段”实指节头表中的节（Section），与`-l`查看的程序头段（Segment）不同。[修改原因 补出教材第203页6.1.3节“节/段”口语混用提醒][GNU readelf的-S选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-section-information) · [GNU readelf的-l选项](https://sourceware.org/binutils/docs/binutils/readelf.html#index-ELF-program-header-information)

**对照`.text`和第一个`LOAD`。** 第201页的`.text`在文件中的范围是`[0x2d0, 0x2d0 + 0x733d4) = [0x2d0, 0x736a4)`，单位为字节，落在第202页第一个`LOAD`的文件范围`[0, 0xa165f)`内。虚拟地址的相对距离为`0x080482d0 - 0x08048000 = 0x2d0`字节，与文件中的相对偏移相同，也与段号`00`列出`.text`相符。`.text`的`AX`表示分配到内存且含有指令，段上的`RE`表示读、执行权限。同一份节表中`.data`也是`PROGBITS`，用途还要结合节名和标志判断。[ELF gABI的节类型和标志](https://gabi.xinuos.com/elf/03-sheader.html#section-type) · [ELF gABI的段权限](https://gabi.xinuos.com/elf/08-pheader.html#segment-permissions)

**核对第二个`LOAD`的零填充范围。** 第202页的文件字节区间为`[0xa1f5c, 0xa1f5c + 0x01024) = [0xa1f5c, 0xa2f80)`，其文件终点`0xa2f80`正好与第201页`.bss`的`Off=0a2f80`一致。[修改原因 补出文件终点0xa2f80与第201页.bss的Off=0a2f80对齐，使文件偏移与虚拟地址双线闭环]从其虚拟起点`0x080eaf5c`分别加上`FileSiz=0x01024`和`MemSiz=0x01e48`，得到零填充的虚拟地址范围`[0x080ebf80, 0x080ecda4)`。按`PT_LOAD`规则，尾部总量为`0x01e48 - 0x01024 = 0xe24`，即3620字节。[ELF gABI的PT_LOAD零填充规则](https://gabi.xinuos.com/elf/08-pheader.html#segment-types)

第201页的`.data`结束于`0x080eb060 + 0x0f20 = 0x080ebf80`，也就是该页`.bss`起点。`.bss`的`NOBITS`表示文件中没有相应的内容字节。第203页段号`01`还在`.bss`后列出`__libc_freeres_ptrs`。节头摘录缺少`.bss`的`Size`、`Al`和后续节的边界，无法从段的总量分出各个节和可能的对齐填充。**待核实**的是`.bss`的确切大小，需要原始`hello`或完整的`readelf -SW hello`回显。[ELF gABI的sh_size、sh_addralign和NOBITS](https://gabi.xinuos.com/elf/03-sheader.html#section-header-table-entry)

### 4. `execve()`怎样装载ELF并设置两个执行入口？

路径由`PT_INTERP`及其解释器的打开结果决定。讨论的内核版本为Linux 5.4.34。

| 条件 | 控制权怎样交接 |
| --- | --- |
| 有`PT_INTERP`，解释器可打开且装载成功 | 内核映射主程序和解释器 → 首次返回用户态进入解释器入口 → 动态链接后按`AT_ENTRY`跳到主程序ELF入口（常规glibc为`_start` → `__libc_start_main()` → `main()`）。 |
| 无`PT_INTERP`且装载成功，如第220页静态`hello` | 内核映射主程序 → 首次返回用户态直接进入主程序ELF入口（第220页为`0x804887f`，常规glibc经`_start` → `__libc_start_main()` → `main()`）。 |
| 有`PT_INTERP`，路径有效但解释器文件不存在 | 内核在`flush_old_exec()`之前因`open_exec()`失败退出，原地址空间未被替换 → 回到原程序的调用点之后，`execve()`返回`-1`且`errno=ENOENT`。 |

[修改原因 补齐概要表中常规C程序的_start→__libc_start_main()→main()终点、第220页静态入口0x804887f，以及失败路径早于flush_old_exec()的临界条件]

1. **识别格式并准备装载。** 第223至227页的`search_binary_handler()`调用注册的ELF处理函数`load_elf_binary()`，它检查ELF类型和架构并读取程序头。第221页用`.interp`节显示路径内容，内核按`PT_INTERP`的`p_offset`和`p_filesz`读出路径并尝试打开解释器。[search_binary_handler()调用装载器](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1653-L1673) · [load_elf_binary()读取并检查ELF头和程序头](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L701-L723) · [PT_INTERP路径的读取与打开](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L725-L760)
2. **换入地址空间并选择第一次用户态取指的位置。** 通过检查后，装载器调用`flush_old_exec()`切换地址空间，按主程序的`PT_LOAD`建立映射和补零。有解释器时再映射解释器。第227至228页省略了主程序的映射循环，可在源码中看到段地址加装载偏移后传给`elf_map()`。[切换地址空间并布置用户栈](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L843-L868) · [elf_map()映射主程序段](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L977-L1002) · [set_brk()和padzero()处理段尾](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1038-L1054)

   第228页的代码先从`load_elf_interp()`取得解释器装载调整量，再加解释器ELF头的`e_entry`作为`elf_entry`。无解释器时取主程序自己的运行入口。内核把选中的入口和新栈顶传给`start_thread`。第229页的原生x86-64实现写入`pt_regs.ip`和`pt_regs.sp`，第230页的ARM64实现写入`pt_regs.pc`和`pt_regs.sp`，这些字段决定下一条用户态指令的位置和用户栈顶。[修改原因 补出教材第230页ARM64的start_thread实现，与第2题双架构对照保持对称]第222页将`load_elf_interp()`写成链接器起点，按第228页的代码应把它理解为内核侧的映射与地址计算函数。[解释器和主程序分支选择elf_entry](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1056-L1085) · [调用start_thread设置执行现场](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1153-L1155) · [x86-64的start_thread_common()写入IP和SP](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L449-L479)
3. **动态链接器将控制权交给主程序。** 内核在带`argc`、`argv`、`envp`的初始用户栈上安排辅助向量。主程序文件中的`e_entry`加本次装载偏移后写入`AT_ENTRY`，解释器装载基址写入`AT_BASE`（注：教材第228页代码摘录在此处用省略号跳过了`loc->elf_ex.e_entry += load_bias`与`create_elf_tables()`，需按下列源码复核）。[修改原因 补标教材第228页省略号跳过了load_bias调整与create_elf_tables()，落实缺口标注规范]因此动态程序首次取指使用解释器入口，完成启动所需的链接工作后才使用`AT_ENTRY`。[主程序e_entry加load_bias](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1035-L1037) · [create_elf_tables()设置AT_BASE和AT_ENTRY](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L247-L254) · [create_elf_tables()填写初始栈](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L305-L341)

   在glibc 2.31的i386实现中，解释器读取`AT_ENTRY`，装入依赖库并完成启动所需的重定位。[_dl_sysdep_start()读取AT_ENTRY](https://github.com/bminor/glibc/blob/glibc-2.31/elf/dl-sysdep.c#L129-L137) · [dl_main()装入依赖库](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L1799-L1806) · [dl_main()完成重定位](https://github.com/bminor/glibc/blob/glibc-2.31/elf/rtld.c#L2255-L2267)

   解释器在初始化之后跳到主程序入口。第222至223页及第228页把程序入口写作`main`，这里的常规C程序入口通常是`_start`，它把`main`交给C运行库启动例程，后者再调用`main()`。[i386解释器初始化并跳向主程序](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/dl-machine.h#L160-L212) · [_start把main交给__libc_start_main](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/start.S#L95-L114) · [C运行库调用main](https://github.com/bminor/glibc/blob/glibc-2.31/csu/libc-start.c#L334-L342)

**回显能验证什么。** 第213页用`gcc hello.o -o hello.dynamic -m32`构建动态主程序。第221页的`readelf -l`显示`DYN`（`ET_DYN`）和主程序文件入口`0x420`。`INTERP`的文件偏移`0x154`、长度`0x13`字节，与同页`.interp`节一致，字符串是`/lib/ld-linux.so.2`。根据主程序用途、`ET_DYN`和`PT_INTERP`三项证据，该例符合这个内核版本的PIE装载分支。第220页的静态`hello`显示`ET_EXEC`和入口`0x804887f`，第202页的程序头中没有`INTERP`。[load_elf_binary()选择ET_DYN主程序的装载偏移](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L927-L974) · [ELF gABI的Program Interpreter](https://gabi.xinuos.com/elf/09-dynamic.html#program-interpreter)

第221页说共有9条程序头，只刊出`PHDR`和`INTERP`。**待核实**的细节包括该文件的完整`LOAD`布局、原构建实际生效的PIE选项，以及某次运行的两个入口地址。分别需要原文件的完整`readelf -l`回显、原工具链的构建记录、实际解释器ELF头及同一次执行的辅助向量或调试记录。对该样例，主程序运行入口由`0x420`加本次主程序装载偏移得到，解释器运行入口由实际解释器的`e_entry`加该次`AT_BASE`得到。[getauxval(3)的AT_BASE和AT_ENTRY](https://man7.org/linux/man-pages/man3/getauxval.3.html#DESCRIPTION)

#### 追问　解释器文件不存在

**触发点。** 假设主ELF可访问、格式和架构检查通过，`PT_INTERP`也读出了有效路径，只是该路径在调用进程可见的文件系统中找不到解释器。第227至228页的摘录跳过了打开这一步。Linux 5.4.34的`load_elf_binary()`在`open_exec(elf_interpreter)`得到错误指针后，取出`-ENOENT`并跳到`out_free_ph`，释放程序头后返回。[open_exec()失败后提取PTR_ERR](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L743-L760) · [out_free_ph经out返回retval](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L1156-L1170) · [execve(2)的ENOENT](https://man7.org/linux/man-pages/man2/execve.2.html#ERRORS)

**错误交付。** 第226页摘录未展示格式处理器返回错误后的判断。完整代码在`search_binary_handler()`中先检查`retval < 0 && !bprm->mm`（本例`bprm->mm`仍非空，故跳过`force_sigsegv(SIGSEGV)`），随后因`-ENOENT != -ENOEXEC`直接返回该错误码而不继续试探其他格式处理器。负值经`exec_binprm()`和`__do_execve_file()`的清理分支回传到系统调用入口，用户态`execve()`返回`-1`并设置`errno = ENOENT`。[修改原因 补出search_binary_handler()中!bprm->mm触发SIGSEGV的判断，与下段临界分界闭环][search_binary_handler()和exec_binprm()保留错误](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1659-L1710) · [__do_execve_file()清理并返回retval](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1822-L1860) · [execve(2)的RETURN VALUE](https://man7.org/linux/man-pages/man2/execve.2.html#RETURN_VALUE)

**临界分界与原映像状态。** 以`flush_old_exec()`中`exec_mmap()`执行`tsk->mm = mm`并将`bprm->mm`置空（`fs/exec.c#L1291`）作为“可回退 vs 不可回退”的临界分界：解释器打开失败（`L756`）早于`load_elf_binary()`中的`flush_old_exec()`（`L847`），`bprm->mm`仍指向待装载的新地址空间，由`__do_execve_file()`的`out:`分支调用`mmput(bprm->mm)`释放；原任务继续使用旧地址空间，且失败早于`start_thread()`改写用户态现场，因此返回旧程序的`execve()`调用点之后继续运行。相对地，若失败发生在`flush_old_exec()`将`bprm->mm`置空之后，旧映像已不可恢复，`search_binary_handler()`会调用`force_sigsegv(SIGSEGV)`终止进程。[修改原因 点明flush_old_exec()后bprm->mm==NULL触发SIGSEGV的不可逆分界，并补明释放新mm的mmput(bprm->mm)位置][解释器检查后的flush_old_exec调用点](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c#L843-L849) · [flush_old_exec()提交准备好的mm](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1258-L1291) · [exec_mmap()切换当前任务的mm](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1010-L1039)

## 学习体会

把两章放回Shell启动外部程序的情景，我会先问“有没有新任务可以调度”，再问“返回用户态的地址是从哪里取的”。核对`fork()`时，可以从`wake_up_new_task()`前后的分支判断子任务能不能开始运行。核对`execve()`时，可以从`exec_mmap()`的交接点判断失败后能不能回到原程序。再复习书中的两个`hello`时，可以先用文件字段对上节和段，然后用运行记录对上解释器和主程序的实际入口。
