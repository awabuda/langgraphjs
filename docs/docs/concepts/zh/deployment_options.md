# 部署选项（Deployment Options）

## 概述

LangGraph Platform 提供 4 种主要部署选项：

1. **[自托管 Lite（Self-Hosted Lite）](#自托管-lite)**：所有计划均可用。

2. **[自托管企业版（Self-Hosted Enterprise）](#自托管企业版)**：仅适用于**企业**计划。

3. **[云 SaaS（Cloud SaaS）](#云-saas)**：适用于 **Plus** 和**企业**计划。

4. **[自带云（Bring Your Own Cloud）](#自带云)**：仅适用于**企业**计划，且**仅在 AWS 上**。

## 自托管企业版

> 自托管企业版仅适用于**企业**计划。

使用自托管企业版部署，你负责管理基础设施，包括设置和维护所需的数据库和 Redis 实例。

使用 [LangGraph CLI](./langgraph_cli.md) 构建 Docker 镜像，然后可以在自己的基础设施上部署。

## 自托管 Lite

> 自托管 Lite 版本适用于所有计划。

自托管 Lite 部署选项是 LangGraph Platform 的免费（最多执行 100 万个节点）有限版本，可以在本地或自托管方式运行。

使用 [LangGraph CLI](./langgraph_cli.md) 构建 Docker 镜像，然后可以在自己的基础设施上部署。

## 云 SaaS

> 云 SaaS 版本仅适用于 **Plus** 和**企业**计划。

LangGraph Platform 的[云 SaaS](./langgraph_cloud.md) 版本作为 [LangSmith](https://smith.langchain.com/) 的一部分托管。

提供与 GitHub 的集成，允许从 GitHub 上的任意仓库部署代码。

## 自带云

> 自带云版本仅适用于**企业**计划。

结合了云和自托管的最佳特性——我们管理基础设施，但基础设施全部在你的云中运行。目前仅在 AWS 上可用。
