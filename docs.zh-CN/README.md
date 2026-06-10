# OpenClaw 源代码概览

OpenClaw 代码库的结构指南。OpenClaw 是一个个人 AI 助手网关，负责在消息通道与 AI 模型提供商之间路由消息，并提供 macOS、iOS 和 Android 配套应用。

另请参阅：**[系统流程](system-flow.md)** — 端到端消息生命周期图。

本概览基于 **20260605 快照**。相比 20260405 的主要新增内容：Packages monorepo 拆分（从 `src/` 提取出 22 个独立包）、新消息通道（QQ Bot、SMS、微信、元宝、ClickClack）、新增 LLM 提供商（Cerebras、DeepInfra、LM Studio、Novita）、配置格式迁移至 `openclaw.json`。

## 核心运行时（[`src/`](../openclaw-snapshots/20260605/src/)）

网关是一个 Node.js 22.19+ TypeScript（ESM）进程（推荐使用 Node 24）。入口文件：[`src/entry.ts`](../openclaw-snapshots/20260605/src/entry.ts) → [`src/cli/program/build-program.ts`](../openclaw-snapshots/20260605/src/cli/program/build-program.ts)（Commander.js CLI）。

### Agents（智能体）（[`src/agents/`](../openclaw-snapshots/20260605/src/agents/)）— 最大的子系统

AI 执行引擎。管理智能体实例、模型路由、工具/技能执行、沙箱隔离和会话上下文。子模块：

- [`tools/`](../openclaw-snapshots/20260605/src/agents/tools/) — 内置工具定义和执行策略
- [`pi-extensions/`](../openclaw-snapshots/20260605/src/agents/pi-extensions/) — Pi（助手框架）扩展点
- [`pi-embedded-runner/`](../openclaw-snapshots/20260605/src/agents/pi-embedded-runner/) — 嵌入式智能体运行器
- [`sandbox/`](../openclaw-snapshots/20260605/src/agents/sandbox/) — 不可信代码的执行沙箱
- [`schema/`](../openclaw-snapshots/20260605/src/agents/schema/) — 智能体配置模式
- [`skills/`](../openclaw-snapshots/20260605/src/agents/skills/) — 内置技能定义（新技能发布到 ClawHub）

### Gateway（网关）（[`src/gateway/`](../openclaw-snapshots/20260605/src/gateway/)）

WebSocket 协议中心。处理所有客户端连接（应用、Web UI、CLI）、身份验证、速率限制和消息分发。关键文件：[`server.impl.ts`](../openclaw-snapshots/20260605/src/gateway/server.impl.ts)。

- [`server/`](../openclaw-snapshots/20260605/src/gateway/server/) — WebSocket 服务器生命周期
- [`protocol/`](../openclaw-snapshots/20260605/src/gateway/protocol/) — 通信协议模式与验证
- [`server-methods/`](../openclaw-snapshots/20260605/src/gateway/server-methods/) — RPC 方法处理器

### Channel（消息通道）（[`src/channels/`](../openclaw-snapshots/20260605/src/channels/)）

对消息平台的统一抽象。每个内置通道在 `src/` 下有独立目录：

- [`src/telegram/`](../openclaw-snapshots/20260605/src/telegram/)、[`src/discord/`](../openclaw-snapshots/20260605/src/discord/)、[`src/slack/`](../openclaw-snapshots/20260605/src/slack/)、[`src/signal/`](../openclaw-snapshots/20260605/src/signal/)、[`src/imessage/`](../openclaw-snapshots/20260605/src/imessage/)、[`src/web/`](../openclaw-snapshots/20260605/src/web/)（WhatsApp）、[`src/line/`](../openclaw-snapshots/20260605/src/line/)
- [`src/channels/`](../openclaw-snapshots/20260605/src/channels/) — 共享传输层、白名单/黑名单过滤、通道插件接口
- [`src/routing/`](../openclaw-snapshots/20260605/src/routing/) — 账户解析、会话密钥派生、通道与智能体之间的消息路由

### Provider（模型提供商）（[`src/providers/`](../openclaw-snapshots/20260605/src/providers/)）

AI 模型提供商集成（Anthropic、OpenAI、Google、DeepSeek 等）。通过统一接口进行抽象，使智能体与具体模型无关。

### 配置与状态

- [`src/config/`](../openclaw-snapshots/20260605/src/config/) — 配置文件加载、验证、通道能力、认证模式。配置文件位于 `~/.openclaw/openclaw.json`（JSON5 格式）
- [`src/sessions/`](../openclaw-snapshots/20260605/src/sessions/) — 会话状态与生命周期
- [`src/memory/`](../openclaw-snapshots/20260605/src/memory/) — 基于 Embedding 的检索、上下文持久化（LanceDB 后端）
- [`src/context-engine/`](../openclaw-snapshots/20260605/src/context-engine/) — 智能体提示词的上下文检索与增强
- [`src/model-catalog/`](../openclaw-snapshots/20260605/src/model-catalog/) — Provider/模型能力注册表；驱动模型选择 UI 和路由决策
- [`src/provider-runtime/`](../openclaw-snapshots/20260605/src/provider-runtime/) — Provider 运行时抽象层（认证、凭证解析、模型路由）

### 内容处理

- [`src/media/`](../openclaw-snapshots/20260605/src/media/) — 文件类型检测、图片/文档处理
- [`src/media-understanding/`](../openclaw-snapshots/20260605/src/media-understanding/) — 视觉/图像分析
- [`src/markdown/`](../openclaw-snapshots/20260605/src/markdown/) — HTML/Markdown 转换
- [`src/link-understanding/`](../openclaw-snapshots/20260605/src/link-understanding/) — URL 元数据提取

### CLI 与 UI

- [`src/cli/`](../openclaw-snapshots/20260605/src/cli/) — 命令解析、交互式提示、进度指示器
- [`src/commands/`](../openclaw-snapshots/20260605/src/commands/) — CLI 命令实现（智能体、通道、引导设置、状态、配置）
- [`src/tui/`](../openclaw-snapshots/20260605/src/tui/) — 终端 UI
- [`src/terminal/`](../openclaw-snapshots/20260605/src/terminal/) — 表格渲染、ANSI 安全换行、配色方案

### 任务与流程（[`src/tasks/`](../openclaw-snapshots/20260605/src/tasks/)）

持久化任务/流程编排系统。追踪跨对话轮次的异步工作（子 Agent 运行、后台生成任务、ACP 流程），以 SQLite 为状态后端。详见 [tasks.md](tasks.md)。

- `TaskRegistry` — 生命周期管理：queued → running → succeeded/failed/cancelled
- `TaskFlowRegistry` — 带阻塞依赖和版本控制的流程生命周期
- 投递运行时：根据通知策略将状态更新推送到消息频道
- 插件访问接口：`PluginRuntimeTasks`、`BoundTaskRunsRuntime`、`BoundTaskFlowsRuntime`

### MCP（[`src/mcp/`](../openclaw-snapshots/20260605/src/mcp/)）

Model Context Protocol 服务器支持。详见 [mcp.md](mcp.md)。

- 向外部 MCP 客户端（如 Claude Code）暴露 OpenClaw 工具（记忆、频道）
- 支持 stdio 和 HTTP（SSE / streamable-http）传输
- `channel-bridge.ts` — Claude ↔ OpenClaw 双向消息路由
- 配置：`~/.openclaw/openclaw.json` 中的 `mcpServers` 映射

### 媒体生成

统一生成 API，采用可插拔 Provider，均作为 Agent 工具暴露：

| 目录 | 工具 | Provider（通过扩展） |
|------|------|---------------------|
| [`src/image-generation/`](../openclaw-snapshots/20260605/src/image-generation/) | `image_generate` | OpenAI DALL-E、xAI、Fal、ComfyUI |
| [`src/video-generation/`](../openclaw-snapshots/20260605/src/video-generation/) | `video_generate` | Runway、Alibaba Wan、Google、Haiper |
| [`src/music-generation/`](../openclaw-snapshots/20260605/src/music-generation/) | `music_generate` | Google Lyria、MiniMax、Udio、ComfyUI |

三者均遵循相同模式：Provider 注册表 → 能力检查 → 生成请求（失败时回退）。支持生成和编辑（图像）模式，提供分辨率/宽高比/时长控制。

### Web 工具（[`src/web-fetch/`](../openclaw-snapshots/20260605/src/web-fetch/)、[`src/web-search/`](../openclaw-snapshots/20260605/src/web-search/)）

基于 Provider 路由的 Web 访问工具：

- `web_fetch` — curl/wget/native fetch，按 Provider 进行凭证验证
- `web_search` — Brave（优先）、DuckDuckGo、Exa、Perplexity、Tavily、Searxng、Gemini、Grok、Kimi

### 实时能力

| 目录 | 用途 |
|------|------|
| [`src/realtime-voice/`](../openclaw-snapshots/20260605/src/realtime-voice/) | 双向语音对话（ElevenLabs 等）— 音频流、工具调用事件、标记同步的 Provider 接口 |
| [`src/realtime-transcription/`](../openclaw-snapshots/20260605/src/realtime-transcription/) | 流式语音转文字 — 部分/最终转录回调、语音检测 |

### 其他重要子系统

| 目录 | 用途 |
|------|------|
| [`src/acp/`](../openclaw-snapshots/20260605/src/acp/) | Agent Control Protocol — 智能体间通信 |
| [`src/llm/`](../openclaw-snapshots/20260605/src/llm/) | LLM 工具与模型辅助（从 providers 子系统提取；由智能体和实时路径共享） |
| [`src/plugins/`](../openclaw-snapshots/20260605/src/plugins/) | 插件发现、加载、钩子系统 |
| [`src/plugin-sdk/`](../openclaw-snapshots/20260605/src/plugin-sdk/) | 面向扩展开发者的公共 API（300+ 导出项） |
| [`src/flows/`](../openclaw-snapshots/20260605/src/flows/) | 声明式 UI 流程贡献，用于引导向导（频道设置、Provider 选择器、模型选择器、健康检查） |
| [`src/interactive/`](../openclaw-snapshots/20260605/src/interactive/) | 频道消息的交互式 UI 元素（按钮、下拉菜单） |
| [`src/bindings/`](../openclaw-snapshots/20260605/src/bindings/) | 会话绑定记录 — 跨频道的对话到会话关联 |
| [`src/memory-host-sdk/`](../openclaw-snapshots/20260605/src/memory-host-sdk/) | 记忆管理 SDK：Embedding（Voyage、Mistral、Bedrock、Ollama、Gemini）、向量搜索、Dreaming（轻度/深度/REM 整合） |
| [`src/bootstrap/`](../openclaw-snapshots/20260605/src/bootstrap/) | Node.js 启动：TLS 环境设置、系统 CA 证书检测 |
| [`src/pairing/`](../openclaw-snapshots/20260605/src/pairing/) | 设备配对流程 |
| [`src/canvas-host/`](../openclaw-snapshots/20260605/src/canvas-host/) | A2UI — 助手渲染的实时画布 |
| [`src/browser/`](../openclaw-snapshots/20260605/src/browser/) | 浏览器自动化 |
| [`src/node-host/`](../openclaw-snapshots/20260605/src/node-host/) | 沙箱化 Node.js 执行环境 |
| [`src/tts/`](../openclaw-snapshots/20260605/src/tts/) | 文字转语音 |
| [`src/auto-reply/`](../openclaw-snapshots/20260605/src/auto-reply/) | 离线/批量回复、广播组 |
| [`src/hooks/`](../openclaw-snapshots/20260605/src/hooks/) | 插件钩子定义 |
| [`src/security/`](../openclaw-snapshots/20260605/src/security/) | 安全工具 |
| [`src/secrets/`](../openclaw-snapshots/20260605/src/secrets/) | 凭证管理 |
| [`src/i18n/`](../openclaw-snapshots/20260605/src/i18n/) | 国际化 |
| [`src/logging/`](../openclaw-snapshots/20260605/src/logging/) | 结构化日志 |
| [`src/infra/`](../openclaw-snapshots/20260605/src/infra/) | 端口管理、网络、进程生命周期 |
| [`src/talk/`](../openclaw-snapshots/20260605/src/talk/) | 对话管理工具 |
| [`src/trajectory/`](../openclaw-snapshots/20260605/src/trajectory/) | 智能体轨迹与运行追踪 |
| [`src/transcripts/`](../openclaw-snapshots/20260605/src/transcripts/) | 对话记录存储与管理（JSONL、SQLite 后端） |

## 扩展（[`extensions/`](../openclaw-snapshots/20260605/extensions/)）

通道与功能插件，每个都是一个 pnpm 工作区包，命名为 `@openclaw/<name>`。模式：

```json
{
  "name": "@openclaw/slack",
  "version": "2026.3.11",
  "type": "module",
  "openclaw": { "extensions": ["./index.ts"] }
}
```

单一 `index.ts` 入口文件，运行时动态加载。运行时依赖放在 `dependencies` 中；核心 `openclaw` 包放在 `peerDependencies` 中（通过 jiti 别名解析）。

扩展目录现包含约 136 个包（相比 20260405 新增 37 个）。AI 模型 Provider 以扩展形式捆绑，而非内嵌在 `src/providers/`。

**消息类扩展：** slack、discord、telegram、msteams、signal、whatsapp、imessage、irc、matrix、mattermost、googlechat、synology-chat、feishu、line、nextcloud-talk、zalo、zalouser、tlon、nostr、twitch、qqbot、sms、clickclack、yuanbao

**功能类扩展：** voice-call、talk-voice、phone-control、memory-core、memory-lancedb、copilot-proxy、llm-task、acpx、device-pair、diagnostics-otel、diffs、open-prose、thread-ownership、lobster、canvas、workboard

**AI Provider 扩展：** anthropic、openai、google、amazon-bedrock、amazon-bedrock-mantle、microsoft、microsoft-foundry、mistral、groq、fireworks、together、deepseek、qwen、alibaba、byteplus、moonshot、minimax、stepfun、venice、xai、ollama、litellm、sglang、openrouter、vllm、perplexity、huggingface、deepgram、elevenlabs、fal、nvidia、xiaomi、kimi-coding、kilocode、cerebras、deepinfra、lmstudio、novita、arcee

**搜索 Provider 扩展：** brave、duckduckgo、exa、searxng、tavily、firecrawl

**生成类扩展：** comfy（ComfyUI 工作流）、runway（视频）、synthetic、pixverse（视频）

**基础设施扩展：** cloudflare-ai-gateway、vercel-ai-gateway、opencode、opencode-go、openshell、bonjour（mDNS 发现）、admin-http-rpc（管理 API）、policy（访问策略引擎）、tokenjuice（速率/Token 预算管理）、webhooks（出站 Webhook 投递）

**QA/测试扩展：** qa-channel（合成 QA 频道）、qa-lab（QA 自动化 + 调试 UI）、qa-matrix（跨通道 QA 矩阵）、diagnostics-prometheus

**认证类扩展：** google-gemini-cli-auth、qwen-portal-auth、minimax-portal-auth

**共享模块：** [`extensions/shared/`](../openclaw-snapshots/20260605/extensions/shared/) 提供通用测试辅助工具。

## 包（[`packages/`](../openclaw-snapshots/20260605/packages/)）

从 `src/` 提取为独立工作区包的核心协议和运行时库（20260605 新增）。此拆分使 SDK 可独立分发，并实现更清晰的依赖图。

| 包名 | 用途 |
|------|------|
| `acp-core` | ACP 协议类型与序列化 |
| `agent-core` | 智能体运行时核心（运行器、会话管理） |
| `gateway-client` | 连接网关的 TypeScript 客户端 SDK |
| `gateway-protocol` | 网关通信协议模式与验证 |
| `llm-core` | LLM Provider 接口与路由 |
| `llm-runtime` | LLM 执行与流式运行时 |
| `markdown-core` | Markdown 处理工具 |
| `media-core` | 媒体类型处理与格式检测 |
| `media-generation-core` | 统一媒体生成接口 |
| `media-understanding-common` | 共享媒体理解工具 |
| `model-catalog-core` | 模型目录与能力注册表 |
| `net-policy` | 网络策略执行 |
| `normalization-core` | 输入规范化工具 |
| `plugin-sdk` | 公共插件开发 SDK |
| `sdk` | 根客户端 SDK |
| `speech-core` | 语音处理接口（STT/TTS） |
| `terminal-core` | 终端 UI 组件 |
| `tool-call-repair` | 工具调用错误修正与重试 |
| `web-content-core` | Web 内容提取工具 |

## 配套应用（[`apps/`](../openclaw-snapshots/20260605/apps/)）

### 共享 SDK（[`apps/shared/OpenClawKit/`](../openclaw-snapshots/20260605/apps/shared/OpenClawKit/)）

一个 Swift 包（iOS 18+、macOS 15+），导出三个库供移动端和桌面端应用共同使用：

- **OpenClawProtocol** — IPC 通信格式
- **OpenClawKit** — 核心客户端 SDK（网关发现、连接、认证）
- **OpenClawChatUI** — SwiftUI 聊天组件

依赖项：ElevenLabsKit（语音）、Textual（UI 渲染）。

### macOS（[`apps/macos/`](../openclaw-snapshots/20260605/apps/macos/)）

Xcode 项目，包含多个模块化目标：

- **OpenClaw** — 菜单栏应用，托管网关进程
- **OpenClawDiscovery** — Bonjour/mDNS 网络发现
- **OpenClawIPC** — 进程间通信守护程序
- **OpenClawMacCLI** — `openclaw-mac` 命令行桥接
- **OpenClawProtocol** — 共享协议定义

### iOS（[`apps/ios/`](../openclaw-snapshots/20260605/apps/ios/)）

SwiftUI 应用，按功能领域组织：日历、相机、聊天、通讯录、设备、网关、实时活动、位置、媒体、运动、引导设置、提醒事项、屏幕、设置、状态、语音。包含 WatchApp/WatchExtension、ShareExtension 和 ActivityWidget。使用 `@Observable`（Observation 框架），不使用旧版 `ObservableObject`。

### Android（[`apps/android/`](../openclaw-snapshots/20260605/apps/android/)）

Kotlin 应用（`ai.openclaw.app`）。关键组件：`MainActivity`、`MainViewModel`、`NodeRuntime`（嵌入式 Node.js）、`GatewaySession`、`GatewayDiscovery`（mDNS）、`ChatController`、`CameraCaptureManager`。将 Node.js 网关作为前台服务运行（`NodeForegroundService`）。

## Swabble（[`Swabble/`](../openclaw-snapshots/20260605/Swabble/)）

独立的 Swift 6.2 包 — 基于 macOS 26 Speech.framework 的设备端唤醒词守护程序。

三个产物：
- **Swabble**（库，`Sources/SwabbleCore/`）— 语音处理管线：`AVAudioEngine` → `BufferConverter` → `SpeechAnalyzer`/`SpeechTranscriber`
- **SwabbleKit**（库，`Sources/SwabbleKit/`）— 唤醒词门控工具，多平台支持（iOS 17+/macOS 15+）
- **swabble**（CLI，`Sources/swabble/`）— `serve`、`transcribe`、`test-hook`、`mic`、`setup`、`doctor`、`status`、`service` 命令

配置文件位于 `~/.config/swabble/config.json`。钩子协议：匹配到唤醒词后，运行配置的命令并传入 `SWABBLE_TEXT` 环境变量。

## 术语表

在 OpenClaw 中有特定含义或容易混淆的术语。

| 术语 | 在 OpenClaw 中的含义 |
|------|----------------------|
| **Pi** | Anthropic 的智能体 AI 框架（`@mariozechner/pi-agent-core`、`pi-ai`、`pi-coding-agent`）。嵌入在每个智能体中的执行引擎 — 不是角色名，不是数字。 |
| **Agent（智能体）** | 配置驱动的 AI 身份（模型、工作区、工具、技能、沙箱、绑定）。不是执行引擎本身 — 执行引擎是 Pi 运行器。多个智能体可以共存，各自拥有不同配置。 |
| **Skill（技能）** 与 **Tool（工具）** | **Skill** 是注入系统提示词的 Markdown 指令集（SKILL.md）— 模型阅读后自行决定如何行动。**Tool** 是模型可以直接调用的可执行函数。Skill 负责"教"，Tool 负责"做"。 |
| **Channel（通道）** 与 **Provider（提供商）** | **Channel** 是消息平台集成（Telegram、Discord、WhatsApp）。**Provider** 是 AI 模型后端（Anthropic、OpenAI、Google）。两者都是"集成"，但处于不同层级。 |
| **Extension（扩展）** 与 **Plugin（插件）** | **Extension** 是 `extensions/` 中的工作区包（如 `@openclaw/slack`）。**Plugin** 是更广泛的运行时概念 — 扩展是插件的一种类型。代码中有时会混用这两个词。 |
| **Node（节点）** | 连接到网关的配套设备（iOS、Android、macOS 应用）。不是指 Node.js 或 DOM 节点。在 `NodeRegistry` 中跟踪，包含能力信息和待处理的调用。 |
| **Binding（绑定）** | 将通道会话（私聊、群组、公会）映射到特定智能体的路由规则。按优先级层级解析：私聊 → 上级 → 公会+角色 → 账户 → 通道 → 默认。 |
| **Compaction（压缩）** | 当上下文窗口溢出时，对旧对话轮次进行摘要。会重写磁盘上的 JSONL 记录。不是数据压缩或归档 — 而是由 LLM 驱动的带有结构化分段和质量保障的重写。 |
| **Context Pruning（上下文裁剪）** | 每次请求时移除上下文窗口中过时的工具结果。轻量操作，不涉及磁盘写入。与 Compaction（重写历史）和历史限制（限制轮次数）不同。 |
| **Block / Block Reply** | 智能体的流式响应块。与"阻塞"（同步等待）无关。Block 合并器会在发送前合并相邻的块。 |
| **Profile（配置文件）** | 含义多重：**认证配置文件** = 模型提供商的凭证集（API 密钥、OAuth 令牌）。**浏览器配置文件** = 独立的 Chrome 实例，拥有独立的 CDP 端口和用户数据目录。 |
| **Session（会话）** | 含义多重：通常指对话记录（带有 parentId DAG 的 JSONL 文件）。但 **ACP session** = 内存中的 UUID→网关映射（24小时 TTL）。**Cron session** = 临时的按任务记录。请注意区分具体类型。 |
| **Subagent（子智能体）** | 父智能体在对话过程中派生的子智能体。将结果作为工具结果返回给父智能体。通过深度追踪防止无限嵌套。不是备份/降级智能体。 |
| **Lane（通道槽位）** | 信号量式的并发槽位。三个独立通道（主通道、子智能体、Cron），每个都有可配置的并发运行上限。超出的请求排队等待槽位释放。 |
| **Heartbeat（心跳）** | 按计划定期发送给智能体的提示 — 不是健康检查 ping。用于主动的智能体行为（如检查 RSS 源）。在一个更小的模型上运行。 |
| **A2UI** | Assistant-to-UI（助手到界面）。一个实时画布，智能体在连接的显示节点上渲染 HTML/CSS/JS。 |
| **ACP** | Agent Control Protocol（智能体控制协议）。基于 ndjson-over-stdio 的机器对机器智能体通信协议（IDE 集成、外部自动化）。 |
| **FS-Bridge** | 沙箱文件 I/O 层，负责主机↔容器路径转换并实施边界安全。不是通用文件系统抽象 — 而是沙箱化工具执行的安全组件。 |
| **Safe Binary（安全二进制）** 与 **Skill Binary（技能二进制）** | **Safe binary** 是硬编码白名单可执行文件（rm、cp、ls），每个二进制有独立的参数验证。**Skill binary** 是由技能封装的任意 CLI，当 `autoAllowSkills=true` 时自动批准。两者都跳过审批提示，但原因不同。 |
| **Bot Account（机器人账户）** 与 **User Account（用户账户）** | **Bot account**：智能体拥有自己的身份（Telegram/Discord 机器人令牌）。**User account**：智能体以用户身份登录（WhatsApp 二维码、Signal、iMessage）— 消息来自用户本人的号码。相同的 `ChannelPlugin` 接口处理两种模式。 |
| **Task（任务）** 与 **Flow（流程）** | **Task** 是具有生命周期的单个异步工作单元（queued → running → terminal）。**Flow** 是具有共同目标的有序任务集合。流程可以因任务而阻塞；任务只能属于一个流程。两者均持久化到 SQLite 中。 |
| **TaskRuntime（任务运行时）** | 任务的执行上下文：`"subagent"`（派生 Agent）、`"acp"`（外部协议）、`"cli"`（命令行）或 `"cron"`（定时任务）。决定投递和重试策略。 |
| **Dreaming（梦境/记忆整合）** | 助手空闲时在后台运行的记忆整合任务。三种模式：轻度（每日摘要）、深度（提取结构化记忆）、REM（合成长期模式）。通过 Cron 调度，使用独立的小模型运行。 |
| **MCP** | Model Context Protocol（模型上下文协议）。用于工具/资源暴露的开放协议。OpenClaw 可作为 MCP 服务器，向 Claude Code 等外部客户端暴露插件工具和频道操作。 |

## 关键架构模式

1. **消息流：** Channel 接收入站消息 → 路由解析账户/会话 → 智能体通过模型提供商处理 → 响应通过 Channel 路由回去。

2. **插件隔离：** 扩展是独立的工作区包，各有自己的 `package.json`。通过 `openclaw.extensions` 字段注册，运行时动态加载。插件专有依赖不会污染根目录。

3. **网关作为中心：** 所有客户端（应用、Web、CLI）通过 WebSocket 连接到网关。网关是状态、配置和消息路由的唯一真实来源。

4. **配套应用连接：** 原生应用通过 mDNS（Bonjour）发现网关，使用双向 TLS 设备配对进行认证，并通过网关 WebSocket 协议通信。

5. **控制界面：** 基于 Lit 的 Web 组件，使用旧版装饰器。由网关提供服务，用于浏览器端交互。
