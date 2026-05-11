# LangGraph.js CLI

LangGraph.js CLI 是一个多平台命令行工具，用于在本地构建和运行 [LangGraph.js API 服务器](./langgraph_server.md)。它为跨所有主要操作系统（Linux、Windows、MacOS）开发和测试 Agent 提供了 [LangGraph Studio 桌面应用](./langgraph_studio.md)的替代方案。生成的服务器包含图的运行、线程、assistants 等所有 API 端点，以及运行 Agent 所需的其他服务，包括用于 checkpointing 和存储的托管数据库。

## 安装

```bash
# npx（无需安装）
npx @langchain/langgraph-cli

# npm
npm install @langchain/langgraph-cli

# pnpm
pnpm add @langchain/langgraph-cli
```

## 命令

### `build`

`langgraph build` 命令构建可直接部署的 [LangGraph API 服务器](./langgraph_server.md) Docker 镜像。

### `dev`

`langgraph dev` 命令启动一个不需要 Docker 安装的轻量级开发服务器，适合快速开发和测试：

- **热重载**：自动检测代码更改并重新加载
- **内存状态与本地持久化**：服务器状态存储在内存中以提高速度，但在重启之间本地持久化

> **注意**：此命令仅用于本地开发和测试，不推荐用于生产。

### `up`

`langgraph up` 命令在 Docker 容器中本地启动 [LangGraph API 服务器](./langgraph_server.md) 实例。需要本地运行 Docker 服务器，以及用于本地开发的 LangSmith API 密钥或用于生产使用的许可证密钥。

服务器包含图的运行、线程、assistants 等所有 API 端点，以及运行 Agent 所需的其他服务，包括用于 checkpointing 和存储的托管数据库。

### `dockerfile`

`langgraph dockerfile` 命令生成可用于构建和部署 [LangGraph API 服务器](./langgraph_server.md) 实例的 [Dockerfile](https://docs.docker.com/reference/dockerfile/)。如果想进一步自定义 Dockerfile 或以更自定义的方式部署，这很有用。

> **注意**：`langgraph dockerfile` 命令将 `langgraph.json` 文件中的所有配置转换为 Dockerfile 命令。使用此命令时，每次更新 `langgraph.json` 文件后都需要重新运行它，否则更改不会反映在构建或运行的 Dockerfile 中。
