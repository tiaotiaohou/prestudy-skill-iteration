# Linux内核课程预习作业（Phase 4）

## 预习范围

孟宁、娄嘉鹏《庖丁解牛Linux操作系统分析》。下文页码均为书内页码。

- 第5章《进程的描述和创建》，第154至197页。
- 第6章《可执行程序工作原理》，第198至233页。

## 学习理解

### 第5章《进程的描述和创建》

- **5.1进程的描述（第154至162页）。** 内核用`task_struct`记录任务的标识、调度状态、父子关系和资源引用。教材图5-1从进程描述符连到`mm_struct`、`files_struct`等结构。调度上下文保存在内核栈及架构相关的`thread`字段中，切换任务时用到的栈指针、返回位置怎样保存，取决于架构和内核版本。
- **5.2进程地址空间（第163至172页）。** `mm_struct`描述用户地址空间，虚拟内存区域（VMA）记录一段地址的范围、权限和映射对象，页表负责地址转换。教材的大页实验先准备大页池并挂载`hugetlbfs`，再观察大页的分配与访问。大页能以更少的页表项或TLB条目覆盖同样大小的地址区间，实验结果还取决于分配条件和访问模式。
- **5.3进程的创建（第172至197页）。** 启动时有预先定义的0号任务`init_task`，`rest_init()`再创建`kernel_init`和`kthreadd`。对普通用户进程，`fork()`以当前任务为模板准备子进程的描述符、资源和首次运行现场，完成后将子进程放入可调度队列。父进程和子进程分别恢复各自的用户态现场，从同一处调用之后继续。教材以x86和ARM64展示了初始现场的两种布局。

### 第6章《可执行程序工作原理》

- **6.1 ELF目标文件格式（第198至204页）。** 本节区分可重定位文件、可执行文件和共享目标文件。ELF头标识文件类别、架构，并提供入口值和两张表的位置。节头表说明文件按用途组织了哪些内容，程序头表说明运行时怎样根据文件构造进程映像。
- **6.2程序的编译过程（第204至208页）。** 以教材的`hello.c`为例，预处理展开头文件和宏，编译生成汇编，汇编生成可重定位的`hello.o`，链接再合并输入并处理符号引用、重定位等工作，产出可执行文件。独立生成`hello.o`时，节的最终装载位置尚未确定。
- **6.3链接与库（第208至218页）。** 符号解析确定引用由哪个定义满足，重定位按布局修正引用位置。静态链接把所需库代码纳入输出文件。动态链接保留共享库依赖和运行时需要的链接信息，可在程序启动时装入依赖，也可以在程序运行时用`dlopen()`打开库、用`dlsym()`查找符号。
- **6.4可执行程序的加载及6.5总结（第218至233页）。** 教材以Shell先创建子进程、再在子进程中调用`execve()`为例。内核按程序头映射ELF，建立初始用户栈，再改写用户态返回现场。通常的动态链接程序先进入解释器，由它完成启动所需的链接工作并交给主程序。一次成功的`execve()`在原进程中开始执行新映像，调用点之后的旧程序代码不会继续执行。

## 阅读中的问题及解答

### 1. `task_struct`怎样表示进程状态和父子关系？

教材第154至155页的结构摘录和图5-1标出`state`、`real_parent`和`parent`。第156至157页给出状态转换图和状态常量，第158至159页用字段摘录及图5-3展开了子进程链表。

| 表示内容 | 字段 | 怎样读 |
| --- | --- | --- |
| 可运行性和等待状态 | `state` | `TASK_RUNNING`为`0`，就绪等待CPU和正在CPU上执行都用这个值。睡眠等待常见`TASK_INTERRUPTIBLE`和`TASK_UNINTERRUPTIBLE`，停止、被跟踪也有各自的状态位。 |
| 退出阶段 | `exit_state` | `EXIT_ZOMBIE`表示已退出、退出信息仍待回收，`EXIT_DEAD`用于已进入最终回收阶段的任务。第157页的源码把这些值归在独立的退出状态字段中。 |
| 向上找到父任务 | `real_parent`、`parent` | `real_parent`指向进程亲缘关系中的父任务，`parent`用于确定退出通知和等待报告的对象。普通未被跟踪的子进程中两者通常相同，`ptrace`跟踪时可以不同。 |
| 向下遍历子任务、横向找到兄弟任务 | `children`、`sibling` | `children`是该进程的直接子进程链表表头，每个子进程用自己的`sibling`节点挂入父进程的这条双向链表。 |

按第159页图5-3，从P₀的`children`可以遍历P₁、P₂、P₃的`sibling`节点，P₄则通过自己的`sibling`挂在P₃的`children`表下。第158页的`tasks`用于全局进程链表，图中的亲缘关系用的是上述指针与子进程链表。

**查证依据。** 以教材相近的Linux 5.4.34稳定版为准，`sched.h`分别定义`state`和`exit_state`的状态位，并注明两个父指针的用途。`copy_process()`把子进程的`sibling`接入`real_parent->children`，跟踪代码可以把`parent`改指向跟踪者。第154页结构旁的简短注释把正值概括为停止态，判断具体状态时可用第157页的宏定义。[Linux 5.4.34 sched.h](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/sched.h) · [fork.c的链表插入](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2168-L2194) · [ptrace.c的父指针设置](https://github.com/gregkh/linux/blob/v5.4.34/kernel/ptrace.c#L65-L76)

### 2. 从`fork()`到子进程第一次运行，内核做了什么？父、子进程怎样得到返回值？

以第5.3节的普通用户进程成功创建子进程为例。教材第183至189页展示`_do_fork()`、`copy_process()`和`dup_task_struct()`，第190至197页展示架构相关的上下文，第197页图5-7汇总了父进程和子进程的两条执行路线。

1. **建立任务和资源。** 父进程从用户态进入内核，`_do_fork()`调用`copy_process()`。其中`dup_task_struct()`分配子进程描述符及其内核栈，以父进程描述符为模板初始化，再分别处理调度信息、打开文件、信号和地址空间等资源。普通`fork()`有独立的用户地址空间，私有的可写内存页可以先共享物理页，随后通过写时复制保持隔离。子进程有自己的文件描述符表，继承的描述符仍可引用与父进程相同的打开文件描述。
2. **构造首次执行现场，登记子进程。** 以第191至192页的Linux 5.4.34 x86-64代码为例，`copy_thread_tls()`把父进程的用户态寄存器现场复制到子进程的`pt_regs`，把`childregs->ax`设为`0`。子进程的`thread.sp`指向新内核栈上的`fork_frame`，其中`ret_addr`设置为`ret_from_fork`。内核还分配PID、确定父任务，并把子进程挂入相应的进程链表。第196至197页的ARM64摘录用`cpu_context.pc`和`cpu_context.sp`保存首次进入内核的起点和栈位置，用`childregs->regs[0] = 0`准备用户态的返回值。
3. **入队并分别返回。** 父进程在`_do_fork()`中用`pid_vnr()`取自己所在PID命名空间可见的子进程PID，调用`wake_up_new_task()`让子进程成为可运行任务，再经正常系统调用返回路径把该PID交给父进程。调度器选中子进程后，切换到它准备好的内核栈，从`ret_from_fork`运行，完成调度收尾并恢复用户寄存器。子进程因此在用户态得到`0`，从`fork()`调用之后接着执行。两者谁先在用户态继续，由调度时机决定。

第177至179页的示例用一次`pid = fork()`说明分支结果。父进程拿到正PID，所以进入带`wait(NULL)`的父分支，子进程拿到`0`，进入`pid == 0`分支。第5.3.2节正文说两条分支都能产生输出，图5-5展示的是各自执行的分支。成功等待子进程退出后，父进程才会走到示例中的完成提示。创建失败时，用户态`fork()`返回`-1`并设置`errno`，也就只有调用方的失败分支。

**查证依据**

- Linux 5.4.34的`fork.c`核对了PID的取得和入队顺序。该版`sched_fork()`先设`TASK_NEW`，`wake_up_new_task()`再设`TASK_RUNNING`并入队，细化了第156页图5-2和第197页图5-7所画的就绪阶段。用户态返回值、写时复制和文件继承见`fork(2)`。该手册也指出，glibc的NPTL实现可以用具有等效语义的`clone`进入内核。[Linux 5.4.34 fork.c](https://github.com/gregkh/linux/blob/v5.4.34/kernel/fork.c#L2329-L2393) · [调度器源码](https://github.com/gregkh/linux/blob/v5.4.34/kernel/sched/core.c) · [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html)
- 第191至193页区分了x86的Linux 5.4.34栈帧与Linux 3.18.6里保存的`thread.ip`。第196页的ARM64摘录写作`copy_thread()`，所查Linux 5.4.34稳定版的函数名为`copy_thread_tls()`，本题所需的初始PC、SP和返回寄存器设置一致。[x86-64现场设置](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/process_64.c#L374-L412) · [x86-64 ret_from_fork](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/entry/entry_64.S#L330-L347) · [ARM64现场设置](https://github.com/gregkh/linux/blob/v5.4.34/arch/arm64/kernel/process.c#L363-L422)

### 3. 对同一个ELF文件，节表和程序头表各描述什么？怎样用`readelf`核对？

以第6.1.2节的同一个32位静态链接`hello`为例。第199页的生成命令是`gcc -o hello hello.c -static -m32`，需要支持32位x86目标的GCC及相应的静态库和启动文件。下列命令使用教材中的文件名，实操时可换成实际ELF文件路径。

```sh
readelf -S hello
readelf -l hello
```

| 视图 | 描述的对象 | 用命令核对什么 |
| --- | --- | --- |
| 节头表，`readelf -S` | ELF文件中的节，例如代码、数据、符号表和字符串表。 | 查节名、类型、虚拟地址、文件偏移、大小和标志。第201页的回显中，`.text`是`PROGBITS`，地址为`0x080482d0`，文件偏移为`0x2d0`，`AX`表示分配到内存且包含可执行指令。`.bss`的类型为`NOBITS`，有内存大小，文件里无需存放相应的初始化字节。 |
| 程序头表，`readelf -l` | 用于构造进程映像的段和其他装载信息。一个`LOAD`段可以覆盖多个节。 | 查`Type`、`Offset`、`VirtAddr`、`FileSiz`、`MemSiz`、`Flg`和`Align`。第202至203页的回显共有6条程序头，其中两条是`LOAD`。从`Section to Segment mapping`可核对`.text`属于第一个可读、可执行的`LOAD`，`.data`和`.bss`属于第二个可读、可写的`LOAD`。 |

第202页第二个`LOAD`的`MemSiz`大于`FileSiz`。对`PT_LOAD`而言，这个差值所对应的内存以零填充。节头表让人看见其中有`.bss`这类节，程序头表给出装载器实际采用的文件范围、内存范围和保护标志。对于带装载偏移的ELF，命令显示的是文件记录的虚拟地址，运行时地址还取决于映射位置。

**查证依据。** 教材第199至203页的结构和回显对应ELF规范中的Section Header和Program Header。第201至202页用`.text`解释`PROGBITS`，具体内容仍要结合节名和标志判断，同一份回显中的`.data`也属于`PROGBITS`。GNU Binutils文档确认大写`-S`显示节头，`-l`显示程序头，小写`-s`查看符号表。[ELF gABI节头表](https://gabi.xinuos.com/elf/03-sheader.html) · [ELF gABI程序头表](https://gabi.xinuos.com/elf/08-pheader.html) · [GNU readelf文档](https://sourceware.org/binutils/docs/binutils/readelf.html)

### 4. `execve()`怎样装载ELF？动态链接器入口和程序入口各在什么时候使用？

一次成功的`execve(path, argv, envp)`会替换调用进程的程序映像。按第6.4节和Linux 5.4.34的ELF路径，可以把关键工作分为三步。

1. **识别并映射文件。** 内核打开指定文件，检查执行条件并准备参数。`search_binary_handler()`在已注册的装载器中尝试匹配，ELF由`load_elf_binary()`处理。它读取ELF头及程序头，按各个`PT_LOAD`的文件偏移、虚拟地址、权限和大小建立映射，处理内存大于文件的零填充部分。有`PT_INTERP`时，内核从该程序头指定的文件范围读出解释器路径，并用`load_elf_interp()`映射解释器自己的可装载段。（第223至228页）
2. **准备初始栈和第一次用户态执行的位置。** 内核安排`argc`、`argv`、`envp`和辅助向量。辅助向量里的`AT_ENTRY`是主程序加上装载偏移后的入口，`AT_BASE`给出解释器的装载基址。若有解释器，内核把解释器文件的`e_entry`加上其装载偏移，作为首次进入用户态的指令地址。`start_thread(regs, elf_entry, bprm->p)`将这个地址和新用户栈写入保存的寄存器现场。教材的x86-64例子设置`regs->ip`和`regs->sp`，ARM64例子设置`regs->pc`和`regs->sp`。（第228至230页）
3. **由动态链接器交给主程序。** CPU首次进入用户态时执行动态链接器入口。链接器在用户态装入依赖库，完成启动所需的符号解析、重定位等工作，然后按`AT_ENTRY`将控制权交给主程序入口。以常规glibc启动代码为例，该入口通常是`_start`，由它进入C运行库启动例程，后者再调用`main()`。对教材第220页那种没有解释器的静态`hello`，内核直接从主程序的ELF入口开始用户态执行。（第220至223页、第228至230页）

**教材示例。** 第213页用`hello.o`链接出`hello.dynamic`。第221页展示`readelf -l hello.dynamic`和`readelf -S hello.dynamic`的回显，`INTERP`与`.interp`都对应文件偏移`0x154`、长度`0x13`。同页`readelf -p .interp hello.dynamic`显示路径为`/lib/ld-linux.so.2`。回显中的`Entry point 0x420`属于主程序的ELF头。有装载偏移时须换算成运行时地址。它和解释器ELF头里的入口值来自两个文件。复核其他二进制时，应使用其实际路径，通过`readelf -l`确认解释器，再分别用`readelf -h`核对主程序和解释器的入口值。

**查证依据**

- 第222页把动态链接器的起点写成`load_elf_interp`，而第228页代码给出了实际的地址计算。Linux 5.4.34的`load_elf_interp()`在内核中运行并返回装载调整量，内核加上解释器的`e_entry`后才得到用户态入口。第221页从节名`.interp`解释路径，内核使用的是`PT_INTERP`程序头。另据该版本的`prepare_binprm()`和`BINPRM_BUF_SIZE`，初次读入的文件头缓冲区为256字节，第222页写的128字节与该版本有出入。[Linux 5.4.34 fs/exec.c](https://github.com/gregkh/linux/blob/v5.4.34/fs/exec.c#L1572-L1586) · [BINPRM_BUF_SIZE定义](https://github.com/gregkh/linux/blob/v5.4.34/include/uapi/linux/binfmts.h#L19) · [ELF装载和辅助向量源码](https://github.com/gregkh/linux/blob/v5.4.34/fs/binfmt_elf.c) · [execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)
- 第222至223页及第228页把程序入口写成`main`。对照与教材32位x86示例同架构的glibc 2.31代码，可以看到解释器读取`AT_ENTRY`、完成初始化后跳转，而主程序的`_start`把`main`传给`__libc_start_main`。因此`e_entry`要按该ELF的启动入口解释，通常的C程序会在运行库初始化之后才进入`main`。[ELF gABI动态链接](https://gabi.xinuos.com/elf/09-dynamic.html) · [glibc读取AT_ENTRY](https://github.com/bminor/glibc/blob/glibc-2.31/elf/dl-sysdep.c#L117-L139) · [glibc i386动态链接器入口](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/dl-machine.h#L150-L214) · [glibc i386程序启动代码](https://github.com/bminor/glibc/blob/glibc-2.31/sysdeps/i386/start.S#L57-L126)

## 学习体会

把第5章和第6章放回Shell启动外部程序的场景，我可以用两个问题检查自己是否理解了流程。第一个是“哪个任务接着执行”。`fork()`准备出一个新的任务和两份独立的返回现场，父、子进程因此能在同一处调用之后走不同分支。第二个是“回到用户态时从哪里取指”。`execve()`把已有任务的返回现场改为新映像的入口，动态链接程序还要经过解释器到主程序入口的交接。

复习时可以用第199页的同一份`hello`对照节和段，再用第221页的`hello.dynamic`区分解释器路径、两个文件各自的入口值和实际运行地址。如果后续调试动态程序，可在支持该ELF架构且安装了对应解释器的Linux环境中，依次核对首次用户态指令、主程序的`_start`和`main`。实际地址需要以当次映射和调试记录为准。
