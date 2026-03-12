# Agent 子系统

最大的子系统。管理 AI Agent 实例、模型路由、工具/技能执行、沙箱隔离和会话上下文。基于 **Pi SDK**（`@mariozechner/pi-coding-agent`、`pi-ai`、`pi-agent-core`）构建，OpenClaw 将其直接嵌入到运行时中。

## 架构概览

```
User Message (via Channel)
    ↓
Route Resolution (src/routing/resolve-route.ts)
    → determines agentId, sessionKey, binding match
    ↓
Agent Command (src/commands/agent.ts)
    ↓
runEmbeddedPiAgent() [src/agents/pi-embedded-runner/run.ts]
    ├─ Plugin hooks (before_model_resolve, before_agent_start)
    ├─ Model resolution + auth profile loading
    ├─ Workspace setup
    └─ Model Fallback Loop:
        └─ runEmbeddedAttempt() [run/attempt.ts]
            ├─ Session creation/loading
            ├─ System prompt building (context + tools + skills)
            ├─ Tool resolution (SDK + OpenClaw + plugin tools)
            ├─ Pi Agent session.stream()
            └─ subscribeEmbeddedPiSession()
                ├─ Parse text / tool calls
                ├─ Tool execution + result insertion
                ├─ Streaming callbacks (partial reply, block reply, reasoning)
                └─ Compaction retry on context overflow
    ↓
EmbeddedPiRunResult (payloads, metadata, usage)
    ↓
Delivery (messaging tools → channel, or direct reply)
    ↓
Session Update (persist to sessions.json + JSONL transcript)
```

## 入口点

- [`src/commands/agent.ts`](../../openclaw-snapshots/20260312/src/commands/agent.ts) — 主 Agent 命令处理器
- [`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run.ts) — 核心执行编排器
- [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run/attempt.ts) — 单次 API 请求 + 工具循环
- [`src/agents/cli-runner.ts`](../../openclaw-snapshots/20260312/src/agents/cli-runner.ts) — 外部 CLI Agent 运行器（Claude CLI 等）
- [`src/commands/agent-via-gateway.ts`](../../openclaw-snapshots/20260312/src/commands/agent-via-gateway.ts) — 基于网关的调用方式

## Agent 配置与 Schema

Agent 在 YAML 配置文件中声明（`~/.openclaw/config.yml`）：

```yaml
agents:
  defaults:
    model: "anthropic/claude-opus-4-6"
    workspace: ~/my-workspace
    # ... shared defaults for all agents

  list:
    - id: "main"
      default: true
      name: "Primary Agent"
      model: "anthropic/claude-opus-4-6"
      workspace: ~/workspace
      skills: ["nano-pdf", "coding-agent"]
      sandbox:
        mode: "non-main"
      tools:
        allow: ["group:fs", "group:web", "exec"]

    - id: "coding"
      model: "anthropic/claude-sonnet-4-6"
      workspace: ~/code-workspace
      sandbox:
        mode: "all"
```

### 关键 Agent 字段

| 字段 | 用途 |
|------|------|
| `id` | 标识符（规范化为小写） |
| `default` | 是否为路由的默认 Agent |
| `workspace` | 工作目录 |
| `model` | 主模型 + 备选模型（`{primary, fallback: [...]}`） |
| `skills` | 技能白名单（未定义 = 全部） |
| `tools` | 工具允许/拒绝列表 |
| `sandbox` | Docker 沙箱配置 |
| `identity` | 头像、名称、系统指令 |
| `subagents` | 可生成的子 Agent 及其模型配置 |
| `runtime` | `"embedded"`（Pi 运行器，默认）或 `"acp"`（外部） |
| `heartbeat` | 定期心跳设置 |
| `params` | 流式参数（temperature 等） |

### 继承链

```
agents.defaults (global defaults)
  → agents.list[*] (agent-specific overrides)
    → CLI flags (--model, --workspace)
      → session-level settings (/think directive)
```

### Schema 校验

基于 Zod 的校验位于 `src/config/zod-schema.agents.ts`。自定义 `superRefine` 规则要求：ACP 绑定需要具体的 peer ID，ACP 仅支持 Discord/Telegram，模型格式校验（`provider/model`）。插件/扩展配置在运行时通过 `applyPluginSchemas()` 合并。

## Agent 绑定与路由

基于配置的路由规则将 Agent 绑定到频道/群组/对等方：

```yaml
bindings:
  - agentId: "coding"
    match:
      channel: "discord"
      peer: { kind: "group", id: "123456" }
      roles: ["developer"]
```

**绑定匹配顺序**（首先匹配的优先）：
1. Peer + 角色匹配
2. Guild/Team + 角色匹配
3. Guild/Team 匹配
4. 账户匹配
5. 频道匹配
6. 默认 Agent

### 私信会话作用域

| 作用域 | 行为 |
|--------|------|
| `main` | 所有私信共享一个会话 |
| `per-peer` | 每个 Peer 独立会话 |
| `per-channel-peer` | 按频道 + Peer 隔离 |
| `per-account-channel-peer` | 完全隔离 |

## Agent 生命周期

### 阶段 1：初始化
- 验证 Agent ID 和工作目录
- 加载 Agent 配置和技能快照
- 从 `~/.openclaw/agents/{agentId}/sessions/` 加载会话文件

### 阶段 2：执行前钩子
- `before_model_resolve` — 插件可覆盖 provider/model
- `before_agent_start` — 旧版模型覆盖
- `before_prompt_build` — 修改会话消息

### 阶段 3：流式处理与工具执行
- 通过 Pi SDK 会话流式传输模型响应
- 处理推理/思考块
- 执行工具，将结果插回会话
- 消息工具发送去重
- 跟踪 cron.add 调用

### 阶段 4：完成
- 收集最终使用统计
- 用新消息更新会话文件
- 将载荷投递到频道
- 触发会话记录更新事件

### 错误处理与故障转移

故障分类：`auth`、`rate_limit`、`overloaded`、`timeout`、`billing`、`context_overflow`、`model_not_found`、`image_size`、`session_expired`、`unknown`。

**重试策略**：
1. 认证配置轮换（对同一 provider 尝试下一个配置）
2. Provider 降级（尝试链中的下一个 provider）
3. 压缩重试（总结会话，减少上下文后重试）
4. 思考级别降级（降低推理开销）

## Agent 存储

```
~/.openclaw/agents/{agentId}/
    agent/
        models.json         # auto-generated model catalog
        auth.jsonl          # auth profile store
    sessions/
        sessions.json       # session index
        {sessionId}.jsonl   # conversation transcripts
```

## 系统提示词组装

注入系统提示词的组件：

1. 机器/频道上下文（主机名、频道标签、时区）
2. 所有者/发送者信息（身份、角色策略）
3. 工作区引导文件（`.claude/` 中的 README、GUIDELINES、ARCHITECTURE 文件）
4. 工具目录（可用工具及其 Schema）
5. 技能提示词（已安装技能的描述）
6. 模型提示（provider 能力、推理支持）
7. 思考级别指导
8. 心跳提示词（定期运行指令）

## 详细子系统文档

- [工具](tools.md) — 工具定义、执行管道、策略、审批流程、循环检测
- [模型路由](model-routing.md) — Provider 抽象、模型选择、降级、流式处理
- [会话与上下文](sessions.md) — 会话生命周期、上下文引擎、记忆、压缩
- [技能](skills.md) — 技能定义、发现、调用
- [沙箱](sandbox.md) — 基于 Docker 的执行隔离
- [Pi 扩展](pi-extensions.md) — Pi SDK 集成、扩展点、嵌入式运行器
