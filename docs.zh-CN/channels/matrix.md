# Matrix

## 库

**@vector-im/matrix-bot-sdk**（v0.8.0-element.3）— Matrix 客户端库。**@matrix-org/matrix-sdk-crypto-nodejs**（v0.4.0+）用于端到端加密（原生 Rust 加密绑定，首次初始化时自动下载）。**markdown-it** 用于 Markdown → Matrix HTML 转换。**music-metadata** 用于音视频时长提取。

## 认证

- **Access Token**（推荐）：从 homeserver 预生成
- **密码**（旧版）：用户名 + 密码，登录后存储 Token
- **凭据**：`homeserver`（完整 URL）、`userId`（`@bot:matrix.org`）、`accessToken`
- **持久化**：`~/.openclaw/sessions/credentials/matrix/credentials.json`（按账号：`credentials-{accountId}.json`）
- **环境变量**：`MATRIX_HOMESERVER`、`MATRIX_USER_ID`、`MATRIX_ACCESS_TOKEN`、`MATRIX_PASSWORD`

账号类型可配置 — 可以是 Bot 账号或用户的个人账号。

## 消息类型

- **文本**：`m.room.message`，msgtype 为 `m.text`。Markdown → HTML5（formatted_body）。
- **媒体**：图片（`m.image`）、音频（`m.audio`）、视频（`m.video`）、文件（`m.file`）、语音消息（`m.audio` + `org.matrix.msc3245.voice`）
- **表情回应**：`m.reaction` 事件（m.annotation 关联）
- **投票**：`m.poll.start`（MSC3381）、`m.poll.response`、`m.poll.end`。公开/不公开类型。
- **帖子**：`m.thread` 关联（MSC3856），带回退回复
- **@提及**：`m.mentions` 数组（MSC3952）+ `matrix.to` HTML 链接
- **已读回执**：`m.receipt` 事件，自动发送

## 媒体处理

- **上传**：到 homeserver 媒体仓库。返回 MXC URL：`mxc://homeserver/serverName/mediaId`。
- **加密**：若启用端到端加密，媒体以加密方式上传，附带密钥/文件载荷
- **处理**：提取图片尺寸，通过 music-metadata 解析音频时长，语音检测（`.m4a`、`.webm`、`.ogg`、`.mp3`）
- **大小**：通过 `mediaMaxMb` 配置

## 速率限制

- **按房间发送队列**：每个房间消息间隔 150ms（`KeyedAsyncQueue`）
- **文本分块限制**：4000 字符
- **私聊缓存 TTL**：30 秒
- **成员数缓存**：每个房间 30 秒

## 房间 / 私聊支持

**房间类型**：私聊（m.direct）、公开房间、私密/仅邀请房间。

**私聊检测**（级联）：m.direct 账号数据 → 成员数 ≤2 → is_direct 标志。30 秒缓存 TTL。

**按房间配置**：`rooms[roomId]` 或 `groups[roomId]`，支持通配符 `"*"`。字段：`enabled`、`allow`、`requireMention`、`tools`、`autoReply`、`users`、`skills`、`systemPrompt`。

**自动加入策略**：`"always"` | `"allowlist"` | `"off"`。白名单：房间 ID/别名列表。

**帖子**：`m.thread` 关联，带 `is_falling_back` 标志（用于不支持帖子的客户端）。帖子范围内的回复。

## 连接管理

- **客户端引导**：`MatrixClient`，使用 `SimpleFsStorageProvider`（状态/同步）+ `RustSdkCryptoStorageProvider`（端到端加密）
- **同步**：初始同步带可配置限制，然后持续长轮询。启动有宽限期。
- **存储**：`~/.openclaw/sessions/matrix/{accountKey}/` 根目录。独立的加密存储。
- **加密准备**：对已加入的房间调用 `Crypto.prepare()`。原生运行时依赖自动下载。
- **按账号隔离**：独立的存储/加密/凭据

## 关键配置

```yaml
channels.matrix:
  homeserver: "https://matrix.org"
  userId: "@bot:matrix.org"
  accessToken: "..."
  encryption: false
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  replyToMode: "off"
  threadReplies: "off"       # off | inbound | always
  mediaMaxMb: 20
  textChunkLimit: 4000
  autoJoin: "off"            # always | allowlist | off
  autoJoinAllowlist: []
  rooms:
    "!abc:matrix.org":
      enabled: true
      requireMention: true
  actions:
    reactions: true
    messages: true
    pins: false
```

## 平台特性

- **@提及格式**：`m.mentions` 带 `user_ids` 数组 + matrix.to HTML 链接（`https://matrix.to/#/@user:server`）
- **房间 ID 格式**：`!xxxxx:homeserver.org`
- **帖子回退**：包含 `is_falling_back` 标志，用于不支持帖子的客户端
- **加密媒体**：文件载荷而非 URL；由客户端解密
- **语音消息**：双重编码（`m.audio` + `org.matrix.msc3245.voice`）
- **投票类型**：同时支持 `m.poll.start` 和旧版 `org.matrix.msc3381.poll.start`
- **加密库下载**：首次使用时若缺失则自动下载原生 Rust 库
- **Homeserver 兼容性**：支持任何符合 Matrix 规范的 homeserver（Synapse、Dendrite、Element 等）
- **存储迁移**：旧版存储自动迁移到新路径
