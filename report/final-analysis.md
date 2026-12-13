# 预习作业Skill迭代总结

20262811张骞

## 起点与比较方法

手写阶段，我按创建虚拟机、注册内存、运行vCPU的顺序理解QEMU和KVM的分工，又从同一个容器进程追问根目录、PID和CPU时间分别由什么决定。初版Skill把这些疑问变成预习题，并要求在作业中保留教材位置和查证依据。起始材料存于手工阶段的作业和反思，初版规则以`skill-v1`为准。[初始作业](../handmade/homework1.md) · [初始反思](../handmade/reflection.md) · [v1规则](../skill/v1/skill.md)

终测让v1和v7回答《庖丁解牛Linux操作系统分析》第10、11章（书内第291至353页）的同一组4题。我逐题核对两版原稿的结论、出处、适用条件及后续修订。两次运行的模型标识和采样设置为待核实项，观察结果限于这组原稿。[v1复跑原稿](../output/v1/final-comparison.md) · [v7原稿](../output/v7/generated.md)

## 七轮迭代记录

| 阶段 | 审阅问题和改动 | Git证据 |
| --- | --- | --- |
| Phase 3，v1→v2 | 小节覆盖不均，书内页码与PDF页码容易混用。增加按小节梳理范围、核对关键参数，并区分真实回显与推演。 | `a106b33` [v2变更](../skill/v2/changelog.md) |
| Phase 4，v2→v3 | 第5、6章的长答案难找结论，源码链接定位过宽。反馈给出具体位置，要求先交代关键路径，再就地给出可定位的证据。 | `4f513a3` [v3变更](../skill/v3/changelog.md) |
| Phase 5，v3→v4 | 教材术语、内核版本和计算范围仍会混用。补齐多路径对照、教材省略位置，以及段级零填充和单个节大小的判断依据。 | `3b87ddc` [v4变更](../skill/v4/changelog.md) |
| Phase 6，v4→v5 | 生成后仍漏检页码、表格和计算，长答案引文密集。加入交稿前自检、修订及回查，并合并重复或相邻引用。 | `123b80f` [v5变更](../skill/v5/changelog.md) |
| Phase 7，v5→v6 | 两道失败追问能判定错误码，临界分界和回滚仍需补充。用触发与清理、错误交付、临界点、谁继续执行组织答案。 | `fce8407` [v6变更](../skill/v6/changelog.md) |
| Phase 8，v6→v7 | 换到第7章后，网卡收包答案缺交接总览，部分上下文判据需在正文来回查找。补交接表、架构对照、循环聚合和固定版式。 | `4659447` [v7变更](../skill/v7/changelog.md) |
| Phase 9，终版对照 | 回到第10、11章复跑v1和v7。两版都能回答核心问题，v7增添源码行号和复核命令，人工仍补了11处细节。 | `5aa9a9e`原稿 · `f376d83`批注 |

## 同题引文数量变化

第5、6章共同4题的外链数按Markdown外链出现次数统计，重复出现计入。v5新增的两道失败追问从这一组统计中剔除。

| 输出版本 | v2 | v3 | v4 | v5 |
| --- | --- | --- | --- | --- |
| 共同4题外链数 | 20 | 46 | 65 | 45 |

v3到v4强化了出处定位，引用数量随之增加。v5引入合并相邻证据和去掉无关签名链接的自检，共同题外链从65条降到45条。第7章跨章节测试中，v6的网卡收包题仍用了20条外链。因此v7把证据预算落实到每个交接阶段，要求优先定位改变状态、数据或控制权的代码。[v4自检反馈](../feedback/v4-to-v5.md) · [第7章审阅反馈](../feedback/v6-to-v7.md)

## v1与v7同题终测

第10、11章终测的4题中，v1复跑有17条外链，v7有29条。按链接是否带源码行号锚点统计，两者分别为0条和16条。行号让关键操作更易定位，较多引文也增加了阅读负担。具体改进以结论附近能复核的证据为准。

| 题目 | 两份原稿的对照 | 人工审阅补足的内容 |
| --- | --- | --- |
| KVM文件描述符 | 两版都选`vmfd`。v1已说明同一进程地址空间的前提，v7给出了更紧邻结论的API行号。核心结论持平。[v1](../output/v1/final-comparison.md#L22) · [v7](../output/v7/generated.md#L22) | 并列第298页`&region`和第300页`&memory`，补`current->mm`校验和第299页初始化寄存器的调用顺序。[批注](../output/v7/human-edited.md#L24) |
| chroot、procfs与ps | 两版已区分根目录、挂载与PID视图。v1写明所缺构建选项和回显，v7进一步列出查程序来源、版本和退出码的命令。[v1](../output/v1/final-comparison.md#L36) · [v7](../output/v7/generated.md#L36) | 补教材原命令、BusyBox非DESKTOP分支，并加入`stat -f -c '%T' /proc`核对文件系统类型。[批注](../output/v7/human-edited.md#L46) |
| 同一任务的内外层PID | 两版都用`NStgid`和`NSpid`核对映射。v7定位到逐层输出的内核代码，也给出了要读取的宿主和内层文件。[v1](../output/v1/final-comparison.md#L50) · [v7](../output/v7/generated.md#L52) | 补第331至332页的`unshare`说明，并用同一案例解释内层procfs读到的编号，以及线程组ID和线程ID的异同。[批注](../output/v7/human-edited.md#L62) |
| cgroups版本与限额 | 两版都识别教材示例为v1，也都说明CPU配额和周期的关系。v7分步定位挂载与控制组，原稿仍需把教材命令与控制文件清单对应准确。[v1](../output/v1/final-comparison.md#L60) · [v7](../output/v7/generated.md#L68) | 第330页命令写入`cpuset.cpus`，同页清单另列CFS配额和周期。补第327页层级回显、v1内存上限的清除语义，以及父组控制器和祖先限额的检查。[批注](../output/v7/human-edited.md#L70) |

这次批注按题分布为2、3、2、4处。第4题有一项可直接从书内命令核对。第330页的`cpuset.cpus`示例限制可运行CPU的编号集合，CFS配额则要一起读取配额和周期。类似的区别应在具体问题里指出，并核对控制组所在的层级。[v7审阅稿](../output/v7/human-edited.md#L76) · [Linux CFS带宽控制](https://www.kernel.org/doc/html/v5.4/scheduler/sched-bwc.html) · [Linux cgroup v2](https://www.kernel.org/doc/html/v5.4/admin-guide/cgroup-v2.html)

## 个人收获

手工反思中，我还拿不准`KVM_SET_USER_MEMORY_REGION`应当使用哪个文件描述符，也想弄清这三类描述符各自负责什么。审阅时，我沿教材中的创建、注册和运行顺序，核对每一步接收的对象和实参。即使最终答案同为`vmfd`，从代码中找到请求类型和所属地址空间，仍能让我知道结论在哪些条件下成立。[手工反思](../handmade/reflection.md) · [KVM接口文档](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region)

容器部分，我把根目录、可见进程、PID编号和可用CPU时间放回同一个进程的例子逐项查证。教材里的`ps`现象需要原始回显和程序构建信息，cgroups实际限额需要读取目标组及祖先组的控制文件。把缺失证据写成具体可查的命令，是这几轮最能复用的做法。[第2题待核实项](../output/v7/human-edited.md#L50) · [第4题待核实项](../output/v7/human-edited.md#L86)

我在手工反思里也把这两章连到进程调度实验，分别看宿主调度vCPU、客户机调度任务和容器进程由宿主内核调度。后来对失败分支与跨层接力的审阅，让“谁执行、交接什么、失败后谁还能继续”成了复习其他章节时能直接使用的问题。[手工反思](../handmade/reflection.md) · [失败路径规则](../skill/v6/skill.md) · [跨层规则](../skill/v7/skill.md)

## Git关键节点

- `phase1-handmade`（`4995d46`）保存初始作业和反思。`skill-v1`（`de196fc`）保存初版Skill。
- `skill-v7`（`4659447`）定位终版规则。`5aa9a9e`保存同题原稿，`f376d83`保存11处人工批注。
- `final-report`定位总结报告及其PDF。各轮生成稿、审阅稿、反馈和变更说明可沿仓库目录与提交复核。[GitHub仓库](https://github.com/tiaotiaohou/prestudy-skill-iteration)
