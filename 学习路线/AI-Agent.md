# 用 12 个问题学懂 Agent

每讲都有独立的例子。点击标题进入互动图解，完成自测后再动手验证。图中的数据均为教学假设。

## 1 · [Agent 如何完成一个任务？](https://swyoung-dd.github.io/learning-notes/#lesson-1-1)

从一次观星计划，看懂 AI 如何分解问题、使用工具，再根据结果改变决定。

练习 · 画出周六与周日两条查询路径，标出省掉的一次查询。

[参考资料 · 执行循环 · OpenAI](https://openai.com/index/unrolling-the-codex-agent-loop/)

## 2 · [什么时候该停下来？](https://swyoung-dd.github.io/learning-notes/#lesson-2-1)

让一个找书助手在没有结果时也能体面地结束任务。

练习 · 模拟空列表、超时和成功返回，分别写下停止条件。

[参考资料 · 工具与工作流 · Anthropic](https://www.anthropic.com/research/building-effective-agents)

## 3 · [模型该读哪些信息？](https://swyoung-dd.github.io/learning-notes/#lesson-3-1)

在一段越来越长的旅行对话里，筛出订票时需要的证据。

练习 · 比较完整历史和摘要，检查到达时间有没有丢失。

[参考资料 · 上下文工程 · Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

## 4 · [记忆怎样接受更正？](https://swyoung-dd.github.io/learning-notes/#lesson-4-1)

通过一次搬家，区分当下的信息、长期偏好和旧记录。

练习 · 让用户依次出差、搬家、更正，再开一个会话验证。

[参考资料 · 记忆更新 · Memora](https://arxiv.org/abs/2604.20006)

## 5 · [工具、技能和协议有何区别？](https://swyoung-dd.github.io/learning-notes/#lesson-5-1)

用整理一批旅行照片的过程，理解 Agent 的运行环境。

练习 · 列出相册的只读工具、整理规则和需要确认的动作。

[参考资料 · 模型上下文协议 · MCP](https://modelcontextprotocol.io/)

## 6 · [长任务中断了怎么办？](https://swyoung-dd.github.io/learning-notes/#lesson-6-1)

让整理 100 份讲义的任务可以从断点恢复。

练习 · 模拟第 37 份摘要写完后断电，检查恢复结果。

[参考资料 · 长任务运行 · Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

## 7 · [一个助手还是多个助手？](https://swyoung-dd.github.io/learning-notes/#lesson-7-1)

对照翻译与校稿，判断哪些工作适合同时做。

练习 · 分别画出独立翻译和依赖翻译的时间线。

[参考资料 · 多智能体的适用条件](https://arxiv.org/abs/2512.08296)

## 8 · [重复执行会产生两份预约吗？](https://swyoung-dd.github.io/learning-notes/#lesson-8-1)

从一间自习室的预约，理解审批、重试和幂等。

练习 · 模拟预约已提交而回执丢失，核对最终只有一条预约。

[参考资料 · 持久化 · LangGraph](https://docs.langchain.com/oss/python/langgraph/persistence)

## 9 · [怎样证明助手做对了？](https://swyoung-dd.github.io/learning-notes/#lesson-9-1)

用一次日程调整，学会检查回答、动作和最终结果。

练习 · 给改期任务写四个自动检查条件和一个反例。

[参考资料 · 如何评估 Agent · Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

## 10 · [一次成功能说明什么？](https://swyoung-dd.github.io/learning-notes/#lesson-10-1)

给解题助手三次机会，区分偶尔成功和稳定成功。

练习 · 计算四道题的单次总体正确率，再与两种重复测试标准比较。

[参考资料 · 不同评估方式的分歧](https://arxiv.org/abs/2611.14581)

## 11 · [失败案例怎样变成改进？](https://swyoung-dd.github.io/learning-notes/#lesson-11-1)

从一个日期小错误出发，走完一次对照实验。

练习 · 保留一组未见日期，比较新旧规则的误读率和追问率。

[参考资料 · Agent 工程 · Stanford CS329Z](https://cs329z.stanford.edu/)

## 12 · [什么时候值得训练模型？](https://swyoung-dd.github.io/learning-notes/#lesson-12-1)

先检查题目、工具和评价，再决定是否改变模型参数。

练习 · 手画一个迷宫，设计一条会诱发绕圈的奖励规则，再修正它。

[参考资料 · 推理与训练 · Berkeley](https://llmagents-learning.org/sp25)

## 系统课程与延伸阅读

[Stanford CS329Z](https://cs329z.stanford.edu/) · [Berkeley LLM Agents](https://llmagents-learning.org/f24) · [ReAct 论文](https://arxiv.org/abs/2210.03629) · [Deep Agents 官方文档](https://docs.langchain.com/oss/python/deepagents/overview)
