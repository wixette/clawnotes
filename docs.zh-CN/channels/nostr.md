# Nostr

## 依赖库

**nostr-tools** — Nostr 协议实现。使用 `SimplePool` 进行多中继节点连接。在 `nostr-bus.ts` 中有自定义总线。实现了 NIP-01（个人资料元数据）和 NIP-04（加密私信）。

## 认证方式

- **私钥**：hex 格式（64 字符）或 nsec bech32 格式
- **公钥**：从私钥派生（npub1 bech32 或 hex）
- 无服务端认证；基于密钥的身份体系

## 消息类型

仅支持私信（NIP-04 加密，kind:4）。个人资料元数据（kind:0）：name、display_name、about、picture、banner、website、nip05、lud16。

不支持媒体消息 — 仅纯文本加 URL（最多 4000 字符）。不支持群组和频道。

## 媒体处理

无原生媒体支持。媒体 URL 嵌入文本中。个人头像/横幅 URL 仅允许 HTTPS。

## 速率限制

由中继节点行为隐式控制。**每个中继节点的熔断器**：5 次失败后打开，30 秒重置，半开状态。**健康追踪**：成功率、延迟、近期活跃度。**中继节点评分**：`(success_rate + recency_bonus - latency_penalty)`。

## 私信支持

仅支持私信（1:1 NIP-04 加密）。基于公钥定位。不支持群组/频道。

私信策略：`"pairing"` | `"allowlist"` | `"open"` | `"disabled"`。允许来源：公钥（npub 或 hex）。

已读追踪：LRU 缓存，最多 100K 条，TTL 1 小时，防止重复处理。

## 连接管理

- **WebSocket 中继连接**：多个中继节点提供冗余（默认：`wss://relay.damus.io`、`wss://nos.lol`）
- **每个中继节点的健康追踪**：成功次数、失败次数、延迟
- **EOSE 回调**：存储事件结束信号，用于初始同步
- **熔断器**：半开状态用于恢复
- **优雅关闭**：收到停止信号时关闭

## 关键配置

```yaml
channels.nostr:
  privateKey: "..."          # hex or nsec format
  relays:
    - "wss://relay.damus.io"
    - "wss://nos.lol"
  dmPolicy: "pairing"
  allowFrom: []              # pubkeys (npub or hex)
  profile:
    name: "My Bot"
    displayName: null
    about: null
    picture: null            # HTTPS URL
    banner: null
    website: null
    nip05: null
    lud16: null
```

## 平台特性

- **私钥验证**：64 字符 hex 或 `nsec1` 前缀
- **公钥规范化**：接受 npub1 或 hex，转换为统一格式
- **私信加密**：NIP-04（使用共享密钥进行 XOR，基于 libsodium）
- **个人资料发布**：kind:0 事件发送到所有已配置的中继节点
- **中继节点评分**：0-1 范围，综合成功率、延迟、近期活跃度
- **指标上报**：`relay.circuit_breaker.open/close`、`relay.error`、`event.rejected.*`
