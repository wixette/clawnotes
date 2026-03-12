# Gateway ↔ Channels Architecture

## Dependency Direction

**Unidirectional: Gateway → Channels.** Zero files in `src/channels/` import from `src/gateway/`. The gateway orchestrates channel lifecycles by pulling from the channel plugin registry; channels are fully decoupled from gateway internals.

```
Gateway (server.impl.ts)
  │ creates
  ▼
ChannelManager (server-channels.ts)
  │ loads plugins from
  ▼
Channel Plugin Registry (channels/plugins/index.ts)
  │ each plugin implements
  ▼
ChannelPlugin interface (channels/plugins/types.plugin.ts)
```

## The ChannelPlugin Contract

Every channel — built-in or external extension — implements `ChannelPlugin<ResolvedAccount>`. The interface is a bag of optional **adapter slots**:

```typescript
type ChannelPlugin<ResolvedAccount> = {
  id: ChannelId;
  meta: ChannelMeta;                    // UI labels, docs links
  capabilities: ChannelCapabilities;    // Feature matrix (threads, polls, reactions, etc.)

  // Required
  config: ChannelConfigAdapter;         // Account CRUD, enable/disable

  // Lifecycle
  gateway?: ChannelGatewayAdapter;      // start/stop listeners, QR login, logout
  setup?: ChannelSetupAdapter;          // Onboarding wizard hooks
  auth?: ChannelAuthAdapter;            // Login flows

  // Messaging
  outbound?: ChannelOutboundAdapter;    // Send text/media/polls
  messaging?: ChannelMessagingAdapter;  // Target resolution

  // Security
  security?: ChannelSecurityAdapter;    // DM policy, allowlists
  pairing?: ChannelPairingAdapter;      // Allow-from management

  // Features
  groups?: ChannelGroupAdapter;         // Mention requirements, tool policy per group
  commands?: ChannelCommandAdapter;     // Native command gating
  directory?: ChannelDirectoryAdapter;  // User/group lookup
  actions?: ChannelMessageActionAdapter;// Polls, reactions, buttons
  heartbeat?: ChannelHeartbeatAdapter;  // Keep-alive
  status?: ChannelStatusAdapter;        // Health probes, account snapshots
};
```

Channels never need to know about the gateway. They receive a `ChannelGatewayContext` with config, abort signal, status getter/setter, and an optional `channelRuntime` SDK for dispatching replies and resolving routes.

## ChannelManager — The Gateway's Orchestration Layer

Created in `server.impl.ts` during gateway startup. Lives in `server-channels.ts`.

```typescript
type ChannelManager = {
  startChannels(): Promise<void>;            // Auto-start all configured channels
  startChannel(id, accountId?): Promise<void>;
  stopChannel(id, accountId?): Promise<void>;
  markChannelLoggedOut(id, cleared, accountId?): void;
  getRuntimeSnapshot(): ChannelRuntimeSnapshot;
  isManuallyStopped(id, accountId): boolean;
  resetRestartAttempts(id, accountId): void;
};
```

For each configured channel+account pair, it:
1. Loads the `ChannelPlugin` from the registry
2. Calls `plugin.gateway.startAccount(ctx)` — the channel begins listening (e.g., Telegram long-poll, Slack Socket Mode, WhatsApp webhook)
3. Tracks `ChannelAccountSnapshot` (enabled, configured, running, connected, lastError, reconnectAttempts)
4. Auto-restarts failed channels with exponential backoff
5. Manages abort signals for clean shutdown

The gateway also exposes channel operations as RPC methods (`server-methods/channels.ts`): `channels.status` (with optional deep probe/audit), `channels.logout`, etc.

## Channel Registry and Discovery

`src/channels/plugins/index.ts` maintains the active plugin list. Built-in channels are registered at startup; external plugins are discovered via `discoverOpenClawPlugins()` (workspace + global npm). Channel ordering is hardcoded in `CHAT_CHANNEL_ORDER`. Aliases normalize input (`imsg` → `imessage`).

`src/channels/dock.ts` extracts a lightweight capability subset (allowlists, groups, threading, mentions) for cross-cutting features without pulling in full plugin code.

## Message Flow: Inbound

```
External platform (Telegram, WhatsApp, Slack, ...)
  │ channel-specific listener (started by gateway adapter)
  ▼
Channel inbound handler (e.g., src/web/auto-reply/monitor/on-message.ts)
  │ echo detection, group gating, broadcast check
  ▼
Route resolution (src/routing/resolve-route.ts)
  │ binding tiers: peer → parent → guild+roles → guild → team → account → channel → default
  ▼
Session key derivation (src/routing/session-key.ts)
  │ format: agent:{agentId}:{channel}:{accountId}:{peerKind}:{peerId}
  ▼
Auto-reply dispatch (src/auto-reply/dispatch.ts → reply/dispatch-from-config.ts)
  │ fires message_received hook, dedup check
  ▼
Agent invocation (getReplyFromConfig → Pi/Claude model)
  │ streams tool results → blocks → final reply
  ▼
Reply dispatcher (src/auto-reply/reply/reply-dispatcher.ts)
  │ serializes payloads via Promise chain, applies human delay
  ▼
Cross-provider routing decision
  │ if originating channel ≠ current surface → routeReply()
  ▼
Outbound delivery (see below)
```

### Route Resolution Tiers

When an inbound message arrives, `resolveAgentRoute()` matches it against agent bindings in priority order:

1. **binding.peer** — direct peer (DM or specific group) → agent
2. **binding.peer.parent** — thread parent inheritance
3. **binding.guild+roles** — Discord guild + member roles
4. **binding.guild** — Discord guild only
5. **binding.team** — MS Teams team
6. **binding.account** — channel + account scoped
7. **binding.channel** — channel-wide broadcast
8. **default** — fallback agent

### Session Scoping

DM session scope is configurable per agent:
- `main` — all DMs share one session
- `per-peer` — one session per sender
- `per-channel-peer` — per sender per channel
- `per-account-channel-peer` — fully isolated

Session metadata (`src/channels/session.ts`) records `lastChannel`, `lastTo`, `lastAccountId` so replies route back correctly.

### Broadcast

`maybeBroadcastMessage()` checks `cfg.broadcast[peerId]` for a list of agent IDs. If set, the message fans out to all listed agents in parallel with isolated session keys. Normal dispatch is skipped.

## Message Flow: Outbound

```
Reply dispatcher or gateway RPC (send, chat.send)
  │
  ▼
deliverOutboundPayloads() (src/infra/outbound/deliver.ts)
  │ write-ahead queue persists payload before sending
  │ fires message_sending hook (can cancel/modify)
  ▼
loadChannelOutboundAdapter() (src/channels/plugins/outbound/load.ts)
  │ loads channel-specific outbound handler
  ▼
Channel outbound adapter
  │ sendText() / sendMedia() / sendPayload() / sendPoll()
  │ handles platform formatting (HTML for Telegram, markdown for Signal, etc.)
  │ respects platform chunk limits (channel-specific chunker)
  ▼
External platform API
  │
  ▼
fires message_sent hook
session mirroring (appends to transcript)
delivery queue ACK
```

### Outbound Adapter Contract

```typescript
type ChannelOutboundAdapter = {
  deliveryMode: "direct" | "gateway" | "hybrid";
  chunker?: (text: string, limit: number) => string[];
  textChunkLimit?: number;
  chunkerMode?: "text" | "markdown";
  resolveTarget?: (cfg, to, allowFrom, accountId) => { ok, to } | { ok: false, error };
  sendText?: (ctx) => Promise<OutboundDeliveryResult>;
  sendMedia?: (ctx) => Promise<OutboundDeliveryResult>;
  sendPayload?: (ctx) => Promise<OutboundDeliveryResult>;
  sendPoll?: (ctx) => Promise<ChannelPollResult>;
};
```

**Delivery modes**: `direct` — channel sends via its own API (WhatsApp, Telegram). `gateway` — message routed through gateway daemon (Discord, Slack socket). `hybrid` — runtime choice.

### Write-Ahead Queue

`deliver.ts` persists payloads to a delivery queue before sending. On crash, unacknowledged payloads redeliver on restart. Cron deliveries can bypass the queue with `skipQueue: true`.

## Allowlists and Security

`src/channels/allow-from.ts` and `allowlist-match.ts` implement per-channel, per-account access control:

- **DM policy**: `allowlist` (only listed senders) or `denylist` (block listed, allow rest)
- **Group allow-from**: per-group allowlist, falls back to channel allowlist
- **Matching**: exact ID → display name (if enabled) → wildcard `"*"`
- **Group gating**: `resolveRequireMention()` controls whether @mention is needed in groups
- **Tool policy**: `resolveToolPolicy()` restricts tool access per group

## Transport Health

`src/channels/transport/stall-watchdog.ts` monitors inbound connection liveness:

```typescript
createArmableStallWatchdog({
  label: "telegram-account-123",
  timeoutMs: 30_000,
  checkIntervalMs: 5_000,
  onTimeout: (meta) => { /* restart listener */ }
});
```

Arms when the listener starts, touches on each inbound message, fires callback if idle too long. Used by gateway adapters to detect stalled connections and trigger restarts.

## Account Snapshots

`ChannelAccountSnapshot` captures runtime state per channel+account:

```typescript
{
  accountId, name, enabled, configured, linked, running, connected,
  tokenStatus: "available" | "configured_unavailable" | "missing",
  lastConnectedAt, lastMessageAt, lastError, reconnectAttempts,
  allowFrom, dmPolicy, mode,
  probe?, audit?   // from status adapter
}
```

`projectSafeChannelAccountSnapshotFields()` strips sensitive values for display in `status --all`.

## External Plugin SDK

External channel plugins (extensions) receive a `channelRuntime` context via the plugin SDK (`src/plugin-sdk/channel-lifecycle.ts`):

```typescript
channelRuntime: {
  reply: { dispatchReplyWithBufferedBlockDispatcher() },
  routing: { resolveAgentRoute() },
  session: { recordInboundSession(), ... },
  media: { fetchRemoteMedia(), ... },
  commands: { authorizeCommand(), ... },
  groups: { resolveRequireMention(), ... },
  pairing: { resolveAllowFrom(), ... },
}
```

This lets extension channels dispatch AI replies, resolve routes, manage sessions, and fetch media without importing any gateway internals.

## Hook Integration Points

Plugins and skills hook into the message lifecycle:

| Hook | When | Can modify? |
|------|------|-------------|
| `message_received` | Inbound arrives | No (informational) |
| `message_sending` | Before delivery | Yes — cancel or modify payload |
| `message_sent` | After successful delivery | No (informational) |

## Use Scenarios: Bot Account vs User's Own Account

The `ChannelPlugin` contract is deliberately **account-type-agnostic**. The gateway calls the same `plugin.outbound.sendText()` regardless of whether the underlying account is a bot or the user's personal account. The distinction lives entirely in how the channel authenticates.

### Mode A: Bot account — "assistant you talk to"

The agent has its own separate identity. Users talk *to* the bot; the bot replies as itself.

Channels: **Telegram** (bot token), **Discord** (bot token), **Slack** (botToken, default).

### Mode B: User's own account — "assistant that acts as you"

The agent logs in *as the user*. Messages sent by the agent come **from the user's own phone number or account**. Recipients see the user, not a bot.

Channels: **WhatsApp** (QR code pairing via Baileys), **Signal** (signal-cli with user's number), **iMessage** (local Mac access or BlueBubbles bridge), **Zalo Personal** (QR login via zca-js), **Matrix** (homeserver + userId + token, can be personal).

**Slack** is a hybrid — `userToken` enables Mode B (posts as the user), `botToken` uses Mode A.

### Per-channel account type matrix

| Channel | Account type | Auth method | Sends as |
|---------|-------------|-------------|----------|
| WhatsApp | User's own | QR code pairing | User's phone number |
| Signal | User's own | signal-cli (user's number) | User's Signal identity |
| iMessage | User's own | Local Mac / BlueBubbles | User's iMessage account |
| Zalo Personal | User's own | QR code pairing | User's Zalo account |
| Matrix | Configurable | homeserver + userId + token | Configured user or bot |
| Slack | Both modes | botToken or userToken | Depends on token type |
| Telegram | Bot only | Bot token | Bot account |
| Discord | Bot only | Bot token | Bot account |
| Voice Call | Rented number | Provider creds (Twilio etc.) | Provider phone number |

### Reactive messaging (auto-reply)

Both modes support **reactive messaging** through the `auto-reply` subsystem. The inbound flow is identical regardless of account type:

1. Channel listener receives message (as bot, or as user monitoring own inbox)
2. Route resolution → agent invocation → reply dispatch → outbound delivery

For user-account channels (WhatsApp, Signal, iMessage), this means the agent monitors the user's inbound messages and replies from the user's account automatically. Echo detection (`src/web/auto-reply/monitor/on-message.ts`) prevents the agent from replying to its own outbound messages.

WhatsApp also supports a `selfChatMode` option where the user and agent share the same WhatsApp account — the agent distinguishes "messages from the user" vs "messages from contacts" within the same number.

### Proactive messaging (cron and gateway send)

Both modes also support **proactive messaging** — the agent initiates conversations without an inbound trigger.

**Cron** (`src/cron/`): Agents can send scheduled messages to any recipient on any channel. Delivery config specifies:
- `delivery.channel` — target channel (defaults to last inbound channel)
- `delivery.to` — target recipient (can be arbitrary)
- `delivery.accountId` — which account to send from
- Modes: `announce` (send to channel), `webhook` (POST to URL), `none` (suppress)

**Gateway `send` RPC** (`src/gateway/server-methods/send.ts`): Can push to arbitrary recipients on any configured channel. No restriction on account type — works for both bot and user accounts.

This means both of the following are supported:
- Agent proactively pings a friend via WhatsApp (using user's own number) on a schedule
- Agent sends a Discord notification via bot account at a cron interval

### Security boundary: allowlists and pairing

For user-account channels, the key safety mechanism is **allowlists and pairing** — not the account type itself.

- `dmPolicy: "pairing"` — unknown senders must be approved before the agent auto-replies on the user's behalf
- `dmPolicy: "allowlist"` — only explicitly listed senders get responses
- `dmPolicy: "denylist"` — block specific senders, allow the rest
- Group-level tool policies restrict what the agent can do in specific group chats
- Mention requirements (`resolveRequireMention`) control whether @mention is needed in groups

This prevents the agent from auto-replying to everyone in the user's contacts when operating in user-account mode.

### Why the architecture doesn't distinguish these

The `ChannelPlugin` adapters (`gateway.startAccount`, `outbound.sendText`, `security.resolveDmPolicy`) are identical for both modes. A channel that authenticates via QR code as the user and a channel that authenticates via bot token both implement the same interface. The gateway orchestrator doesn't know or care which mode a channel uses — it just calls the adapter methods. This is by design: the plugin contract was built to be account-type-agnostic from the start.

## Summary

The gateway is the **orchestrator** — it manages channel lifecycles, exposes RPC methods, and wires up the message pipeline. Channels are **plugins** — stateless adapters that implement a well-defined contract. The routing layer (`src/routing/`) and outbound delivery infrastructure (`src/infra/outbound/`) sit between them as shared plumbing. The dependency flows strictly downward: Gateway → Channels/Routing/Outbound. Channels never reach back into the gateway.

The architecture supports two first-class use cases through the same plugin interface: **"assistant you talk to"** (bot account) and **"assistant that acts as you"** (user's own account), with both reactive (auto-reply) and proactive (cron/send) messaging.
