# 插件系统

插件发现、加载、生命周期和 SDK。实现分布在 `src/plugins/`、`src/plugin-sdk/` 和 `src/hooks/` 中。

## 插件发现

按优先级顺序扫描 4 个来源（名称冲突时优先级高的生效）：

| 来源 | 位置 |
|--------|----------|
| `config` | 配置中指定的路径 |
| `workspace` | `<workspace>/.openclaw/extensions/` |
| `global` | `~/.openclaw/extensions/` |
| `bundled` | 随 OpenClaw 一起发布 |

发现的内容包括：
- 直接扩展文件（`.ts`、`.js`、`.mts`、`.mjs`、`.cjs`）
- 包含 `openclaw.extensions` 入口点的 `package.json` 的包目录
- 默认入口：`index.ts`、`index.js`、`index.mjs`

**安全检查**：验证路径安全性（不可逃逸插件根目录）、非内置插件的所有权验证、不允许全局可写目录。1 秒发现缓存合并突发重载。

## 插件清单

每个插件需要 `openclaw.plugin.json`：

```json
{
  "id": "my-plugin",
  "configSchema": {},
  "kind": "memory",
  "channels": ["discord"],
  "providers": ["my-provider"],
  "skills": ["my-skill"],
  "name": "My Plugin",
  "description": "...",
  "version": "1.0.0",
  "uiHints": {
    "apiKey": { "label": "API Key", "sensitive": true }
  }
}
```

`package.json` 中的包元数据：
```json
{
  "openclaw": {
    "extensions": ["./index.ts"],
    "channel": { ... },
    "install": { ... }
  }
}
```

## 插件加载

使用 **Jiti**（即时 TypeScript 加载器）进行动态导入。加载流程：

1. 跨所有来源发现候选项
2. 加载清单（缓存到清单注册表中）
3. 根据清单 schema 验证插件配置
4. 边界检查源路径
5. 通过 Jiti 加载模块（对 `openclaw/plugin-sdk/*` 导入进行路径别名）
6. 执行 `register()` 或 `activate()` 函数
7. 记录到插件注册表

**无热重载** — 插件在启动时一次性加载。

## 插件模块格式

```typescript
// Function export
export default (api: OpenClawPluginApi) => {
  api.registerTool(myTool);
  api.on("before_tool_call", handler);
};

// Or object export
export default {
  id: "my-plugin",
  register(api: OpenClawPluginApi) {
    api.registerChannel(myChannel);
  }
};
```

## 插件 SDK（300+ 导出）

### 注册方法

| 方法 | 注册内容 |
|--------|-----------|
| `registerTool(tool, opts)` | Agent 工具（静态或工厂） |
| `registerHook(events, handler)` | 事件处理器 |
| `registerChannel(plugin)` | 聊天频道实现 |
| `registerProvider(provider)` | 认证/模型提供者 |
| `registerImageGenerationProvider(provider)` | 图像生成 Provider |
| `registerVideoGenerationProvider(provider)` | 视频生成 Provider |
| `registerMusicGenerationProvider(provider)` | 音乐生成 Provider |
| `registerWebSearchProvider(provider)` | 网络搜索 Provider |
| `registerWebFetchProvider(provider)` | 网络抓取 Provider |
| `registerCommand(command)` | 插件斜杠命令 |
| `registerService(service)` | 后台服务 |
| `registerCli(registrar)` | CLI 子命令 |
| `registerHttpRoute(params)` | 网关上的 HTTP 路由 |
| `registerGatewayMethod(method, handler)` | 网关 RPC 方法 |
| `registerContextEngine(id, factory)` | 记忆/上下文引擎 |
| `on(hookName, handler)` | 类型化 Hook 注册 |

### 运行时工具

通过 `api.runtime` 访问：

| 属性 | 访问内容 |
|----------|-----------|
| `runtime.config` | 配置 |
| `runtime.system` | 操作系统操作 |
| `runtime.media` | 媒体转码 |
| `runtime.tts` | 文字转语音 |
| `runtime.stt` | 语音转文字 |
| `runtime.tools` | 记忆/搜索工具 |
| `runtime.channel` | 频道操作 |
| `runtime.logging` | 日志 |
| `runtime.modelAuth` | 模型凭据访问 |
| `runtime.subagent` | 子 Agent 生成/控制（仅网关） |
| `runtime.tasks` | 任务与流程运行时（见下文） |

### 任务运行时 API

插件可通过 `api.runtime.tasks` 创建和跟踪任务/流程：

```typescript
const tasks: PluginRuntimeTasks = api.runtime.tasks;
// BoundTaskRunsRuntime — 为当前 Agent 创建、取消、列出任务运行
// BoundTaskFlowsRuntime — 创建/管理多步骤流程
```

SDK 导出的关键类型：`TaskRunDetail`、`TaskFlowDetail`、`TaskFlowView`、`TaskRunView`、`TaskStatus`、`TaskNotifyPolicy`。

### 频道 SDK 辅助工具

40+ 频道辅助导出：`ChannelPlugin`、`ChannelCapabilities`、`ChannelMeta`、认证/消息/网关适配器、账户列表辅助工具、频道专有配置 schema。

## Hook 系统（24 个 Hook）

### Agent 生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `before_model_resolve` | Agent 前 | 覆盖模型/提供者选择 |
| `before_prompt_build` | Agent 前 | 注入系统/上下文提示词 |
| `before_agent_start` | Agent | 旧版组合 Hook（模型 + 提示词） |
| `before_agent_reply` | Agent | 在投递前拦截/修改回复（可阻止或修改） |
| `reply_dispatch` | Agent | 回复投递后的分发 Hook，供内置插件使用（如 ACPX） |
| `llm_input` | Agent | 检查 LLM 输入（只读，可观测性） |
| `llm_output` | Agent | 检查 LLM 输出/用量（只读） |
| `agent_end` | Agent | Agent 运行完成 |

### 会话生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `session_start` | 会话 | 会话创建/恢复 |
| `session_end` | 会话 | 会话结束 |
| `before_compaction` | 会话 | 消息压缩前 |
| `after_compaction` | 会话 | 压缩后（统计） |
| `before_reset` | 会话 | `/new` 或 `/reset` 前 |
| `before_message_write` | 会话 | JSONL 写入前（可阻止/修改） |

### 工具生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `before_tool_call` | 工具 | 可阻止、修改参数或放行 |
| `after_tool_call` | 工具 | 只读：结果、错误、耗时 |
| `tool_result_persist` | 工具 | JSONL 写入前修改消息 |

### 消息生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `message_received` | 消息 | 入站消息（只读） |
| `message_sending` | 消息 | 发送前 — 可修改/取消 |
| `message_sent` | 消息 | 发送后（只读） |

### 子 Agent 生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `subagent_spawning` | 子 Agent | 验证或拒绝生成 |
| `subagent_delivery_target` | 子 Agent | 自定义投递目标 |
| `subagent_spawned` | 子 Agent | 生成后（只读） |
| `subagent_ended` | 子 Agent | 子 Agent 完成（只读） |

### 网关生命周期

| Hook | 阶段 | 用途 |
|------|-------|---------|
| `gateway_start` | 网关 | 服务器已启动（只读） |
| `gateway_stop` | 网关 | 服务器正在停止（只读） |

**安全性**：`before_prompt_build` 和 `before_agent_start` 需要在配置中显式设置 `allowPromptInjection: true` 才能启用提示词注入。默认：禁用。

## 插件隔离

- **模块级**：每个插件通过 Jiti 独立加载，拥有自己的模块作用域
- **配置级**：插件接收过滤后的上下文（agentId、sessionId、messageChannel、requesterSenderId），而非完整内部状态
- **文件级**：边界检查防止逃逸插件根目录
- **认证级**：模型认证封装防止跨提供者凭据访问
- **无真正沙箱**：插件是受信任的代码（从用户控制的位置加载）；隔离是逻辑上的，非加密的

## 启用/禁用

```yaml
plugins:
  enabled: true
  allow: ["discord", "telegram"]    # allowlist (empty = all)
  deny: ["experimental-plugin"]     # denylist
  slots:
    memory: "memory-lancedb"        # only one memory plugin active
  entries:
    discord:
      enabled: true
      config: { ... }
```

默认启用的内置插件：`device-pair`、`phone-control`、`talk-voice`。

## 服务生命周期

```typescript
type OpenClawPluginService = {
  id: string;
  start: (ctx) => void | Promise<void>;
  stop?: (ctx) => void | Promise<void>;
};
```

注册表加载后按顺序启动，关闭时按逆序停止。上下文包括：`config`、`workspaceDir`、`stateDir`、`logger`。

## 扩展包结构

`extensions/` 中约 106 个内置扩展（相比 2026 年 3 月快照的约 42 个大幅增加）。每个扩展都是一个 pnpm 工作区包：

```
extensions/discord/
  ├── openclaw.plugin.json     # Manifest
  ├── package.json             # Dependencies + openclaw metadata
  ├── index.ts                 # Entry point
  └── src/
      ├── channel.ts           # ChannelPlugin implementation
      ├── runtime.ts           # Runtime hooks
      └── ...
```

**插件类别**：频道（Discord、Telegram、Slack 等）、记忆（core、LanceDB）、认证提供者（Gemini、Qwen）、功能（diffs、diagnostics、device-pair）、集成（Teams、Matrix）、模型提供者（Anthropic、OpenAI、Google 等，新增）、图像生成（DALL-E、xAI、Fal）、视频生成（Runway、Alibaba）、音乐生成（Lyria、MiniMax）、网络搜索（Brave、DDG、Exa）、网络抓取（Firecrawl、native）、QA（qa-channel、qa-lab）。

### MCP 插件捆绑

插件可通过 `src/plugins/bundle-mcp.ts` 捆绑 MCP 服务器配置。捆绑的 MCP 服务器在插件加载时从清单中读取，并合并到网关的 MCP 配置中。这使得插件（如 `memory-lancedb`）无需用户手动配置即可声明 MCP 服务器。

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/plugins/discovery.ts`](../openclaw-snapshots/20260605/src/plugins/discovery.ts) | 跨 4 个来源的候选扫描 |
| [`src/plugins/loader.ts`](../openclaw-snapshots/20260605/src/plugins/loader.ts) | 基于 Jiti 的模块加载 |
| [`src/plugins/manifest.ts`](../openclaw-snapshots/20260605/src/plugins/manifest.ts) | 清单解析和验证 |
| [`src/plugins/types.ts`](../openclaw-snapshots/20260605/src/plugins/types.ts) | 插件 API 类型 + Hook 事件类型 |
| [`src/plugins/registry.ts`](../openclaw-snapshots/20260605/src/plugins/registry.ts) | 中央插件注册表 |
| [`src/plugins/hooks.ts`](../openclaw-snapshots/20260605/src/plugins/hooks.ts) | Hook 执行运行器 |
| [`src/plugins/tools.ts`](../openclaw-snapshots/20260605/src/plugins/tools.ts) | 插件工具解析 |
| [`src/plugins/manifest-registry.ts`](../openclaw-snapshots/20260605/src/plugins/manifest-registry.ts) | 清单去重缓存 |
| [`src/plugin-sdk/index.ts`](../openclaw-snapshots/20260605/src/plugin-sdk/index.ts) | 公共 SDK 导出 |
| [`src/hooks/internal-hooks.ts`](../openclaw-snapshots/20260605/src/hooks/internal-hooks.ts) | 核心内部 Hook 管线 |
