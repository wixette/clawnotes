# 技能

## 什么是技能？

技能是一种结构化的、可发现的指令集，用于增强 Agent 的能力。与工具（可执行函数）不同，技能本质上是**文档制品**——带有 YAML frontmatter 的 Markdown 文件，被注入到 Agent 的系统提示词中，让模型了解如何使用它们。

技能可以选择通过 `command-dispatch: tool` 分发到工具，但它们本身不是工具。

## 技能格式

每个技能位于一个包含 `SKILL.md` 文件的目录中：

```markdown
---
name: nano-pdf
description: Edit PDFs with natural language
metadata:
  openclaw:
    emoji: "📄"
    requires: ["nano-pdf"]
    install:
      brew: nano-pdf
user-invocable: true
disable-model-invocation: false
command-dispatch: tool
command-tool: nano-pdf
---

## Usage

Use the `nano-pdf` CLI to edit PDF files...
```

### 关键 Frontmatter 字段

| 字段 | 用途 |
|------|------|
| `name` | 技能标识符 |
| `description` | 人类可读的描述 |
| `user-invocable` | 用户是否可通过聊天命令触发（如 `/nano-pdf`） |
| `disable-model-invocation` | 阻止模型引用此技能 |
| `command-dispatch` | 可选的 `"tool"` — 将斜杠命令直接映射到工具 |
| `command-tool` | 分发到哪个工具 |
| `metadata.openclaw` | OpenClaw 特定配置：表情符号、依赖项、安装说明 |

## 发现与加载

技能从多个来源发现，优先级由低到高：

| 来源 | 位置 | 备注 |
|------|------|------|
| 额外目录 | `config.skills.load.extraDirs` | 用户指定的外部路径 |
| 插件 | 插件清单（已启用的插件） | 动态加载 |
| 内置 | `<root>/skills` 或 `OPENCLAW_BUNDLED_SKILLS_DIR` | 随 OpenClaw 发布 |
| 托管 | `~/.openclaw/config/skills` | 管理员管理 |
| 个人 Agent | `~/.agents/skills` | 用户的个人技能库 |
| 项目 Agent | `<workspace>/.agents/skills` | 项目特定 |
| 工作区 | `<workspace>/skills` | 项目级覆盖（最高优先级） |

技能名称冲突时，高优先级来源覆盖低优先级来源。

插件技能在检查插件启用状态、ACP 路由规则和内存槽位决策后加载。

## 技能的使用方式

技能**不会被直接执行**——它们被集成到系统提示词中：

1. `buildWorkspaceSkillsPrompt()` 将符合条件的技能格式化为 Markdown 块
2. 该块被注入到 Agent 的系统提示词中
3. 模型读取技能描述并决定如何使用
4. 标记为 `user-invocable: true` 的技能会生成斜杠命令（如 `/nano-pdf`）
5. 可选的 `command-dispatch: tool` 将命令直接映射到工具调用

### 技能过滤

- Agent 级别：`agents.list[].skills` — 技能名称白名单（未定义 = 全部）
- 提示词中最大技能数：`skills.limits.maxInPrompt`
- 最大字符数：`skills.limits.maxChars`
- 内置白名单：`skills.allowBundled`（限制加载哪些内置技能）

## 配置

```yaml
skills:
  allowBundled: ["nano-pdf", "coding-agent"]  # undefined = all
  install:
    preferBrew: true
    nodeManager: "pnpm"
  limits:
    maxCandidatesPerRoot: 100
    maxLoadedPerSource: 50
    maxInPrompt: 30
    maxChars: 50000
  entries:
    nano-pdf:
      enabled: true
      env:
        API_KEY: "..."
```

## 内置技能目录（58 个技能）

所有内置技能位于 `skills/*/SKILL.md`（核心）或 `extensions/*/skills/*/SKILL.md`（扩展）。大多数封装了现有 CLI——SKILL.md 教会模型如何使用该 CLI，`metadata.openclaw.install` 声明安装方式。

### 效率与笔记

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `apple-notes` | `memo` | 创建、查看、编辑、删除和搜索 Apple Notes。支持文件夹和富文本。仅 macOS。 |
| `apple-reminders` | `remindctl` | 管理 Apple Reminders 列表和任务——创建、完成、删除、按日期/列表查询。仅 macOS。 |
| `bear-notes` | `grizzly` | 在 Bear 应用中创建和管理笔记。支持标签、Markdown、搜索和归档。仅 macOS。 |
| `obsidian` | `obsidian-cli` | 在 Obsidian 知识库中读取、创建、搜索和链接笔记。处理 frontmatter 和 wiki 链接。 |
| `notion` | Notion REST API | 页面、数据库和块的 CRUD 操作。使用 API Token 认证（`NOTION_TOKEN`）。无 CLI 二进制文件——直接 HTTP 调用。 |
| `things-mac` | Things 3 URL scheme | Things 3 中的任务管理——项目、区域、标签、截止日期、清单。仅 macOS。 |
| `trello` | Trello REST API | 看板、列表、卡片、标签、成员。API Key + Token 认证。 |
| `canvas` | （内置工具） | 在已连接的 OpenClaw 显示节点上渲染 HTML/CSS/JS 内容。命令分发到 `canvas` 工具。 |

### 通信与消息

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `bluebubbles` | BlueBubbles API | 通过 BlueBubbles 服务器发送 iMessage。需要运行中的 BlueBubbles 实例和 API Key。 |
| `discord` | （message 工具） | Discord 特定操作：回应、置顶、创建话题、消息格式化。分发到 message 工具。 |
| `imsg` | `imsg` | 通过 Messages.app CLI 发送/接收 iMessage 和 SMS。读取对话、发送给联系人。仅 macOS。 |
| `slack` | （message 工具） | Slack 操作：回应、置顶、频道主题、话题回复。分发到 message 工具。 |
| `wacli` | `wacli` | WhatsApp 消息——发送消息、读取聊天记录、列出联系人/群组。需要已链接的设备。 |
| `xurl` | `xurl` | X（Twitter）API CLI——发推、读时间线、发私信、搜索。OAuth Token 认证。 |
| `voice-call` | （内置工具） | 通过 Twilio、Telnyx 或 Plivo 拨打和接听电话。分发到 voice-call 工具。 |

### 开发与编程

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `coding-agent` | 多种 | 将任务委派给外部编程 Agent：Codex CLI、Claude Code、Pi、OpenCode。在工作区上下文中生成子进程。支持并行委派给多个 Agent。 |
| `github` | `gh` | 完整的 GitHub 工作流：创建/审查 PR、管理 Issue、检查 CI 状态、浏览仓库、发布版本。封装 GitHub CLI。 |
| `gh-issues` | `gh` + 子 Agent | 通过为每个 Issue 生成并行子 Agent 自动修复 GitHub Issue。每个 Agent 获取 Issue 上下文，创建修复分支并开启 PR。 |
| `oracle` | （内置） | 将提示词与指定文件打包为单一长上下文载荷进行分析。适用于无需工具调用的跨文件推理。 |
| `skill-creator` | （内置） | 创建、编辑和改进 SKILL.md 文件。了解技能格式规范并校验 frontmatter。 |

### 文件、文档与媒体

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `nano-pdf` | `nano-pdf` | 用自然语言编辑 PDF——合并、拆分、旋转、添加/删除页面、填写表单、提取文本。通过 brew 安装。 |
| `video-frames` | `ffmpeg` | 按时间戳或间隔提取帧，创建片段，从视频文件生成缩略图。 |
| `camsnap` | RTSP/ONVIF | 从网络安防摄像头捕获帧或短视频片段。支持 RTSP 流和 ONVIF 发现。 |

### 音频与语音

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `openai-whisper` | `whisper` | 使用 OpenAI 的 Whisper 模型进行本地语音转文本。完全离线，无需 API Key。通过 `uv` 安装。 |
| `openai-whisper-api` | OpenAI API | 通过 OpenAI Whisper API 进行云端语音转文本。比本地更快，需要 `OPENAI_API_KEY`。 |
| `sag` | `sag` | 通过 ElevenLabs API 进行文字转语音，带本地音频播放。多种语音，流式输出。 |
| `sherpa-onnx-tts` | `sherpa-onnx` | 本地离线文字转语音。无需 API Key，本地运行 ONNX 模型。通过 Go 安装。 |
| `songsee` | `songsee` | 从音频文件生成频谱图（频率可视化图表）。适用于音频分析。 |

### AI 与图像生成

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `gemini` | `gemini` | 对 Google Gemini 模型进行一次性查询。适用于快速获取第二意见或利用 Gemini 特有能力。 |
| `nano-banana-pro` | Gemini 3 Pro API | 使用 Google 的 Gemini 3 Pro 模型生成图像。返回图像 URL。 |
| `openai-image-gen` | OpenAI Images API | 通过 DALL-E/GPT-Image 批量生成图像。支持尺寸、风格和质量参数。 |

### 智能家居与硬件

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `blucli` | `blucli` | 控制 Bluesound/NAD 音频播放器——播放、暂停、音量、队列、预设、分组。 |
| `eightctl` | `eightctl` | 控制 Eight Sleep 智能床垫——温度、计划、闹钟、睡眠追踪数据。 |
| `openhue` | `openhue` | Philips Hue 灯光控制——开/关、亮度、颜色、场景、房间、计划。自动发现网桥。 |
| `sonoscli` | `sonoscli` | Sonos 音箱控制——播放、音量、分组、收藏、队列管理。 |
| `spotify-player` | `spogo` / `spotify_player` | 终端 Spotify——播放、暂停、跳过、搜索、播放列表、队列。需要 Spotify Premium。 |

### 实用工具

| 技能 | CLI | 功能描述 |
|------|-----|---------|
| `1password` | `op` | 访问 1Password 保管库——读取密钥、列出项目、创建/编辑条目。使用 1Password CLI 和生物识别解锁。 |
| `blogwatcher` | `blogwatcher` | 监控博客和 RSS/Atom 订阅源的新文章。可配置检查间隔，内容摘要。 |
| `clawhub` | `clawhub` | 从 ClawHub 注册表（技能市场）发现、安装和发布技能。 |
| `gifgrep` | `gifgrep` | 从 Tenor 和 Giphy 搜索 GIF。提供 TUI 选择器挑选合适的 GIF。 |
| `gog` | `gog` | Google Workspace CLI——Gmail、Calendar、Drive、Docs、Sheets、Contacts。OAuth 认证。广泛的 Workspace 访问。 |
| `goplaces` | `goplaces` | Google Places API 查询——查找商家、获取详情、评价、营业时间、路线。 |
| `healthcheck` | （内置） | 主机安全审计——检查防火墙、磁盘加密、开放端口、软件更新、SSH 配置。 |
| `himalaya` | `himalaya` | IMAP/SMTP 邮件客户端——阅读、发送、搜索、管理文件夹。支持多账户。 |
| `mcporter` | `mcporter` | 管理 MCP（Model Context Protocol，模型上下文协议）服务器——安装、配置、启动/停止、列出可用服务器。 |
| `model-usage` | （内置） | 显示来自 CodexBar 的模型 Token 用量和费用摘要。跟踪跨 Provider 的支出。 |
| `ordercli` | `ordercli` | 追踪 Foodora/Deliveroo 的外卖订单——订单状态、预计送达时间、历史记录。 |
| `peekaboo` | `peekaboo` | macOS UI 自动化——点击按钮、读取屏幕内容、通过辅助功能 API 与任何应用交互。仅 macOS。 |
| `session-logs` | （内置） | 搜索和分析 Agent 会话记录——查找过去的对话、提取决策、调试问题。 |
| `summarize` | （内置） | 摘要 URL（网页）、本地文件或 YouTube 视频。提取关键要点为简洁摘要。 |
| `tmux` | `tmux` | 远程控制 tmux 会话——创建、附加、发送按键、捕获面板。用于管理长时间运行的进程。 |
| `weather` | `wttr.in` | 任意地点的当前天气和多日预报。使用 wttr.in API（无需 Key）。 |

### 扩展技能

这些随 OpenClaw 扩展（插件）发布，不在核心技能目录中。

| 技能 | 扩展 | 功能描述 |
|------|------|---------|
| `feishu-doc` | Feishu | 读写飞书/Lark 文档，支持表格、图片和富文本格式。 |
| `feishu-drive` | Feishu | 云存储文件管理——在飞书云盘中上传、下载、列出、移动、搜索文件。 |
| `feishu-perm` | Feishu | 管理飞书工作区中的文档权限和协作者。 |
| `feishu-wiki` | Feishu | 浏览和编辑飞书知识库（Wiki）——空间、节点、内容。 |
| `prose` | open-prose | OpenProse VM 用于多 Agent 写作工作流——带审批阶段的协作写作。 |
| `lobster` | lobster | 带人工审批检查点的多步骤 Agent 工作流。 |
| `diffs` | diffs | 生成带查看器 URL 和文件制品的真实 diff。比纯文本 diff 更丰富。 |
| `acp-router` | acp-router | 将 ACP（Agent Communication Protocol，Agent 通信协议）请求路由到 Pi、Claude Code、Codex、OpenCode 或 Gemini CLI 后端。 |

### 安装方式

技能在 `metadata.openclaw.install` 中声明安装依赖：

| 方式 | 示例 | 备注 |
|------|------|------|
| `brew` | `nano-pdf` | Homebrew formula |
| `brew-cask` | （macOS 应用） | Homebrew Cask |
| `go` | `sherpa-onnx-tts` | 从模块路径 `go install` |
| `npm` / `node` | （Node 包） | 通过配置的 `nodeManager`（npm/pnpm/yarn） |
| `uv` | `openai-whisper` | 通过 uv 安装 Python 包 |
| `download` | （二进制发布） | 直接下载 + 解压 |

技能可以通过 `metadata.openclaw.os` 限制到特定操作系统（例如 `["darwin"]` 表示仅 macOS）。

## 技能 vs 工具

| 方面 | 技能 | 工具 |
|------|------|------|
| 本质 | 文档/指令 | 可执行函数 |
| 执行方式 | 模型解读并遵循 | 直接函数调用 |
| 注册方式 | 从目录发现 SKILL.md 文件 | 代码中的工厂函数 |
| 提示词注入 | 格式化后加入系统提示词 | Schema 列在工具目录中 |
| 用户调用 | 斜杠命令（可选） | 通过模型工具调用 |
| 可分发到工具 | 是（通过 `command-dispatch: tool`） | 不适用 |

## 沙箱同步

当 `workspaceAccess !== "rw"` 时，技能在启动时会被**复制到沙箱工作区**（而非挂载），使模型即使在隔离容器中也能访问技能定义。
