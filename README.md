# [AI 面试速刷 · FlashQ](https://swyoung-dd.github.io/learning-notes/interview/)

整理自 2026 年 9–12 月的 27 篇面经与复盘，43 道题涵盖 Agent、RAG、模型原理、训练对齐、推理部署和工程评测。点击题目旁的提及篇数查看每题来源。篇数是样本内考点覆盖量。

[在线刷题](https://swyoung-dd.github.io/learning-notes/interview/) · [章节目录](https://swyoung-dd.github.io/learning-notes/interview/#book) · [离线 HTML](interview/index.html)

## 从零学 AI · 16 章系统课程

从第一行 Python 开始，逐步学习算法、数学、神经网络、大模型和 Agent，最后完成一个有证据可查的读书助手。课程可独立学习，面试题是选做练习。每章包含示例、可调整的实验和自检题。完成进度只存放在当前浏览器。

使用 Python 3 运行代码块。16 个基础实验只依赖标准库，页面内展示的是运行结果与交互演示。最后一章的可选扩展还需要本机 Ollama 和支持工具调用的模型。

1. [用 Python 写出第一个程序](https://swyoung-dd.github.io/learning-notes/interview/#read/python) · 把自然语言任务变成输入、处理规则和可验证的输出。
1. [数据结构与时间复杂度](https://swyoung-dd.github.io/learning-notes/interview/#read/structures) · 理解数据怎么放，为什么同一个问题换种存法就能快很多。
1. [排序、二分、双指针与滑动窗口](https://swyoung-dd.github.io/learning-notes/interview/#read/search) · 学会用已经掌握的条件排除不可能的候选。
1. [递归、树与图搜索](https://swyoung-dd.github.io/learning-notes/interview/#read/graph) · 从文件夹层级走到最短路径，理解访问顺序如何影响答案。
1. [贪心、回溯与动态规划](https://swyoung-dd.github.io/learning-notes/interview/#read/dp) · 从同一个找零问题看清局部选择、枚举与复用的区别。
1. [向量、矩阵与概率](https://swyoung-dd.github.io/learning-notes/interview/#read/math) · 从两份偏好列表出发读懂点积、相似度和 softmax。
1. [模型怎样从错误中学习](https://swyoung-dd.github.io/learning-notes/interview/#read/learning) · 亲手完成预测、计算损失、求梯度、更新和验证。
1. [从文本到下一个 token](https://swyoung-dd.github.io/learning-notes/interview/#read/language) · 先做一个能用计数预测后续的语言模型，再理解神经网络解决了什么。
1. [从一个词到整层 Transformer](https://swyoung-dd.github.io/learning-notes/interview/#read/model) · 把前面学过的矩阵乘法、概率与神经网络连起来，手算一次信息传递。
1. [预训练、微调与偏好学习](https://swyoung-dd.github.io/learning-notes/interview/#read/training) · 分清训练样本、可更新参数和奖励信号，再选择合适的训练方法。
1. [推理引擎如何服务很多人](https://swyoung-dd.github.io/learning-notes/interview/#read/inference) · 算清一次请求会消耗多少时间、内存和计算，再决定怎样提速。
1. [从资料到有证据的回答](https://swyoung-dd.github.io/learning-notes/interview/#read/rag) · 用一个小型文档库走通索引、查找、筛选和回答。
1. [从语言模型到第一个 Agent](https://swyoung-dd.github.io/learning-notes/interview/#read/agent) · 亲手跟踪模型、程序、工具之间传递的数据，写出能停止的执行循环。
1. [设计可恢复的智能体运行环境](https://swyoung-dd.github.io/learning-notes/interview/#read/runtime) · 从单步工具到持久任务，弄清记忆、工具协议、计划、协作与恢复的关系。
1. [评估、性能与线上可靠性](https://swyoung-dd.github.io/learning-notes/interview/#read/engineering) · 让系统在出错、变慢和并发时也能被准确评价。
1. [做一个会找证据的读书助手](https://swyoung-dd.github.io/learning-notes/interview/#read/project) · 把索引、动作选择、验证和评测组合成一个可执行的小系统。

## 从题目查原理

题目页可以直接查看短答、原理、对照、示例与追问。点击「系统课程」跳到相关段落，点击「考点详解」单独复习该题。原有 43 道题与考点链接仍可访问。

---

# 图解智能体 · Agent Atlas

**[直接打开互动课程 →](https://swyoung-dd.github.io/learning-notes/)**

从一次周末观星计划开始，跟着图解一步一步学习 AI Agent。无需编程基础。12 讲主课、10 道观星练习、36 篇 Deep Agents 拓展阅读。浏览器只在本机记录进度。

- [主课目录](学习路线/AI-Agent.md)
- [执行循环](知识卡片/Agent-Loop.md)
- [观星实验](实验/01-固定流程与自主决策.md)
- [学习模板](模板)

下载 [index.html](index.html) 即可离线学习。新增主题可沿用文件中的 course、refs、tasks 结构，每一步提供情境、决策、示例结果与自测。

教学形式参考 [Designed to Scale](https://designed-to-scale.vercel.app/)。Deep Agents 拓展内容整理于 2026-11-26，每篇均附原文，配置请以对应官方文档为准。
