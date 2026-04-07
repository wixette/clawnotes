# 工具

## 概述

工具是 Agent 与外部世界交互的接口——文件操作、Shell 命令、Web 访问、消息收发、浏览器自动化等。内置约 25 个工具，另有插件工具，通过多级策略管道进行管理。

## 工具定义与注册

工具使用 TypeBox Schema 进行参数校验。每个工具包含 `name`、`description`、`parameters` Schema 和 `execute` 函数。工厂函数（如 `createBrowserTool()`、`createWebFetchTool()`）接收配置并返回 `AnyAgentTool`。

[`src/agents/openclaw-tools.ts`](../../openclaw-snapshots/20260405/src/agents/openclaw-tools.ts) 中的 `createOpenClawTools()` 组装所有内置工具。插件工具通过 [`src/plugins/tools.ts`](../../openclaw-snapshots/20260405/src/plugins/tools.ts) 中的 `resolvePluginTools()` 加载，标记有 `pluginId` 和 `optional` 标志。

## 内置工具目录

| 类别 | 工具 |
|------|------|
| **文件操作** | `read`、`write`、`edit`、`apply_patch` |
| **运行时** | `exec`（Shell）、`process`（后台进程管理） |
| **Web** | `web_search`（基于 Provider 路由：Brave、DDG、Exa、Perplexity、Tavily、Searxng、Gemini、Grok、Kimi）、`web_fetch`（基于 Provider 路由：curl、wget、native、Firecrawl） |
| **记忆** | `memory_search`、`memory_get` |
| **会话/多 Agent** | `sessions_list`、`sessions_history`、`sessions_send`、`sessions_spawn`、`subagents` |
| **消息** | `message`（发送到频道） |
| **UI/浏览器** | `browser`（Playwright）、`canvas`（A2UI） |
| **媒体（分析）** | `image`（视觉分析）、`pdf`（PDF 提取 + 视觉）、`tts`（文字转语音） |
| **媒体（生成）** | `image_generate`（含后台变体）、`video_generate`（含后台变体）、`music_generate`（含后台变体） |
| **自动化** | `cron`（定时任务）、`gateway`（控制）、`nodes`（设备管理） |
| **其他** | `agents_list`、`session_status` |

频道特定操作工具：`telegram-actions`、`discord-actions`、`slack-actions`、`whatsapp-actions`。

### 生成类工具

`image_generate`、`video_generate` 和 `music_generate` 是基于 Provider 路由的工具，分别由 `src/image-generation/`、`src/video-generation/` 和 `src/music-generation/` 提供支持。Provider 扩展通过插件 SDK 注册其能力；工具定义根据已配置的 Provider 在运行时动态生成。每个工具都支持后台变体（如 `image_generate_background`），用于基于任务状态追踪的异步生成。

## 执行管道

1. 模型发出工具调用 → 调用 `execute(toolCallId, params, signal, onUpdate)`
2. 参数处理：camelCase + snake_case 降级、`required`/`trim`/`allowEmpty` 校验
3. 运行 `before_tool_call` 插件钩子（可阻止或修改）
4. 循环检测检查（见下文）
5. 工具使用组合中止信号执行（会话级 + 模型级）
6. 结果清理：图片调整大小（最大 1200px，5MB），大结果截断
7. Provider 特定的 Schema 清理（Gemini 移除不支持的关键字，xAI 移除约束，OpenAI 强制 `type: "object"`）
8. 结果作为 `AgentToolResult`（文本/图片内容块）返回给模型

## 工具策略管道

`applyToolPolicyPipeline()` 按顺序应用八级策略层级：

1. **配置文件策略** — 工具预设（`minimal`、`coding`、`messaging`、`full`）
2. **Provider 配置文件策略** — 按消息 Provider（如语音）
3. **全局允许/拒绝** — `tools.allow`、`tools.deny`
4. **全局 Provider 策略** — `tools.byProvider.allow/deny`
5. **Agent 策略** — `agents[agentId].tools.allow/deny`
6. **Agent Provider 策略** — `agents[agentId].tools.byProvider.allow/deny`
7. **群组策略** — 频道配置中的群组级 `tools.allow`
8. **沙箱策略** — `tools.sandbox.tools.allow/deny`

支持 Glob 模式：`web_*`、`exec`、`*fetch*`。工具分组通过 `expandToolGroups()` 展开：

| 分组 | 工具 |
|------|------|
| `group:fs` | read、write、edit、apply_patch |
| `group:runtime` | exec、process |
| `group:web` | web_search、web_fetch |
| `group:memory` | memory_search、memory_get |
| `group:sessions` | sessions_*、subagents |
| `group:ui` | browser、canvas |
| `group:messaging` | message |
| `group:automation` | cron、gateway |
| `group:nodes` | nodes |
| `group:agents` | agents_list |
| `group:media` | image、pdf、tts |
| `group:generate` | image_generate、video_generate、music_generate（及后台变体） |
| `group:plugins` | 所有插件工具 |

## 仅限所有者的工具

默认受限：`cron`、`gateway`、`nodes`、`whatsapp_login`。当 `senderIsOwner === false` 时，`applyOwnerOnlyToolPolicy()` 会过滤这些工具。

## 子 Agent 工具限制

**子 Agent 始终被拒绝的工具**：`gateway`、`agents_list`、`whatsapp_login`、`session_status`、`cron`、`memory_search`、`memory_get`、`sessions_send`。

**叶子子 Agent（深度 >= maxSpawnDepth）额外被拒绝的工具**：`subagents`、`sessions_list`、`sessions_history`、`sessions_spawn`。

## Exec 审批系统

Shell 命令经过审批流程（[`src/infra/exec-approvals.ts`](../../openclaw-snapshots/20260405/src/infra/exec-approvals.ts)）：

- **安全模式**：`deny`（阻止）、`allowlist`（安全二进制文件检查）、`full`（全部允许）
- **询问模式**：`off`（不提示）、`on-miss`（不在白名单时询问）、`always`
- **安全二进制文件**：仅使用标准输入的二进制文件无需审批即可运行（如 `tr`、`base64`）
- 审批请求通过 JSONL Socket 发送到审批守护进程
- Python/Node 脚本中的 Shell 变量注入检测（预检）

## 循环检测

检测器位于 [`pi-tools.before-tool-call.ts`](../../openclaw-snapshots/20260405/src/agents/pi-tools.before-tool-call.ts)：

| 检测器 | 捕获的情况 |
|--------|-----------|
| `genericRepeat` | 相同参数的重复工具调用 |
| `knownPollNoProgress` | 无进展的轮询循环 |
| `pingPong` | 交替的工具调用模式 |

**阈值**：10 次调用时警告，20 次时关键阻止，全局熔断器在 30 次。历史记录大小：30 条。

## 超时与缓存

- 通过 `ExecToolDefaults.timeoutSec` 设置工具级超时
- 自动后台阈值：`backgroundMs`
- 默认 10 秒后显示进度提示
- Web 工具：带可配置 TTL 的响应缓存，`withTimeout()` 包装 fetch
- 缓存键：带哈希盐值的规范化 URL

## 错误处理

- `ToolInputError`（400）— 参数错误
- `ToolAuthorizationError`（403）— 策略阻止
- 钩子/策略阻止时抛出带上下文的标准错误
- 返回给模型前，超过 8KB 默认限制的结果会被截断
