# Assistants

构建 Agent 时，经常需要进行不改变图逻辑的快速更改。例如，仅仅更改提示或 LLM 选择就可能对 Agent 的行为产生显著影响。Assistants 提供了一种简便的方式来进行和保存这类 Agent 配置更改。至少有两个使用场景：

- Assistants 给开发者提供了一种快速简便的方式来修改和版本化 Agent 用于实验。
- 可以通过 LangGraph Studio 修改 Assistants，提供了一种无代码方式来配置 Agent（例如，面向业务用户）。

Assistants 基于["配置"](low_level.md#configuration)的概念构建。虽然["配置"](low_level.md#configuration)在开源 LangGraph 库中也可用，但 assistants 只存在于 [LangGraph Platform](langgraph_platform.md) 中。这是因为 Assistants 与你部署的图紧密耦合，所以我们只能在同时部署图时提供它们。

## 配置 Assistants

实际上，assistant 只是具有特定配置的图的一个_实例_。因此，多个 assistant 可以引用同一个图，但可以包含不同的配置，如提示、模型和其他图配置选项。

## 版本化 Assistants

创建 assistant 后，可以保存和版本化它以跟踪配置随时间的变化。可以从三个层面理解：

1. 图定义了通用的 Agent 应用逻辑
2. Agent 配置选项表示可以更改的参数
3. Assistant 版本保存和跟踪 Agent 配置选项的特定设置

例如，假设你有一个通用写作 Agent。你创建了一个适合写作的通用图架构。然而，有不同类型的写作，如博客和推文。为了在每个使用场景上获得最佳性能，需要对使用的模型和提示进行一些小的更改。在这种设置中，可以为每个使用场景创建一个 assistant——一个用于博客写作，一个用于发推文。它们共享相同的图结构，但可能使用不同的模型和不同的提示。
