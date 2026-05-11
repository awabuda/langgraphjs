# 自托管（Self-Hosted）

## 版本

自托管部署有两个版本：[自托管企业版](./deployment_options.md#自托管企业版)和[自托管 Lite](./deployment_options.md#自托管-lite)。

### 自托管 Lite

自托管 Lite 版本是 LangGraph Platform 的有限版本，可以在本地或自托管方式运行（最多执行 100 万个节点）。使用自托管 Lite 版本时，用 [LangSmith](https://smith.langchain.com/) API 密钥进行认证。

### 自托管企业版

自托管企业版是 LangGraph Platform 的完整版本。使用时需要获取许可证密钥，在运行 Docker 镜像时传入。要获取许可证密钥，请[联系销售团队](https://www.langchain.com/contact-sales)。

## 要求

- 使用 `langgraph-cli` 和/或 [LangGraph Studio](./langgraph_studio.md) 应用在本地测试图。
- 使用 `langgraph build` 命令构建镜像。

## 工作原理

1. 在自己的基础设施上部署 Redis 和 Postgres 实例。
2. 使用 [LangGraph CLI](./langgraph_cli.md) 为 [LangGraph Server](./langgraph_server.md) 构建 Docker 镜像。
3. 部署一个 Web 服务器来运行 Docker 镜像并传入必要的环境变量。
