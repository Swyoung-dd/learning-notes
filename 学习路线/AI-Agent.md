# AI Agent · 十二周学习路线

贯穿项目是一个处理模拟询盘的助手。先写下预测，再修改系统。保留旧版本和同一组测试输入，方便知道变化来自哪里。

| 周 | 核心问题 | 本周交付物 |
| --- | --- | --- |
| 01 | 哪一步交给模型决定？ | [固定流程与自主决策](../实验/01-固定流程与自主决策.md) 的两份行为记录 |
| 02 | 怎样执行工具并可靠停止？ | 一个有参数校验、步数上限和失败处理的 [Agent Loop](../知识卡片/Agent-Loop.md) |
| 03 | 哪些上下文能帮助下一步决策？ | 全量历史、摘要与按需检索的错误案例及用量对照 |
| 04 | 如何处理客户更正和过期信息？ | 跨会话记忆测试，区分新事实、冲突和遗忘 |
| 05 | 工具、Skills 与 MCP 如何分工？ | 一张调用路径图，标出输入、返回值和权限检查 |
| 06 | 为什么长任务能够恢复？ | 中途停止并重启一次，记录遗漏或重复的步骤 |
| 07 | 多个 Agent 能解决单个 Agent 的哪些问题？ | 在等预算下比较串行和可并行任务 |
| 08 | 审批、重试和业务写入怎样配合？ | 在模拟环境重现写入成功后响应丢失，验证重试只产生一条记录 |
| 09 | 如何判断任务真的成功？ | 测试集、评分规则、人工复核样例 |
| 10 | 换模型或改提示后效果稳定吗？ | 重复运行，统计成功率、错误动作、耗时和每次成功的成本 |
| 11 | 能否从失败轨迹改进系统？ | 从开发集选一个失败模式，做一次单变量修改并用留出集复测 |
| 12 | 什么时候值得训练模型？ | 比较改工具、改提示、增加示例和训练的依据，写一页决策记录 |

## 按需阅读

- 基础与设计：[Stanford CS329Z](https://cs329z.stanford.edu/) · [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) · [ReAct](https://arxiv.org/abs/2210.03629)
- 上下文与记忆：[Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Memora](https://arxiv.org/abs/2604.20006)
- 长任务与协作：[Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) · [Scaling Agent Systems](https://arxiv.org/abs/2512.08296)
- 评估与训练：[Demystifying Evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [Berkeley Advanced LLM Agents](https://llmagents-learning.org/sp25)
