# LangGraph SDK

LangGraph Platform 提供 Python 和 JS SDK，用于与 [LangGraph Server API](./langgraph_server.md) 交互。

## 安装

```bash
# Python
pip install langgraph-sdk

# JS
yarn add @langchain/langgraph-sdk
```

## Python 同步 vs 异步

Python SDK 提供同步（`get_sync_client`）和异步（`get_client`）两种客户端：

```python
# 异步
from langgraph_sdk import get_client
client = get_client(url=..., api_key=...)
await client.assistants.search()

# 同步
from langgraph_sdk import get_sync_client
client = get_sync_client(url=..., api_key=...)
client.assistants.search()
```
