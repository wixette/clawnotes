# Tlon (Urbit)

## 依赖库

**@tloncorp/api** — Tlon/Urbit API 客户端。通过 `urbitFetch` 自定义 HTTP poke API（避免 EventSource 冲突）。**@urbit/aura** 用于 scot/da 数字格式化。自定义 SSE 客户端用于事件流。

## 认证方式

- **访问码**：8 字符以上，从 Urbit 的认证 cookie 派生
- **Ship 名称**：Urbit 地址（`~sampel-palnet` 格式）
- **URL**：Urbit ship 的基础 URL（http 或 https）
- **会话**：基于 cookie，通过 `authenticate()` 自动获取
- **SSRF 防护**：可配置私有网络白名单

## 消息类型

- 私信文本消息
- 群组频道消息
- 线程回复（`replyToId` 引用）
- **Story 格式**：复杂内容结构（图片、markdown、区块）
- 富内容：Story 中的文本 + 图片区块

## 媒体处理

- **入站**：从消息中提取图片
- **出站**：`uploadImageFromUrl()` → 上传后的 URL
- **Story 格式**：图片区块，可附带标题

## 速率限制

无显式客户端速率限制。依赖 Urbit 原生限制。异步 poke 操作（发送即忘）。

## 私信 / 群组支持

- **私信**：`~ship` 格式（白名单中的私信邀请）
- **群组频道**：`chat/~host/channel-name`（nest 路径）
- **线程回复**：通过 ID 引用父帖
- **自动发现**：扫描用户所在的所有群组
- **群组邀请白名单**：防范恶意邀请
- **私信自动接受**：来自 dmAllowlist 的私信
- **群组自动接受**：可配置
- 按频道的授权规则：`mode`（restricted/open）+ `allowedShips`

## 连接管理

- **SSE**（Server-Sent Events）用于事件流
- **HTTP poke API**：与 SSE 分离（避免通道冲突）
- 认证一次 → 获取 cookie → 复用进行 poke
- 收到中止信号时优雅清理
- 设置管理器存储运行时频道规则/授权

## 关键配置

```yaml
channels.tlon:
  ship: "~sampel-palnet"
  url: "https://myship.example.com"
  code: "..."
  allowPrivateNetwork: false
  groupChannels: []
  dmAllowlist: []
  groupInviteAllowlist: []
  autoDiscoverChannels: false
  autoAcceptDmInvites: false
  autoAcceptGroupInvites: false
  ownerShip: null             # for approval requests
  authorization:
    channelRules: {}
  defaultAuthorizedShips: []
```

## 平台特性

- **Urbit 地址**：`~sampel-palnet` 格式（4 字符原子，短横线分隔）
- **Nest 格式**：`chat/~host/channel-name`（空间路径）
- **消息 ID**：客户端生成 `fromShip/scot('ud', timestamp)`
- **时间戳**：Unix 毫秒 → Urbit @ud（原子无符号十进制数）
- **线程回复**：格式化的 `replyId` 为带点的 @ud（Tlon 要求）
- **Story 内容**：复杂嵌套结构（content、author、sent、kind、blob、meta）
- **SSE 通道**：自动生成（`${epoch}-${uuid}`）
- **Poke mark**：根据目标使用 `chat-dm-action` 或 `channel-action-1`
- **Cookie 格式**：以文本存储；提取 `;` 之前的第一部分
- **审批系统**：owner ship 接收私信/频道/群组邀请请求
- **文本限制**：10000 字符
