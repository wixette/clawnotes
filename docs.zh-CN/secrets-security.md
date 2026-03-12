# 密钥与安全

凭据管理（`src/secrets/`）和安全工具（`src/security/`）。

## 密钥存储后端

三种后端类型用于解析密钥引用：

### 环境变量 (`env`)

最简单的后端 — 从 `process.env` 读取。可选的 `allowlist` 限制可引用的环境变量。

### 基于文件 (`file`)

两种模式：
- **`singleValue`**：整个文件内容即为密钥（去除换行符）
- **`json`**（默认）：JSON 对象，通过 JSON Pointer（RFC 6901）路径访问密钥

安全性：文件必须归当前用户所有，不可全局/组可写。可选的符号链接路径支持。

### 可执行文件 (`exec`)

通过子进程的基于协议的解析：

```
Parent → stdin:  { protocolVersion: 1, provider: "vault", ids: ["api-key", "token"] }
Child  → stdout: { protocolVersion: 1, values: { "api-key": "sk-...", "token": "..." } }
```

可配置项：`timeoutMs`（默认 5 秒）、`noOutputTimeoutMs`、`maxOutputBytes`（默认 1MB）。执行上下文：通过 `passEnv`/`env` 属性过滤环境变量。路径安全：`trustedDirs`、`allowInsecurePath`、`allowSymlinkCommand`。

## 密钥引用

配置中的三种引用形式：

1. **直接引用**：`{ source: "env"|"file"|"exec", provider: "my-vault", id: "api-key" }`
2. **模板引用**：`"${ENV_VAR_NAME}"`（仅 env，使用默认提供者）
3. **旧版引用**：`{ source, id }`（提供者从默认值推断）

### 解析限制

| 限制 | 默认值 | 用途 |
|-------|---------|---------|
| `maxProviderConcurrency` | 4 | 并行提供者调用数 |
| `maxRefsPerProvider` | 512 | 单个提供者调用的引用数 |
| `maxBatchBytes` | 256 KB | 可执行请求负载大小 |

### 引用 ID 验证

- 环境变量名：`^[A-Z][A-Z0-9_]{0,127}$`
- 文件路径：RFC 6901 JSON Pointer（转义序列：`~0`→`~`，`~1`→`/`）
- 可执行 ID：`^[A-Za-z0-9][A-Za-z0-9._:/-]{0,255}$`，带路径遍历阻止

## 凭据类型

三种模式存储在认证配置文件（每个 Agent 的 `auth-profiles.json`）中：

| 模式 | 字段 | 说明 |
|------|--------|-------|
| `api_key` | key，可选 email | 静态，无过期 |
| `oauth` | access、refresh、expires | 通过 `@mariozechner/pi-ai` 自动刷新 |
| `token` | token，可选 expires | 静态 bearer，可选过期 |

认证配置文件冷却时间按配置追踪：默认 5 小时退避，最大 24 小时，24 小时失败窗口。

## 静态加密

**无加密库** — 依赖操作系统文件权限：

```typescript
// All sensitive files written as:
fs.writeFileSync(path, data, 'utf8');
fs.chmodSync(path, 0o600);  // owner read/write only
// Directories:
fs.mkdirSync(dir, { recursive: true, mode: 0o700 });
```

通过临时文件 + 重命名实现原子写入，防止崩溃时的部分写入。

敏感文件位置：
- `~/.openclaw/identity/device-auth.json`（设备令牌）
- `~/.openclaw/agents/{agentId}/agent/auth-profiles.json`（API 密钥、OAuth 令牌）

## 安全工具

### 时序安全的密钥比较 (`secret-equal.ts`)

```typescript
function safeEqualSecret(provided, expected) {
  const hash = (s) => createHash("sha256").update(s).digest();
  return timingSafeEqual(hash(provided), hash(expected));
}
```

通过比较 SHA-256 哈希的常量时间比较来防止时序攻击。

### ReDoS 防护 (`safe-regex.ts`)

分析正则表达式令牌以检测灾难性回溯模式（`(a+)+`、`(a*)*`、带无限量词的歧义交替）。LRU 缓存（256 条目，2048 字符测试窗口）。对不安全模式返回 `null`。

### 提示词注入检测 (`external-content.ts`)

检测 14 种可疑模式：
- `ignore.*previous.*instructions`
- `you are now a`
- `system:\s*(prompt|override)`
- `rm -rf`、`delete all`
- `</?system>` 标签、`[System Message]`

**包装机制**：外部内容用唯一的随机边界标记（8 字节十六进制 ID）包装。反欺骗：检测 `<<` 变体的同形字/全角字符。安全警告前置于包装块中。

### SSRF 防护

详见 [infra.md](infra.md)（`src/infra/net/ssrf.ts`）。屏蔽私有 IP、元数据端点、链路本地地址。两阶段 DNS 验证。

### 纯文本 HTML 清理

将 HTML 转换为频道适配的标记：`<b>` → `*bold*`（WhatsApp），`<br>` → `\n`，剥离剩余标签。

## 加密原语

全部使用 Node.js 内置 `crypto`：

| 原语 | 用途 |
|-----------|-------|
| SHA-256 (`createHash`) | 设备身份、审批签名、配置哈希 |
| `randomBytes()` | 安全令牌生成、边界标记 |
| `randomUUID()` | 会话 ID、唯一标识符 |
| `timingSafeEqual()` | 常量时间密钥比较 |
| `createPrivateKey()` + `sign()` | Apple Push Notification (APNS) JWT 签名 |

无外部加密库。HTTPS/TLS 处理传输加密（通过 Node.js `undici`）。

## 速率限制

固定窗口速率限制器（`src/infra/fixed-window-rate-limit.ts`）：

```typescript
createFixedWindowRateLimiter({ maxRequests: 120, windowMs: 10_000 })
// Returns: { allowed: boolean, retryAfterMs: number, remaining: number }
```

用于 ACP 会话创建、控制面写操作和其他防滥用敏感端点。

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/secrets/resolve.ts`](../openclaw-snapshots/20260312/src/secrets/resolve.ts) | 密钥解析引擎（env、file、exec 后端） |
| [`src/secrets/ref-contract.ts`](../openclaw-snapshots/20260312/src/secrets/ref-contract.ts) | 引用 ID 验证模式 |
| [`src/secrets/shared.ts`](../openclaw-snapshots/20260312/src/secrets/shared.ts) | 安全文件写入辅助工具（0o600 权限） |
| [`src/config/types.secrets.ts`](../openclaw-snapshots/20260312/src/config/types.secrets.ts) | 密钥提供者配置类型 |
| [`src/security/secret-equal.ts`](../openclaw-snapshots/20260312/src/security/secret-equal.ts) | 时序安全比较 |
| [`src/security/safe-regex.ts`](../openclaw-snapshots/20260312/src/security/safe-regex.ts) | ReDoS 防护 |
| [`src/security/external-content.ts`](../openclaw-snapshots/20260312/src/security/external-content.ts) | 提示词注入检测 |
| [`src/security/dangerous-tools.ts`](../openclaw-snapshots/20260312/src/security/dangerous-tools.ts) | ACP 危险工具列表 |
| [`src/agents/auth-profiles/oauth.ts`](../openclaw-snapshots/20260312/src/agents/auth-profiles/oauth.ts) | OAuth 凭据处理 |
| [`src/agents/auth-profiles/profiles.ts`](../openclaw-snapshots/20260312/src/agents/auth-profiles/profiles.ts) | 认证配置文件管理 |
| [`src/infra/device-identity.ts`](../openclaw-snapshots/20260312/src/infra/device-identity.ts) | 设备 ID (SHA-256) |
| [`src/infra/device-auth-store.ts`](../openclaw-snapshots/20260312/src/infra/device-auth-store.ts) | 设备认证令牌存储 |
| [`src/infra/net/ssrf.ts`](../openclaw-snapshots/20260312/src/infra/net/ssrf.ts) | SSRF 防护 |
| [`src/infra/fixed-window-rate-limit.ts`](../openclaw-snapshots/20260312/src/infra/fixed-window-rate-limit.ts) | 速率限制器 |
