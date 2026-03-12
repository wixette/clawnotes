# System Flow

How a typical message traverses the OpenClaw system — from inbound arrival to outbound reply.

```mermaid
graph TD
    %% ── External surfaces ──────────────────────────────
    Platforms["External Platforms\n(Telegram · Discord · WhatsApp · Slack · Signal · iMessage · …)"]
    Clients["Operator Clients\n(CLI · TUI · Web UI · Companion Apps)"]
    IDEs["IDE / External Agents"]

    %% ── Inbound path ──────────────────────────────────
    Platforms -- "webhook / long-poll / socket" --> Channel
    Clients  -- "WebSocket RPC" --> GW
    IDEs     -- "ndjson / stdio" --> ACP

    subgraph Gateway["Gateway  (WebSocket hub)"]
        GW["RPC Dispatch\n& Auth"]
        ACP["ACP Translator"]
    end

    Channel["Channel Plugin\n(inbound listener)"]
    Channel -- "message_received hook" --> Route

    subgraph Routing["Route Resolution"]
        Route["Resolve Binding\n(peer → guild → account → default)"]
        Route --> SessionKey["Derive Session Key"]
    end

    SessionKey --> AutoReply

    subgraph AutoReply["Auto-Reply"]
        QueueDecision{"Agent busy?"}
        QueueDecision -- "no" --> DirectRun["Direct Run"]
        QueueDecision -- "yes" --> Queue["Queue\n(steer · followup · collect · interrupt)"]
        Queue -- "drain on idle" --> DirectRun
    end

    GW -- "chat.send / agent RPC" --> DirectRun

    %% ── Agent execution ───────────────────────────────
    DirectRun --> AgentRunner

    subgraph Agent["Agent Execution  (Pi Embedded Runner)"]
        AgentRunner["Load Config\n& Auth Profile"]
        AgentRunner --> SessionLoad["Load Session\n(JSONL transcript)"]
        SessionLoad --> ContextBuild["Context Assembly\n(history limit · sanitize · skills · system prompt)"]
        ContextBuild --> ModelCall["Stream to Model"]
        ModelCall -- "text chunks\n+ tool calls" --> ToolLoop{"Tool call?"}
        ToolLoop -- "yes" --> ToolExec["Execute Tool"]
        ToolExec -- "result" --> ModelCall
        ToolLoop -- "no (stop)" --> Payloads["Collect Response\nPayloads"]
        ModelCall -- "context overflow" --> Compaction["Compaction\n(summarize old turns)"]
        Compaction --> ModelCall
    end

    subgraph Tools["Tool Execution"]
        ToolExec --> BuiltIn["Built-in Tools\n(fs · exec · web_search · browser)"]
        ToolExec --> MemTool["memory_search"]
        ToolExec --> MsgTool["message\n(send to channel)"]
        ToolExec -.->|"if sandboxed"| Sandbox["Sandbox\n(Docker + FS-Bridge)"]
        BuiltIn -.-> Sandbox
    end

    MemTool --> Memory

    subgraph Memory["Long-Term Memory  (SQLite)"]
        HybridSearch["Hybrid Search\n(BM25 + vector cosine)"]
        HybridSearch --> MemFiles["Memory Files\n(MEMORY.md · memory/*.md)"]
        HybridSearch --> Transcripts["Session Transcripts\n(*.jsonl)"]
    end

    subgraph Providers["Model Providers"]
        ModelCall --> Provider["Provider Adapter\n(Anthropic · OpenAI · Google · Ollama · …)"]
        Provider -- "fallback on error" --> FallbackProvider["Next Provider\nin Fallback Chain"]
    end

    %% ── Outbound path ─────────────────────────────────
    Payloads --> Outbound
    MsgTool --> Outbound

    subgraph Delivery["Outbound Delivery"]
        Outbound["Apply Send Policy\n& Format per Channel"]
        Outbound --> Chunk["Chunk by\nPlatform Limits"]
    end

    Chunk --> ChannelOut["Channel Plugin\n(outbound adapter)"]
    ChannelOut --> Platforms

    %% ── Session persistence ───────────────────────────
    Payloads --> SessionSave["Persist to\nSession Store"]
    SessionSave --> JSONL[("JSONL Transcript\n+ sessions.json")]
    SessionLoad --> JSONL

    %% ── Plugin hooks (cross-cutting) ──────────────────
    PluginHooks["Plugin Hooks\n(24 lifecycle events)"]
    PluginHooks -.-> AgentRunner
    PluginHooks -.-> ToolExec
    PluginHooks -.-> Outbound
    PluginHooks -.-> SessionLoad

    %% ── Styling ───────────────────────────────────────
    classDef external fill:#e8f0fe,stroke:#4285f4,color:#1a1a1a
    classDef gateway fill:#fef7e0,stroke:#f9ab00,color:#1a1a1a
    classDef agent fill:#e6f4ea,stroke:#34a853,color:#1a1a1a
    classDef tools fill:#fce8e6,stroke:#ea4335,color:#1a1a1a
    classDef storage fill:#f3e8fd,stroke:#9334e6,color:#1a1a1a
    classDef hook fill:#fff,stroke:#999,stroke-dasharray: 5 5,color:#666

    class Platforms,Clients,IDEs external
    class GW,ACP gateway
    class AgentRunner,SessionLoad,ContextBuild,ModelCall,ToolLoop,Payloads,Compaction,DirectRun agent
    class ToolExec,BuiltIn,MemTool,MsgTool,Sandbox tools
    class JSONL,HybridSearch,MemFiles,Transcripts,SessionSave storage
    class PluginHooks hook
```

## Reading the Diagram

**Bold path** (the typical message lifecycle):

1. Message arrives from an external platform via a **channel plugin**
2. **Route resolution** matches the message to an agent and derives a session key
3. **Auto-reply** decides whether to run immediately or queue (if the agent is busy)
4. The **Pi embedded runner** loads the session transcript, assembles context, and streams to the **model provider**
5. The model may invoke **tools** (file ops, shell, web search, browser, memory) — each result feeds back into the model for the next turn
6. When the model stops, response **payloads** are delivered back through the **channel plugin** to the platform
7. The conversation is **persisted** to the JSONL transcript for the next turn

**Side paths**:

- **Operator clients** (CLI, TUI, Web UI, companion apps) connect via WebSocket to the gateway, which dispatches to the same agent runner
- **IDE / external agents** connect via ACP (ndjson over stdio), translated to gateway RPC
- **Long-term memory** is searched on-demand via the `memory_search` tool — hybrid BM25 + vector search over memory files and session transcripts
- **Compaction** fires when the context window overflows, summarizing old turns so the conversation can continue
- **Plugin hooks** fire at 24 lifecycle points across agent execution, tool calls, messaging, and sessions
- **Sandbox** (Docker) isolates tool execution when configured — the FS-Bridge translates host↔container paths
