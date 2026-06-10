# 元宝（Yuanbao）

## 概述

腾讯元宝是腾讯的 AI 助手平台。OpenClaw 频道插件通过 WebSocket 将元宝 Bot 接入 OpenClaw，支持用户私聊和群聊。状态：生产可用。需要 OpenClaw 2026.4.10 或更高版本。

## 库

与腾讯元宝平台建立 WebSocket 连接。内置捆绑插件，无需单独安装。

## 认证

- **App Key + App Secret**：从元宝 App 获取（在应用设置中创建机器人）
- **Token 格式**：`appKey:appSecret`（冒号分隔）
- 配置项：`channels.yuanbao.accounts.<id>.appKey` + `channels.yuanbao.accounts.<id>.appSecret`
- 或通过 `channels.yuanbao.accounts.<id>.token` 使用预签名 Token

## 快速设置

```bash
openclaw channels add --channel yuanbao --token "appKey:appSecret"
openclaw gateway restart
```

交互式向导：

```bash
openclaw channels login --channel yuanbao
```

## 消息类型

### 接收
- 文字、图片、文件、音频/语音、视频、表情/自定义表情、自定义元素（链接卡片等）

### 发送
- 文字（支持 Markdown）、图片、文件、音频、视频、表情
- 引用回复（`replyToMode`）：`"off"`、`"first"`（默认）、`"all"`
- 不支持线程回复（平台不支持）

## 访问控制

### 私聊

`channels.yuanbao.dm.policy`：
- `"pairing"` — 未知用户收到配对码；通过 CLI 批准
- `"allowlist"` — 只有 `allowFrom` 中的用户可以对话
- `"open"`（默认）— 允许所有用户
- `"disabled"` — 禁用所有私聊

```bash
openclaw pairing list yuanbao
openclaw pairing approve yuanbao <CODE>
```

### 群聊

`channels.yuanbao.requireMention`（默认：`true`）。回复 Bot 消息视为隐式 @提及。

## 速率限制 / 消息限制

- `maxChars`：单条消息最大字符数（默认：3000）
- `mediaMaxMb`：媒体上传/下载限制（默认：20 MB）
- `overflowPolicy`：超限处理策略——`"split"`（默认）或 `"stop"`

## 连接管理

仅支持 WebSocket。不支持长轮询或 Webhook 模式。

## 关键配置

```yaml
channels.yuanbao:
  enabled: true
  defaultAccount: "default"
  dm:
    policy: "open"
    allowFrom: []
  requireMention: true
  outboundQueueStrategy: "merge-text"   # 或 "immediate"
  minChars: 2800
  maxChars: 3000
  idleMs: 5000
  mediaMaxMb: 20
  historyLimit: 100
  disableBlockStreaming: false
  replyToMode: "first"                  # "off" | "first" | "all"
  markdownHintEnabled: true
  fallbackReply: "暂时无法解答，你可以换个问题问问我哦"
  debugBotIds: []
```

## 多账号

```json5
{
  channels: {
    yuanbao: {
      defaultAccount: "main",
      accounts: {
        main: {
          appKey: "key_xxx",
          appSecret: "secret_xxx",
          name: "主 Bot",
        },
        backup: {
          appKey: "key_yyy",
          appSecret: "secret_yyy",
          name: "备用 Bot",
          enabled: false,
        },
      },
    },
  },
}
```

## 多智能体路由

```json5
{
  bindings: [
    {
      agentId: "agent-a",
      match: {
        channel: "yuanbao",
        peer: { kind: "direct", id: "user_xxx" },
      },
    },
    {
      agentId: "agent-b",
      match: {
        channel: "yuanbao",
        peer: { kind: "group", id: "group_zzz" },
      },
    },
  ],
}
```

## 内置命令

| 命令 | 描述 |
|------|------|
| `/help` | 显示可用命令 |
| `/status` | 显示 Bot 状态 |
| `/new` | 开始新会话 |
| `/stop` | 停止当前运行 |
| `/restart` | 重启 OpenClaw |
| `/compact` | 压缩会话上下文 |

元宝支持原生斜杠命令菜单；Gateway 启动时命令会自动同步至平台。

## 平台特性

- 群聊历史上下文：`historyLimit`（默认 100）条非提及群消息会作为下次被提及时的上下文
- 流式输出：默认启用块级流式输出（`disableBlockStreaming: false`）；设为 `true` 则一次性发送完整回复
- Markdown 提示注入：默认启用，防止 AI 将整个回复包裹在代码块中
- `outboundQueueStrategy: "merge-text"` 会缓冲输出直到达到 `minChars` 或 `idleMs` 超时；`"immediate"` 则逐块即时发送

## 故障排查

- **Bot 在群聊中不响应**：确认 Bot 已加入群组；确认已 @提及 Bot（默认必须）
- **Bot 收不到消息**：检查 `appKey` 和 `appSecret`；确认 Gateway 正在运行；查看日志 `openclaw logs --follow`
- **Bot 发送空回复或兜底回复**：检查模型是否返回有效内容；通过 `channels.yuanbao.fallbackReply` 自定义兜底文字
- **App Secret 泄露**：在元宝 App 重置 App Secret，更新配置，重启 Gateway
