# 语音通话

## 依赖库

多个电话服务提供商 API：**Twilio**、**Telnyx**、**Plivo**、**Mock**（测试用）。通过 `VoiceCallProvider` 接口实现提供商无关性。**OpenAI API** 用于语音转文本（Whisper）和文本转语音。

## 认证方式

| 提供商 | 凭据 |
|--------|------|
| Twilio | Account SID + Auth Token（HTTP Basic Auth） |
| Telnyx | API Key v2 + Connection ID + Public Key（Webhook 验证） |
| Plivo | Auth ID + Auth Token（HMAC-SHA256 签名） |
| Mock | 无 |

每个提供商的 Webhook 签名方式不同 — 处理前需先验证。

## 消息类型

- **语音通话**：外呼/来电
- **文本转语音**：流式或播放
- **语音转文本**：实时或批量转录
- **通话模式**：`"notify"`（消息 + 挂断）或 `"conversation"`（交互式）
- **IVR**：交互式语音应答模式

## 媒体处理

- **音频流**：Twilio Media Streams（WebSocket），用于实时双向音频
- **文本转语音提供商**：OpenAI（可配置模型/语音）、ElevenLabs（voice ID、model ID）、Amazon Polly（Twilio 原生支持，通过 TwiML）
- **语音转文本**：OpenAI Realtime API 或标准 Whisper
- **回声消除**：提供商级别处理

## 速率限制

由提供商处理通话限制。内存中跟踪最大并发通话数。最大通话时长：每次通话可配置 `maxDurationSeconds`，超时自动挂断。

## 支持范围

**仅电话号码**：一对一通话（收发均为 E.164 格式）。不支持群组。来电策略：`"disabled"` | `"allowlist"` | `"pairing"` | `"open"`。

## 连接管理

- **Webhook 服务器**：本地 HTTP，端口 3334，绑定 127.0.0.1
- **隧道**：可选 ngrok 或 Tailscale，用于公开 Webhook
- **状态持久化**：`~/.openclaw/voice-calls/calls.jsonl` — 重启时恢复，并向提供商验证
- **端口冲突处理**：启动失败时清理资源

## 关键配置

```yaml
channels.voice-call:
  provider: "twilio"         # twilio | telnyx | plivo | mock
  fromNumber: "+1234567890"
  toNumber: null             # default recipient
  enabled: true

  twilio:
    accountSid: "..."
    authToken: "..."
  telnyx:
    apiKey: "..."
    connectionId: "..."
    publicKey: "..."
  plivo:
    authId: "..."
    authToken: "..."

  inboundPolicy: "disabled"
  allowFrom: []
  inboundGreeting: null

  outbound:
    defaultMode: "notify"    # notify | conversation
    notifyHangupDelaySec: 3
  ringTimeoutMs: 30000
  maxDurationSeconds: 300

  serve:
    port: 3334
    bind: "127.0.0.1"
    path: "/voice/webhook"
  publicUrl: null

  streaming:
    enabled: false
    openaiApiKey: null
    sttModel: "whisper-1"
    streamPath: "/voice/stream"

  tts:
    provider: "openai"       # openai | elevenlabs | polly
    openai:
      model: "tts-1"
      voice: "alloy"
      apiKey: null

  tunnel:
    provider: "none"         # none | ngrok | tailscale-serve | tailscale-funnel
    ngrokAuthToken: null
    ngrokDomain: null
```

## 平台特性

- **Twilio Media Streams**：WebSocket 双向音频；需要特殊设置
- **Twilio 签名**：使用排序后的 POST 参数进行 HMAC-SHA1；URL 必须完全匹配
- **Twilio TwiML**：基于 XML 的响应格式，动态生成
- **Telnyx Ed25519**：使用 Ed25519 签名而非 HMAC；需要导入公钥
- **Plivo 双重签名**：V3（排序参数）和 V2（旧版 base64 nonce）
- **重放保护**：提供商特定，10 分钟窗口，10K 条缓存
- **ngrok 免费版变通方案**：信任回环转发头以重建公共 URL
- **通话状态持久化**：JSONL 存储；重启时恢复并验证
- **提供商事件规范化**：将提供商事件映射为统一的 `NormalizedEvent` 模式
- **最大时长计时器**：主动监控；重启后仍然有效
- **Host 头注入防护**：验证主机名格式（RFC 1123 + ngrok 域名）
