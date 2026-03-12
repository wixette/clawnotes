# IRC

## 库

**自定义 RFC 1459 实现**，使用 Node.js 的 `net`（TCP）和 `tls`（TLS/SSL）模块。无外部 IRC 库 — 手动构建以实现精细控制。内置 NickServ IDENTIFY/REGISTER 支持。

## 认证

- **服务器密码**：可选，按连接设置（用于密码保护的服务器）
- **NickServ**：三种模式：禁用、仅 IDENTIFY、REGISTER+IDENTIFY。服务名称可配置（默认 "NickServ"）。密码来源：环境变量 `IRC_PASSWORD` → passwordFile → 配置。
- **连接**：连接时发送 Nick + username + realname，然后是服务器密码，再是 NickServ 命令

## 消息类型

仅文本。私聊消息（PRIVMSG）发送给用户或频道。自定义 `[reply:messageId]` 后缀标记（OpenClaw 特有，非原生 IRC）。

**不支持**：图片、视频、音频、表情回应、帖子、富文本格式。控制字符（0x00–0x1F、0x7F）被剥离以防止格式攻击。Markdown 表格转换为纯文本。

文本分块限制：350 字符（可配置），智能换行分割。

## 媒体处理

无。媒体 URL 以纯文本链接形式包含在消息中。不自动下载媒体 URL。

## 速率限制

无显式限制。消息分块（最大 350 字符）按顺序发送。连接超时：15 秒。

## 频道 / 私聊支持

- **频道**：以 `#` 或 `&` 开头的名称
- **私聊**：向昵称发送的直接消息
- **私聊策略**：`"open"` | `"allowlist"` | `"pairing"` | `"disabled"`
- **群组策略**：`"open"` | `"allowlist"` | `"disabled"`

**白名单匹配**（优先级顺序）：
1. `nick!user@host`（完整身份，推荐）
2. `nick!user`（不含主机）
3. `nick@host`（不含用户名）
4. `nick`（仅昵称 — 需要 `dangerouslyAllowNameMatching=true`）

昵称不区分大小写。按频道配置：`requireMention`、`tools`、`toolsBySender`（按昵称的工具访问权限）、`skills`、`systemPrompt`。

## 连接管理

每个账号一个持久 TCP/TLS 连接。启动时根据 `channels` 配置数组自动加入频道。通过 `QUIT` 优雅关闭（可选原因）。逐行 RFC 1459 解析，事件处理器：`onPrivmsg`、`onNotice`、`onError`、`onLine`。

无内置自动重连；依赖监控生命周期管理。

## 关键配置

```yaml
channels.irc.accounts.{accountId}:
  host: "irc.example.com"
  port: 6697
  tls: true
  nick: "mybot"
  username: "mybot"
  realname: "OpenClaw Bot"
  password: null
  nickserv:
    enabled: false
    service: "NickServ"
    password: null
    register: false
    registerEmail: null
  dmPolicy: "open"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  channels: ["#general"]
  mentionPatterns: []
  historyLimit: 20
  textChunkLimit: 350
  chunkMode: "length"
  dangerouslyAllowNameMatching: false
  groups:
    "#channel":
      requireMention: true
      tools: { allow: [], deny: [] }
      toolsBySender: {}
```

## 平台特性

- **昵称冲突**：自动回退昵称（添加 `_` 后缀），最多重试两次
- **控制字符过滤**：移除 IRC 颜色代码、粗体、下划线
- **无流式传输**：响应合并后以完整块发送
- **不区分大小写**：频道/昵称不区分大小写；配置保留原始大小写
- **回复约定**：自定义 `[reply:messageId]` 后缀 — OpenClaw 特有
- **NickServ 特性**：连接后立即发送 IDENTIFY（在 JOIN 之前）；REGISTER 需要邮箱
- **文本清理**：先解码字面转义序列（`\r`、`\n`、`\t`、`\xHH`、`\uHHHH`），再剥离控制字符
- **按昵称工具访问**：`toolsBySender` 允许在频道内设置按用户的工具策略
