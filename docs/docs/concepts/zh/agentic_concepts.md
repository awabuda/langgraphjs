# Agent 架构（Agent Architectures）

许多 LLM 应用在 LLM 调用之前和/或之后实现特定的控制流步骤。例如 [RAG](https://github.com/langchain-ai/rag-from-scratch) 检索与问题相关的文档，并将这些文档传递给 LLM 以基于模型的响应。

有时我们希望 LLM 系统能自行选择控制流来解决更复杂的问题。这是 [Agent](https://blog.langchain.dev/what-is-an-agent/) 的一种定义：_Agent 是使用 LLM 决定应用控制流的系统_。LLM 控制应用的方式有很多：

- LLM 可以在两条潜在路径之间路由
- LLM 可以决定调用哪些工具
- LLM 可以决定生成的答案是否足够或是否需要更多工作

因此，有许多不同类型的 [Agent 架构](https://blog.langchain.dev/what-is-a-cognitive-architecture/)，给予 LLM 不同程度的控制。

## 路由器（Router）

路由器允许 LLM 从一组指定选项中选择单个步骤。这是一种控制程度相对有限的 Agent 架构，因为 LLM 通常只控制单个决策并返回一组有限的输出。路由器通常使用以下概念：

### 结构化输出（Structured Output）

LLM 的结构化输出通过提供 LLM 在响应中应遵循的特定格式或 schema 来工作。常见方法：

1. **提示工程**：指示 LLM 以特定格式响应。
2. **输出解析器**：使用后处理从 LLM 响应中提取结构化数据。
3. **工具调用**：利用某些 LLM 的内置工具调用功能生成结构化输出。

结构化输出对于路由至关重要，因为它们确保 LLM 的决策可以被系统可靠地解释和执行。

## 工具调用 Agent（Tool Calling Agent）

路由器允许 LLM 做单个决策，而更复杂的 Agent 架构通过两种方式扩展 LLM 的控制：

1. **多步骤决策**：LLM 可以控制一系列决策而不只是一个。
2. **工具访问**：LLM 可以从多种工具中选择并使用来完成任务。

[ReAct](https://arxiv.org/abs/2210.03629) 是一种流行的通用 Agent 架构，结合了这两种扩展，整合了三个核心概念：

1. **工具调用**：允许 LLM 根据需要选择和使用各种工具。
2. **内存**：使 Agent 能保留和使用之前步骤的信息。
3. **规划**：赋能 LLM 创建和遵循多步骤计划来实现目标。

可以使用 `createReactAgent` 来使用这种架构。

### 工具调用

工具在想让 Agent 与外部系统交互时很有用。外部系统（如 API）通常需要特定的输入 schema 或有效载荷，而不是自然语言。当我们将 API 绑定为工具时，我们让模型了解所需的输入 schema。模型会根据用户的自然语言输入决定是否调用工具，并返回符合工具 schema 的输出。

### 内存

内存对 Agent 至关重要，使其能在多步骤问题解决过程中保留和利用信息：

1. **短期内存**：允许 Agent 访问序列中早期步骤获得的信息。
2. **长期内存**：使 Agent 能回忆之前交互的信息，如对话中的过去消息。

LangGraph 提供对内存实现的完全控制：

- `State`：用户定义的 schema，指定要保留的内存的确切结构。
- `Checkpointers`：在不同交互中每步存储 state 的机制。

### 规划

在 ReAct 架构中，LLM 在 while 循环中被反复调用。每步 Agent 决定调用哪些工具以及这些工具的输入。然后执行这些工具，输出作为观察反馈给 LLM。当 Agent 决定不值得再调用更多工具时，while 循环终止。

### ReAct 实现

预置的 `createReactAgent` 实现与论文有几点不同：

- 使用**工具调用**让 LLM 调用工具，而论文使用提示 + 原始输出解析（因为论文写作时工具调用还不存在）。
- 使用**消息**提示 LLM，而论文使用字符串格式化。
- 允许工具有多个输入，而论文要求所有工具输入为单个字符串。
- 允许同时调用多个工具，而论文每次只调用一个工具。
- 默认不要求 LLM 显式生成"思考"步骤（因为 LLM 已经变得更强大，这不再是必要的）。

## 自定义 Agent 架构

虽然路由器和工具调用 Agent（如 ReAct）很常见，但针对特定任务[自定义 Agent 架构](https://blog.langchain.dev/why-you-should-outsource-your-agentic-infrastructure-but-own-your-cognitive-architecture/)通常会带来更好的性能。LangGraph 提供了几个强大功能：

### Human-in-the-loop

人类参与可以显著提高 Agent 的可靠性，尤其是对于敏感任务：

- 批准特定操作
- 提供反馈以更新 Agent state
- 在复杂决策过程中提供指导

### 并行化

并行处理对于高效的多 Agent 系统和复杂任务至关重要。LangGraph 通过 [Send](./low_level.md#send) API 支持并行化：

- 并发处理多个 state
- 实现类 map-reduce 操作
- 高效处理独立子任务

### 子图

[子图](./low_level.md#subgraphs)对于管理复杂 Agent 架构至关重要，特别是在[多 Agent 系统](./multi_agent.md)中：

- 为各个 Agent 隔离 state 管理
- 层级组织 Agent 团队
- 控制 Agent 与主系统之间的通信

### 反思

反思机制可以通过以下方式显著提高 Agent 的可靠性：

1. 评估任务完成情况和正确性
2. 提供迭代改进的反馈
3. 实现自我纠正和学习

虽然通常基于 LLM，但反思也可以使用确定性方法。例如在编码任务中，编译错误可以作为反馈。
