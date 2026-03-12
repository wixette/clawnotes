# 网关内部实现

WebSocket 协议中枢。所有客户端——CLI、TUI、Web UI、伴侣应用、ACP——都连接到这里。本文档涵盖具体实现：服务器生命周期、线路协议、认证、连接管理和并发。RPC 方法接口请参见 [cli-ui.md](cli-ui.md)。

## 服务器生命周期

### 启动流程

```
startGatewayServer(port, options)
  ↓
Load + validate config, migrate legacy configs
  ↓
activateRuntimeSecrets() → resolve secret references
  ↓
ensureGatewayStartupAuth() → generate tokens if missing
  ↓
loadGatewayTlsRuntime() → load or auto-generate TLS certs
  ↓
createChannelManager() → initialize channel plugins
  ↓
loadGatewayPlugins() → discover + load extensions
  ↓
Create auth rate limiters (general + browser)
  ↓
resolveGatewayListenHosts() → bind IPv4/IPv6 loopback aliases
  ↓
For each host: create HTTP(S) server + WebSocketServer
  ↓
Attach upgrade handler → start accepting connections
  ↓
Start maintenance timers (health, keepalive, cleanup)
  ↓
Apply lane concurrency limits from config
```

### HTTP 服务器创建

- 多个 HTTP 服务器（每个绑定主机一个）用于 IPv4/IPv6
- TLS：如果启用，使用 `createHttpsServer(tlsOptions, handler)`；否则使用纯 HTTP
- WebSocketServer：`new WebSocketServer({noServer: true, maxPayload: 25MB})`
- 通过 `attachGatewayUpgradeHandler()` 附加升级处理器

## 线路协议

### 帧类型

所有通信都是基于 WebSocket 的 JSON。三种帧类型：

**请求**（客户端 → 服务端）：
```json
{"type": "req", "id": "req-123", "method": "chat.send", "params": {...}}
```

**响应**（服务端 → 客户端）：
```json
{"type": "res", "id": "req-123", "ok": true, "result": {...}}
// or on error:
{"type": "res", "id": "req-123", "ok": false, "error": {"code": 403, "message": "..."}}
```

**事件**（服务端 → 客户端，主动推送）：
```json
{"type": "event", "event": "health", "payload": {...}, "seq": 42, "stateVersion": {"presence": 5, "health": 12}}
```

### 连接握手

每个连接的首次交互：

1. 服务端发送带有 nonce + 时间戳的 `connect.challenge`
2. 客户端必须在 10 秒内以包含以下内容的 `connect` 请求响应：

```typescript
ConnectParams = {
  minProtocol, maxProtocol,                    // version negotiation
  client: {id, displayName?, version, platform, deviceFamily?, mode, instanceId?},
  role: "operator" | "node",                    // authorization role
  scopes: string[],                             // permission scopes
  device?: {id, publicKey, signature, signedAt, nonce},  // device identity
  auth?: {token?, deviceToken?, password?},     // credentials
  caps?, commands?, permissions?, pathEnv?,     // capability declarations
}
```

### Schema 校验

AJV 编译的 schema 在消息处理期间同步校验所有帧。`formatValidationErrors()` 生成人类可读的错误消息。

### 大小限制

- 最大负载：每条消息 25 MB（`MAX_PAYLOAD_BYTES`）
- 最大发送缓冲区：每个 socket 50 MB（`MAX_BUFFERED_BYTES`）—— 慢速消费者将被断开连接

## 连接状态机

```
[HTTP Upgrade accepted]
    ↓
[PENDING] — handshake timer = 10s
  ├── Challenge sent with nonce
  └── Waiting for connect request
    ↓
  (connect request arrives, validated, auth passes)
    ↓
[CONNECTED] — handshake timer cleared, normal RPC handling
    ↓
[CLOSED] — handshake timeout / invalid frame / auth failure / socket error
```

### 每连接状态

```typescript
type GatewayWsClient = {
  socket: WebSocket,
  connect: ConnectParams,       // role, scopes, device, client info
  connId: string,               // unique connection ID
  presenceKey?: string,         // device/CLI presence tracking
  clientIp?: string,            // for audit + rate limiting
  canvasHostUrl?: string,       // A2UI canvas endpoint
}
```

所有连接在全局 `Set<GatewayWsClient>` 中跟踪。断开连接时：更新在线状态、注销节点注册、清理订阅。

## 认证

### 三阶段认证解析

在连接握手期间按顺序尝试：

1. **共享密钥** —— 通过时序安全比较验证 token 或密码
2. **设备 token** —— 如果共享认证失败且存在设备身份，尝试显式 `deviceToken`（回退：使用 `token` 字段作为设备 token）
3. **设备签名** —— 验证对负载的 Ed25519 签名

### 设备签名负载

两个版本用于向后兼容：

- **V3**：`"v3|deviceId|clientId|mode|role|scopes|signedAtMs|token|nonce|platform|deviceFamily"`
- **V2**：`"v2|deviceId|clientId|mode|role|scopes|signedAtMs|token|nonce"`

通过 `verifyDeviceSignature(publicKey, payload, signature)` 验证。

### 设备配对

如果设备之前未配对：
1. `requestDevicePairing()` 注册待处理请求
2. 广播 `device.pair.requested` 事件（发送给具有管理员权限的客户端）
3. 管理员调用 `approveDevicePairing()`（或在策略允许时自动批准）
4. 广播 `device.pair.resolved`
5. 设备接收绑定到其 ID 的权限范围

### 认证失败处理

失败时，响应包含 `recommendedNextStep`：
- `"retry_with_device_token"` —— token 不匹配但存在设备身份
- `"update_auth_credentials"` —— token/密码错误
- `"wait_then_retry"` —— 被限流

失败响应发送后，连接以代码 1008 关闭。

## 限流

### 认证限流（滑动窗口）

按 IP、按范围的限流器：

| 配置项 | 默认值 |
|--------|---------|
| `maxAttempts` | 10 |
| `windowMs` | 60s |
| `lockoutMs` | 5 分钟 |
| `exemptLoopback` | true（127.0.0.1 永不受限） |

三个范围：共享密钥、设备 token、hook 认证。Key 已规范化（IPv4 映射的 IPv6 会被标准化）。每 60 秒后台清理。

### 控制面限流

针对破坏性方法（`config.apply`、`config.patch`、`update.run`）：

- 每个设备 ID + 客户端 IP **每 60 秒 3 个请求**
- 滑动窗口桶，包含计数 + windowStartMs

### 未授权洪水防护

按连接跟踪重复的未授权方法调用。如果超过阈值，连接被强制关闭（代码 1008）。

## 消息分发

### 请求路由

```
socket.on("message")
  ↓
Parse JSON, validate RequestFrame schema
  ↓
If not yet connected → handshake-only (connect method)
  ↓
If connected → normal RPC routing:
  ↓
authorizeGatewayMethod(method, client)  →  check role + scopes
  ↓
consumeControlPlaneWriteBudget()  →  rate limit check
  ↓
Route to handler from merged handler map:
  core handlers + plugin handlers + exec approval handlers + secrets handlers
  ↓
Handler runs async (fire-and-forget pattern)
  ↓
respond(ok, result, error) → send response frame
```

### 处理器组（约 26 组）

connect、logs、voicewake、health、channels、chat、cron、device、execApprovals、web、models、config、wizard、talk、toolsCatalog、tts、skills、sessions、system、update、node、nodePending、push、send、usage、agent、agents、browser。

### 角色与权限授权

- **角色**：`operator`（人类用户）、`node`（伴侣设备）
- **权限范围**：`operator.admin`（完全访问）、`operator.approvals`、`operator.pairing` 等
- 每个方法在分发前检查授权
- `operator.admin` 绕过所有权限检查

## 事件广播

### 广播机制

```typescript
for (const client of clients) {
  // 1. Targeting filter (optional connId set)
  // 2. Scope guard (exec.approval.*, device.pair.*, node.pair.* need specific scopes)
  // 3. Slow consumer check (bufferedAmount > 50MB → close or drop)
  // 4. Send JSON frame
}
```

非定向事件上有全局单调递增的 `seq` 计数器。`stateVersion` 包含 `{presence, health}` 版本号，用于客户端状态一致性。

### 事件权限守卫

| 事件模式 | 所需权限范围 |
|---------------|---------------|
| `exec.approval.*` | `operator.admin` 或 `operator.approvals` |
| `device.pair.*` | `operator.admin` 或 `operator.pairing` |
| `node.pair.*` | `operator.admin` 或 `operator.pairing` |

### 周期性事件

| 事件 | 间隔 | 备注 |
|-------|----------|-------|
| `health` | 60s | 完整健康快照（含探测），递增 healthVersion |
| `tick` | 30s | 心跳时间戳，对慢速客户端丢弃 |
| Agent 事件 | 活动时 | Agent 执行状态变化 |
| 在线状态更新 | 变更时 | 递增 presenceVersion |

## 健康监控

全局状态，带去重的异步刷新：

```
refreshGatewayHealthSnapshot({probe: true})
  → if already refreshing, return existing promise (dedup)
  → else: getHealthSnapshot() → cache result → increment healthVersion → broadcast
```

健康内容：agent 状态、频道连接、cron 任务状态、队列深度、内存/进程指标、运行时间、版本、更新可用性。

启动时预加载，之后每 60 秒刷新。

## 并发

### 命令通道

三个独立通道，使用信号量式并发控制：

| 通道 | 默认值 | 配置项 |
|------|---------|--------|
| `Main` | 可配置 | `agents[id].maxConcurrentRuns` |
| `Subagent` | 可配置 | `subagents.maxConcurrentRuns` |
| `Cron` | 1 | `cron.maxConcurrentRuns` |

实现在 `src/process/command-queue.js`。超出的请求排队等待空闲槽位。

### 请求处理

每个 RPC 请求获得自己的异步任务（即发即忘）。实际并发受以下因素约束：
- Node.js 事件循环（单线程 I/O）
- 命令通道限制（agent 执行）
- 控制面限流（配置写入）

### Agent 运行跟踪

`agentRunSeq` 映射跟踪每个会话的活动运行以进行去重。每 5 分钟清理一次（5 分钟 TTL，最大 10K 条目）。`chatAbortControllers` 映射支持运行取消。

## TLS

### 证书处理

```yaml
gateway:
  tls:
    enabled: true
    autoGenerate: true           # default: generate self-signed if missing
    certPath: ~/.openclaw/gateway/tls/gateway-cert.pem
    keyPath: ~/.openclaw/gateway/tls/gateway-key.pem
    caPath: null                 # optional CA for mTLS
```

### 自签名证书生成

使用 OpenSSL：`openssl req -x509 -newkey rsa:2048 -sha256 -days 3650 -nodes -subj /CN=openclaw-gateway`。密钥文件以 0o600 权限写入。最低 TLS 版本：**TLSv1.3**。

### 指纹

从 X509 证书计算 SHA-256 指纹。在 mDNS 发现期间广播，用于设备配对验证。

## 节点注册表

跟踪伴侣设备连接（iOS、Android、macOS 节点）：

```typescript
class NodeRegistry {
  nodesById: Map<string, NodeSession>      // device/client ID → session
  nodesByConn: Map<string, string>         // connId → nodeId
  pendingInvokes: Map<string, PendingInvoke>  // RPC to nodes

  register(client) → track node + capabilities + commands
  unregister(connId) → cleanup + cancel pending invokes
  invoke(params) → send request to node, await result (30s timeout)
  sendEvent(nodeId, event, payload) → direct WebSocket push
}
```

NodeSession 跟踪：nodeId、connId、displayName、platform、version、deviceFamily、capabilities、支持的命令、permissions、connectedAtMs。

## 维护定时器

| 定时器 | 间隔 | 用途 |
|-------|----------|---------|
| 健康刷新 | 60s | 探测频道、构建快照、广播 |
| 心跳 tick | 30s | 向所有客户端发送 tick 事件 |
| 去重清理 | 5 分钟 | 清除过期的去重条目（5 分钟 TTL，最大 1000） |
| Agent 运行序列裁剪 | 5 分钟 | 限制为 10K 条目 |

所有定时器在网关关闭时清理。

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`server.impl.ts`](../openclaw-snapshots/20260312/src/gateway/server.impl.ts) | 主服务器生命周期 |
| [`server-runtime-state.ts`](../openclaw-snapshots/20260312/src/gateway/server-runtime-state.ts) | HTTP 服务器创建、客户端集合、全局状态 |
| [`server-http.ts`](../openclaw-snapshots/20260312/src/gateway/server-http.ts) | HTTP/HTTPS 服务器工厂 |
| [`server-methods.ts`](../openclaw-snapshots/20260312/src/gateway/server-methods.ts) | RPC 处理器聚合与分发 |
| [`server-broadcast.ts`](../openclaw-snapshots/20260312/src/gateway/server-broadcast.ts) | 带权限守卫的事件广播 |
| [`server-maintenance.ts`](../openclaw-snapshots/20260312/src/gateway/server-maintenance.ts) | 周期性定时器（健康、心跳、清理） |
| [`server-lanes.ts`](../openclaw-snapshots/20260312/src/gateway/server-lanes.ts) | 命令通道并发配置 |
| [`server-constants.ts`](../openclaw-snapshots/20260312/src/gateway/server-constants.ts) | 最大负载、缓冲区限制 |
| [`server/ws-connection.ts`](../openclaw-snapshots/20260312/src/gateway/server/ws-connection.ts) | WebSocket 连接生命周期 |
| [`server/ws-connection/message-handler.ts`](../openclaw-snapshots/20260312/src/gateway/server/ws-connection/message-handler.ts) | 帧解析、认证、分发 |
| [`server/ws-connection/auth-context.ts`](../openclaw-snapshots/20260312/src/gateway/server/ws-connection/auth-context.ts) | 认证状态解析 |
| [`server/ws-types.ts`](../openclaw-snapshots/20260312/src/gateway/server/ws-types.ts) | GatewayWsClient 类型 |
| [`server/health-state.ts`](../openclaw-snapshots/20260312/src/gateway/server/health-state.ts) | 健康快照缓存与版本管理 |
| [`protocol/schema/frames.ts`](../openclaw-snapshots/20260312/src/gateway/protocol/schema/frames.ts) | 线路协议帧 schema |
| [`protocol/index.ts`](../openclaw-snapshots/20260312/src/gateway/protocol/index.ts) | AJV 编译的校验器 |
| [`auth-rate-limit.ts`](../openclaw-snapshots/20260312/src/gateway/auth-rate-limit.ts) | 滑动窗口认证限流器 |
| [`control-plane-rate-limit.ts`](../openclaw-snapshots/20260312/src/gateway/control-plane-rate-limit.ts) | 配置写入限流器 |
| [`device-auth.ts`](../openclaw-snapshots/20260312/src/gateway/device-auth.ts) | 设备签名验证 |
| [`node-registry.ts`](../openclaw-snapshots/20260312/src/gateway/node-registry.ts) | 伴侣设备连接跟踪 |
| [`src/infra/tls/gateway.ts`](../openclaw-snapshots/20260312/src/infra/tls/gateway.ts) | TLS 证书加载与自签名生成 |
