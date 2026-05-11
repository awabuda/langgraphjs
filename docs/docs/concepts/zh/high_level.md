# 为什么选择 LangGraph？

LLM 非常强大，尤其是在连接到其他系统（如检索器或 API）时。这就是为什么许多 LLM 应用在 LLM 调用之前和/或之后使用控制流步骤。例如 [RAG](https://github.com/langchain-ai/rag-from-scratch) 检索与问题相关的文档，并将这些文档传递给 LLM 以基于模型的响应。LLM 调用之前和/或之后的控制流步骤通常被称为"链（chain）"。链是使用 LLM 编程的流行范式，具有较高的可靠性——每次链调用都运行相同的步骤集。

然而，我们常常希望 LLM 系统能自行选择控制流！这是 [Agent](https://blog.langchain.dev/what-is-an-agent/) 的一种定义：Agent 是使用 LLM 决定应用控制流的系统。与链不同，Agent 给予 LLM 对应用步骤序列的某种程度的控制。使用 LLM 控制应用的例子：

- 使用 LLM 在两条潜在路径之间路由
- 使用 LLM 决定调用众多工具中的哪一个
- 使用 LLM 决定生成的答案是否足够或是否需要更多工作

有许多不同类型的 [Agent 架构](https://blog.langchain.dev/what-is-a-cognitive-architecture/)，给予 LLM 不同程度的控制。在一个极端，路由器允许 LLM 从一组指定选项中选择单个步骤；在另一个极端，完全自主的长时间运行 Agent 可能对给定问题有完全自由选择任意步骤序列的权力。

Agent 架构中常用的几个概念：

- [工具调用](agentic_concepts.md#tool-calling)：这通常是 LLM 做决策的方式
- 执行操作：LLM 的输出通常用作操作的输入
- [内存](agentic_concepts.md#memory)：可靠的系统需要了解已发生的事情
- [规划](agentic_concepts.md#planning)：规划步骤（显式或隐式）对于确保 LLM 在做决策时以最高保真度做出决策很有用

## 挑战

实践中，控制和可靠性之间往往存在权衡。给予 LLM 更多控制时，应用通常变得不那么可靠。这可能是由于 LLM 的不确定性和/或 Agent 使用（采取）的工具（或步骤）选择中的错误。

## 核心原则

LangGraph 的动机是帮助改善这一曲线，在给予 Agent 更多应用控制权的同时保持更高的可靠性。以下是 LangGraph 几个使其非常适合构建可靠 Agent 的支柱：

**可控性（Controllability）**

LangGraph 通过将应用流程表示为一组节点和边，给予开发者高度的控制。所有节点都可以访问和修改公共状态（内存）。应用的控制流可以使用连接节点的边来设置，无论是确定性的还是通过条件逻辑。

**持久化（Persistence）**

LangGraph 为开发者提供多种使用短期或长期内存（如通过数据库）持久化图 state 的选项。

**Human-in-the-Loop**

持久化层支持几种不同的与 Agent 的 human-in-the-loop 交互模式；例如，可以暂停 Agent、审查其 state、编辑 state，以及批准后续步骤。

**流式输出（Streaming）**

LangGraph 对流式输出提供一流支持，可以在 Agent 执行过程中向用户（或开发者）展示 state。LangGraph 支持事件流（如工具调用被执行）以及 LLM 可能发出的 token 流。

## 调试

构建图后，通常需要测试和调试它。[LangGraph Studio](https://github.com/langchain-ai/langgraph-studio) 是专门用于可视化和调试 LangGraph 应用的 IDE。

## 部署

对 LangGraph 应用有信心后，许多开发者希望有一条简单的部署路径。[LangGraph Cloud](/langgraphjs/cloud) 是 LangChain 团队提供的一种有主见的、简单的部署 LangGraph 对象的方式。当然，你也可以使用 [Express.js](https://expressjs.com/) 等服务，并在 Express.js 服务器内部调用你的图。
