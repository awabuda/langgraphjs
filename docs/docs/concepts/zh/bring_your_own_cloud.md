# 自带云（Bring Your Own Cloud，BYOC）

## 架构

控制平面（由我们托管）和数据平面（由你托管，由我们管理）分离。

|  | 控制平面 | 数据平面 |
|--|---------|---------|
| 作用 | 管理部署、修订版本 | 运行你的 LangGraph 图，存储你的数据 |
| 托管位置 | LangChain 云账户 | 你的云账户 |
| 谁来配置和监控 | LangChain | LangChain |

LangChain 对你云账户中创建的资源没有直接访问权限，只能通过 AWS API 与它们交互。你的数据无论是静止还是传输中都不会离开你的云账户/VPC。

## 要求

- 你已经在使用 AWS。
- 使用 `langgraph-cli` 和/或 [LangGraph Studio](./langgraph_studio.md) 应用在本地测试图。
- 使用 `langgraph build` 命令构建镜像，然后推送到你的 AWS ECR 仓库（`docker push`）。

## 工作原理

1. 我们提供一个 [Terraform 模块](https://github.com/langchain-ai/terraform/tree/main/modules/langgraph_cloud_setup)，你运行它来设置我们的要求：
   - 创建一个 AWS 角色（我们的控制平面将假设该角色来配置和监控资源）
   - 标记现有 VPC/子网或创建新的并标记为 `langgraph-cloud-enabled`

2. 在 `smith.langchain.com` 中创建 LangGraph Cloud 项目，提供：
   - 上一步创建的 AWS 角色 ID
   - 从中拉取服务镜像的 AWS ECR 仓库

3. 我们使用上述角色在你的云账户中配置资源。

4. 我们监控这些资源以确保正常运行时间和从错误中恢复。
