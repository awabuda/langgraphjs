# 概念指南（中文版）

本目录是 LangGraph 官方 `docs/concepts/` 文档的中文翻译，与原文件一一对应。

## LangGraph 核心

| 文件 | 内容 |
|------|------|
| [low_level.md](./low_level.md) | LangGraph 术语表：图、State、节点、边、Channel、Pregel、Checkpoint 等核心概念 |
| [high_level.md](./high_level.md) | 为什么选择 LangGraph？核心设计原则 |
| [agentic_concepts.md](./agentic_concepts.md) | Agent 架构：路由器、工具调用 Agent、ReAct、自定义架构 |
| [multi_agent.md](./multi_agent.md) | 多 Agent 系统：网络、监督者、层级、交接模式 |
| [breakpoints.md](./breakpoints.md) | 断点：静态断点、动态断点、NodeInterrupt |
| [human_in_the_loop.md](./human_in_the_loop.md) | Human-in-the-loop：interrupt 函数、设计模式、常见陷阱 |
| [v0-human-in-the-loop.md](./v0-human-in-the-loop.md) | Human-in-the-loop 旧版（使用静态断点） |
| [time-travel.md](./time-travel.md) | 时间旅行：回放、分叉 |
| [persistence.md](./persistence.md) | 持久化：Checkpoint、Memory Store、Checkpointer 库 |
| [memory.md](./memory.md) | 内存：短期内存、长期内存、写入/管理/表示记忆的策略 |
| [streaming.md](./streaming.md) | 流式输出：各种流式模式、streamEvents |
| [functional_api.md](./functional_api.md) | 函数式 API：entrypoint、task、确定性、幂等性 |
| [faq.md](./faq.md) | 常见问题 |

## LangGraph Platform

| 文件 | 内容 |
|------|------|
| [langgraph_platform.md](./langgraph_platform.md) | LangGraph Platform 概述 |
| [langgraph_server.md](./langgraph_server.md) | LangGraph Server：功能、部署内容 |
| [langgraph_studio.md](./langgraph_studio.md) | LangGraph Studio：可视化调试 IDE |
| [langgraph_cli.md](./langgraph_cli.md) | LangGraph CLI：build、dev、up、dockerfile 命令 |
| [deployment_options.md](./deployment_options.md) | 部署选项：自托管 Lite/企业版、云 SaaS、自带云 |
| [application_structure.md](./application_structure.md) | 应用结构：langgraph.json 配置文件 |
| [assistants.md](./assistants.md) | Assistants：图的配置实例，支持版本化 |
| [auth.md](./auth.md) | 认证与访问控制：authenticate()、on() 处理器 |

## 阅读建议

读源码时推荐顺序：

1. `low_level.md` — 建立核心概念（Pregel、Channel、State、Checkpoint）
2. `persistence.md` — 理解持久化机制
3. `human_in_the_loop.md` — 理解 interrupt 机制
4. `streaming.md` — 理解流式输出
5. `functional_api.md` — 了解函数式 API 与图 API 的对比

平台部署相关（`langgraph_platform.md` 及其他）与源码阅读关系不大，可按需参考。
