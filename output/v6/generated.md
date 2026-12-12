# Linux操作系统分析预习作业

## 一、预习范围

《庖丁解牛Linux操作系统分析》第7章《中断处理、内核线程和设备驱动》，书内第234至254页。

| 小节 | 书内页码 | 预习重点 |
| --- | --- | --- |
| §7.1中断处理概述 | 234–242 | x86和ARM64的事件分类，硬中断分发，软中断的执行条件 |
| §7.2内核线程概述 | 242–248 | 内核线程的执行入口，`kthreadd`如何处理创建请求 |
| §7.3设备驱动程序 | 248–254 | 驱动接口与中断回调的注册，设备就绪后如何通知等待者 |

## 二、学习理解

- **中断处理（第234至242页）。** CPU响应中断后进入架构相关入口，Linux通用IRQ层再按中断描述符调用驱动注册的处理函数。需要及时确认的设备事件由上半部处理，可延后的工作交给下半部。硬中断退出后，只有当前已离开中断上下文且本CPU还有挂起的软中断，`irq_exit()`才尝试处理它们。
- **内核线程（第242至248页）。** 内核线程的入口是指定的内核函数。教材用`kthreadd`说明创建请求如何经`kthread_create_list`交给内核线程创建者。分析下半部时，还要看线程进入回调前设置了什么执行状态，具体判据见第3题。
- **设备驱动（第248至254页）。** 用户读写字符设备时，经`file_operations`中的回调进入驱动。硬件主动通报事件时，经IRQ描述符找到驱动的中断处理函数。第254页的阻塞`recv()`把两条路径联系起来。接收进程先等待，随后由收包路径把数据放入套接字队列并唤醒接收者。

## 三、阅读中的问题及解答

### 1. x86和ARM64分别怎样分类？各举一例说明判据

| 架构 | 教材的分类 | 判据与例子 |
| --- | --- | --- |
| x86（第234至235页，§7.1.1） | 按事件来源区分外部中断和异常。外部中断分可屏蔽中断与不可屏蔽中断（NMI）。异常分故障（Fault）、陷阱（Trap）和退出（Abort）。 | 普通可屏蔽外部中断受标志寄存器中的`IF`控制，NMI不受该位控制。异常再看保存的续行位置和能否可靠恢复。以缺页`#PF`为例，触发点是当前指令的访存，保存的指令指针指向故障指令，缺页故障可修复时会重试该指令，因此属于Fault。Trap的续行位置在触发指令执行之后，Abort无法保证可靠续行。 |
| ARM64（第235页，§7.1.1） | AArch64把四种入口都归入异常，包括同步异常、IRQ、FIQ和系统错误（SError）。后面三类属于异步异常。 | 看事件能否归因于正在执行的指令。例：当前`LDR`访问未映射的地址，MMU地址翻译失败并产生Data Abort。异常在该指令的访存过程中报告，属于同步异常。外设IRQ和FIQ是异步中断入口。某些由内存系统异步报告的硬件错误可走SError入口。 |

第235页把`int $0x80`和断点一起用来说明“自陷”。按Intel手册的硬件术语，`INT n`产生软件中断，`INT3`触发的断点异常`#BP`才属于Trap。教材里的“不可屏蔽”在此指不受`IF`控制。 [Intel SDM卷3A §7.3.3软件中断](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=206) · [§7.5异常分类](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=207) · [#BP断点陷阱](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=231) · [§7.8.1屏蔽条件](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=209)

第235页把FIQ称为“高优先级”，并把同步异常类比为x86的陷阱。按Arm的AArch64异常模型，IRQ和FIQ是独立路由的入口，具体中断的优先级由中断控制器等配置决定。同步异常也覆盖上述指令访存失败，与x86的Fault同样有可类比的情况。 [Arm《AArch64 Exception Model》同步访存异常](https://documentation-service.arm.com/static/67ac57fb091bfc3e0a9479cc#page=18) · [IRQ、FIQ与SError](https://documentation-service.arm.com/static/67ac57fb091bfc3e0a9479cc#page=22)

### 2. 网卡收包时，谁执行各步，在哪里交接？

选教材第236页的网卡收包例，以及第254页“网卡就绪后唤醒阻塞`recv()`”的接续过程。第252至254页给出通用驱动骨架和注册时机，未刊出这个网络例的具体驱动、NAPI回调和协议栈代码。下文用**Linux 5.4.34、x86-64、Intel e1000的共享设备IRQ**补证，假设网卡已启用，接收的是能通过检查并成功送达普通IPv4 UDP套接字的报文，有接收进程正阻塞等待。路径中的函数名和调用条件来自该版本源码。

准备阶段，驱动在探测时把`e1000_clean`注册为NAPI轮询回调。接口打开时请求IRQ，注册的上半部为`e1000_intr`，IRQ号取自`adapter->pdev->irq`，回调参数`dev_id`是`netdev`。注册成功后，驱动启用NAPI和网卡中断。 [`netif_napi_add()`登记轮询回调](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L1011-L1015) · [`e1000_open()`注册并启用中断](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L1388-L1401) · [`e1000_request_irq()`设置共享标志与回调](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L256-L269)

1. **网卡发中断，CPU把它交给驱动上半部。** 网卡收包后通知CPU。x86-64的`do_IRQ()`从`regs->orig_ax`取反得到向量，用向量索引本CPU的`vector_irq[]`，得到`irq_desc`后交给通用IRQ层。IRQ层通过`action->handler(irq, action->dev_id)`进入已登记的`e1000_intr()`。第237至238页给出通用分发片段，向量查表来自x86-64源码。 [`do_IRQ()`查向量并分发](https://github.com/gregkh/linux/blob/v5.4.34/arch/x86/kernel/irq.c#L233-L251) · [`generic_handle_irq_desc()`调用`desc->handle_irq`](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/irqdesc.h#L150-L157)
2. **上半部确认中断，把轮询交给网络软中断。** `e1000_intr()`读取并清除中断原因寄存器`ICR`中的原因。此处假设`ICR`非零、设备未关闭且`napi_schedule_prep()`成功。驱动先屏蔽网卡中断，再调用`__napi_schedule()`，把此设备的NAPI实例挂进本CPU的`poll_list`并置位`NET_RX_SOFTIRQ`，最后返回`IRQ_HANDLED`（1）。队列项和挂起位就是交接点。第236页只讲上、下半部的分工，第239页只展示通用软中断登记，未展开网卡如何提交轮询。 [`e1000_intr()`确认、屏蔽、调度并返回](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L3741-L3783) · [`__napi_schedule()`使用本CPU队列](https://github.com/gregkh/linux/blob/v5.4.34/net/core/dev.c#L5898-L5905) · [`____napi_schedule()`入队并挂起软中断](https://github.com/gregkh/linux/blob/v5.4.34/net/core/dev.c#L3877-L3882)
3. **下半部取出轮询项，由驱动把包交给网络栈。** 第238至242页给出软中断的两个主要执行入口，硬中断退出时直接处理，或由本CPU的`ksoftirqd`随后处理。该例对应`NET_RX_SOFTIRQ`注册的`net_rx_action()`。它取轮询项交给`napi_poll()`，后者按预算调用`n->poll`，即`e1000_clean()`。轮询回调通过`adapter->clean_rx`清理已完成的收包项。在教材未展开的驱动收包路径中，`e1000_receive_skb()`设置协议类型，再调用`napi_gro_receive()`把报文交给网络接收层。`napi_complete_done()`返回真且设备仍启用时，驱动重新打开网卡中断。 [`net_rx_action()`从轮询表取项](https://github.com/gregkh/linux/blob/v5.4.34/net/core/dev.c#L6342-L6365) · [`e1000_clean()`收包及恢复中断的条件](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L3790-L3813) · [`e1000_receive_skb()`交给NAPI接收层](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L3988-L3999)

   查证回调衔接。 [`NET_RX_SOFTIRQ`注册`net_rx_action`](https://github.com/gregkh/linux/blob/v5.4.34/net/core/dev.c#L10218-L10221) · [`napi_poll()`调用`n->poll`](https://github.com/gregkh/linux/blob/v5.4.34/net/core/dev.c#L6289-L6299) · [e1000普通收包分支向`e1000_receive_skb()`交包](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L4442-L4456)
4. **协议栈唤醒等待者，由接收进程继续读。** 以成功入队的UDP数据报为例，UDP接收代码将其加入目标套接字的接收队列，再调用`sk_data_ready`。普通套接字的默认回调`sock_def_readable()`唤醒套接字等待队列上的接收进程。被唤醒的进程等调度器安排后，从原来阻塞的接收路径继续检查队列，取得数据后结束`recv()`。第254页叙述了唤醒与续行，未刊出套接字回调和等待代码。 [UDP入队后调用`sk_data_ready`](https://github.com/gregkh/linux/blob/v5.4.34/net/ipv4/udp.c#L1495-L1509) · [`sock_def_readable()`唤醒套接字等待队列](https://github.com/gregkh/linux/blob/v5.4.34/net/core/sock.c#L2794-L2806) · [`__skb_recv_udp()`等待后继续接收](https://github.com/gregkh/linux/blob/v5.4.34/net/ipv4/udp.c#L1698-L1716)

   查证队列与等待。 [`__udp_enqueue_schedule_skb()`选择`sk_receive_queue`](https://github.com/gregkh/linux/blob/v5.4.34/net/ipv4/udp.c#L1447-L1452) · [套接字初始化`sk_data_ready`为`sock_def_readable`](https://github.com/gregkh/linux/blob/v5.4.34/net/core/sock.c#L2893-L2897) · [等待者在`__skb_wait_for_more_packets()`休眠并结束等待](https://github.com/gregkh/linux/blob/v5.4.34/net/core/datagram.c#L87-L126)

**待核实（实验环境）。** 题目未提供实际网卡型号、IRQ号或收包跟踪记录。若要把上述源码路径对应到具体机器，需要用`ethtool -i <接口>`确认驱动，用`/proc/interrupts`定位IRQ，并结合CPU号和中断、软中断跟踪事件确认本次收包由哪个入口处理。

### 3. 软中断和工作队列的回调分别在哪里执行？能否睡眠？

这里比较第236页和第239至242页介绍的软中断和工作队列。实现依据为**Linux 5.4.34通用内核代码，适用于x86-64和ARM64**，采用普通非实时内核、未强制IRQ线程化。工作队列指由worker线程执行回调的普通workqueue。

| 机制 | 谁执行，在哪里进入回调 | 能否睡眠 |
| --- | --- | --- |
| 软中断（第238至242页） | `irq_exit()`在仍有本地挂起请求且`!in_interrupt()`时尝试就地执行。也可由`ksoftirqd`在`run_ksoftirqd()`中执行。两条路都进入`__do_softirq()`，由它调用`h->action(h)`。 | **不能。** `__do_softirq()`在回调前把`SOFTIRQ_OFFSET`加到抢占计数，回调结束后才撤销。就算当前任务是`ksoftirqd`，回调仍处于软中断上下文。 |
| 工作队列（第236、242页） | 普通worker线程在`worker_thread()`中取出工作项，交给`process_one_work()`，最终调用`worker->current_func(work)`。 | **可在可调度的进程上下文睡眠。** 回调若已进入原子区、持有自旋锁、关闭本地硬中断或禁用抢占，就要先退出相应区段，再调用可能阻塞的接口。 |

第236、239和241页的“进程上下文”描述的是`ksoftirqd`可以作为被调度的线程承担软中断。第239页提到的计数清零在此应看`in_interrupt()`检查的中断相关位，整个抢占计数可以还有其他位。判断**回调**的睡眠条件，要补看第241至242页摘录省去的计数操作。`__do_softirq()`在`h->action(h)`之前设置服务软中断的状态位，`run_ksoftirqd()`的`cond_resched()`位于它返回之后。第239页的“软中断”是这里的Linux延期处理机制，“软件中断”则可指第1题中x86由`INT`指令触发的事件。 [`irq_exit()`尝试处理挂起软中断](https://github.com/gregkh/linux/blob/v5.4.34/kernel/softirq.c#L403-L418) · [`__do_softirq()`设置计数并调用回调](https://github.com/gregkh/linux/blob/v5.4.34/kernel/softirq.c#L267-L294) · [`run_ksoftirqd()`在处理结束后才调用`cond_resched()`](https://github.com/gregkh/linux/blob/v5.4.34/kernel/softirq.c#L595-L609)

查证软中断的调用和退出。 [`invoke_softirq()`决定是否就地处理](https://github.com/gregkh/linux/blob/v5.4.34/kernel/softirq.c#L361-L385) · [`__do_softirq()`撤销计数](https://github.com/gregkh/linux/blob/v5.4.34/kernel/softirq.c#L315-L321) · [`in_serving_softirq()`用`SOFTIRQ_OFFSET`判断执行状态](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/preempt.h#L91-L104)

第242页用内核线程解释工作队列，未刊出实际派发代码。看普通worker调用`process_one_work()`，它先释放工作池自旋锁，再调用工作函数。例如可能阻塞的`mutex_lock()`可以用于具备可睡眠条件的worker回调，软中断回调和worker持自旋锁的区段都不能调用。实际检查时要沿调用链确认执行上下文和锁、抢占、关中断状态。 [worker从队列取工作项并调用`process_one_work()`](https://github.com/gregkh/linux/blob/v5.4.34/kernel/workqueue.c#L2410-L2420) · [`process_one_work()`释放工作池锁后调用回调](https://github.com/gregkh/linux/blob/v5.4.34/kernel/workqueue.c#L2242-L2272) · [内核锁文档对可能睡眠接口的限制](https://github.com/gregkh/linux/blob/v5.4.34/Documentation/kernel-hacking/locking.rst#L1298-L1306)

### 4. 共享IRQ上，一个处理函数发现本设备没有产生中断怎么办？

以下是**Linux 5.4.34、x86-64的普通共享设备硬IRQ**上的一次假设事件，分发和聚合使用通用IRQ代码。假设同一IRQ已成功注册两个主处理函数，调用顺序为A后B，没有唤醒IRQ线程。A是e1000，读取`ICR`得到0并返回`IRQ_NONE`（0）。B认领并处理本次中断，假设返回`IRQ_HANDLED`（1）。本轮聚合值为1。

**触发与资源状态。** `e1000_intr()`进入后先读中断原因寄存器`ICR`。读值为0时立即返回，发生在屏蔽网卡中断和提交NAPI轮询之前，A没有为本次调用取得需要回滚的资源。其IRQ注册项和B的注册项继续保留。第236至238页介绍注册与分发，第254页未展开驱动判断中断归属的代码。 [`e1000_intr()`检查`ICR`并返回`IRQ_NONE`](https://github.com/gregkh/linux/blob/v5.4.34/drivers/net/ethernet/intel/e1000/e1000_main.c#L3741-L3774) · [`irqreturn_t`中`IRQ_NONE`和`IRQ_HANDLED`的定义](https://github.com/gregkh/linux/blob/v5.4.34/include/linux/irqreturn.h#L5-L16)

**状态怎样交付。** A将`IRQ_NONE`交还给IRQ核心的`__handle_irq_event_percpu()`，由局部变量`res`接收。这是主处理函数的状态值，用户态没有对应的`errno`。本轮`retval`初值为`IRQ_NONE`。A走`switch`的默认分支，退出的是`switch`，接着执行`retval |= res`，得到`0 | 0 = 0`。遍历宏随后移动到`action->next`，核心继续调用B，并传入B自己的`dev_id`。B返回后，聚合值变为`0 | 1 = 1`。第238页摘录止于回调的退出跟踪语句，省略了迭代宏定义、返回值分支和聚合。 [`for_each_action_of_desc`沿`action->next`迭代](https://github.com/gregkh/linux/blob/v5.4.34/kernel/irq/internals.h#L161-L162) · [`__handle_irq_event_percpu()`调用、判断并按位聚合](https://github.com/gregkh/linux/blob/v5.4.34/kernel/irq/handle.c#L137-L181)

**分界与续行。** `handle_irq_event()`在遍历前设置`IRQD_IRQ_INPROGRESS`，A返回时分发仍在进行。链表走完后才形成整条IRQ的处理结果。启用未处理中断检测时（`!noirqdebug`），`note_interrupt()`看到的是整轮返回值。随后核心重新取得`desc->lock`，清除该位，再返回外层IRQ流程。本例B已认领，A的返回不会给本次增加未处理计数。若两者都返回`IRQ_NONE`，且进入常规统计分支，则更新`desc->irqs_unhandled`和`desc->last_unhandled`。第237至238页只展示调用链和循环前半段，未刊出上述状态位和统计调用。 [`handle_irq_event_percpu()`交付聚合值，`handle_irq_event()`标记和结束分发](https://github.com/gregkh/linux/blob/v5.4.34/kernel/irq/handle.c#L184-L210) · [`note_interrupt()`按聚合的`IRQ_NONE`更新统计](https://github.com/gregkh/linux/blob/v5.4.34/kernel/irq/spurious.c#L384-L396)

## 四、学习体会

- 复习中断时先辨认是哪一层在分类。第235页的AArch64同步异常按事件与指令的关系来判定，第238至242页的Linux软中断按延期任务的执行机制来理解。
- 复查第254页的收包例时，可沿三个交接点定位代码。驱动先把NAPI实例放入轮询表，收包回调再把报文交给网络栈，协议栈最后把数据交给套接字接收队列并唤醒接收进程。
- 复查共享中断时，先记单个`action`的返回值，再看整个IRQ的聚合值。用这两个观察点可以解释为什么同一轮中A返回`IRQ_NONE`，B仍然能处理该IRQ。
