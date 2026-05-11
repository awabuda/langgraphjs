# 认证与访问控制（Authentication & Access Control）

LangGraph Platform 提供了一个灵活的认证和授权系统，可以与大多数认证方案集成。

## 核心概念

### 认证 vs 授权

- **认证（Authentication，AuthN）**：验证你*是谁*。作为每个请求的中间件运行。
- **授权（Authorization，AuthZ）**：确定你*能做什么*。在每个资源的基础上验证用户的权限和角色。

在 LangGraph Platform 中，认证由 `authenticate()` 处理器处理，授权由 `on()` 处理器处理。

### 默认安全模型

**LangGraph Cloud**：
- 默认使用 LangSmith API 密钥
- 在 `x-api-key` 头中需要有效的 API 密钥
- 可以用自定义认证处理器定制

**自托管**：
- 默认没有认证
- 完全灵活地实现安全模型
- 你控制认证和授权的所有方面

## 系统架构

典型的认证设置涉及三个主要组件：

1. **认证提供者（Identity Provider/IdP）**：管理用户身份和凭证的专用服务，处理用户注册、登录、密码重置等，成功认证后颁发 token（JWT、会话 token 等）。

2. **LangGraph 后端（Resource Server）**：包含业务逻辑和受保护资源的 LangGraph 应用，验证认证提供者的 token，根据用户身份和权限强制访问控制。

3. **客户端应用（Frontend）**：Web 应用、移动应用或 API 客户端，收集用户凭证并发送给认证提供者，接收 token 并在请求 LangGraph 后端时包含这些 token。

```mermaid
sequenceDiagram
    participant Client as 客户端应用
    participant Auth as 认证提供者
    participant LG as LangGraph 后端

    Client->>Auth: 1. 登录（用户名/密码）
    Auth-->>Client: 2. 返回 token
    Client->>LG: 3. 带 token 的请求
    Note over LG: 4. 验证 token（authenticate()）
    LG-->>Auth: 5. 获取用户信息
    Auth-->>LG: 6. 确认有效性
    Note over LG: 7. 应用访问控制（on()）
    LG-->>Client: 8. 返回资源
```

## 认证

认证作为每个请求的中间件运行。`authenticate()` 处理器接收请求信息，应该：

1. 验证凭证
2. 如果有效，返回包含用户身份和信息的用户信息
3. 如果无效，抛出 `HTTPException` 或错误

```typescript
import { Auth, HTTPException } from "@langchain/langgraph-sdk/auth";

const isValidKey = (key: string) => true; // 实现你的验证逻辑

export const auth = new Auth().authenticate(async (request: Request) => {
  const apiKey = request.headers.get("x-api-key");

  if (!apiKey || !isValidKey(apiKey)) {
    throw new HTTPException(401, { message: "Invalid API key" });
  }

  return {
    identity: "user-123",      // 必填，唯一用户标识符
    permissions: [],            // 必填，权限列表
    is_authenticated: true,     // 可选，默认为 true
    role: "admin",              // 自定义字段
    org_id: "org-123",
  };
});
```

## 授权

认证后，LangGraph 调用 `on()` 处理器来控制对特定资源（如线程、assistants、crons）的访问。这些处理器可以：

1. 通过直接修改 `value["metadata"]` 对象，在资源创建时添加元数据。
2. 通过返回过滤器对象，在搜索/列表或读取操作期间按元数据过滤资源。
3. 如果访问被拒绝，抛出 HTTP 错误。

```typescript
export const auth = new Auth()
  .authenticate(async (request: Request) => ({
    identity: "user-123",
    permissions: [],
  }))
  .on("*", ({ value, user }) => {
    // 创建过滤器将访问限制为仅此用户的资源
    const filters = { owner: user.identity };

    if ("metadata" in value) {
      value.metadata ??= {};
      value.metadata.owner = user.identity;
    }

    return filters;
  });
```

### 特定资源处理器

可以通过链接资源和操作名称为特定资源和操作注册处理器：

```typescript
export const auth = new Auth()
  .authenticate(async (request: Request) => ({
    identity: "user-123",
    permissions: ["threads:write", "threads:read"],
  }))
  // 匹配所有资源和操作（最不具体）
  .on("*", ({ event, user }) => {
    throw new HTTPException(403, { message: "Forbidden" });
  })
  // 匹配 "threads" 资源的所有操作
  .on("threads", ({ permissions, value, user }) => {
    if (!permissions.includes("write")) {
      throw new HTTPException(403, { message: "缺少必要权限" });
    }
    if ("metadata" in value) {
      value.metadata ??= {};
      value.metadata.owner = user.identity;
    }
    return { owner: user.identity };
  })
  // 仅匹配线程创建操作（最具体，优先级最高）
  .on("threads:create", ({ value, user, permissions }) => {
    if (!permissions.includes("write")) {
      throw new HTTPException(403, { message: "缺少必要权限" });
    }
    value.metadata ??= {};
    value.metadata.owner = user.identity;
    return { owner: user.identity };
  });
```

### 过滤操作

授权处理器可以返回 `null`、布尔值或过滤器对象：

- `null`、`void` 和 `true`：授权访问所有底层资源
- `false`：拒绝访问所有底层资源（抛出 403 错误）
- 元数据过滤器对象：限制对资源的访问，支持精确匹配和操作符

支持的操作符：
- 精确匹配简写：`{"field": "value"}`
- 精确匹配：`{"field": {"$eq": "value"}}`
- 包含：`{"field": {"$contains": "value"}}`

## 常见访问模式

### 单所有者资源

将所有线程、assistants、crons 和运行限定到单个用户，适用于普通聊天机器人应用：

```typescript
export const auth = new Auth()
  .authenticate(async (request: Request) => ({
    identity: "user-123",
    permissions: ["threads:write", "threads:read"],
  }))
  .on("*", ({ value, user }) => {
    if ("metadata" in value) {
      value.metadata ??= {};
      value.metadata.owner = user.identity;
    }
    return { owner: user.identity };
  });
```

### 基于权限的访问

根据**权限**控制访问，适用于希望某些角色对资源有更广泛或更受限访问的情况：

```typescript
export const auth = new Auth()
  .authenticate(async (request: Request) => ({
    identity: "user-123",
    permissions: ["threads:write", "threads:read"],
  }))
  .on("threads:create", ({ value, user, permissions }) => {
    if (!permissions.includes("threads:write")) {
      throw new HTTPException(403, { message: "Unauthorized" });
    }
    if ("metadata" in value) {
      value.metadata ??= {};
      value.metadata.owner = user.identity;
    }
    return { owner: user.identity };
  });
```
