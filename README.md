# 预习作业Skill迭代

基于本学期教材，记录从独立完成预习作业到开发、测试和迭代Skill的过程。

## 目录

| 路径 | 内容 |
| --- | --- |
| `handmade/` | 独立手写的`homework1.md`和`reflection.md` |
| `skill/vN/` | 第N版`skill.md`及说明设计与改动的`changelog.md` |
| `output/vN/` | 第N版生成的`generated.md`及带人工批注的`human-edited.md` |
| `feedback/` | 每轮提交给AI的反馈，如`v1-to-v2.md` |
| `report/` | 总结报告`final-analysis.md` |

## 运行方式

1. 先独立完成Phase 1，把手写作业与反思保存到`handmade/`。反思记录具体卡住的知识点，以及当时希望AI提供什么帮助。
2. 完成手写阶段后，根据实际卡点编写`skill/v1/skill.md`，在同目录的`changelog.md`记录设计依据。
3. 测试第N版时，在新对话中把该版`skill.md`、教材片段和预习题交给AI，要求按该版流程生成作业。把原稿存为`output/vN/generated.md`。
4. 复制原稿为`human-edited.md`，手动修订，用方括号或颜色标出修改原因。把给AI的具体反馈放进`feedback/`，再据此修改下一版Skill并记录变更。
5. 用相同的教材片段、预习题、模型和评价标准对比v1与v7。总结各轮变化、Skill演进逻辑和个人收获，从Git关键节点整理证据并导出最终报告PDF。

## Git记录

每完成一项有意义的操作就提交。标题用`[phaseN] 简短描述`，正文写清改动内容和原因。

关键节点完成并提交后，打上对应标签`phase1-handmade`、`skill-v1`至`skill-v7`、`final-report`。提交作业时提供Git仓库链接和最终报告PDF。
