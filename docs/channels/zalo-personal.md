# Zalo Personal (User Account)

Status: experimental. Automates a **personal Zalo account** via native `zca-js` inside OpenClaw. Bundled plugin — normal packaged builds do not need a separate install.

> **Warning:** This is an unofficial integration and may result in account suspension or ban. Use at your own risk.

## Library

**zca-js** — in-process Zalo client library. No external `zca`/`openzca` CLI binary required. Runs entirely inside OpenClaw.

## Channel ID

`zalouser` — kept distinct from `zalo` (the Zalo Bot API channel) to make it explicit this automates a personal user account.

## Authentication

- **QR login** (primary): `openclaw channels login --channel zalouser` → scan QR with Zalo mobile app
- **Credential persistence**: stored in OpenClaw state directory under `zalouser` profile
- **Multi-profile**: separate credentials per profile; profile selection via config `profile` field, or env `ZALOUSER_PROFILE` / `ZCA_PROFILE` (legacy fallback)

Profile resolution order: explicit `profile` in config → `ZALOUSER_PROFILE` → `ZCA_PROFILE` → account id (or `default`).

## Quick Setup

```bash
openclaw channels login --channel zalouser
```

Enable the channel:

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      dmPolicy: "pairing",
    },
  },
}
```

Restart the gateway. First DM contact triggers a pairing code — approve it:

```bash
openclaw pairing list zalouser
openclaw pairing approve zalouser <code>
```

## Message Types

- Text, images/photos, voice, attachments, link messages
- Typing events (sent before reply as best-effort)
- Reactions: `react` action; use `remove: true` to remove a specific emoji reaction
- Delivered + seen acknowledgements (best-effort, when event metadata is present)

No threads. Outbound text chunked to ~2000 characters (Zalo client limits).

## Media Handling

- **Inbound**: images (with width/height metadata), videos, voice (TTL-based temporary URLs), attachments
- **Outbound**: attachments via `uploadAttachment()` with buffer or file path
- **Local roots**: configurable via `mediaLocalRoots`

## Access Control (DMs)

`channels.zalouser.dmPolicy`: `pairing` (default), `allowlist`, `open`, `disabled`.

`channels.zalouser.allowFrom` should use stable Zalo user IDs. Can reference static sender access groups (`accessGroup:<name>`). If a raw name remains in config, startup resolves it only when `channels.zalouser.dangerouslyAllowNameMatching: true` is enabled; otherwise sender checks are ID-only.

## Group Access

Default: `channels.zalouser.groupPolicy = "open"` (groups allowed).

Restrict to allowlist:

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["1471383327500481391"],
      groups: {
        "123456789": { allow: true },
      },
    },
  },
}
```

- `groupAllowFrom`: controls which senders in allowed groups trigger the bot; falls back to `allowFrom` when unset
- `groups.<id>.requireMention`: whether group replies require a mention (default: `true`). Quoting a bot message counts as an implicit mention
- Group allowlist matching is ID-only by default; enable `channels.zalouser.dangerouslyAllowNameMatching: true` for name-based matching (break-glass compatibility mode)
- When a group message is skipped due to mention requirement, OpenClaw stores it as pending group history and includes it on the next processed group message
- `channels.zalouser.historyLimit`: group history limit (fallback: `messages.groupChat.historyLimit`, default 50)

Example with mention config:

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groups: {
        "*": { allow: true, requireMention: true },
        "Work Chat": { allow: true, requireMention: false },
      },
    },
  },
}
```

## Rate Limiting

No explicit rate limiting. Listener watchdog: 30-second check interval, 35-second max gap. Auto-retry on connection loss.

## Connection Management

Listener-based WebSocket connection. Auto-restart on close. Member info fetched during group init in chunks of 80. Group context cached (5-min TTL, 500-entry limit).

## Multi-Account

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      defaultAccount: "default",
      accounts: {
        work: { enabled: true, profile: "work" },
      },
    },
  },
}
```

## Finding IDs

```bash
openclaw directory self --channel zalouser
openclaw directory peers list --channel zalouser --query "name"
openclaw directory groups list --channel zalouser --query "work"
```

## Key Config

```yaml
channels.zalouser:
  profile: null
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "open"
  groupAllowFrom: []
  historyLimit: 20
  groups: {}
  dangerouslyAllowNameMatching: false
```

## Platform Quirks

- Credentials format: imei, userAgent, language, cookie (JSON serializable)
- Group member fetch: chunks at 80 members max
- Message type: numeric enum
- Emoji reactions: icon field (icon object or string)
- Profile-based isolation: separate API instances per profile

## Troubleshooting

- **Login doesn't stick**: run `openclaw channels status --probe`; re-login with `openclaw channels logout --channel zalouser && openclaw channels login --channel zalouser`
- **Allowlist/group name didn't resolve**: use numeric IDs in `allowFrom`/`groupAllowFrom` and stable group IDs in `groups`; enable `dangerouslyAllowNameMatching` if you truly need name-based matching
- **Upgraded from old CLI-based setup**: remove any old external `zca` process assumptions — the channel runs fully in-process without external CLI binaries
