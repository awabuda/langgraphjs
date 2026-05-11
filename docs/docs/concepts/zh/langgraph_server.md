# LangGraph Server

## 概述

LangGraph Server 提供了一个用于创建和管理基于 Agent 应用的 API。它基于 [assistants](assistants.md) 的概念构建，assistants 是为特定任务配置的 Agent，包含内置的[持久化](persistence.md#memory-store)和**任务队列**。这个多功能 API 支持广泛的 Agent 应用使用场景，从后台处理到实时交互。

## 主要功能

- **流式端点**：暴露[多种不同流式模式](streaming.md)的端点，即使对于连续流式事件之间可能间隔数分钟的长时间运行 Agent 也能正常工作。
- **后台运行**：支持在后台启动 assistants，提供用于轮询 assistant 运行状态的端点和用于有效监控运行状态的 webhook。
- **支持长时间运行**：阻塞端点发送定期心跳信号，防止处理耗时请求时出现意外连接关闭。
- **任务队列**：添加任务队列确保在突发请求时不丢失任何请求。
- **水平可扩展基础设施**：LangGraph Server 设计为水平可扩展，允许根据需要扩大或缩小使用量。
- **双重发送支持**：处理用户在图完成运行之前发送第二条消息的情况，提供四种不同的处理方式。
- **优化的 Checkpointer**：LangGraph Platform 内置针对 LangGraph 应用优化的 checkpointer。
- **Human-in-the-loop 端点**：暴露所有支持 human-in-the-loop 功能所需的端点。
- **内存**：除线程级持久化外，LangGraph Platform 还内置内存存储。
- **定时任务（Cron Jobs）**：内置支持调度任务，可以自动化定期操作（如数据清理或批处理）。
- **Webhook**：允许应用向外部系统发送实时通知和数据更新。
- **监控**：与 LangSmith 监控平台无缝集成，提供应用性能和健康状况的实时洞察。

## 你在部署什么？

部署 LangGraph Server 时，你在部署一个或多个[图](#graphs)、一个用于[持久化](persistence.md)的数据库和一个任务队列。

### 图

使用 LangGraph Server 部署图时，你在部署一个 [Assistant](assistants.md) 的"蓝图"。

Assistant 是与特定配置设置配对的图。每个图可以创建多个 assistant，每个都有独特的设置以适应不同的使用场景。

部署后，LangGraph Server 会自动为每个图使用图的默认配置设置创建一个默认 assistant。

### 持久化和任务队列

LangGraph Server 使用数据库进行持久化和任务队列。目前只支持 [Postgres](https://www.postgresql.org/) 作为 LangGraph Server 的数据库，[Redis](https://redis.io/) 作为任务队列。

如果使用 LangGraph Cloud 部署，这些组件由 LangGraph 管理。如果在自己的基础设施上部署 LangGraph Server，需要自行设置和管理这些组件。
