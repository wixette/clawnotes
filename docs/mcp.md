# Model Context Protocol (MCP)

OpenClaw acts as an **MCP server**, exposing its tools and channel operations to external MCP clients (such as Claude Code). Introduced in the 20260405 snapshot. Implementation: [`src/mcp/`](../openclaw-snapshots/20260605/src/mcp/).

## Overview

MCP (Model Context Protocol) is an open protocol for exposing tools and resources to AI agents. OpenClaw implements the server side:

- External clients connect and call OpenClaw tools (memory recall/store, channel send/receive)
- Transport: stdio (for CLI integration) or HTTP with SSE / streamable-http (for network clients)
- Auth: gateway token passed via `OpenClawMcpServeOptions`

## Server Types

### Plugin Tools Server (`src/mcp/plugin-tools-serve.ts`)

Exposes plugin-registered tools to external MCP clients. For example, memory tools (`memory_recall`, `memory_store`) registered by the `memory-core` extension become callable from Claude Code.

### Channel Server (`src/mcp/channel-server.ts`)

Exposes OpenClaw messaging channels. External clients can send and receive messages through any configured channel.

Uses `OpenClawChannelBridge` (`src/mcp/channel-bridge.ts`) for bidirectional routing:
- `ClaudeChannelMode`: `"auto"` (automatic message delivery) or `"manual"` (user-controlled)
- Handles permission requests between the external client and OpenClaw gateway

## Configuration

```yaml
# ~/.openclaw/config.yml
mcpServers:
  my-server:
    type: "stdio"                  # or "http"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-memory"]

  remote-server:
    type: "http"
    url: "https://mcp.example.com/sse"
    transport: "sse"               # or "streamable-http"
```

MCP server config is validated by `src/config/mcp-config.ts` and exposed as `McpServerConfig` in the public schema.

## Agent Integration

Agents can use MCP server tools via `src/agents/embedded-pi-mcp.ts`. MCP configuration is loaded via `loadEmbeddedPiMcpConfig()` and bundled into the Pi agent's tool set alongside built-in and plugin tools.

Transport variants:
- Stdio: `src/agents/mcp-stdio.ts` — spawns MCP server as subprocess
- HTTP: `src/agents/mcp-http.ts` — connects to running HTTP MCP server

## Plugin MCP Bundling

Plugins can ship their own MCP server configurations. At load time, `src/plugins/bundle-mcp.ts` reads MCP configs from plugin manifests and merges them into the gateway's active MCP server set. This lets a plugin like `memory-lancedb` declare an MCP server without requiring the user to add it manually to config.

## Key Files

| File | Purpose |
|------|---------|
| [`src/mcp/plugin-tools-serve.ts`](../openclaw-snapshots/20260605/src/mcp/plugin-tools-serve.ts) | MCP server exposing plugin tools |
| [`src/mcp/channel-server.ts`](../openclaw-snapshots/20260605/src/mcp/channel-server.ts) | MCP server for channel operations |
| [`src/mcp/channel-bridge.ts`](../openclaw-snapshots/20260605/src/mcp/channel-bridge.ts) | Bidirectional Claude ↔ OpenClaw bridge |
| [`src/mcp/channel-tools.ts`](../openclaw-snapshots/20260605/src/mcp/channel-tools.ts) | Tool definitions for channel ops |
| [`src/agents/embedded-pi-mcp.ts`](../openclaw-snapshots/20260605/src/agents/embedded-pi-mcp.ts) | MCP config loading for embedded Pi agent |
| [`src/agents/mcp-stdio.ts`](../openclaw-snapshots/20260605/src/agents/mcp-stdio.ts) | Stdio transport for MCP servers |
| [`src/agents/mcp-http.ts`](../openclaw-snapshots/20260605/src/agents/mcp-http.ts) | HTTP transport for MCP servers |
| [`src/config/mcp-config.ts`](../openclaw-snapshots/20260605/src/config/mcp-config.ts) | MCP server config validation |
| [`src/config/types.mcp.ts`](../openclaw-snapshots/20260605/src/config/types.mcp.ts) | `McpServerConfig` type definitions |
| [`src/plugins/bundle-mcp.ts`](../openclaw-snapshots/20260605/src/plugins/bundle-mcp.ts) | Plugin MCP manifest merging |
