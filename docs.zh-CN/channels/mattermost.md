# Mattermost

## 依赖库

**ws** (v8.19.0)，用于 WebSocket 连接，配合 REST API v4 端点使用。**zod** 用于数据模式验证。

## 认证方式

- **方式**：Bearer 令牌（Bot 令牌）
- **来源**：配置项 `botToken`、环境变量 `MATTERMOST_BOT_TOKEN`（默认账号）、环境变量 `MATTERMOST_URL` 作为基础 URL
- **端点**：自动规范化为 `/api/v4` 后缀

## 消息类型

- 纯文本消息
- 文件附件（先上传再通过 file_id 引用，两步流程）
- 交互式按钮（card/action 属性）
- 消息表情回应（不带冒号的 emoji 名称，如 "thumbsup"）
- 斜杠命令（原生及基于技能的）
- 正在输入指示器（通过单独端点）

文本分块限制：4000 字符（可配置）。分块模式：`"length"` 或 `"newline"`。

## 媒体处理

- **上传**：通过单独端点上传，返回文件信息（ID、名称、MIME 类型、大小）。文件上传与消息发送是分开的。
- **下载**：通过 `loadOutboundMediaFromUrl`
- **元数据**：缓存在消息属性中

## 速率限制

代码中未实现显式速率限制。依赖 Mattermost 服务端限制。并发请求去重缓存：TTL 5 分钟，最多 2000 条。

## 团队 / 频道 / 私信支持

- **团队**：服务器支持多团队（启动时获取 team_id）
- **频道**：通过 ID 或团队内名称解析
- **私信**：`createMattermostDirectChannel`（用户配对）
- **线程**：通过 root ID 跟踪线程回复
- **目标解析**：`channel:#name`、`user:@username`、直接使用 ID

**聊天模式**：`"oncall"`（仅@提及时触发）、`"onmessage"`（所有消息触发）、`"onchar"`（前缀字符触发，默认 `[">", "!"]`）。

## 连接管理

- **主要方式**：WebSocket 实时事件（`posted`、`reaction_added`、`reaction_removed`）
- **重连**：内置指数退避重连机制
- **序列号跟踪**：确保消息可靠送达

## 关键配置

```yaml
channels.mattermost:
  botToken: "..."
  baseUrl: "https://chat.example.com"
  chatmode: "oncall"           # oncall | onmessage | onchar
  oncharPrefixes: [">", "!"]
  requireMention: true
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  textChunkLimit: 4000
  blockStreaming: false
  actions:
    reactions: true
  commands:
    native: true
  interactions:
    callbackBaseUrl: null      # for button callbacks
```

## 平台特性

- **需要 Team ID**：启动时获取，用于频道操作
- **私信频道**：发送前需先创建（自动解析）
- **文件上传 → 消息发送**：两步流程
- **消息编辑**：仅更新文本，不更新文件
- **表情回应**：emoji 名称不带冒号
- **系统消息**：自动过滤（设置了 `type` 字段的消息）
- **交互式按钮**：需要配置回调 URL
- **消息属性**：用于存储元数据（API 响应中不保证返回）
