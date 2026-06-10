# Agent Control Protocol (ACP)

基于 `@agentclientprotocol/sdk` 构建的机器对机器 Agent 通信协议。支持 IDE 集成、外部 Agent 自动化，以及 ACP 客户端与 OpenClaw Agent 之间的双向流式传输。

## 架构

三层结构：

```
ACP Client (IDE / external agent)
    ↕ ndjson over stdio (Web Streams API)
ACP Server (translator.ts)
    ↕ WebSocket RPC
OpenClaw Gateway
```

ACP 服务器将 ACP 协议桥接到网关原生的 WebSocket RPC。每个 ACP 服务器实例使用单个令牌向网关认证，并在 stdio 上接受客户端连接。

## 协议

**传输层**：基于 stdio 的双向 ndjson 流。

### 请求/响应类型

| 操作 | 用途 |
|-----------|---------|
| `Initialize` | 握手 — 声明能力（图片支持、会话列表、加载/恢复） |
| `NewSession` | 使用 UUID 创建新的 ACP 会话 |
| `LoadSession` | 通过键或标签恢复已有的网关会话 |
| `Prompt` | 发送用户文本/附件，等待停止原因 |
| `SetMode` | 更改思考级别、推理模式 |
| `SetConfig` | 调整详细级别、用量详情、权限提升 |
| `Cancel` | 立即停止活跃运行（异步通知） |
| `ListSessions` | 枚举可用的网关会话 |

### 服务器 → 客户端通知

以 `SessionNotification` 形式流式发送，带标签：

| 标签 | 内容 |
|-----|---------|
| `agent_message_chunk` | 流式文本 |
| `agent_thought_chunk` | 流式推理 |
| `tool_call` | 工具调用 + 结果 |
| `available_commands_update` | 斜杠命令列表 |
| `current_mode_update` | 模式变更 |
| `config_option_update` | 配置变更 |

### 会话配置选项

暴露给 ACP 客户端用于运行时控制：

- `thought_level`：off / minimal / low / medium / high / xhigh / adaptive
- `verbose_level`：off / on / full
- `reasoning_level`：off / on / stream
- `response_usage`：off / tokens / full
- `elevated_level`：off / on / ask / full

## ACP 会话与常规会话

| 方面 | ACP 会话 | 常规会话 |
|--------|-------------|-----------------|
| 生命周期 | 24 小时空闲 TTL，5000 条时 LRU 淘汰 | 持久保存直到删除 |
| 存储 | 内存中（UUID → 网关会话键） | 磁盘（每个 Agent 一个 JSONL 文件） |
| 所有权 | ACP 客户端进程 | 用户/频道 |
| 模式 | `persistent`（长期）或 `oneshot`（单次） | 交互式 |

ACP 会话存储将 ACP 会话 UUID 映射到网关会话键。网关会话保存实际的历史记录、模型状态和令牌用量。

## 绑定（频道 → ACP 路由）

绑定将频道对话映射到 ACP Agent 会话：

```yaml
acp:
  bindings:
    - match:
        channel: discord | telegram
        accountId: "account-1" | "*"    # wildcard = default account
        peer:
          id: "conversation-id"
      agentId: "mybot"
      acp:
        agent: "harness-agent"          # ACP runtime backend agent
        mode: "persistent" | "oneshot"
        cwd: "/path"
        backend: "acpx"
        label: "my-session"
```

**解析优先级**：精确 accountId + conversationId → 通配符 accountId → 无匹配（使用默认路由）。

**会话键格式**：`agent:{agentId}:acp:binding:{channel}:{accountId}:{hash}`，其中 hash = `sha256(channel:accountId:conversationId)[0:16]`。

## ACP 运行时

执行 ACP 会话的可插拔后端。通过 `registerAcpRuntimeBackend()` 全局注册。

```typescript
interface AcpRuntime {
  ensureSession(input): Promise<AcpRuntimeHandle>
  runTurn(input): AsyncIterable<AcpRuntimeEvent>
  cancel(input): Promise<void>
  close(input): Promise<void>
  // Optional: getCapabilities, getStatus, setMode, setConfigOption
}
```

回合期间流式发送的运行时事件：`text_delta`、`status`、`tool_call`、`done`、`error`。

## 斜杠命令

ACP 会话中可用的命令：`/help`、`/commands`、`/status`、`/context`、`/whoami`、`/id`、`/subagents`、`/config`、`/debug`、`/usage`、`/stop`、`/restart`、`/dock-telegram`、`/dock-discord`、`/dock-slack`、`/activation`、`/send`、`/reset`、`/new`、`/think`、`/verbose`、`/reasoning`、`/elevated`、`/model`、`/queue`、`/bash`、`/compact`。

## 安全性

**认证**：网关令牌或密码。ACP 服务器会警告不要使用 CLI `--token`（在 `ps` 中可见）；建议使用 `--token-file` 或环境变量。

**工具权限**：ACP 客户端对每次工具调用接收 `RequestPermissionRequest`：
- **自动批准**：`read`、`search`、`web_search`、`memory_search`
- **始终提示**：`exec`、`spawn`、`shell`、`sessions_spawn`、`sessions_send`、`gateway`、`fs_write`、`fs_delete`、`fs_move`、`apply_patch`
- `read` 工具限定在会话 CWD 范围内（防止路径逃逸）

**策略门控**：
- `acp.enabled` — 禁用整个 ACP 子系统
- `acp.dispatch.enabled` — 禁用频道 → ACP 调度
- `acp.allowedAgents` — 限制哪些 Agent 可以通过 ACP 运行

**速率限制**：每 10 秒 120 次会话创建。每次提示最大 2 MB（CWE-400 缓解）。

**来源追踪**（可选）：`off`、`meta`（追踪来源会话 + 频道）、`meta+receipt`（在提示中附加人类可读的回执块，包含桥接名称、主机名、CWD、ACP 会话 ID）。

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/acp/server.ts`](../openclaw-snapshots/20260605/src/acp/server.ts) | ACP 服务器 — 网关 WebSocket + stdio 监听器 |
| [`src/acp/client.ts`](../openclaw-snapshots/20260605/src/acp/client.ts) | ACP 客户端启动器，带工具权限处理 |
| [`src/acp/translator.ts`](../openclaw-snapshots/20260605/src/acp/translator.ts) | 协议翻译（ACP ↔ 网关 RPC） |
| [`src/acp/session.ts`](../openclaw-snapshots/20260605/src/acp/session.ts) | 内存中的 ACP 会话存储（UUID 映射、空闲回收） |
| [`src/acp/session-mapper.ts`](../openclaw-snapshots/20260605/src/acp/session-mapper.ts) | 通过网关解析会话键/标签 |
| [`src/acp/commands.ts`](../openclaw-snapshots/20260605/src/acp/commands.ts) | 斜杠命令定义 |
| [`src/acp/policy.ts`](../openclaw-snapshots/20260605/src/acp/policy.ts) | ACP 策略门控（enabled、allowedAgents） |
| [`src/acp/persistent-bindings.resolve.ts`](../openclaw-snapshots/20260605/src/acp/persistent-bindings.resolve.ts) | 绑定匹配（频道 → 会话） |
| [`src/acp/persistent-bindings.route.ts`](../openclaw-snapshots/20260605/src/acp/persistent-bindings.route.ts) | 绑定路由应用 |
| [`src/acp/persistent-bindings.lifecycle.ts`](../openclaw-snapshots/20260605/src/acp/persistent-bindings.lifecycle.ts) | 绑定会话创建/复用 |
| [`src/acp/runtime/types.ts`](../openclaw-snapshots/20260605/src/acp/runtime/types.ts) | AcpRuntime 接口 |
| [`src/acp/runtime/registry.ts`](../openclaw-snapshots/20260605/src/acp/runtime/registry.ts) | 运行时后端注册 |
| [`src/acp/control-plane/manager.core.ts`](../openclaw-snapshots/20260605/src/acp/control-plane/manager.core.ts) | 控制面会话 + 回合编排 |
