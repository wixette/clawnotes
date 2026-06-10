# Model Context Protocol（MCP）

OpenClaw 作为 **MCP 服务器**，向外部 MCP 客户端（如 Claude Code）暴露其工具和频道操作。在 20260405 快照中引入。实现位于 [`src/mcp/`](../openclaw-snapshots/20260605/src/mcp/)。

## 概述

MCP（Model Context Protocol）是一种用于向 AI Agent 暴露工具和资源的开放协议。OpenClaw 实现了服务器端：

- 外部客户端连接后可调用 OpenClaw 工具（记忆召回/存储、频道发送/接收）
- 传输方式：stdio（用于 CLI 集成）或 HTTP with SSE / streamable-http（用于网络客户端）
- 认证：通过 `OpenClawMcpServeOptions` 传入网关 Token

## 服务器类型

### 插件工具服务器（`src/mcp/plugin-tools-serve.ts`）

向外部 MCP 客户端暴露插件注册的工具。例如，`memory-core` 扩展注册的记忆工具（`memory_recall`、`memory_store`）可从 Claude Code 调用。

### 频道服务器（`src/mcp/channel-server.ts`）

暴露 OpenClaw 消息频道。外部客户端可通过任何已配置的频道发送和接收消息。

使用 `OpenClawChannelBridge`（`src/mcp/channel-bridge.ts`）实现双向路由：
- `ClaudeChannelMode`：`"auto"`（自动消息投递）或 `"manual"`（用户控制）
- 处理外部客户端与 OpenClaw 网关之间的权限请求

## 配置

```yaml
# ~/.openclaw/config.yml
mcpServers:
  my-server:
    type: "stdio"                  # 或 "http"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-memory"]

  remote-server:
    type: "http"
    url: "https://mcp.example.com/sse"
    transport: "sse"               # 或 "streamable-http"
```

MCP 服务器配置由 `src/config/mcp-config.ts` 验证，并以 `McpServerConfig` 形式在公共 Schema 中暴露。

## Agent 集成

Agent 可通过 `src/agents/embedded-pi-mcp.ts` 使用 MCP 服务器工具。MCP 配置通过 `loadEmbeddedPiMcpConfig()` 加载，并与内置工具和插件工具一起捆绑进 Pi Agent 的工具集。

传输变体：
- Stdio：`src/agents/mcp-stdio.ts` — 以子进程形式启动 MCP 服务器
- HTTP：`src/agents/mcp-http.ts` — 连接到运行中的 HTTP MCP 服务器

## 插件 MCP 捆绑

插件可以捆绑自己的 MCP 服务器配置。加载时，`src/plugins/bundle-mcp.ts` 从插件清单中读取 MCP 配置，并将其合并到网关的活跃 MCP 服务器集合中。这使得 `memory-lancedb` 等插件无需用户手动配置即可声明 MCP 服务器。

## 关键文件

| 文件 | 用途 |
|------|------|
| [`src/mcp/plugin-tools-serve.ts`](../openclaw-snapshots/20260605/src/mcp/plugin-tools-serve.ts) | 暴露插件工具的 MCP 服务器 |
| [`src/mcp/channel-server.ts`](../openclaw-snapshots/20260605/src/mcp/channel-server.ts) | 频道操作的 MCP 服务器 |
| [`src/mcp/channel-bridge.ts`](../openclaw-snapshots/20260605/src/mcp/channel-bridge.ts) | Claude ↔ OpenClaw 双向桥接 |
| [`src/mcp/channel-tools.ts`](../openclaw-snapshots/20260605/src/mcp/channel-tools.ts) | 频道操作的工具定义 |
| [`src/agents/embedded-pi-mcp.ts`](../openclaw-snapshots/20260605/src/agents/embedded-pi-mcp.ts) | 嵌入式 Pi Agent 的 MCP 配置加载 |
| [`src/agents/mcp-stdio.ts`](../openclaw-snapshots/20260605/src/agents/mcp-stdio.ts) | MCP 服务器的 stdio 传输 |
| [`src/agents/mcp-http.ts`](../openclaw-snapshots/20260605/src/agents/mcp-http.ts) | MCP 服务器的 HTTP 传输 |
| [`src/config/mcp-config.ts`](../openclaw-snapshots/20260605/src/config/mcp-config.ts) | MCP 服务器配置验证 |
| [`src/config/types.mcp.ts`](../openclaw-snapshots/20260605/src/config/types.mcp.ts) | `McpServerConfig` 类型定义 |
| [`src/plugins/bundle-mcp.ts`](../openclaw-snapshots/20260605/src/plugins/bundle-mcp.ts) | 插件 MCP 清单合并 |
