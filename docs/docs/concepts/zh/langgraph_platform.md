# LangGraph Platform

## 概述

LangGraph Platform 是一个将 Agent 应用部署到生产环境的商业解决方案，基于开源的 [LangGraph 框架](./high_level.md)构建。

LangGraph Platform 由几个协同工作的组件组成，支持 LangGraph 应用的开发、部署、调试和监控：

- **[LangGraph Server](./langgraph_server.md)**：服务器定义了一个有主见的 API 和架构，融入了部署 Agent 应用的最佳实践，让你专注于构建 Agent 逻辑而不是开发服务器基础设施。
- **[LangGraph Studio](./langgraph_studio.md)**：专门的 IDE，可以连接到 LangGraph Server，实现本地可视化、交互和调试。
- **[LangGraph CLI](./langgraph_cli.md)**：帮助与本地 LangGraph 交互的命令行界面。
- **Python/JS SDK**：提供与已部署 LangGraph 应用交互的编程方式。
- **Remote Graph**：允许你与任何已部署的 LangGraph 应用交互，就像它在本地运行一样。

## 为什么使用 LangGraph Platform？

LangGraph Platform 旨在使 Agent 应用的部署无缝且生产就绪。

对于简单应用，部署 LangGraph Agent 可以像使用自定义服务器逻辑一样简单——例如设置 Hono 端点并直接调用 LangGraph：

```ts
import { Hono } from "hono";
import { StateGraph } from "@langchain/langgraph";

const graph = new StateGraph(...)
const app = new Hono();

app.get("/foo", (c) => {
  const res = await graph.invoke(...);
  return c.json(res);
});
```

随着应用规模扩大或添加复杂功能，部署需求往往会演变。LangGraph Platform 处理以下常见挑战：

- **流式支持**：LangGraph Server 提供多种流式模式，优化各种应用需求。
- **后台运行**：对于处理时间较长的 Agent（如数小时），LangGraph Server 支持在后台启动 Agent 运行，并提供轮询端点和 webhook 来有效监控运行状态。
- **支持长时间运行**：LangGraph Server 的 API 通过发送定期心跳信号，防止处理耗时请求时出现意外连接关闭。
- **处理突发请求**：LangGraph Server 包含任务队列，确保即使在高负载下也能一致处理请求而不丢失。
- **双重发送（Double Texting）**：内置策略处理用户快速发送多条消息的情况。
- **Checkpointer 和内存管理**：LangGraph Platform 包含优化的 checkpointer 和内存存储，跨会话管理 state，无需自定义解决方案。
- **Human-in-the-loop 支持**：LangGraph Server 为 human-in-the-loop 场景提供专门端点。
