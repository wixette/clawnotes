# Slack

## 库

**Slack Bolt 框架**（`@slack/bolt`）+ **Web API**（`@slack/web-api`）。支持 Socket Mode 和 HTTP Receiver。

## 认证

三种 Token 类型：

1. **Bot Token**（必需）— 通过 `SLACK_BOT_TOKEN` 环境变量或配置。权限范围：`chat:write`、`files:write`，可选 `chat:write.customize`。
2. **App Token**（仅 Socket Mode）— 通过 `SLACK_APP_TOKEN` 环境变量或配置。格式：`xapp-*`。与 Bot Token 的 API 应用 ID 交叉验证。
3. **User Token**（可选）— 通过 `SLACK_USER_TOKEN` 环境变量或配置。启用以用户身份发送消息（模式 B）。

**认证错误分类**：
- 不可恢复：`account_inactive`、`invalid_auth`、`token_revoked`、`token_expired`、`not_authed`、`org_login_required`、`missing_scope`、`invalid_token` → 永久失败，不重试
- 可恢复：网络/临时错误 → 指数退避

## 连接模式

**Socket Mode**（默认）：通过 Bolt 的实时 WebSocket。重连策略：2s → 30s，倍率 1.8，抖动 0.25，最多 12 次尝试。监听 `"disconnected"`、`"unable_to_socket_mode_start"`、`"error"` 事件。

**HTTP Webhook**：使用 HTTPReceiver，带签名密钥验证。监听可配置的 Webhook 路径。

## 消息类型

**入站**：标准消息、`message_changed`、`message_deleted`、`thread_broadcast`、`app_mention`、表情回应、成员加入/离开、置顶、频道事件。载荷：`text`（mrkdwn）、`ts`、`thread_ts`、`user`/`bot_id`、`channel`、`channel_type`、`files`、`attachments`。

**出站**：通过 `chat.postMessage` 发送文本（mrkdwn 格式），Block Kit（1–50 个块），文件上传（三步流程：`getUploadURLExternal` → POST → `completeUploadExternal`），帖子回复，自定义身份（`username`、`icon_url`/`icon_emoji`），表情回应。

文本限制：4000 字符（Slack API 限制），可通过 `textChunkLimit` 配置。

**mrkdwn 格式**：Markdown → Slack mrkdwn 转换。保留尖括号标记（`<@U123>`、`<#C123>`、`<mailto:>`、`<http:>`）。链接格式为 `<URL|label>`。

## 媒体处理

- **下载**：每条消息最多 8 个文件，3 个并发下载。认证：首次请求使用 `Authorization` 头；重定向到预签名 CDN（无需认证）。
- **SSRF 白名单**：`*.slack.com`、`*.slack-edge.com`、`*.slack-files.com`
- **大小限制**：默认 20 MB（`mediaMaxMb`）
- **HTML 防护**：检测返回的登录页面而非二进制文件；除非预期 `.html` 否则拒绝
- **音频异常**：Slack 音频文件到达时 MIME 类型为 `video/*`；转录时覆盖为 `audio/*`
- **上传**：现代三步流程（非已废弃的 `files.uploadV2`）

## 速率限制

- Web API：2 次重试，指数退避（倍率 2，500ms–3s，随机化）。依赖 SDK 内置的 429 处理。
- 草稿流式更新：最小间隔 250ms，默认 1000ms
- 并发媒体下载：上限 3 个
- 消息防抖：同一发送者/帖子的连续消息在防抖窗口内合并

## 频道 / 私聊 / 帖子支持

**频道类型**：
- 公开（`C*`）、私有（`G*`）、私聊（`D*`）、群组私聊（`G*`，需开启）

**私聊策略**：`"open"`、`"pairing"`（对未知发送者的质询-响应），`"disabled"`。允许列表缓存 5 秒 TTL。

**按频道配置**：`enabled`、`allow`、`requireMention`、`allowBots`、`users`、`skills`、`systemPrompt`。回退顺序：显式条目 → 通配符 `"*"` → 默认值。

**帖子**：`thread_ts` 检测。缺失的 `thread_ts` 通过 `conversations.history` 解析（缓存 60 秒，500 条目）。防抖键隔离帖子：`channel:thread_ts:sender`。历史范围：`"thread"` 或 `"channel"`。可选继承父级上下文。

## 斜杠命令

可配置命令名称（默认：`openclaw`）。可选临时回复。用于路由的会话前缀。带内存存储的外部参数菜单。

## 关键配置

```yaml
channels.slack.accounts.{accountId}:
  botToken: "..."
  appToken: "..."            # 仅 Socket Mode
  userToken: null            # 可选，用于用户级操作
  signingSecret: null        # 仅 HTTP 模式
  mode: "socket"             # socket | http
  historyLimit: 20
  textChunkLimit: 4000
  mediaMaxMb: 20
  dm:
    enabled: true
    policy: "pairing"
    allowFrom: []
    groupEnabled: false
  requireMention: true
  thread:
    historyScope: "thread"   # thread | channel
    inheritParent: false
  reactionNotifications: "off"   # off | own | allowlist | all
  slashCommand:
    enabled: true
    name: "openclaw"
    ephemeral: true
  groupPolicy: "closed"
  channels:
    "C123456":
      allow: true
      requireMention: false
```

## 平台特性

- **App mention 竞争**：`app_mention` 分发在 60 秒重试窗口内优先于后续的 `message` 分发；私聊中的 `app_mention` 事件被丢弃
- **转发附件**：从 `is_share: true` 附件中提取（最多 8 个）；图片重新下载
- **自定义身份降级**：当缺少 `chat:write.customize` 权限范围时优雅降级
- **Block Kit 回退**：自动从 blocks 生成回退文本
- **dangerouslyAllowNameMatching**：启用基于用户名的白名单匹配（默认：仅 ID 匹配）
