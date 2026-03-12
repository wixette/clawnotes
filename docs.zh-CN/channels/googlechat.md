# Google Chat

## 依赖库

**google-auth-library** (v10.6.1)，用于 OAuth2 认证，通过 REST 调用 Google Chat API（`https://chat.googleapis.com/v1` 及上传端点）。

## 认证方式

- **方式**：使用 `google-auth-library` 的 OAuth2 服务账号
- **令牌范围**：`https://www.googleapis.com/auth/chat.bot`
- **凭据来源**：内联 JSON、JSON 文件（`serviceAccountFile`）、环境变量（`GOOGLE_CHAT_SERVICE_ACCOUNT` 或 `GOOGLE_CHAT_SERVICE_ACCOUNT_FILE`）
- **验证**：ID 令牌验证，含签发方校验（`chat@system.gserviceaccount.com`）。证书缓存 TTL 为 10 分钟。认证缓存有大小上限（最多 32 条）。
- **受众类型**：`"app-url"` 或 `"project-number"`

## 消息类型

- 纯文本消息
- 附件（文件/图片），通过 multipart 上传
- 消息标注（@提及、斜杠命令、富链接、自定义表情）
- 表情回应（基于 emoji）
- 会话线程（回复线程的回退模式：`REPLY_MESSAGE_FALLBACK_TO_NEW_THREAD`）

文本分块限制：4000 字符（支持 markdown 感知）。阻塞流式响应（合并后再发送）。

## 媒体处理

- **上传**：multipart/related 格式，包含边界头信息。支持文件名和内容类型元数据。
- **下载**：通过 `media/{resourceName}?alt=media` 进行流式读取，并强制检查大小。
- **最大大小**：默认 20 MB（`mediaMaxMb`）
- **附件令牌**：上传返回的是令牌，而非即时资源引用

## 速率限制

基于路径的 Webhook 并发请求限制。依赖 Google API 配额，无显式的按账号速率限制。

## 空间 / 私信支持

- **空间**：公开/私有（`spaces/{id}`）
- **用户**：通过 `findDirectMessage` API 发送私信（邮箱到空间的映射）
- **线程**：失败时回退到新线程
- **私信策略**：可配置，支持白名单
- **群组策略**：空间访问控制

## 连接管理

仅支持 HTTP Webhook（无持久连接）。Webhook 路径可配置。入站请求使用 Bearer 令牌验证。通过插件路由注册事件。

## 关键配置

```yaml
channels.googlechat:
  serviceAccount: "{...}"    # inline JSON
  serviceAccountFile: null   # or path to JSON
  audience: "..."
  audienceType: "app-url"    # app-url | project-number
  webhookPath: null
  botUser: "..."
  mediaMaxMb: 20
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  replyToMode: "off"
```

## 平台特性

- 需要同时提供 `audience` 和 `audienceType` 才能完成 Webhook 验证
- 创建私信前需要先查找对方（不能直接使用用户 ID 发送）
- 附件上传返回的是令牌，而非即时资源引用
- 文本分块限制：4000 字符（支持 markdown 感知）
- 阻塞流式响应（合并后再发送）
