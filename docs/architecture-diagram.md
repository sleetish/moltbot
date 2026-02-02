# OpenClaw Architecture Diagram

## High-Level System Overview

```
+========================================================================+
|                           OPENCLAW GATEWAY                             |
|                        (src/gateway/server.impl.ts)                    |
+========================================================================+
        |              |              |              |            |
        v              v              v              v            v
  +-----------+  +-----------+  +---------+  +----------+  +-----------+
  | Channels  |  |  Agents   |  | Plugins |  |   HTTP   |  | WebSocket |
  | Manager   |  |  System   |  | Runtime |  | Endpoints|  |  Runtime  |
  +-----------+  +-----------+  +---------+  +----------+  +-----------+
```

## Detailed Architecture

```
 MESSAGING PLATFORMS                        OPENCLAW SYSTEM
 ==================                        ================

 +-----------+
 | WhatsApp  |---+
 | (Baileys) |   |     +--------------------------------------------------+
 +-----------+   |     |              GATEWAY SERVER                       |
 +-----------+   |     |          (src/gateway/server.impl.ts)             |
 | Telegram  |---+     |                                                  |
 | (Bot API) |   |     |  +-------------------------------------------+  |
 +-----------+   |     |  |         CHANNEL LAYER                      |  |
 +-----------+   +---->|  |                                            |  |
 | Discord   |---+     |  |  +----------+  +---------+  +-----------+ |  |
 | (discord.js)  |     |  |  | Channel  |  | Channel |  | Channel   | |  |
 +-----------+   |     |  |  | Registry |  |  Dock   |  | Plugins   | |  |
 +-----------+   |     |  |  | (catalog)|  | (caps)  |  | (lifecycle| |  |
 |  Slack    |---+     |  |  +----------+  +---------+  +-----------+ |  |
 | (Bolt)    |   |     |  |                                            |  |
 +-----------+   |     |  |  src/channels/registry.ts                  |  |
 +-----------+   |     |  |  src/channels/dock.ts                      |  |
 | Signal    |---+     |  |  src/channels/plugins/                     |  |
 | (REST)    |         |  +-------------------------------------------+  |
 +-----------+         |                    |                             |
 +-----------+         |                    v                             |
 | iMessage  |---+     |  +-------------------------------------------+  |
 | (macOS)   |   |     |  |         ROUTING LAYER                      |  |
 +-----------+   +---->|  |                                            |  |
 +-----------+         |  |  resolve-route.ts                          |  |
 |  LINE     |---+     |  |    - channel + account + peer -> agent     |  |
 +-----------+   |     |  |    - binding resolution                    |  |
                 |     |  |    - guild/team context                    |  |
 EXTENSIONS:     |     |  |    - fallback to default                   |  |
 +-----------+   |     |  |                                            |  |
 | MS Teams  |---+     |  |  allowlist-match.ts (ACL checks)          |  |
 | Matrix    |---+     |  |  group-mentions.ts (mention gating)       |  |
 | Zalo      |---+     |  +-------------------------------------------+  |
 | Voice     |---+     |                    |                             |
 | Google    |---+     |                    v                             |
 |  Chat     |         |  +-------------------------------------------+  |
 +-----------+         |  |         AGENT LAYER                        |  |
                       |  |                                            |  |
                       |  |  src/agents/agent.ts                       |  |
                       |  |    - System prompt + persona               |  |
                       |  |    - Session loading (JSONL)               |  |
                       |  |    - Tool registration                     |  |
                       |  |    - pi-agent-core execution               |  |
                       |  |                                            |  |
                       |  |  +-------+  +--------+  +-----------+     |  |
                       |  |  | Agent |  | Agent  |  | Agent     |     |  |
                       |  |  |  "A"  |  |  "B"   |  | "default" |     |  |
                       |  |  +-------+  +--------+  +-----------+     |  |
                       |  |                                            |  |
                       |  +-------------------------------------------+  |
                       |                    |                             |
                       |                    v                             |
                       |  +-------------------------------------------+  |
                       |  |      LLM PROVIDERS                         |  |
                       |  |                                            |  |
                       |  |  +----------+ +--------+ +-------+        |  |
                       |  |  | Anthropic| | OpenAI | |Google |        |  |
                       |  |  | (Claude) | | (GPT)  | |Gemini |        |  |
                       |  |  +----------+ +--------+ +-------+        |  |
                       |  |  +----------+ +--------+ +-------+        |  |
                       |  |  | Bedrock  | | Groq   | | Qwen  |        |  |
                       |  |  +----------+ +--------+ +-------+        |  |
                       |  |                                            |  |
                       |  |  @mariozechner/pi-agent-core               |  |
                       |  +-------------------------------------------+  |
                       |                    |                             |
                       |                    v                             |
                       |  +-------------------------------------------+  |
                       |  |      REPLY PIPELINE                        |  |
                       |  |                                            |  |
                       |  |  auto-reply/reply.ts                       |  |
                       |  |    - Parse response (text + tool results)  |  |
                       |  |    - Chunk for channel text limits         |  |
                       |  |    - Format per-channel (markdown, etc.)   |  |
                       |  |    - Deliver via channel adapter           |  |
                       |  +-------------------------------------------+  |
                       |                                                  |
                       +--------------------------------------------------+
```

## Message Flow

```
 INBOUND                    PROCESSING                     OUTBOUND
 =======                    ==========                     ========

 User sends      Channel-specific      Route        Agent         Reply
 message on  --> ingestion (webhook --> resolve  --> execution --> chunking &
 platform        or polling)           + ACLs       (LLM call)    delivery
                                                    + tools       back to
                      |                   |            |          platform
                      v                   v            v
                 Extract:            Match to:     Execute:
                 - text              - agent        - system prompt
                 - media             - session      - conversation history
                 - sender ID         - permissions  - tool calls (bash,
                 - group/DM                           search, media, etc.)
                 - thread context                   - streaming response
```

## Plugin/Extension Architecture

```
 +-----------------------------+      +---------------------------------+
 |     PLUGIN SDK              |      |     EXTENSION PACKAGES          |
 |  (src/plugin-sdk/index.ts)  |      |     (extensions/*)              |
 |                             |      |                                 |
 |  Exports:                   |      |  extensions/discord/            |
 |  - ChannelPlugin interface  | <--- |  extensions/msteams/            |
 |  - Config schema builders   |      |  extensions/matrix/             |
 |  - Gateway RPC types        |      |  extensions/zalo/               |
 |  - Shared utilities         |      |  extensions/voice-call/         |
 |                             |      |  extensions/llm-task/           |
 +-----------------------------+      |  extensions/google-chat/        |
              |                       |  ... (30+ extensions)           |
              v                       +---------------------------------+
 +-----------------------------+                    |
 |     PLUGIN RUNTIME          |                    |
 |  (src/plugins/runtime.ts)   | <------------------+
 |                             |    load at startup
 |  - Discovery & loading      |
 |  - HTTP route mounting      |
 |  - Service registration     |
 |  - Lifecycle management     |
 +-----------------------------+
```

## Infrastructure & Support Systems

```
 +------------------+  +------------------+  +------------------+
 |   CONFIGURATION  |  |   MEDIA PIPELINE |  |   CLI LAYER      |
 |                  |  |                  |  |                  |
 | ~/.openclaw/     |  | src/media/       |  | src/cli/         |
 |   config.json    |  |   fetch.ts       |  |   entry.ts       |
 |   sessions/      |  |   store.ts       |  |   program/       |
 |   credentials/   |  |   host.ts        |  |   (Commander.js) |
 |   agents/        |  |   image-ops.ts   |  |                  |
 |                  |  |   mime.ts        |  | Commands:        |
 | Hot-reload via   |  |                  |  |  gateway run     |
 | config-reload.ts |  | /tmp/openclaw/   |  |  agent manage    |
 +------------------+  |  (media cache)   |  |  channels setup  |
                       +------------------+  |  config set      |
                                             |  plugins install |
 +------------------+  +------------------+  |  models list     |
 |   DISCOVERY      |  |   HTTP / WS      |  +------------------+
 |                  |  |                  |
 | Bonjour (mDNS)  |  | Express 5.x      |
 | Tailscale        |  | :18789 (default) |
 | Node discovery   |  |                  |
 |                  |  | /v1/chat/compl.  |
 | server-          |  | /v1/responses    |
 |  discovery.ts    |  | /control-ui      |
 +------------------+  | WebSocket (ws)   |
                       +------------------+

 +------------------+  +------------------+
 |   STATE / DATA   |  |  SCHEDULING      |
 |                  |  |                  |
 | JSONL sessions   |  | server-cron.ts   |
 | SQLite (vec)     |  | Periodic tasks   |
 | File-based locks |  | Heartbeat pings  |
 |                  |  |                  |
 | Per-agent, per-  |  | heartbeat-       |
 | session, per-    |  |  runner.ts       |
 | channel state    |  |                  |
 +------------------+  +------------------+
```

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js 22+ (ESM) |
| Language | TypeScript 5.9+ (strict) |
| CLI | Commander.js |
| Gateway | Express 5.x + WebSocket (ws) |
| State | JSONL files, SQLite (embeddings) |
| Agent Core | @mariozechner/pi-agent-core |
| Testing | Vitest (70% coverage) |
| Build | TypeScript + Rolldown |
| Linting | Oxlint + Oxfmt |
| Package Manager | pnpm 10.x |
