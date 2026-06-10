# Model Routing & Providers

## Provider Abstraction

All providers implement a unified interface via the Pi SDK's `Model<Api>` type. Common properties: `id`, `name`, `api`, `provider`, `baseUrl`, `reasoning`, `input`, `cost`, `contextWindow`, `maxTokens`, `headers`, `compat`.

Provider IDs normalized via `normalizeProviderId()` (e.g., `"z.ai"` → `"zai"`, `"bedrock"` → `"amazon-bedrock"`).

**Provider capabilities registry** maps provider → tool schema format, reasoning block handling, turn validation quirks.

## Supported Providers

As of the 20260405 snapshot, AI providers are bundled as extensions in `extensions/` rather than embedded in `src/providers/`. Provider extensions register themselves via `registerProvider()` in the plugin SDK.

**Major**:
- Anthropic, Amazon Bedrock, Amazon Bedrock Mantle, OpenAI, Azure OpenAI, Google Gemini, Mistral, GitHub Copilot

**Proxy/Aggregator**:
- OpenRouter, LiteLLM, CloudFlare AI Gateway, Vercel AI Gateway

**Inference Servers**:
- Ollama, vLLM, SGLang, Hugging Face

**Regional/Chinese**:
- BytePlus/Volcengine, Doubao, Qwen/Alibaba (ModelStudio), Moonshot/Kimi, Minimax, Baidu Qianfan, Xiaomi, DeepSeek, StepFun

**Coding-specific**:
- Kilocode, OpenCode Zen, Kimi Coding, BytePlus Plan

**Audio/Voice providers**:
- Deepgram (STT), ElevenLabs (TTS + realtime voice)

**Community**:
- Venice, Together, Fireworks, Groq, Perplexity, xAI, NVIDIA, Fal

**Dynamic discovery**: models auto-discovered from `~/.openclaw/agents/{agentId}/models.json`, populated by Pi SDK's `ModelRegistry`.

## Model Selection

Resolution order in [`model-selection.ts`](../../openclaw-snapshots/20260605/src/agents/model-selection.ts):

1. **Agent-specific override**: `agents.{id}.model.primary`
2. **Global default**: `agents.defaults.model`
3. **Model aliases**: `agents.defaults.models.{provider/model}.alias` → user-friendly names (e.g., `opus` → `anthropic/claude-opus-4-6`)
4. **Default fallback**: `anthropic/claude-opus-4-6`

Model can be string (`"anthropic/claude-opus-4-6"`) or object (`{primary: "...", fallback: [...]}`).

**Model allowlist**: `agents.defaults.models` defines allowed models. Empty = any; explicit list restricts selection.

## Fallback Logic

When a model fails, [`model-fallback.ts`](../../openclaw-snapshots/20260605/src/agents/model-fallback.ts) orchestrates recovery:

```
Primary Model → fail → Auth Profile Rotation → fail → Next Fallback → ... → Last Resort
```

**Trigger conditions**: network errors, rate limit (429), model unavailable (404), context overflow, auth failures.

**Auth profile rotation**: failed profiles marked with cooldown timer. `isProfileInCooldown()` checks before retry. Cooldown duration escalates per-failure.

**Error classification** ([`failover-error.ts`](../../openclaw-snapshots/20260605/src/agents/failover-error.ts)): `auth`, `rate_limit`, `overloaded`, `timeout`, `billing`, `context_overflow`, `model_not_found`, `image_size`, `session_expired`, `unknown`.

## API Key Resolution

Priority order in [`model-auth.ts`](../../openclaw-snapshots/20260605/src/agents/model-auth.ts):

1. **Environment variable**: `${VARNAME}` syntax in config
2. **Auth profile**: stored in `~/.openclaw/agents/{agentId}/profiles.json` (types: `api_key`, `token`, `oauth`)
3. **Keychain**: system keychain integration
4. **Config field**: inline in config YAML

GitHub Copilot uses OAuth token with short expiry — handled via `resolveCopilotApiToken()` with scheduled refresh.

## Provider Configuration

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

## Invocation Pipeline

1. **Message compilation**: load transcript, filter by history limit, sanitize per provider
2. **Model selection**: try primary, then fallback candidates. Skip profiles in cooldown.
3. **Payload assembly**: messages + tools (provider-specific schema) + system prompt + params
4. **Provider overrides applied**: headers, beta flags, cache settings, store flags
5. **Streaming invocation**: SSE or chunked response via wrapped `streamFn`
6. **Stream processing**: parse deltas, accumulate text + tool calls, emit to UI
7. **Tool call execution**: invoke locally or via gateway, collect results
8. **Tool result submission**: add to history, truncate large results, loop back to step 1
9. **Session persistence**: append to JSONL, track usage

## Streaming Wrappers

Each provider has specific stream wrappers:

| Provider | Wrapper | Key Behavior |
|----------|---------|-------------|
| **Anthropic** | [`anthropic-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/anthropic-stream-wrappers.ts) | Beta header merging, context-1m support, cache retention modes, OAuth key detection |
| **OpenAI** | [`openai-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/openai-stream-wrappers.ts) | Responses API `store` flag, server-side compaction (`context_management`), service tier selection |
| **Google** | [`google.ts`](../../openclaw-snapshots/20260605/src/agents/google.ts) | Inter-session message prefixing, thought signature sanitization, turn ordering bootstrap, image sanitization |
| **Others** | [`proxy-stream-wrappers.ts`](../../openclaw-snapshots/20260605/src/agents/proxy-stream-wrappers.ts) | Generic proxy streaming |

## Token Counting & Context Window

- Per-model `contextWindow` from catalog (e.g., 200K for Opus 4.6)
- Default: `DEFAULT_CONTEXT_TOKENS = 128_000` if unspecified
- Budget: ~90% of window after system prompt reservation
- History limiting: `limitHistoryTurns()` pre-filters by count
- Compaction: summarize old turns when approaching limit (max 3 attempts)
- OpenAI Responses API: server-side compaction at 70% threshold

## Provider Quirks

| Provider | Quirk | Workaround |
|----------|-------|-----------|
| Anthropic | Native tool schema, beta features | Convert to native format; add `anthropic-beta` header |
| Google/Gemini | Function calls must follow user turn; limited schema keywords | Inject bootstrap turn; sanitize schema; strip `<thought>` blocks |
| OpenAI | Responses API `store` flag | Force/strip per config |
| OpenRouter | Pass-through proxy | Auto-detect upstream provider from model ID |
| Ollama/vLLM | Requires dummy API key | Detect missing key; provide hint |
| GitHub Copilot | Short-lived OAuth token | Token exchange + scheduled refresh |
| Mistral | Strict 9-char tool call IDs | `transcriptToolCallIdMode: "strict9"` |
| Reasoning models | Extended thinking (Anthropic 4.6, DeepSeek) | Configurable thinking level: off/minimal/low/medium/high/xhigh/adaptive |

## Provider Support Files (`src/providers/`)

A small auxiliary directory with provider-specific logic that doesn't fit in the main agent model routing:

| File | Purpose |
|------|---------|
| [`github-copilot-auth.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-auth.ts) | Copilot OAuth flow — device code grant, token persistence |
| [`github-copilot-token.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-token.ts) | Short-lived token exchange + scheduled refresh (tokens expire frequently) |
| [`github-copilot-models.ts`](../../openclaw-snapshots/20260605/src/providers/github-copilot-models.ts) | Dynamic model discovery from Copilot API (available models vary by subscription) |
| `google-shared.*.ts` | Google/Gemini turn ordering — ensures function call results always follow a user turn (Gemini API requirement) |
| [`kilocode-shared.ts`](../../openclaw-snapshots/20260605/src/providers/kilocode-shared.ts) | Kilocode provider shared utilities |
| [`qwen-portal-oauth.ts`](../../openclaw-snapshots/20260605/src/providers/qwen-portal-oauth.ts) | Qwen/Alibaba ModelStudio OAuth token management |

These are consumed by the streaming wrappers and model resolution code in `src/agents/`. The separation exists because they contain auth/token lifecycle logic that is provider-specific but not agent-specific.
