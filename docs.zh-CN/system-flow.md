# 系统流程

一条典型消息在 OpenClaw 系统中的完整流转过程 — 从入站到达到出站回复。

```mermaid
graph TD
    %% ── 外部接入面 ──────────────────────────────
    Platforms["外部平台\n(Telegram · Discord · WhatsApp · Slack · Signal · iMessage · …)"]
    Clients["操作端客户端\n(CLI · TUI · Web UI · 配套应用)"]
    IDEs["IDE / 外部智能体"]

    %% ── 入站路径 ──────────────────────────────────
    Platforms -- "webhook / long-poll / socket" --> Channel
    Clients  -- "WebSocket RPC" --> GW
    IDEs     -- "ndjson / stdio" --> ACP

    subgraph Gateway["Gateway（WebSocket 中心）"]
        GW["RPC 分发\n& 认证"]
        ACP["ACP 转换器"]
    end

    Channel["Channel 插件\n（入站监听器）"]
    Channel -- "message_received 钩子" --> Route

    subgraph Routing["路由解析"]
        Route["解析 Binding\n（私聊 → 公会 → 账户 → 默认）"]
        Route --> SessionKey["派生 Session Key"]
    end

    SessionKey --> AutoReply

    subgraph AutoReply["自动回复"]
        QueueDecision{"智能体忙？"}
        QueueDecision -- "否" --> DirectRun["直接运行"]
        QueueDecision -- "是" --> Queue["排队\n（引导 · 跟进 · 收集 · 中断）"]
        Queue -- "空闲时消费" --> DirectRun
    end

    GW -- "chat.send / agent RPC" --> DirectRun

    %% ── 智能体执行 ───────────────────────────────
    DirectRun --> AgentRunner

    subgraph Agent["智能体执行（Pi Embedded Runner）"]
        AgentRunner["加载配置\n& 认证配置文件"]
        AgentRunner --> SessionLoad["加载 Session\n（JSONL 记录）"]
        SessionLoad --> ContextBuild["上下文组装\n（历史限制 · 清洗 · 技能 · 系统提示词）"]
        ContextBuild --> ModelCall["流式发送到模型"]
        ModelCall -- "文本块\n+ 工具调用" --> ToolLoop{"工具调用？"}
        ToolLoop -- "是" --> ToolExec["执行工具"]
        ToolExec -- "结果" --> ModelCall
        ToolLoop -- "否（停止）" --> Payloads["收集响应\n载荷"]
        ModelCall -- "上下文溢出" --> Compaction["Compaction\n（摘要旧轮次）"]
        Compaction --> ModelCall
    end

    subgraph Tools["工具执行"]
        ToolExec --> BuiltIn["内置工具\n（fs · exec · web_search · browser）"]
        ToolExec --> MemTool["memory_search"]
        ToolExec --> MsgTool["message\n（发送到通道）"]
        ToolExec -.->|"若已沙箱化"| Sandbox["沙箱\n（Docker + FS-Bridge）"]
        BuiltIn -.-> Sandbox
    end

    MemTool --> Memory

    subgraph Memory["长期记忆（SQLite）"]
        HybridSearch["混合搜索\n（BM25 + 向量余弦）"]
        HybridSearch --> MemFiles["记忆文件\n（MEMORY.md · memory/*.md）"]
        HybridSearch --> Transcripts["会话记录\n（*.jsonl）"]
    end

    subgraph Providers["模型提供商"]
        ModelCall --> Provider["Provider 适配器\n（Anthropic · OpenAI · Google · Ollama · …）"]
        Provider -- "出错时降级" --> FallbackProvider["降级链中\n下一个 Provider"]
    end

    %% ── 出站路径 ─────────────────────────────────
    Payloads --> Outbound
    MsgTool --> Outbound

    subgraph Delivery["出站投递"]
        Outbound["应用发送策略\n& 按通道格式化"]
        Outbound --> Chunk["按平台限制\n分块"]
    end

    Chunk --> ChannelOut["Channel 插件\n（出站适配器）"]
    ChannelOut --> Platforms

    %% ── 会话持久化 ───────────────────────────────
    Payloads --> SessionSave["持久化到\nSession Store"]
    SessionSave --> JSONL[("JSONL 记录\n+ sessions.json")]
    SessionLoad --> JSONL

    %% ── 插件钩子（横切关注点）──────────────────────
    PluginHooks["插件钩子\n（24 个生命周期事件）"]
    PluginHooks -.-> AgentRunner
    PluginHooks -.-> ToolExec
    PluginHooks -.-> Outbound
    PluginHooks -.-> SessionLoad

    %% ── 样式 ───────────────────────────────────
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

## 如何阅读此图

**主路径**（典型消息生命周期）：

1. 消息从外部平台通过 **Channel 插件**到达
2. **路由解析**将消息匹配到智能体并派生会话密钥
3. **自动回复**决定是立即运行还是排队（如果智能体正忙）
4. **Pi 嵌入式运行器**加载会话记录、组装上下文，并流式发送到**模型提供商**
5. 模型可能调用**工具**（文件操作、Shell、Web 搜索、浏览器、记忆）— 每个结果反馈给模型用于下一轮
6. 当模型停止时，响应**载荷**通过 **Channel 插件**投递回平台
7. 对话被**持久化**到 JSONL 记录，供下一轮使用

**旁路**：

- **操作端客户端**（CLI、TUI、Web UI、配套应用）通过 WebSocket 连接到网关，网关将请求分发到同一个智能体运行器
- **IDE / 外部智能体**通过 ACP（ndjson over stdio）连接，转换为网关 RPC
- **长期记忆**通过 `memory_search` 工具按需搜索 — 对记忆文件和会话记录进行 BM25 + 向量混合搜索
- **Compaction** 在上下文窗口溢出时触发，摘要旧轮次以便对话继续进行
- **插件钩子**在智能体执行、工具调用、消息发送和会话管理的 24 个生命周期节点触发
- **沙箱**（Docker）在配置启用时隔离工具执行 — FS-Bridge 负责主机↔容器路径转换
