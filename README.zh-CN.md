# clawnotes

关于 [OpenClaw](https://github.com/openclaw/openclaw) 代码库的技术笔记 — 一个开源的个人 AI 助手网关。

**[English](README.md)**

## 文档

**[docs.zh-CN/](docs.zh-CN/)** — 所有技术笔记，按子系统组织。

| 文档 | 涵盖内容 |
|------|----------|
| [系统流程](docs.zh-CN/system-flow.md) | 端到端消息生命周期图（Mermaid） |
| [概览](docs.zh-CN/) | 代码库结构、术语表、关键架构模式 |
| [Agents](docs.zh-CN/agents/) | 智能体配置、生命周期、工具、模型路由、会话/记忆、技能、沙箱、Pi 扩展 |
| [Channels](docs.zh-CN/channels/) | 20+ 消息平台集成 |
| [Gateway Channels](docs.zh-CN/gateway-channels.md) | 网关 ↔ 通道架构，机器人账户与用户账户模式 |
| [Gateway Internals](docs.zh-CN/gateway-internals.md) | WebSocket 服务器、通信协议、认证、连接管理 |
| [CLI & UI](docs.zh-CN/cli-ui.md) | CLI 命令、TUI、Web 控制界面、RPC API 接口 |
| [Content Processing](docs.zh-CN/content-processing.md) | 媒体处理管线、图片/音频/PDF、TTS/STT、Markdown 渲染 |
| [Auto-Reply](docs.zh-CN/auto-reply.md) | 消息排队、广播组、300+ 斜杠命令 |
| [Plugins](docs.zh-CN/plugins.md) | 插件发现、24 钩子系统、SDK |
| [ACP](docs.zh-CN/acp.md) | Agent Control Protocol，智能体间通信 |
| [Infrastructure](docs.zh-CN/infra.md) | 执行审批、出站消息、SSRF 防护、更新 |
| [Secrets & Security](docs.zh-CN/secrets-security.md) | 凭证管理、加密、提示词注入防护 |
| [Browser Automation](docs.zh-CN/browser-automation.md) | Playwright 集成、认证浏览 |

## 源码快照

**[openclaw-snapshots/](openclaw-snapshots/)** — 只读源码快照，供参考查阅。

| 快照 | 日期 |
|------|------|
| [20260312](openclaw-snapshots/20260312/) | 2026-03-12 |
