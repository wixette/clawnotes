# 模型路由与 Provider

## Provider 抽象

所有 Provider 通过 Pi SDK 的 `Model<Api>` 类型实现统一接口。通用属性包括：`id`、`name`、`api`、`provider`、`baseUrl`、`reasoning`、`input`、`cost`、`contextWindow`、`maxTokens`、`headers`、`compat`。

Provider ID 通过 `normalizeProviderId()` 进行规范化（例如 `"z.ai"` → `"zai"`，`"bedrock"` → `"amazon-bedrock"`）。

**Provider 能力注册表**将 Provider 映射到工具 Schema 格式、推理块处理方式和轮次校验特性。

## 支持的 Provider

从 20260405 快照起，AI Provider 以扩展形式捆绑在 `extensions/` 中，而非内嵌在 `src/providers/`。Provider 扩展通过插件 SDK 的 `registerProvider()` 注册自身。

**主要**：
- Anthropic、Amazon Bedrock、Amazon Bedrock Mantle、OpenAI、Azure OpenAI、Google Gemini、Mistral、GitHub Copilot

**代理/聚合器**：
- OpenRouter、LiteLLM、CloudFlare AI Gateway、Vercel AI Gateway

**推理服务器**：
- Ollama、vLLM、SGLang、Hugging Face

**区域/中国**：
- BytePlus/Volcengine、Doubao、Qwen/Alibaba（ModelStudio）、Moonshot/Kimi、Minimax、Baidu Qianfan、Xiaomi、DeepSeek、StepFun

**编程专用**：
- Kilocode、OpenCode Zen、Kimi Coding、BytePlus Plan

**音频/语音 Provider**：
- Deepgram（STT）、ElevenLabs（TTS + 实时语音）

**社区**：
- Venice、Together、Fireworks、Groq、Perplexity、xAI、NVIDIA、Fal

**动态发现**：模型从 `~/.openclaw/agents/{agentId}/models.json` 自动发现，由 Pi SDK 的 `ModelRegistry` 填充。

## 模型选择

[`model-selection.ts`](../../openclaw-snapshots/20260605/src/agents/model-selection.ts) 中的解析顺序：

1. **Agent 级覆盖**：`agents.{id}.model.primary`
2. **全局默认**：`agents.defaults.model`
3. **模型别名**：`agents.defaults.models.{provider/model}.alias` → 用户友好名称（例如 `opus` → `anthropic/claude-opus-4-6`）
4. **默认降级**：`anthropic/claude-opus-4-6`

模型可以是字符串（`"anthropic/claude-opus-4-6"`）或对象（`{primary: "...", fallback: [...]}`）。

**模型白名单**：`agents.defaults.models` 定义允许的模型。为空 = 任意模型；显式列表则限制选择范围。

## 降级逻辑

当模型失败时，[`model-fallback.ts`](../../openclaw-snapshots/20260605/src/agents/model-fallback.ts) 编排恢复流程：

```
主模型 → 失败 → 认证配置轮换 → 失败 → 下一个备选模型 → ... → 最终兜底
```

**触发条件**：网络错误、限流（429）、模型不可用（404）、上下文溢出、认证失败。

**认证配置轮换**：失败的配置标记冷却计时器。`isProfileInCooldown()` 在重试前检查。冷却时间随失败次数递增。

**错误分类**（[`failover-error.ts`](../../openclaw-snapshots/20260605/src/agents/failover-error.ts)）：`auth`、`rate_limit`、`overloaded`、`timeout`、`billing`、`context_overflow`、`model_not_found`、`image_size`、`session_expired`、`unknown`。

## API Key 解析

[`model-auth.ts`](../../openclaw-snapshots/20260605/src/agents/model-auth.ts) 中的优先顺序：

1. **环境变量**：配置中使用 `${VARNAME}` 语法
2. **认证配置**：存储在 `~/.openclaw/agents/{agentId}/profiles.json`（类型：`api_key`、`token`、`oauth`）
3. **系统钥匙串**：系统钥匙串集成
4. **配置字段**：YAML 配置中的内联值

GitHub Copilot 使用短效期 OAuth Token——通过 `resolveCopilotApiToken()` 处理，带有定时刷新。

## Provider 配置

```yaml
models:
  providers:
    my-provider:
      baseUrl: "https://custom-api.example.com"
      api: "openai-completions"       # or anthropic-messages, etc.
      authHeader: true
      headers:
        custom-header: "${SECRET_REF}"
      models:
        - id: "my-model"
          contextWindow: 128000
          maxTokens: 4096
```

## 调用管道

1. **消息编译**：加载会话记录，按历史限制过滤，按 Provider 特性清理
2. **模型选择**：先尝试主模型，再尝试备选候选。跳过冷却中的配置。
3. **载荷组装**：消息 + 工具（Provider 特定 Schema）+ 系统提示词 + 参数
4. **Provider 覆盖应用**：请求头、Beta 标志、缓存设置、存储标志
5. **流式调用**：通过包装的 `streamFn` 进行 SSE 或分块响应
6. **流处理**：解析增量数据，累积文本 + 工具调用，推送到 UI
7. **工具调用执行**：本地调用或通过网关调用，收集结果
8. **工具结果提交**：添加到历史记录，截断大结果，回到步骤 1 循环
9. **会话持久化**：追加到 JSONL，跟踪用量

## 流式包装器

每个 Provider 有特定的流式包装器：

| Provider | 包装器 | 关键行为 |
|----------|--------|---------|
| **Anthropic** | [`anthropic-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/anthropic-stream-wrappers.ts) | Beta 头合并、context-1m 支持、缓存保留模式、OAuth Key 检测 |
| **OpenAI** | [`openai-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/openai-stream-wrappers.ts) | Responses API `store` 标志、服务端压缩（`context_management`）、服务层级选择 |
| **Google** | [`google.ts`](../../openclaw-snapshots/20260605/src/agents/google.ts) | 跨会话消息前缀、思考签名清理、轮次排序引导、图片清理 |
| **其他** | [`proxy-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/proxy-stream-wrappers.ts) | 通用代理流式处理 |

## Token 计数与上下文窗口

- 每个模型的 `contextWindow` 来自目录（例如 Opus 4.6 为 200K）
- 默认值：未指定时 `DEFAULT_CONTEXT_TOKENS = 128_000`
- 预算：系统提示词预留后约 90% 的窗口空间
- 历史限制：`limitHistoryTurns()` 按数量预过滤
- 压缩：接近限制时总结旧轮次（最多 3 次尝试）
- OpenAI Responses API：在 70% 阈值时进行服务端压缩

## Provider 特殊处理

| Provider | 特性 | 应对方案 |
|----------|------|---------|
| Anthropic | 原生工具 Schema，Beta 功能 | 转换为原生格式；添加 `anthropic-beta` 头 |
| Google/Gemini | 函数调用必须跟在用户轮次之后；Schema 关键字支持有限 | 注入引导轮次；清理 Schema；移除 `<thought>` 块 |
| OpenAI | Responses API `store` 标志 | 根据配置强制/移除 |
| OpenRouter | 透传代理 | 从模型 ID 自动检测上游 Provider |
| Ollama/vLLM | 需要虚拟 API Key | 检测缺失的 Key；提供提示 |
| GitHub Copilot | 短效期 OAuth Token | Token 交换 + 定时刷新 |
| Mistral | 严格的 9 字符工具调用 ID | `transcriptToolCallIdMode: "strict9"` |
| 推理模型 | 扩展思考（Anthropic 4.6、DeepSeek） | 可配置思考级别：off/minimal/low/medium/high/xhigh/adaptive |

## Provider 支持文件（`src/providers/`）

一个小型辅助目录，包含不适合放在主 Agent 模型路由中的 Provider 特定逻辑：

| 文件 | 用途 |
|------|------|
| [`github-copilot-auth.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-auth.ts) | Copilot OAuth 流程——设备代码授权、Token 持久化 |
| [`github-copilot-token.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-token.ts) | 短效期 Token 交换 + 定时刷新（Token 过期频繁） |
| [`github-copilot-models.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-models.ts) | 从 Copilot API 动态发现模型（可用模型因订阅而异） |
| `google-shared.*.ts` | Google/Gemini 轮次排序——确保函数调用结果始终跟在用户轮次之后（Gemini API 要求） |
| [`kilocode-shared.ts`](../../openclaw-snapshots/20260605/src/providers/kilocode-shared.ts) | Kilocode Provider 共享工具函数 |
| [`qwen-portal-oauth.ts`](../../openclaw-snapshots/20260605/src/providers/qwen-portal-oauth.ts) | Qwen/Alibaba ModelStudio OAuth Token 管理 |

这些文件被 `src/agents/` 中的流式包装器和模型解析代码使用。之所以单独存放，是因为它们包含的是 Provider 特定但非 Agent 特定的认证/Token 生命周期逻辑。
