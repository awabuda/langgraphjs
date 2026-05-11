# 常见问题（FAQ）

## 使用 LangGraph 必须使用 LangChain 吗？

不需要！LangGraph 是一个通用框架——节点和边只是 JavaScript/TypeScript 函数。你可以在这些节点和边中使用 LangChain、原始 HTTP 请求，甚至其他框架。

## LangGraph 能与不支持工具调用的 LLM 配合使用吗？

可以！你可以将 LangGraph 与任何 LLM 配合使用。我们使用支持工具调用的 LLM 的主要原因是这通常是让 LLM 做出决策的最便捷方式。如果你的 LLM 不支持工具调用，你仍然可以使用它——只需要编写一些逻辑将原始 LLM 字符串响应转换为关于下一步操作的决策。

## LangGraph 能与开源 LLM 配合使用吗？

可以！LangGraph 对底层使用什么 LLM 完全中立。我们在大多数教程中使用闭源 LLM 的主要原因是它们无缝支持工具调用，而开源 LLM 通常不支持。但工具调用不是必需的（参见上一个问题），所以你完全可以将 LangGraph 与开源 LLM 配合使用。
