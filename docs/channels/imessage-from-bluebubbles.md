# iMessage: Migration from BlueBubbles

Migration guide for moving from `channels.bluebubbles` to the bundled iMessage plugin. BlueBubbles support was removed; OpenClaw supports iMessage through `steipete/imsg` only.

The bundled `imessage` plugin reaches the same private API surface as BlueBubbles (`react`, `edit`, `unsend`, `reply`, `sendWithEffect`, group management, attachments) by driving [`steipete/imsg`](https://github.com/steipete/imsg) over JSON-RPC. If you already run a Mac with `imsg` installed, you can drop the BlueBubbles server and let the plugin talk to Messages.app directly.

## What imsg Does

`imsg` is a local macOS CLI for Messages. OpenClaw starts `imsg rpc` as a child process and talks JSON-RPC over stdin/stdout. There is no HTTP server, webhook URL, background daemon, or port to expose.

- Reads come from `~/Library/Messages/chat.db` using a read-only SQLite handle
- Live inbound messages come from `imsg watch`, which follows `chat.db` filesystem events with a polling fallback
- Sends use Messages.app automation for normal text and file sends
- Advanced actions (read receipts, typing indicators, rich sends, edit, unsend, threaded reply, tapbacks, group management) require `imsg launch`, which injects the helper into Messages.app and requires SIP disabled

## Migration Checklist

1. Verify `imsg` directly: `imsg chats`, `imsg history`, `imsg send`, `imsg rpc --help`
2. Copy behavior keys from `channels.bluebubbles` to `channels.imessage`: `dmPolicy`, `allowFrom`, `groupPolicy`, `groupAllowFrom`, `groups`, `includeAttachments`, `attachmentRoots`, `mediaMaxMb`, `textChunkLimit`, `coalesceSameSenderDms`, `actions`
3. Drop transport keys that no longer exist: `serverUrl`, `password`, webhook URLs
4. If the Gateway is not running on the Messages Mac, set `channels.imessage.cliPath` to an SSH wrapper and `remoteHost` for remote attachment fetches
5. Enable `channels.imessage`, run `openclaw channels status --probe --channel imessage`
6. Test one DM, one allowed group, attachments, and every private API action you expect
7. Delete the BlueBubbles server and old `channels.bluebubbles` config after verification

## Config Translation

| BlueBubbles | bundled iMessage | Notes |
|------------|------------------|-------|
| `channels.bluebubbles.enabled` | `channels.imessage.enabled` | Same semantics |
| `channels.bluebubbles.serverUrl` | *(removed)* | No REST server — plugin spawns `imsg rpc` over stdio |
| `channels.bluebubbles.password` | *(removed)* | No webhook authentication needed |
| *(implicit)* | `channels.imessage.cliPath` | Path to `imsg` (default `imsg`); use a wrapper script for SSH |
| *(implicit)* | `channels.imessage.remoteHost` | `host` or `user@host` — only when `cliPath` is an SSH wrapper |
| `channels.bluebubbles.dmPolicy` | `channels.imessage.dmPolicy` | Same values |
| `channels.bluebubbles.allowFrom` | `channels.imessage.allowFrom` | Pairing approvals carry over by handle |
| `channels.bluebubbles.groupPolicy` | `channels.imessage.groupPolicy` | Same values |
| `channels.bluebubbles.groupAllowFrom` | `channels.imessage.groupAllowFrom` | Same |
| `channels.bluebubbles.groups` | `channels.imessage.groups` | **Copy verbatim** — see Group Registry Footgun below |
| `channels.bluebubbles.includeAttachments` | `channels.imessage.includeAttachments` | **Off by default** — must re-set explicitly; inbound photos silently dropped if missing |
| `channels.bluebubbles.mediaMaxMb` | `channels.imessage.mediaMaxMb` | Default 16 MB on iMessage (BlueBubbles default was 8 MB) |
| `channels.bluebubbles.textChunkLimit` | `channels.imessage.textChunkLimit` | Default 4000 on both |
| `channels.bluebubbles.coalesceSameSenderDms` | `channels.imessage.coalesceSameSenderDms` | Same opt-in; DM-only |
| `channels.bluebubbles.actions.*` | `channels.imessage.actions.*` | Per-action toggles: `reactions`, `edit`, `unsend`, `reply`, `sendWithEffect`, `renameGroup`, `setGroupIcon`, `addParticipant`, `removeParticipant`, `leaveGroup`, `sendAttachment` |

## Group Registry Footgun

The bundled iMessage plugin runs **two** separate group allowlist gates. Both must pass:

1. **Sender allowlist** (`channels.imessage.groupAllowFrom`) — matches by sender handle, `chat_guid`, `chat_identifier`, or `chat_id`
2. **Group registry** (`channels.imessage.groups`) — with `groupPolicy: "allowlist"`, requires either a `groups: { "*": { ... } }` wildcard or an explicit per-`chat_id` entry

If gate 1 passes but gate 2 fails, the message is silently dropped. The most common migration failure: operators copy `groupAllowFrom` and `groupPolicy` but skip the `groups` block, because the BlueBubbles `groups: { "*": { "requireMention": true } }` looks like a mention setting — but it's load-bearing for the registry gate.

Minimum config to keep group messages flowing:

```json5
{
  channels: {
    imessage: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15555550123", "chat_guid:any;-;..."],
      groups: {
        "*": { requireMention: true },
      },
    },
  },
}
```

The Gateway emits two `warn`-level signals for this misconfiguration:
- A one-time startup warn when `groupPolicy: "allowlist"` is set but `groups` is empty
- A one-time per-`chat_id` warn the first time a specific group is dropped at runtime

## Action Parity

| Action | legacy BlueBubbles | bundled iMessage |
|--------|-------------------|-----------------|
| Send text / SMS fallback | ✅ | ✅ |
| Send media (photo, video, file, voice) | ✅ | ✅ |
| Threaded reply | ✅ | ✅ |
| Tapback (`react`) | ✅ | ✅ |
| Edit / unsend (macOS 13+ recipients) | ✅ | ✅ |
| Send with screen effect | ✅ | ✅ |
| Rich text (bold/italic/underline/strikethrough) | ✅ | ✅ |
| Rename group / set group icon | ✅ | ✅ |
| Add / remove participant, leave group | ✅ | ✅ |
| Read receipts and typing indicator | ✅ | ✅ (gated on private API probe) |
| Same-sender DM coalescing | ✅ | ✅ (opt-in, DM-only) |
| Catchup after gateway downtime | ✅ (webhook replay) | ✅ (opt-in via `catchup.enabled`) |

## Pairing, Sessions, and ACP Bindings

- **Pairing approvals** carry over by handle — `allowFrom` recognizes the same `+15555550123` / `user@example.com` strings
- **Sessions** are scoped per agent + chat; old session keys under BlueBubbles do not carry into iMessage sessions
- **ACP bindings** referencing `match.channel: "bluebubbles"` must be updated to `"imessage"`

## No Rollback

There is no supported BlueBubbles runtime to switch back to. If iMessage verification fails, set `channels.imessage.enabled: false`, restart the Gateway, fix the `imsg` blocker, and retry the cutover.
