# SMS (Twilio)

## Overview

OpenClaw can receive and send SMS through a Twilio phone number or Messaging Service. The Gateway registers an inbound webhook route, validates Twilio request signatures by default, and sends replies back through Twilio's Messages API.

## Library

Twilio Messages API (REST). No external SDK — direct HTTPS requests with signature validation via `X-Twilio-Signature`.

## Authentication

- **Account SID**: from Twilio console (`ACxxxxxxxx...`)
- **Auth Token**: from Twilio console
- **Sender**: `fromNumber` (E.164, e.g. `+15551234567`) or `messagingServiceSid` (`MGxxxxxxxx...`)
- **Env**: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` (or `TWILIO_SMS_FROM`), `SMS_PUBLIC_WEBHOOK_URL`
- `authToken` also accepts SecretRef

## Quick Setup

```json5
{
  channels: {
    sms: {
      enabled: true,
      accountSid: "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
      authToken: "twilio-auth-token",
      fromNumber: "+15551234567",
      publicWebhookUrl: "https://gateway.example.com/webhooks/sms",
      dmPolicy: "pairing",
    },
  },
}
```

Point Twilio at the webhook URL: in Twilio **Phone Numbers > Manage > Active numbers**, set **A message comes in** to `https://gateway.example.com/webhooks/sms` via HTTP `POST`.

Then start the gateway and approve the first sender:

```bash
openclaw pairing list sms
openclaw pairing approve sms <CODE>
```

## Message Types

- **Inbound/Outbound**: text (plain text only; markdown stripped, fenced code blocks flattened, links preserved)
- **No**: images, voice, or rich media via this channel
- Long replies are chunked before sending

## Access Control

`channels.sms.dmPolicy`:
- `pairing` (default) — unknown senders receive a pairing code; approve via CLI
- `allowlist` — only senders in `allowFrom` (E.164 numbers) can chat
- `open` — allow all (requires `allowFrom: ["*"]`)
- `disabled`

## Rate Limiting

No explicit implementation. Relies on Twilio API rate limits.

## Connection Management

Webhook (push): inbound messages arrive via HTTP POST from Twilio. No long-polling mode. `publicWebhookUrl` must be publicly reachable HTTPS. Default webhook path: `/webhooks/sms`.

Tail-scale Funnel example for local testing:

```bash
tailscale funnel --bg --set-path /webhooks/sms http://127.0.0.1:<gateway-port>/webhooks/sms
```

## Key Config

```yaml
channels.sms:
  enabled: true
  accountSid: "ACxx..."
  authToken: "..."                       # or SecretRef
  fromNumber: "+15551234567"             # OR messagingServiceSid: "MGxx..."
  publicWebhookUrl: "https://..."
  webhookPath: "/webhooks/sms"           # default
  dmPolicy: "pairing"
  allowFrom: []
  defaultTo: null
  dangerouslyDisableSignatureValidation: false
```

## Multi-Account Config

Each account should use a distinct `webhookPath`:

```json5
{
  channels: {
    sms: {
      accounts: {
        support: {
          enabled: true,
          accountSid: "ACxx...",
          authToken: "...",
          fromNumber: "+15551234567",
          publicWebhookUrl: "https://gateway.example.com/webhooks/sms/support",
          webhookPath: "/webhooks/sms/support",
          dmPolicy: "allowlist",
          allowFrom: ["+15557654321"],
        },
      },
    },
  },
}
```

## Webhook Security

By default, OpenClaw validates `X-Twilio-Signature` using `publicWebhookUrl` and `authToken`. `publicWebhookUrl` must be byte-for-byte identical to the URL configured in Twilio (including scheme, host, path, query string).

For local testing only: `dangerouslyDisableSignatureValidation: true`. Do not use on a public Gateway.

## Sending SMS

```bash
openclaw message send --channel sms --target sms:+15551234567 --message "hello"
# or, when implicit channel selection needed:
openclaw message send --target twilio-sms:+15551234567 --message "hello"
```

## Platform Quirks

- If both `fromNumber` and `messagingServiceSid` are present, `fromNumber` takes precedence
- Trial Twilio accounts can only send to verified numbers
- Inbound SMS coexists with Voice Call on the same Twilio number — configure SMS and Voice webhooks separately
- `sms:` prefix in targets may conflict with iMessage's `sms:` service prefix; use `twilio-sms:` for implicit channel selection

## Troubleshooting

- **Twilio returns 403**: `publicWebhookUrl` does not match URL configured in Twilio — check scheme, host, path, query string byte-for-byte
- **No pairing request appears**: Twilio webhook URL not pointing at the Gateway; verify path and method (`POST`)
- **Outbound sends fail**: verify `accountSid`, `authToken`, and `fromNumber`/`messagingServiceSid` are resolved
- **Agent does not answer**: check `dmPolicy` and `allowFrom`; with `pairing`, the sender must be approved first
