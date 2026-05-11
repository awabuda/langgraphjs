# 应用结构（Application Structure）

## 概述

LangGraph 应用由一个或多个图、一个 LangGraph API 配置文件（`langgraph.json`）、一个指定依赖项的文件以及一个可选的指定环境变量的 `.env` 文件组成。

## 关键概念

使用 LangGraph Platform 部署时，需要提供以下信息：

1. 指定应用依赖项、图、环境变量的 [LangGraph API 配置文件](#配置文件)（`langgraph.json`）。
2. 实现应用逻辑的[图](#图)。
3. 指定运行应用所需[依赖项](#依赖项)的文件。
4. 应用运行所需的[环境变量](#环境变量)。

## 文件结构

JavaScript 应用的典型目录结构：

```plaintext
my-app/
├── src                   # 所有项目代码在此
│   ├── utils             # 可选的图工具
│   │   ├── tools.ts      # 图的工具
│   │   ├── nodes.ts      # 图的节点函数
│   │   └── state.ts      # 图的状态定义
│   └── agent.ts          # 构建图的代码
├── package.json          # 包依赖项
├── .env                  # 环境变量
└── langgraph.json        # LangGraph 配置文件
```

## 配置文件

`langgraph.json` 是一个 JSON 文件，指定部署 LangGraph 应用所需的依赖项、图、环境变量和其他设置。

| 键 | 描述 |
|----|------|
| `dependencies` | **必填**。LangGraph API 服务器的依赖项数组。 |
| `graphs` | **必填**。从图 ID 到定义编译图或创建图的函数的路径的映射。 |
| `env` | `.env` 文件的路径或从环境变量到其值的映射。 |
| `node_version` | 默认为 `20`。 |
| `dockerfile_lines` | 在从父镜像导入后添加到 Dockerfile 的额外行数组。 |

JavaScript 示例：

```json
{
    "dependencies": ["."],
    "graphs": {
        "my_agent": "./your_package/your_file.js:agent"
    },
    "env": {
        "OPENAI_API_KEY": "secret-key"
    }
}
```

## 依赖项

LangGraph 应用可能依赖其他 JavaScript 库。通常需要指定：

1. 目录中指定依赖项的文件（如 `package.json`）。
2. LangGraph 配置文件中的 `dependencies` 键。
3. 使用配置文件中的 `dockerfile_lines` 键指定任何额外的二进制文件或系统库。

## 图

使用配置文件中的 `graphs` 键指定部署的 LangGraph 应用中哪些图可用。可以在配置文件中指定一个或多个图，每个图由唯一名称和路径标识。

## 环境变量

在本地开发时，可以在配置文件的 `env` 键中配置环境变量。对于生产部署，通常需要在部署环境中配置环境变量。
