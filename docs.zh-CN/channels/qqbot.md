# QQ Bot

## 概述

QQ Bot 通过官方 QQ Bot API（WebSocket 网关）将 OpenClaw 连接至 QQ。状态：可下载插件。支持 C2C 私聊、群组 @消息及频道消息，支持富媒体（图片、语音、视频、文件）。不支持表情回应和线程回复。

## 库

官方 QQ Bot API（WebSocket）。无外部第三方 SDK。

## 安装

```bash
openclaw plugins install @openclaw/qqbot
```

## 认证

- **AppID + AppSecret**：从 [QQ 开放平台](https://q.qq.com/) 获取
- **来源**：配置项 `channels.qqbot.appId` + `channels.qqbot.clientSecret`，环境变量 `QQBOT_APP_ID` + `QQBOT_CLIENT_SECRET`，文件 `clientSecretFile`
- AppSecret 不在平台以明文存储——创建后立即保存

## 快速设置

```bash
# 在 QQ 开放平台（q.qq.com）创建 Bot，然后：
openclaw channels add --channel qqbot --token "AppID:AppSecret"
openclaw gateway restart
```

## 最小配置

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: "YOUR_APP_SECRET",
    },
  },
}
```

SecretRef 形式：

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: { source: "env", provider: "default", id: "QQBOT_CLIENT_SECRET" },
    },
  },
}
```

## 多账号配置

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "111111111",
      clientSecret: "secret-of-bot-1",
      accounts: {
        bot2: {
          enabled: true,
          appId: "222222222",
          clientSecret: "secret-of-bot-2",
        },
      },
    },
  },
}
```

每个账号建立独立的 WebSocket 连接，Token 缓存按 `appId` 隔离。

## 消息类型

- **入站**：文字、图片、语音、视频、文件、自定义表情
- **出站**：文字、图片、文件、音频、视频

不支持表情回应和线程回复。

## 群聊

群聊使用 QQ 群 OpenID。将 Bot 加入群组后，用 @提及或配置免提及模式：

```json5
{
  channels: {
    qqbot: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["member_openid"],
      groups: {
        "*": {
          requireMention: true,
          historyLimit: 50,
          tools: { deny: ["exec", "read", "write"] },
        },
        GROUP_OPENID: {
          name: "发布群",
          requireMention: false,
          ignoreOtherMentions: true,
          historyLimit: 20,
          prompt: "回复简短、专注操作。",
        },
      },
    },
  },
}
```

群组配置项：`requireMention`（默认 `true`）、`ignoreOtherMentions`、`historyLimit`、`tools`、`toolsBySender`、`name`、`prompt`。

旧版 `toolPolicy` 条目已废弃——运行 `openclaw doctor --fix` 迁移。

## 语音（STT / TTS）

双层配置，优先级回退：

| 配置项 | 插件专属 | 框架兜底 |
|--------|---------|---------|
| STT | `channels.qqbot.stt` | `tools.media.audio.models[0]` |
| TTS | `channels.qqbot.tts` / `channels.qqbot.accounts.<id>.tts` | `messages.tts` |

## 消息目标格式

| 格式 | 描述 |
|------|------|
| `qqbot:c2c:OPENID` | 私聊（C2C） |
| `qqbot:group:GROUP_OPENID` | 群聊 |
| `qqbot:channel:CHANNEL_ID` | 频道 |

每个 Bot 有独立的用户 OpenID 集合——Bot A 收到的 OpenID 不能用于通过 Bot B 发送消息。

## 内置斜杠命令

| 命令 | 描述 |
|------|------|
| `/bot-ping` | 延迟测试 |
| `/bot-version` | 显示 OpenClaw 版本 |
| `/bot-help` | 列出所有命令 |
| `/bot-me` | 显示发送者 QQ OpenID（用于白名单配置） |
| `/bot-upgrade` | 显示升级指南链接 |
| `/bot-logs` | 将最近的 Gateway 日志导出为文件 |
| `/bot-approve` | 批准待处理的 QQ Bot 操作 |

管理命令（`/bot-me`、`/bot-upgrade`、`/bot-logs`、`/bot-approve`）仅限私聊，且需要发送者 openid 在明确的非通配符 `allowFrom` 列表中。

## 速率限制

无显式实现，依赖 QQ API 原生限制。入站队列按 Peer 管理，群组 Peer 队列上限更大。

## 平台特性

- 每个 Bot 有独立的用户 OpenID 集合，不可跨 Bot 共用
- 群聊使用 OpenID，不是手机号或显示名称
- `QQBOT_APP_ID` 环境变量仅对默认账号生效
- `--token-file` CLI 参数仅设置 AppSecret；AppID 需单独配置
- 主动发送消息可能被 QQ 拦截（若用户近期未互动）

## 故障排查

- **Bot 未响应**：凭证未配置或 Gateway 未启动
- **无法收到入站消息**：检查 `appId` 和 `clientSecret`；确认 Bot 在 QQ 开放平台上已启用
- **反复自回复**：OpenClaw 记录出站 ref 索引并忽略匹配的入站事件（回声防护）
- **语音无法转录**：确认 STT 已配置且 Provider 可访问
