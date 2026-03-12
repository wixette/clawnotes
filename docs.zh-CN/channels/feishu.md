# Feishu / Lark

## 依赖库

**@larksuiteoapi/node-sdk** (v1.59.0) — Feishu 官方 SDK。此外还有：**zod**（数据模式验证）、**@sinclair/typebox**（类型工具）、**https-proxy-agent**（代理支持）。

## 认证方式

- **方式**：App ID + App Secret（OAuth2 应用凭据）
- **来源**：配置项 `appId`/`appSecret`、环境变量 `FEISHU_APP_ID`/`FEISHU_APP_SECRET`
- **令牌**：通过 SDK 自动获取租户访问令牌

## 消息类型

- 文本消息
- 富文本（markdown 转换）
- **交互式卡片**：高级布局，支持卡片流式渲染（增量渲染，显示"思考中..."占位符）
- 文件/图片附件（先上传再通过 key 引用）
- @提及（@用户、@所有人）
- 表情回应（SMILE、THUMBSUP、HEART、CLAP、FLAME 等）
- 消息编辑
- 引用/回复（被撤回的消息会回退到私信发送）

**渲染模式**：`"auto"`（自动检测 markdown）、`"raw"`（纯文本）、`"card"`（交互式卡片）。

## 媒体处理

- **图片上传**：返回资源 key，用于内联嵌入
- **文件上传**：返回文件 key，用于附件引用
- **下载**：流式读取，带大小验证
- **占位符系统**：用于流式卡片更新
- **最大大小**：通过 `mediaMaxMb` 配置

## 速率限制

Webhook 速率限制器，按来源 IP 跟踪。默认最大请求体大小：10 MB。Webhook 请求体超时：30 秒。

## 聊天 / 私信 / 群组支持

- **聊天**：`chat_id`（群组或一对一）
- **用户**：`open_id`、`user_id`、`union_id`、`email`
- **私信**：按用户定位，自动解析聊天
- **话题/线程**：通过 `root_id` 和 `thread_id` 跟踪话题

**群组会话范围**：`"group"` | `"group_sender"` | `"group_topic"` | `"group_topic_sender"`。

## 连接管理

- **主要方式**：通过 SDK 的 WebSocket 连接 `Lark.Client.start(eventDispatcher)`（SDK 托管）
- **备选方式**：HTTP Webhook 服务器（可配置主机/端口），支持 challenge-response 验证
- **传输方式**：每个账号可单独配置（`"websocket"` 或 `"webhook"`，默认 websocket）

## 关键配置

```yaml
channels.feishu:
  appId: "..."
  appSecret: "..."
  domain: "feishu"           # feishu | lark | custom HTTPS URL
  connectionMode: "websocket"  # websocket | webhook
  webhookPath: null
  webhookHost: null
  webhookPort: null
  encryptKey: null
  verificationToken: null
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  groupSessionScope: "group"
  renderMode: "auto"         # auto | raw | card
  streaming: false           # card streaming mode
  replyInThread: false
  reactionNotifications: "off"
  textChunkLimit: 4000
  mediaMaxMb: 20
  httpTimeoutMs: 30000
  typingIndicator: false
  dynamicAgentCreation: false
```

## 平台特性

- **客户端缓存**：按账号缓存实例
- **HTTP 超时注入**：防止队列死锁
- **代理支持**：通过环境变量使用 https-proxy-agent
- **权限名称纠正**：Feishu API 有时在权限错误中返回不正确的 scope 名称
- **撤回消息回退**：自动以私信方式发送
- **发送者名称缓存**：TTL 10 分钟，避免逐条消息调用 API
- **权限授予链接**：从 403 错误中提取，用于 scope 审批
- **Card Kit 流式渲染**：卡片中的增量文本显示
- **Bot 名称预获取**：启动时顺序获取，避免请求突发
- **多账号**：每个账号可单独选择连接模式
