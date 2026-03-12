# MS Teams

## Library

**@microsoft/agents-hosting** (v1.3.1+) — Microsoft Bot Framework SDK. Provides CloudAdapter for Teams interactions. Uses MSAL for token management and Microsoft Graph API for file operations.

## Authentication

- **Credentials**: `appId` (Bot Framework App ID), `appPassword` (client secret), `tenantId` (Azure Tenant ID)
- **Token provider**: `MsalTokenProvider` generates access tokens for:
  - `https://api.botframework.com` (Bot Framework API)
  - `https://graph.microsoft.com` (Graph API for file ops)
- **Sources**: config fields or env vars (`MSTEAMS_APP_ID`, `MSTEAMS_APP_PASSWORD`, `MSTEAMS_TENANT_ID`)

## Message Types

- **Text**: plain text, 4000 character limit per message
- **Adaptive Cards**: JSON-based rich interactive cards (`{type, version, body}`)
- **File attachments**: images, documents via Graph API
- **Polls**: custom poll cards with voting support (max 12 options)
- **Mentions**: `<at>Name</at>` formatted with entities array
- **Threaded messages**: replies within threads

## Media Handling

- **Personal chats (<4 MB)**: base64 inline encoding for images
- **Large files (≥4 MB)**: File Consent Card flow (user approval required)
- **Group/Channel**: OneDrive/SharePoint upload via Graph API → "OpenClawShared" folder → organization-wide sharing links
- **Max size**: 100 MB
- **Non-image in personal chats**: requires FileConsentCard (no inline)

## Rate Limiting

Webhook timeouts: inactivity 30s, request 30s, headers 15s. No explicit rate-limiting queue; synchronous sends.

## Team / Channel / Chat Support

**Conversation types**: `personal`, `groupChat`, `channel`.

**Team configuration**: nested `teams` config with channel mappings. Wildcard support: `teams["*"].channels["*"]`.

**Channel targeting**: via conversation ID format (`19:...@thread.tacv2`), team/channel names (resolved to IDs via Graph).

**Allowlisting**: `allowFrom` (emails, display names, IDs), `groupAllowFrom`. Teams/channels auto-discovery.

**Storage**: ConversationStore (filesystem-based) stores conversation references for proactive messaging. Persistent poll state.

## Connection Management

Webhook-based: Express HTTP server on configurable port (default 3978). CloudAdapter wraps all Bot Framework operations. `continueConversation()` for proactive messaging. `process()` for inbound webhook handling.

## Key Config

```yaml
channels.msteams:
  enabled: true
  appId: "..."
  appPassword: "..."
  tenantId: "..."
  webhook:
    port: 3978
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  allowFrom: []
  groupAllowFrom: []
  historyLimit: 20
  teams:
    "my-team":
      channels:
        "general": {}
```

## Platform Quirks

- **Conversation ID parsing**: can include `;messageid=...` suffix — must strip for session key
- **Mention format**: `<at>Name</at>` XML tags with entities array
- **Bot mention detection**: checks `activity.recipient?.id` against `activity.entities[]`
- **Base64 for images only**: non-image personal chat attachments require FileConsentCard
- **User ID formats**: Bot Framework (`28:xxx`), AAD Object IDs (UUIDs), email format for Graph resolution
- **OneDrive folders**: automatically creates "OpenClawShared" folder
- **File consent**: groups/channels auto-upload to SharePoint; personal chats ask permission
- **Thread format**: conversation ID contains `@thread.tacv2` suffix
