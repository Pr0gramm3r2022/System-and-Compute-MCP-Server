# System Design

## 1. Component overview

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        CC["Claude Code / Claude Desktop<br/>(remote MCP config)"]
        HC["lab/agents/http_client.js<br/>(SSE client)"]
        TM["lab/agents/task_manager.js<br/>(PM agent REPL)"]
        TC["lab/scripts/tetra_client.mjs"]
    end

    subgraph Anthropic["Anthropic API"]
        CLAUDE["Claude Messages API<br/>(tool_use loop)"]
    end

    subgraph Local["Local / Codespace (stdio)"]
        STDIO["lab/server.js<br/>McpServer + StdioServerTransport"]
    end

    subgraph CloudRun["GCP Cloud Run: mcp-server (Docker, node:22)"]
        direction TB
        EXP["Express app<br/>httpmcpserver/http_server.js"]
        MW["Middleware chain<br/>cors → express.json → globalLimiter<br/>(100 req / 15 min / IP)"]
        AUTH["requireAuth<br/>middleware/auth.js"]
        subgraph Routes
            MCP["POST /mcp<br/>Streamable HTTP (stateless)"]
            SSE["GET /sse + POST /messages<br/>legacy SSE (in-memory sessions Map)"]
            PUB["GET / , /health ,<br/>/.well-known/oauth-protected-resource"]
        end
        FACTORY["createServer()<br/>new McpServer per request/session"]
    end

    subgraph Tools["Tool modules (lab/tools/) - shared by both servers"]
        COMP["compute.js<br/>add · multiply · divide · sqrt"]
        FS["filesystem.js<br/>read_file · write_file ·<br/>list_directory · delete_file<br/>(jailed to ~/lab)"]
        DB["database.js<br/>create_task · list_tasks ·<br/>update_task_status"]
        WEB["web.js<br/>http_get<br/>(SSRF guard: blocks private /<br/>link-local / metadata IPs)"]
        SYS["system.js<br/>system_info"]
    end

    subgraph Storage["State"]
        SQLITE[("SQLite (better-sqlite3, WAL)<br/>~/lab/data/lab.db<br/>tasks, notes")]
        LABDIR[("~/lab workspace files")]
        INTERNET(("Public internet APIs"))
    end

    IDP["OAuth IdP (optional)<br/>JWKS endpoint"]

    CC -- "HTTPS + Bearer" --> EXP
    HC -- "HTTPS + Bearer (SSE)" --> EXP
    TM -- "spawns child process<br/>JSON-RPC over stdio" --> STDIO
    TC -- "stdio" --> STDIO
    TM <-- "messages + tool defs /<br/>tool_use blocks" --> CLAUDE

    EXP --> MW --> PUB
    MW --> AUTH
    AUTH --> MCP
    AUTH --> SSE
    AUTH -. "verify RS256 JWT<br/>(if OAUTH_* set)" .-> IDP
    MCP --> FACTORY
    SSE --> FACTORY

    FACTORY --> COMP & FS & DB & WEB & SYS
    STDIO --> COMP & FS & DB & WEB & SYS

    DB --> SQLITE
    FS --> LABDIR
    WEB --> INTERNET
```

## 2. Authenticated request flow (`POST /mcp`)

```mermaid
sequenceDiagram
    autonumber
    participant C as MCP Client
    participant E as Express (Cloud Run)
    participant RL as globalLimiter
    participant A as requireAuth
    participant IdP as OAuth JWKS (optional)
    participant S as McpServer (per request)
    participant T as Tool module

    C->>E: POST /mcp  Authorization: Bearer <token>  (JSON-RPC)
    E->>RL: check IP quota
    alt over 100 req / 15 min
        RL-->>C: 429 Too Many Requests
    end
    RL->>A: next()
    alt no "Bearer " header
        A-->>C: 401 (+ WWW-Authenticate if OAuth on)
    else SHA-256(token) matches a key in MCP_API_KEYS (timing-safe)
        A->>A: audit log AUTH_SUCCESS (api_key) to stderr
    else OAuth enabled
        A->>IdP: fetch signing key by kid (cached 1h)
        IdP-->>A: public key
        A->>A: jwt.verify RS256, aud, iss
        alt invalid
            A-->>C: 401 invalid_token
        end
    else
        A-->>C: 403 Invalid API key
    end
    A->>S: createServer() + StreamableHTTPServerTransport (stateless)
    S->>T: tools/call (zod-validated args)
    T-->>S: { content: [{ type: "text", text }] }
    S-->>C: JSON-RPC result
    Note over S: on res 'close' → transport.close(), server.close()
```

## 3. Agent loop (local `task_manager.js`)

```mermaid
sequenceDiagram
    participant U as User (REPL)
    participant TM as task_manager.js
    participant AL as runAgentLoop (mcp_agent.js)
    participant CL as Claude API
    participant MS as lab/server.js (stdio child)

    TM->>MS: spawn + connect, tools/list
    MS-->>TM: tool schemas → mapped to Anthropic input_schema
    U->>TM: instruction
    TM->>AL: systemPrompt=PM_SYSTEM_PROMPT, tools, toolExecutor
    loop up to 25 iterations
        AL->>CL: messages.create(system, tools, messages)
        alt stop_reason = tool_use
            CL-->>AL: tool_use blocks
            AL->>MS: callTool(name, args)
            MS-->>AL: text result
            AL->>AL: append tool_result, continue
        else stop_reason = end_turn
            CL-->>AL: final text
            AL-->>TM: result
        end
    end
    TM-->>U: Agent: <answer>
    Note over AL: JSON logs → ~/lab/logs/agent.log
```

## 4. Build & deploy pipeline

```mermaid
flowchart LR
    DEV["git push → GitHub"] --> CI["GitHub Actions<br/>npm ci → jest unit tests →<br/>HTTP server integration tests"]
    CI -->|pass, main| BUILD["gcloud builds submit<br/>→ gcr.io/&lt;project&gt;/mcp-server"]
    BUILD --> DEPLOY["gcloud run deploy mcp-server<br/>(us-central1)"]
    DEPLOY --> RUN["Cloud Run service<br/>node httpmcpserver/http_server.js :3000"]
    SECRETS["Env: MCP_API_KEYS,<br/>OAUTH_JWKS_URI / AUDIENCE / ISSUER,<br/>MCP_RESOURCE_URL"] -.-> RUN
```

## Design notes / caveats

- **Two entry points, one tool set.** `lab/server.js` (stdio, local) and `httpmcpserver/http_server.js` (HTTP, deployed) both register the same five tool modules.
- **Stateless `/mcp`** builds a fresh `McpServer` per request, so it scales across Cloud Run instances without sticky sessions. The legacy **SSE** path keeps sessions in an in-memory `Map`, so it only works if the `GET /sse` and `POST /messages` calls hit the same instance.
- **SQLite on Cloud Run is ephemeral and per-instance.** Tasks created on one instance aren't visible on another and are lost on restart. A shared DB (e.g. Postgres; `pg` is already a dependency) would fix that.
- `destructiveLimiter` (middleware/ratelimit.js) and the local `limiter` in http_server.js are defined but never applied to any route.
