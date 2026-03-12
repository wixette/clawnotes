# Twitch

## 依赖库

**@twurple/auth**（OAuth2 令牌管理）+ **@twurple/chat**（Twitch 聊天客户端）。支持 `StaticAuthProvider` 或 `RefreshingAuthProvider`。

## 认证方式

- **OAuth 2.0 访问令牌**：需要 `chat:read`、`chat:write` 权限范围
- **可选**：client secret + refresh token，用于自动令牌刷新
- **来源**：配置项、环境变量 `OPENCLAW_TWITCH_ACCESS_TOKEN`（默认账号）
- **令牌刷新**：跟踪 `expiresIn`、`obtainmentTimestamp`；刷新失败时触发 `onRefreshFailure()` 回调
- 工具：twitchtokengenerator.com 用于生成令牌

## 消息类型

仅支持聊天文本消息。不支持媒体、图片和文件。

用户角色检测：管理员（moderator）、主播（broadcaster/owner）、VIP、订阅者（subscriber）。

Markdown 会被去除（Twitch 聊天不支持富文本格式）。

## 媒体处理

无。仅文本渠道。可嵌入 URL 供手动点击。

## 速率限制

由 `@twurple/chat` 库内部处理。无显式客户端实现。

## 频道支持

**仅公开频道聊天** — 不支持私信。聊天类型：`"group"`（公开直播）。

**基于角色的访问控制**：`allowedRoles`（`"moderator"`、`"owner"`、`"vip"`、`"subscriber"`、`"all"`）。

**用户白名单**：`allowFrom[]`（用户 ID）。

**@提及要求**：`requireMention` 标志。

## 连接管理

ChatClient 连接到单个频道。断线后自动重连（`rejoinChannelsOnReconnect: true`）。消息处理器：`onMessage()`。断开连接：`client.quit()`。

## 关键配置

```yaml
channels.twitch:
  username: "mybot"
  accessToken: "..."
  clientId: "..."
  channel: "streamer_name"
  enabled: true
  allowFrom: []
  allowedRoles: ["all"]
  requireMention: false
  clientSecret: null
  refreshToken: null
```

## 平台特性

- **用户名 ≠ 频道名**：Bot 的用户名和目标频道是分开的
- **白名单使用用户 ID**：应使用 ID 而非用户名（更安全）
- **显示名称**：可能包含特殊字符
- **角色检测**：`msg.userInfo.isBroadcaster`、`msg.userInfo.isSubscriber` 等
- **say() 无消息 ID**：客户端自动生成 UUID
- **Twurple 处理速率限制**：对应用透明
