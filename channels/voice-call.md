# Voice Call

## Library

Multiple telephony provider APIs: **Twilio**, **Telnyx**, **Plivo**, **Mock** (testing). Provider-agnostic via `VoiceCallProvider` interface. **OpenAI APIs** for STT (Whisper) and TTS.

## Authentication

| Provider | Credentials |
|----------|------------|
| Twilio | Account SID + Auth Token (HTTP Basic Auth) |
| Telnyx | API Key v2 + Connection ID + Public Key (webhook verification) |
| Plivo | Auth ID + Auth Token (HMAC-SHA256 signature) |
| Mock | None |

Each provider signs webhooks differently — verified before processing.

## Message Types

- **Voice calls**: outbound/inbound phone calls
- **TTS**: streaming or playback
- **STT**: real-time or batch transcription
- **Call modes**: `"notify"` (message + hangup) or `"conversation"` (interactive)
- **IVR**: interactive voice response patterns

## Media Handling

- **Audio streaming**: Twilio Media Streams (WebSocket) for real-time bidirectional audio
- **TTS providers**: OpenAI (model/voice configurable), ElevenLabs (voice ID, model ID), Amazon Polly (Twilio native via TwiML)
- **STT**: OpenAI Realtime API or standard Whisper
- **Echo cancellation**: provider-level

## Rate Limiting

Provider handles call limits. Max concurrent calls tracked in-memory. Max duration: configurable `maxDurationSeconds` per call with auto-hangup.

## Support

**Phone numbers only**: one-to-one calls (from/to E.164). No groups. Inbound policy: `"disabled"` | `"allowlist"` | `"pairing"` | `"open"`.

## Connection Management

- **Webhook server**: local HTTP on port 3334, bind 127.0.0.1
- **Tunneling**: optional ngrok or Tailscale for public webhook
- **State persistence**: `~/.openclaw/voice-calls/calls.jsonl` — restored on restart with provider verification
- **Port collision handling**: cleans up resources on startup failure

## Key Config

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

## Platform Quirks

- **Twilio Media Streams**: WebSocket bidirectional audio; requires special setup
- **Twilio signature**: HMAC-SHA1 with sorted POST params; URL must match exactly
- **Twilio TwiML**: XML-based response format, dynamically generated
- **Telnyx Ed25519**: uses Ed25519 signatures, not HMAC; requires public key import
- **Plivo dual signature**: V3 (sorted params) and V2 (legacy base64 nonce)
- **Replay protection**: provider-specific, 10-minute window, 10K-entry cache
- **ngrok free tier workaround**: trusts loopback forwarded headers to reconstruct public URL
- **Call state persistence**: JSONL storage; restores and verifies on restart
- **Provider event normalization**: maps provider events to unified `NormalizedEvent` schema
- **Max duration timer**: actively monitored; survives restart
- **Host header injection protection**: validates hostname format (RFC 1123 + ngrok domains)
