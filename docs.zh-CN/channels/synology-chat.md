# Synology Chat

## 依赖库

**原生 HTTP/HTTPS** — 直接使用 Node.js 的 `http`/`https` 模块。表单 URL 编码的请求体。未使用外部 SDK。

## 认证方式

- **基于令牌**：每个账号一个共享密钥
- **来源**：配置项 `token`、环境变量 `SYNOLOGY_CHAT_TOKEN`
- **验证**：常量时间 HMAC-SHA256 比较（防止时序攻击）

## 消息类型

- **仅文本**：不支持 markdown，不支持富文本格式
- **文件 URL**：可通过 URL 附加文件（NAS 下载，最大 32 MB）
- **链接语法**：`<URL|显示文本>`
- 不支持按钮、卡片、交互元素或消息编辑
- 触发词去除、Prompt 注入过滤、截断至 4000 字符

## 媒体处理

- **出站**：`sendFileUrl()` 发送 URL 到 NAS（NAS 下载并附加）
- **入站**：无法通过 Webhook 接收文件
- **限制**：隐含 32 MB（NAS 限制）

## 速率限制

**固定窗口速率限制器**：按用户、按分钟。
- 默认：每用户每分钟 30 次请求
- 窗口：固定 60 秒
- 最大追踪用户数：每账号 5000 人
- 缓存 TTL：用户列表 5 分钟
- 超限返回 429 Too Many Requests
- **内部发送间隔**：两次发送间最少 500ms（硬编码）
- **重试**：3 次尝试，指数退避（基础 300ms）

## 私信支持

**仅私信** — `chatTypes: ["direct"]`。不支持群组、线程、表情回应、编辑/撤回。

## 连接管理

基于 Webhook（被动模式）。注册 Webhook 路径（默认 `/webhook/synology`）。立即确认（204 No Content），异步投递（120 秒超时）。路由冲突处理：先注销过期路由，再重新注册。

## 关键配置

```yaml
channels.synology:
  token: "..."
  incomingUrl: "..."          # Synology Chat incoming webhook URL
  nasHost: "localhost"
  webhookPath: "/webhook/synology"
  dmPolicy: "allowlist"
  allowedUserIds: []
  rateLimitPerMinute: 30
  botName: "OpenClaw"
  allowInsecureSsl: false     # for self-signed certs
  enabled: true
```

## 平台特性

- **用户 ID 不一致**：Webhook 发送的是按集成分配的 user_id，但 Chat API 需要全局 Chat API user_id。解决方式：`resolveChatUserId()` 通过 `user_list` API 获取用户列表并按昵称匹配。缓存 TTL 5 分钟。回退到 Webhook user_id。
- **自签名证书**：本地 NAS 上常见；设置 `allowInsecureSsl: true`
- **表单 URL 编码**：入站和出站请求体均使用此格式
- **最小发送间隔**：500ms 硬编码
- **异步投递**：立即确认 Webhook，异步投递响应
