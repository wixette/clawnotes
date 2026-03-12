# Zalo 个人账号（用户账号）

## 依赖库

**zca-js** — Zalo 客户端 API 封装库，用于用户账号登录。在 `zca-client.ts` 中有自定义类型封装。

## 认证方式

- **二维码登录**（主要方式）：通过 `loginQR()` 配合回调。二维码事件流程：生成 → 过期 → 已扫描 → 已拒绝 → 获取登录信息。
- **凭据登录**：使用 `login(Credentials)`，需要存储的 imei/cookie
- **凭据持久化**：`~/.openclaw/credentials/zalouser/` — 存储 imei、userAgent、language、cookie
- **多配置文件**：每个配置文件独立存储凭据
- **二维码超时**：3 分钟（180 秒）

这是一个**用户自身账号**渠道 — 代理以用户的 Zalo 身份发送消息。

## 消息类型

- 文本消息
- 图片/照片（附带宽高元数据）
- 语音消息
- 链接消息
- 附件消息
- 正在输入事件
- 表情回应：HEART、LIKE、HAHA、WOW、CRY、ANGRY、NONE
- 送达和已读确认

## 媒体处理

- **入站**：图片、视频、语音、附件
- **出站**：通过 `uploadAttachment()` 上传 Buffer 或文件路径
- **语音**：基于 TTL 的临时 URL（`voiceUrl`、`ttl`）
- **批量**：单次调用即可上传多个附件
- 本地根路径可配置：`mediaLocalRoots`

## 速率限制

未显式实现。监听器看门狗：30 秒检查间隔，最大间隔 35 秒。连接丢失时自动重试。

## 群组 / 私信支持

- **私信**：`ThreadType.User` (0) — threadId = userId
- **群组**：`ThreadType.Group` (1) — threadId = groupId
- **群组自动发现**：`autoDiscoverChannels` 标志
- 按群组配置：`allow`、`enabled`、`requireMention`、`tools`
- 群组上下文缓存（TTL 5 分钟，上限 500 条）

## 连接管理

基于监听器的 WebSocket 连接。状态包括：message、error、closed。看门狗监控连接间隔。关闭后自动重启。群组初始化时获取成员信息（每批 80 人）。

## 关键配置

```yaml
channels.zalouser:
  profile: null
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  historyLimit: 20
  groups:
    "group-123":
      allow: true
      enabled: true
      requireMention: true
      tools: { allow: [], deny: [] }
  messagePrefix: null
  responsePrefix: null
```

## 平台特性

- **凭据格式**：imei、userAgent、language、cookie（可 JSON 序列化）
- **群组成员获取**：每批最多 80 人
- **消息类型**：数字枚举
- **表情回应**：icon 字段（icon 对象或字符串）
- **基于配置文件的隔离**：每个配置文件独立的 API 实例
- **成员列表**：`currentMems[]`，包含 id、dName、zaloName、avatar
