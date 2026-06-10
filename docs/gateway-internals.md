# Gateway Internals

The WebSocket protocol hub. All clients — CLI, TUI, web UI, companion apps, ACP — connect here. This doc covers the implementation: server lifecycle, wire protocol, auth, connection management, and concurrency. For the RPC method surface, see [cli-ui.md](cli-ui.md).

## Server Lifecycle

### Startup Flow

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

### HTTP Server Creation

- Multiple HTTP servers (one per bind host) for IPv4/IPv6
- TLS: if enabled, uses `createHttpsServer(tlsOptions, handler)`; otherwise plain HTTP
- WebSocketServer: `new WebSocketServer({noServer: true, maxPayload: 25MB})`
- Upgrade handler attached via `attachGatewayUpgradeHandler()`

## Wire Protocol

### Frame Types

All communication is JSON over WebSocket. Three frame types:

**Request** (client → server):
```json
{"type": "req", "id": "req-123", "method": "chat.send", "params": {...}}
```

**Response** (server → client):
```json
{"type": "res", "id": "req-123", "ok": true, "result": {...}}
// or on error:
{"type": "res", "id": "req-123", "ok": false, "error": {"code": 403, "message": "..."}}
```

**Event** (server → client, unsolicited):
```json
{"type": "event", "event": "health", "payload": {...}, "seq": 42, "stateVersion": {"presence": 5, "health": 12}}
```

### Connect Handshake

First exchange on every connection:

1. Server sends `connect.challenge` with nonce + timestamp
2. Client must respond within 10s with `connect` request containing:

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

### Schema Validation

AJV-compiled schemas validate all frames synchronously during message handling. `formatValidationErrors()` produces human-readable error messages.

### Size Limits

- Max payload: 25 MB per message (`MAX_PAYLOAD_BYTES`)
- Max send buffer: 50 MB per socket (`MAX_BUFFERED_BYTES`) — slow consumers disconnected

## Connection State Machine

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

### Per-Connection State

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

All connections tracked in a global `Set<GatewayWsClient>`. On disconnect: presence updated, node registry unregistered, subscriptions cleaned up.

## Authentication

### Three-Part Auth Resolution

Tried in sequence during connect handshake:

1. **Shared secret** — token or password compared via timing-safe equality
2. **Device token** — if shared auth fails and device identity present, try explicit `deviceToken` (fallback: use `token` field as device token)
3. **Device signature** — verify Ed25519 signature over payload

### Device Signature Payload

Two versions for backward compatibility:

- **V3**: `"v3|deviceId|clientId|mode|role|scopes|signedAtMs|token|nonce|platform|deviceFamily"`
- **V2**: `"v2|deviceId|clientId|mode|role|scopes|signedAtMs|token|nonce"`

Verified via `verifyDeviceSignature(publicKey, payload, signature)`.

### Device Pairing

If device not previously paired:
1. `requestDevicePairing()` registers pending request
2. Broadcasts `device.pair.requested` event (to admin-scoped clients)
3. Admin calls `approveDevicePairing()` (or auto-approve if policy allows)
4. Broadcasts `device.pair.resolved`
5. Device receives scopes bound to its ID

### Auth Failure Handling

On failure, response includes `recommendedNextStep`:
- `"retry_with_device_token"` — token mismatch but device present
- `"update_auth_credentials"` — token/password wrong
- `"wait_then_retry"` — rate limited

Connection closed with code 1008 after failure response.

## Rate Limiting

### Auth Rate Limiting (sliding window)

Per-IP, per-scope limiter:

| Config | Default |
|--------|---------|
| `maxAttempts` | 10 |
| `windowMs` | 60s |
| `lockoutMs` | 5 min |
| `exemptLoopback` | true (127.0.0.1 never limited) |

Three scopes: shared secret, device token, hook auth. Keys normalized (IPv4-mapped IPv6 canonicalized). Background pruning every 60s.

### Control Plane Rate Limiting

For destructive methods (`config.apply`, `config.patch`, `update.run`):

- **3 requests per 60 seconds** per device ID + client IP
- Sliding window bucket with count + windowStartMs

### Unauthorized Flood Guard

Per-connection: tracks repeated unauthorized method calls. If threshold exceeded, connection force-closed (code 1008).

## Message Dispatch

### Request Routing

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

### Handler Groups (~26 groups)

connect, logs, voicewake, health, channels, chat, cron, device, execApprovals, web, models, config, wizard, talk, toolsCatalog, tts, skills, sessions, system, update, node, nodePending, push, send, usage, agent, agents, browser.

### Role & Scope Authorization

- **Roles**: `operator` (human user), `node` (companion device)
- **Scopes**: `operator.admin` (full access), `operator.approvals`, `operator.pairing`, etc.
- Per-method authorization checked before dispatch
- `operator.admin` bypasses all scope checks

## Event Broadcasting

### Broadcast Mechanism

```typescript
for (const client of clients) {
  // 1. Targeting filter (optional connId set)
  // 2. Scope guard (exec.approval.*, device.pair.*, node.pair.* need specific scopes)
  // 3. Slow consumer check (bufferedAmount > 50MB → close or drop)
  // 4. Send JSON frame
}
```

Global monotonic `seq` counter on non-targeted events. `stateVersion` includes `{presence, health}` version numbers for client state consistency.

### Scope Guards on Events

| Event Pattern | Required Scope |
|---------------|---------------|
| `exec.approval.*` | `operator.admin` or `operator.approvals` |
| `device.pair.*` | `operator.admin` or `operator.pairing` |
| `node.pair.*` | `operator.admin` or `operator.pairing` |

### Periodic Events

| Event | Interval | Notes |
|-------|----------|-------|
| `health` | 60s | Full health snapshot with probe, increments healthVersion |
| `tick` | 30s | Keepalive timestamp, dropped for slow clients |
| Agent events | On activity | Agent execution state changes |
| Presence updates | On change | Increments presenceVersion |

## Health Monitoring

Global state with deduplicated async refresh:

```
refreshGatewayHealthSnapshot({probe: true})
  → if already refreshing, return existing promise (dedup)
  → else: getHealthSnapshot() → cache result → increment healthVersion → broadcast
```

Health content: agent statuses, channel connections, cron job status, queue depth, memory/process metrics, uptime, version, update availability.

Primed on startup, then refreshed every 60s.

## Concurrency

### Command Lanes

Three independent lanes with semaphore-style concurrency:

| Lane | Default | Config |
|------|---------|--------|
| `Main` | configurable | `agents[id].maxConcurrentRuns` |
| `Subagent` | configurable | `subagents.maxConcurrentRuns` |
| `Cron` | 1 | `cron.maxConcurrentRuns` |

Implemented in `src/process/command-queue.js`. Excess requests queue until a slot opens.

### Request Handling

Each RPC request gets its own async task (fire-and-forget). Actual concurrency bounded by:
- Node.js event loop (single-threaded I/O)
- Command lane limits (agent execution)
- Control plane rate limits (config writes)

### Agent Run Tracking

`agentRunSeq` map tracks active runs per session for deduplication. Cleaned up every 5 minutes (5 min TTL, max 10K entries). `chatAbortControllers` map enables run cancellation.

## TLS

### Certificate Handling

```yaml
gateway:
  tls:
    enabled: true
    autoGenerate: true           # default: generate self-signed if missing
    certPath: ~/.openclaw/gateway/tls/gateway-cert.pem
    keyPath: ~/.openclaw/gateway/tls/gateway-key.pem
    caPath: null                 # optional CA for mTLS
```

### Self-Signed Generation

Uses OpenSSL: `openssl req -x509 -newkey rsa:2048 -sha256 -days 3650 -nodes -subj /CN=openclaw-gateway`. Keys written with 0o600 permissions. Minimum TLS version: **TLSv1.3**.

### Fingerprint

SHA-256 fingerprint computed from X509 certificate. Broadcast during mDNS discovery for device pairing verification.

## Node Registry

Tracks companion device connections (iOS, Android, macOS nodes):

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

NodeSession tracks: nodeId, connId, displayName, platform, version, deviceFamily, capabilities, supported commands, permissions, connectedAtMs.

## Maintenance Timers

| Timer | Interval | Purpose |
|-------|----------|---------|
| Health refresh | 60s | Probe channels, build snapshot, broadcast |
| Keepalive tick | 30s | Send tick event to all clients |
| Dedupe cleanup | 5 min | Prune stale dedupe entries (5 min TTL, max 1000) |
| Agent run seq trim | 5 min | Cap at 10K entries |

All timers cleaned up on gateway shutdown.

## Key Files

| File | Purpose |
|------|---------|
| [`server.impl.ts`](../openclaw-snapshots/20260605/src/gateway/server.impl.ts) | Main server lifecycle |
| [`server-runtime-state.ts`](../openclaw-snapshots/20260605/src/gateway/server-runtime-state.ts) | HTTP server creation, client set, global state |
| [`server-http.ts`](../openclaw-snapshots/20260605/src/gateway/server-http.ts) | HTTP/HTTPS server factory |
| [`server-methods.ts`](../openclaw-snapshots/20260605/src/gateway/server-methods.ts) | RPC handler aggregation + dispatch |
| [`server-broadcast.ts`](../openclaw-snapshots/20260605/src/gateway/server-broadcast.ts) | Event broadcasting with scope guards |
| [`server-maintenance.ts`](../openclaw-snapshots/20260605/src/gateway/server-maintenance.ts) | Periodic timers (health, keepalive, cleanup) |
| [`server-lanes.ts`](../openclaw-snapshots/20260605/src/gateway/server-lanes.ts) | Command lane concurrency config |
| [`server-constants.ts`](../openclaw-snapshots/20260605/src/gateway/server-constants.ts) | Max payload, buffer limits |
| [`server/ws-connection.ts`](../openclaw-snapshots/20260605/src/gateway/server/ws-connection.ts) | WebSocket connection lifecycle |
| [`server/ws-connection/message-handler.ts`](../openclaw-snapshots/20260605/src/gateway/server/ws-connection/message-handler.ts) | Frame parsing, auth, dispatch |
| [`server/ws-connection/auth-context.ts`](../openclaw-snapshots/20260605/src/gateway/server/ws-connection/auth-context.ts) | Auth state resolution |
| [`server/ws-types.ts`](../openclaw-snapshots/20260605/src/gateway/server/ws-types.ts) | GatewayWsClient type |
| [`server/health-state.ts`](../openclaw-snapshots/20260605/src/gateway/server/health-state.ts) | Health snapshot caching + versioning |
| [`protocol/schema/frames.ts`](../openclaw-snapshots/20260605/src/gateway/protocol/schema/frames.ts) | Wire protocol frame schemas |
| [`protocol/index.ts`](../openclaw-snapshots/20260605/src/gateway/protocol/index.ts) | AJV-compiled validators |
| [`auth-rate-limit.ts`](../openclaw-snapshots/20260605/src/gateway/auth-rate-limit.ts) | Sliding window auth rate limiter |
| [`control-plane-rate-limit.ts`](../openclaw-snapshots/20260605/src/gateway/control-plane-rate-limit.ts) | Config write rate limiter |
| [`device-auth.ts`](../openclaw-snapshots/20260605/src/gateway/device-auth.ts) | Device signature verification |
| [`node-registry.ts`](../openclaw-snapshots/20260605/src/gateway/node-registry.ts) | Companion device connection tracking |
| [`src/infra/tls/gateway.ts`](../openclaw-snapshots/20260605/src/infra/tls/gateway.ts) | TLS cert loading + self-signed generation |
