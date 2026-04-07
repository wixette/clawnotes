# CLI 与 UI

三种前端界面连接同一个 WebSocket RPC 网关：

```
CLI (Commander.js)    TUI (pi-tui)    Web Control UI (Lit)
       │                   │                  │
       └───────────┬───────┴──────────────────┘
                   │
           WebSocket RPC (port 18789)
                   │
            Gateway Server
         (RPC method handlers)
```

三者都是无状态客户端，网关是唯一的数据源。

## CLI (`src/cli/`)

基于 **Commander.js** 构建，使用延迟加载命令导入以优化启动性能。

### 核心命令

| 命令 | 用途 |
|---------|---------|
| `setup` | 初始化本地配置和 Agent 工作区 |
| `onboard` | 交互式引导向导（新用户入口） |
| `configure` | 交互式设置凭据、频道、网关、Agent 默认值 |
| `config` | 非交互式配置工具：`get`、`set`、`unset`、`file`、`validate` |
| `agent` | 通过网关执行一次 Agent 回合 |
| `agents` | 管理隔离的 Agent（工作区、认证、路由） |
| `message` | 发送、读取和管理消息 |
| `memory` | 搜索和重建记忆文件索引 |
| `sessions` | 列出已存储的会话 |
| `status` | 显示频道健康状态和最近的会话接收者 |
| `health` | 从运行中的网关获取健康状态 |
| `doctor` | 健康检查 + 网关和频道的快速修复 |
| `dashboard` | 使用当前认证令牌打开控制 UI |
| `browser` | 管理 OpenClaw 的专用浏览器 |
| `backup` | 创建和验证本地备份归档 |
| `reset` | 重置本地配置/状态（保留 CLI 安装） |
| `uninstall` | 卸载网关服务和本地数据 |

### 子 CLI 命令（注册在 `register.subclis.ts` 中）

| 子 CLI | 用途 |
|---------|---------|
| `gateway` | 运行、检查和查询 WebSocket 网关（守护进程管理） |
| `daemon` | 网关服务（旧版别名） |
| `logs` | 通过 RPC 追踪网关文件日志 |
| `tui` | 打开连接到网关的终端 UI |
| `models` | 发现、扫描和配置模型 |
| `approvals` | 管理执行审批 |
| `nodes` | 管理网关拥有的节点配对和命令 |
| `devices` | 设备配对和令牌管理 |
| `node` | 运行和管理无头节点主机服务 |
| `sandbox` | 管理沙箱容器 |
| `system` | 系统事件、心跳和在线状态 |
| `acp` | Agent Communication Protocol 工具 |

### Agent 命令详情

```
openclaw agent --message <text> [--to <number>] [--session-id <id>]
  [--agent <id>] [--thinking <level>] [--verbose on|off]
  [--channel <channel>] [--reply-to <target>] [--reply-channel <channel>]
  [--deliver] [--json] [--local]
```

支持基于网关的执行和本地嵌入式执行（`--local`）。跨调用的基于会话的对话状态管理。

## TUI (`src/tui/`)

基于 **@mariozechner/pi-tui**（Pi SDK 的终端 UI 库）构建的交互式终端聊天界面。

### 组件

| 组件 | 用途 |
|-----------|---------|
| `ProcessTerminal` | 终端输入处理 |
| `CustomEditor` | 带历史导航的消息编辑器 |
| `ChatLog` | 带消息格式化的聊天历史渲染 |
| `CombinedAutocompleteProvider` | 斜杠命令 + 模型/Agent 自动补全 |

### 斜杠命令

| 命令 | 用途 |
|---------|---------|
| `/help` | 显示可用命令 |
| `/status` | 网关状态摘要 |
| `/agent` | 切换活跃 Agent |
| `/session` | 切换会话 |
| `/model` | 选择模型（支持模糊搜索） |
| `/think` | 设置思考级别（on/minimal/low/medium/high） |
| `/verbose` | 切换详细模式（on/off） |
| `/reasoning` | 切换推理显示 |
| `/usage` | 用量页脚模式（off/tokens/full） |
| `/elevated` | 切换提升权限 |

还支持 `!command` 执行本地 shell 命令（带 bash 模式检测，适配 Windows Git Bash 粘贴回退）。

### 编辑器功能

- 消息历史导航（上/下箭头）
- 输入突发合并用于粘贴检测（macOS iTerm/Terminal、Windows Git Bash）
- 实时工具执行流式显示

## WebSocket RPC 网关 API (`src/gateway/`)

### 协议

- **帧类型**：`req`（请求）、`res`（响应）、`event`（服务器推送）
- **请求**：`{ id, method, params }`
- **响应**：`{ id, ok, payload, error }`
- **事件**：状态版本追踪（在线状态、健康广播）

### RPC 方法

**Agent 与执行**：
- `agent` — 运行 Agent 回合，支持思考级别、会话键、投递路由
- `agent.wait` — 等待 Agent 任务完成（带去重）
- `agents.*` — 列出、添加、删除、绑定 Agent
- `chat.send` — 发送聊天消息，支持会话/附件
- `chat.abort` — 中止正在运行的聊天
- `chat.history` — 获取聊天历史，支持分页
- `chat.inject` — 向对话记录中注入助手消息

**频道与通信**：
- `channels.status` — 频道运行时状态
- `channels.logout` — 从频道登出
- `send` — 向外部频道发送消息
- `send.poll` — 发送投票

**会话与记忆**：
- `sessions.*` — 列出、修改、删除会话
- `memory.*` — 搜索记忆

**配置**：
- `config.*` — 获取/修改配置，应用更新
- `wizard.*` — 运行引导向导步骤

**健康与系统**：
- `health` — 完整健康快照
- `system.*` — 系统事件、心跳、在线状态
- `doctor` — 运行诊断
- `logs` — 追踪实时网关日志

**设备与节点**：
- `devices.*` — 配对/批准/拒绝/撤销设备令牌
- `nodes.*` — 移动端/桌面端节点配对和命令

**模型与工具**：
- `models.*` — 发现、列出、配置模型
- `tools.catalog` — 获取可用工具

**调度与技能**：
- `cron.*` — 管理定时任务
- `skills.*` — 安装、启用/禁用技能、设置 API 密钥

**音频**：
- `talk.*` — 文字转语音配置
- `tts.*` — TTS 生成
- `voicewake.*` — 唤醒词设置

**管理与控制**：
- `exec-approvals.*` — 工具执行审批管理
- `update.run` — 更新 OpenClaw
- `usage.*` — 用量追踪/分析
- `push.*` — 推送通知管理
- `browser.*` — 管理 OpenClaw 浏览器
- `web.*` — Web 提供者操作

### 认证

- **设备认证**：Ed25519 签名（所有客户端的主要机制）
- **令牌认证**：会话令牌
- **密码认证**：可选（已弃用）
- **授权**：基于角色（operator、node、admin），基于范围的方法访问控制
- **速率限制**：针对控制面写操作

## Web 控制 UI (`ui/`)

### 技术栈

- **框架**：Lit（Web Components，通过 `@lit-labs/signals` 实现信号）
- **构建**：Vite → 输出到 `dist/control-ui`
- **Markdown**：Marked + DOMPurify（XSS 防护）
- **状态**：Signal-polyfill 响应式状态管理
- **国际化**：翻译键框架（英文为主）
- **基础路径**：可通过 `OPENCLAW_CONTROL_UI_BASE_PATH` 配置

### 架构

主应用是一个 `LitElement` 组件（`app.ts`），包含模块化的状态处理器：

| 模块 | 职责 |
|--------|---------------|
| `app-chat.ts` | 消息发送、中止、排队 |
| `app-gateway.ts` | 网关 WebSocket 连接 |
| `app-settings.ts` | 标签页导航、主题、定时任务加载 |
| `app-render.ts` | 主渲染函数 |
| `app-events.ts` | 事件日志 |
| `app-polling.ts` | 定期健康/状态轮询 |
| `app-scroll.ts` | 聊天滚动管理 |
| `app-tool-stream.ts` | 工具执行流式显示 |

### 页面 / 标签页

| 标签页 | 显示内容 |
|-----|---------------|
| **Overview** | 带状态摘要的仪表盘 |
| **Chat** | 主聊天界面（消息渲染、工具执行显示） |
| **Agents** | Agent 管理和配置 |
| **Channels** | 频道配置和连接状态 |
| **Config** | 全局配置表单 |
| **Cron** | 定时任务管理 |
| **Devices** | 设备配对和令牌管理 |
| **Sessions** | 会话历史浏览器 |
| **Skills** | 技能/插件管理 |
| **Logs** | 实时日志查看器 |
| **Nodes** | 移动端/桌面端节点管理 |
| **Debug** | 调试工具（仅管理员） |

### 网关连接 (`gateway.ts`)

WebSocket 客户端，支持设备认证（Ed25519 签名）、带重试逻辑的错误处理、客户端模式检测（control-ui / webchat / mobile）。

## 终端渲染 (`src/terminal/`)

CLI 和 TUI 共用的终端输出工具：

- 结构化数据的表格渲染
- ANSI 安全的文本换行（正确处理转义序列）
- 颜色调色板（`palette.ts`）确保样式一致
- 长时间操作的进度旋转器（`progress.ts`）

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/cli/program/build-program.ts`](../openclaw-snapshots/20260405/src/cli/program/build-program.ts) | Commander.js 程序构建器 |
| [`src/cli/program/command-registry.ts`](../openclaw-snapshots/20260405/src/cli/program/command-registry.ts) | 核心命令注册 |
| [`src/cli/program/register.subclis.ts`](../openclaw-snapshots/20260405/src/cli/program/register.subclis.ts) | 子 CLI 命令注册 |
| [`src/cli/program/register.agent.ts`](../openclaw-snapshots/20260405/src/cli/program/register.agent.ts) | Agent 命令定义 |
| [`src/cli/deps.ts`](../openclaw-snapshots/20260405/src/cli/deps.ts) | CLI 依赖注入 |
| [`src/tui/tui.ts`](../openclaw-snapshots/20260405/src/tui/tui.ts) | TUI 入口点 |
| [`src/tui/commands.ts`](../openclaw-snapshots/20260405/src/tui/commands.ts) | 斜杠命令定义 |
| [`src/tui/tui-command-handlers.ts`](../openclaw-snapshots/20260405/src/tui/tui-command-handlers.ts) | 命令执行逻辑 |
| [`src/tui/components/`](../openclaw-snapshots/20260405/src/tui/components/) | 聊天日志、编辑器、消息组件 |
| [`src/gateway/server-methods.ts`](../openclaw-snapshots/20260405/src/gateway/server-methods.ts) | RPC 处理器聚合 |
| [`src/gateway/server-methods/`](../openclaw-snapshots/20260405/src/gateway/server-methods/) | 各 RPC 方法实现 |
| [`src/gateway/protocol/`](../openclaw-snapshots/20260405/src/gateway/protocol/) | 传输协议 schema 和验证 |
| [`src/gateway/server/ws-connection.ts`](../openclaw-snapshots/20260405/src/gateway/server/ws-connection.ts) | WebSocket 连接处理 |
| [`ui/src/ui/app.ts`](../openclaw-snapshots/20260405/ui/src/ui/app.ts) | Web UI 主组件 |
| [`ui/src/ui/gateway.ts`](../openclaw-snapshots/20260405/ui/src/ui/gateway.ts) | Web UI 网关客户端 |
| [`ui/src/ui/views/`](../openclaw-snapshots/20260405/ui/src/ui/views/) | 页面/标签页组件 |
| [`src/terminal/palette.ts`](../openclaw-snapshots/20260405/src/terminal/palette.ts) | ANSI 颜色调色板 |
| [`src/terminal/progress.ts`](../openclaw-snapshots/20260405/src/terminal/progress.ts) | 进度旋转器 |
