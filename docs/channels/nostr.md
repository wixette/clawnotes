# Nostr

## Library

**nostr-tools** — Nostr protocol implementation. Uses `SimplePool` for multi-relay connectivity. Custom bus in `nostr-bus.ts`. Implements NIP-01 (profile metadata) and NIP-04 (encrypted DMs).

## Authentication

- **Private key**: hex (64 chars) or nsec bech32 format
- **Public key**: derived from private key (npub1 bech32 or hex)
- No server-side auth; key-based identity

## Message Types

DMs only (NIP-04 encrypted, kind:4). Profile metadata (kind:0): name, display_name, about, picture, banner, website, nip05, lud16.

No media messages — text only with URLs (max 4000 chars). No groups, no channels.

## Media Handling

No native media support. Media URLs embedded in text. Profile picture/banner URLs validated HTTPS-only.

## Rate Limiting

Implicit via relay behavior. **Circuit breaker per relay**: 5 failures → opens, 30-second reset, half-open state. **Health tracking**: success rate, latency, recency. **Relay scoring**: `(success_rate + recency_bonus - latency_penalty)`.

## DM Support

Direct messages only (1:1 NIP-04 encrypted). Pubkey-based targeting. No group/channel support.

DM policy: `"pairing"` | `"allowlist"` | `"open"` | `"disabled"`. Allow-from: pubkeys (npub or hex).

Seen tracking: LRU with 100K entries, 1-hour TTL to prevent duplicate processing.

## Connection Management

- **WebSocket relay connections**: multiple relays for redundancy (default: `wss://relay.damus.io`, `wss://nos.lol`)
- **Health tracking per relay**: success count, failure count, latency
- **EOSE callback**: End of Stored Events for initial sync
- **Circuit breaker**: half-open state for recovery
- **Graceful close**: on stop signal

## Key Config

```yaml
channels.nostr:
  privateKey: "..."          # hex or nsec format
  relays:
    - "wss://relay.damus.io"
    - "wss://nos.lol"
  dmPolicy: "pairing"
  allowFrom: []              # pubkeys (npub or hex)
  profile:
    name: "My Bot"
    displayName: null
    about: null
    picture: null            # HTTPS URL
    banner: null
    website: null
    nip05: null
    lud16: null
```

## Platform Quirks

- **Private key validation**: 64-char hex or `nsec1` prefix
- **Pubkey normalization**: accepts npub1 or hex, converts to consistent format
- **DM encryption**: NIP-04 (XOR with shared secret, libsodium)
- **Profile publishing**: kind:0 event sent to all configured relays
- **Relay scoring**: 0–1 considering success rate, latency, recency
- **Metrics emission**: `relay.circuit_breaker.open/close`, `relay.error`, `event.rejected.*`
