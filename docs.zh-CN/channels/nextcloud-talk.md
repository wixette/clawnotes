# Nextcloud Talk

## 依赖库

**通过 fetch() 调用 REST API** — Nextcloud OCS API v2.0。端点：`/ocs/v2.php/apps/spreed/api/v1/bot/{roomToken}/message`。使用 Activity Streams 2.0 JSON 请求体格式。

## 认证方式

- **共享密钥**：从 `occ talk:bot:install` 输出中获取的 Bot 密钥
- **来源**：配置项 `botSecret`、文件 `botSecretFile`、环境变量 `NEXTCLOUD_TALK_BOT_SECRET`
- **签名**：对 `random + messageBody` 进行 HMAC-SHA256 签名（按位常量时间比较）
- **后端验证**：可选的 `X-Nextcloud-Talk-Backend` 请求头，根据白名单校验
- **API 认证**：可选的独立用户名/密码，用于房间类型检测

## 消息类型

- 文本（纯文本或 markdown）
- 回复指定消息 ID
- @提及
- 表情回应
- 媒体以 markdown 链接形式发送
- Markdown 表格（自定义转换，模式可配置：`"length"` 或 `"newline"`）
- HTML 格式（取决于 Nextcloud 配置）
- 支持分块流式传输

## 媒体处理

- 媒体以 markdown 链接形式发送（`[标签](url)`）
- 通过 `resolveOutboundMediaUrls()` 上传
- 可通过 `mediaMaxMb` 配置大小
- 无直接文件上传；使用 markdown 样式链接

## 速率限制

无内置速率限制器。依赖 Nextcloud 实例级别的限制。

## 房间 / 私信支持

- **两者均支持**：`chatTypes: ["direct", "group"]`
- **私信策略**：`"pairing"`（默认），支持白名单
- **群组策略**：`"allowlist"`（默认），支持 `"open"`
- **房间检测**：通过可选的 API 凭据解析，区分私信和群组
- **按房间配置**：`rooms` 配置字段，支持 `requireMention`、`tools`、`skills`、`enabled`、`allowFrom`、`systemPrompt`
- **@提及要求**：群组中 `requireMention`（默认 true）

## 连接管理

- **自有 Webhook 服务器**：默认 HTTP 端口 8788，绑定 `0.0.0.0`
- **健康检查端点**：`/healthz` 用于就绪检查
- **重放保护**：防止重复处理（10 分钟窗口，10K 条缓存）
- **优雅关闭**：账号禁用时停止服务器

## 关键配置

```yaml
channels.nextcloud-talk:
  baseUrl: "https://cloud.example.com"
  botSecret: "..."
  apiUser: null               # optional, for room type detection
  apiPassword: null
  webhookPort: 8788
  webhookHost: "0.0.0.0"
  webhookPath: "/nextcloud-talk-webhook"
  webhookPublicUrl: null      # for reverse proxy
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  textChunkLimit: 4000
  chunkMode: "length"
  historyLimit: 20
  rooms:
    "room-token":
      requireMention: true
      tools: { allow: [], deny: [] }
      skills: []
      enabled: true
```

## 平台特性

- **签名验证**：仅对消息体签名，而非整个 JSON 信封
- **房间 vs 私信检测**：需要可选的 API 凭据；否则回退到请求体提示
- **Activity Streams 格式**：格式严格；仅处理 "Create" 事件
- **消息文本字段**：`object.content`，回退到 `object.name`
- **重放攻击防护**：通过签名 + random 追踪，有效期 10 分钟
- **后端白名单**：限制仅接受特定 Nextcloud 实例的请求
- **按房间技能**：可按房间限定可用技能范围
- **分块流式合并**：将多个流式分块合并为单条消息
