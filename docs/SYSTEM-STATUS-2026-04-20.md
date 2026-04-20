# ClaudeClaw System Status — 2026-04-20
*Conroy Browne International | Sovereign OS*

---

## What Is ClaudeClaw

ClaudeClaw is a persistent AI assistant framework that delivers the entire Sovereign Swarm to Conroy's phone via Telegram. Each agent runs as an independent macOS background service (launchd), connected to its own Telegram bot, with access to MCP tools, persistent memory, and the Sovereign Brain knowledge base.

- **Version:** 1.1.0
- **Runtime:** Node.js 22+ (ES modules)
- **AI Engine:** Anthropic Claude Agent SDK (`@anthropic-ai/claude-agent-sdk ^0.2.34`)
- **Model:** `claude-sonnet-4-6` (all agents)
- **Messaging:** Telegram via grammy (`^1.34.0`)
- **Database:** SQLite via better-sqlite3 (per-agent persistent memory)
- **Location:** `/Users/conroybrowne/Sovereign_OS/tools/claudeclaw`

---

## Architecture Overview

```
Conroy's Phone (Telegram)
         |
         v
  [Telegram Bot API]
         |
    +---------+
    | grammy  |  <-- ClaudeClaw bot process (one per agent)
    +---------+
         |
    +----------+
    |  Agent   |  <-- Claude Agent SDK session
    +----------+
     /    |    \
    v     v     v
  [MCP]  [KB]  [Memory]
   |      |      |
   v      v      v
 GHL   Firestore  SQLite
 ClickUp          NotebookLM
 Gmail            (DeepCortex)
 Canva
 Figma
 Airtable
 Fireflies
 etc.
```

### Two Execution Layers (The Doppelganger Rule)

| Layer | Role | Where | Cost |
|-------|------|-------|------|
| **ClaudeClaw (Thinker)** | Strategy, analysis, conversation with Conroy | Local Mac, Telegram | API tokens |
| **Hermes Cloud Run (Doer)** | Autonomous task execution via Paperclip | Google Cloud Run | GCP compute |

Every ClaudeClaw agent has a Hermes doppelganger on Cloud Run. ClaudeClaw thinks. Hermes executes. The bridge between them is Paperclip.

---

## Running Agents — Live Status (April 20, 2026)

**14 of 14 Sovereign Swarm agents are running as persistent launchd services.**

All agents confirmed live via `launchctl list | grep claudeclaw`:

| Agent | Service | PID | Status | Telegram Bot |
|-------|---------|-----|--------|-------------|
| Yano Langley | `com.claudeclaw.yano` | 1289 | Running | `YANO_TELEGRAM_TOKEN` |
| Evelyn Reid | `com.claudeclaw.evelyn` | 15621 | Running | `EVELYN_IMESSAGE_HANDLE` |
| Theo Katsaros | `com.claudeclaw.theo` | 1292 | Running | `THEO_TELEGRAM_TOKEN` |
| Alessandra Moretti-Reyes | `com.claudeclaw.alessandra` | 1295 | Running | `ALESSANDRA_TELEGRAM_TOKEN` |
| Kairo Vega | `com.claudeclaw.kairo` | 1301 | Running | `KAIRO_TELEGRAM_TOKEN` |
| Gia Costa-Moretti | `com.claudeclaw.gia` | 1302 | Running | `GIA_TELEGRAM_TOKEN` |
| Orion Kenji Valeriano | `com.claudeclaw.orion` | 1298 | Running | `ORION_TELEGRAM_TOKEN` |
| Ava Kim | `com.claudeclaw.ava` | 1284 | Running | `AVA_TELEGRAM_TOKEN` |
| Lucian Park | `com.claudeclaw.lucian` | 1311 | Running | `LUCIAN_TELEGRAM_TOKEN` |
| Elara Thorne-Browne | `com.claudeclaw.elara` | 1308 | Running | `ELARA_TELEGRAM_TOKEN` |
| Gary Tan | `com.claudeclaw.gary-tan` | 1310 | Running | `GARY_TAN_TELEGRAM_TOKEN` |
| Kieran Flanagan | `com.claudeclaw.kieran` | 1304 | Running | `KIERAN_TELEGRAM_TOKEN` |
| Sabrina Romanov | `com.claudeclaw.sabrina` | 1297 | Running | `SABRINA_TELEGRAM_TOKEN` |
| Julie McCoy | `com.claudeclaw.julie` | 1320 | Running | `JULIE_TELEGRAM_TOKEN` |

### Utility Agent Slots (Template Only)

These four slots exist as templates for lightweight task routing. They have `agent.yaml.example` files but no active configs:

- `research` — research tasks
- `comms` — communications
- `content` — content production
- `ops` — operations

---

## Agent Configuration Reference

Every agent is defined by an `agent.yaml` in `agents/{id}/agent.yaml`. The config specifies:

- **id** — internal identifier
- **name** — display name
- **model** — LLM model (`claude-sonnet-4-6` for all)
- **identity_core** — path to personality/instructions `.md` file
- **full_soul** — path to deep biographical soul file
- **notebooks** — NotebookLM DeepCortex (personal memory) and Playbook (procedures) IDs
- **mcp_servers** — which MCP servers this agent can access
- **obsidian.vault** — Obsidian vault path for file access
- **telegram_bot_token_env** — env var name for this agent's Telegram bot token
- **voice** — (optional) voice provider and phone number (Gia has Hume voice + phone)

### Agent MCP Access Matrix

| Agent | MCP Servers |
|-------|------------|
| **Yano** (COO) | notebooklm, sovereign-brain, clickup, ghl, gmail, gcal, fireflies, canva, figma, airtable |
| **Evelyn** (Orchestrator) | notebooklm, sovereign-brain, clickup, ghl, airtable |
| **Theo** (Oracle) | notebooklm, sovereign-brain, ghl, clickup, gmail |
| **Alessandra** (Narrative) | notebooklm, sovereign-brain, ghl, gmail, canva, gamma |
| **Kairo** (Revenue) | notebooklm, sovereign-brain, ghl, clickup |
| **Gia** (Reactivation) | notebooklm, sovereign-brain, ghl, gmail |
| **Orion** (Intelligence) | notebooklm, sovereign-brain, fireflies, notebooklm, lunarcrush |
| **Ava** (Growth) | notebooklm, sovereign-brain, ghl, airtable, canva |
| **Lucian** (Offers) | notebooklm, sovereign-brain, ghl |
| **Elara** (Art Direction) | notebooklm, sovereign-brain, canva, figma, gamma |
| **Gary Tan** (Engineering) | notebooklm, sovereign-brain |
| **Kieran** (Content Engine) | notebooklm, sovereign-brain, airtable, ghl |
| **Sabrina** (Remotion) | notebooklm, sovereign-brain |
| **Julie** (Avatar) | notebooklm, sovereign-brain, heygen, canva |

### NotebookLM DeepCortex Notebook IDs (Per-Agent Long-Term Memory)

| Agent | DeepCortex ID | Playbook ID |
|-------|--------------|-------------|
| Yano | `240092aa-540d-404a-ba15-9ad7599e88e3` | `4151e904-4bca-4044-b37c-9c4cf4de08d2` |
| Evelyn | `2a723e7b-684b-432b-aa65-81a113d0c1dc` | `e31a87c4-059e-4b81-aaa2-682a172964e6` |
| Theo | `ae7ac56d-9e3b-4a6b-9014-a091096da023` | `1f1ef920-7dd8-4e3f-975f-7d659fed768f` |
| Alessandra | `9ee603f0-36fd-47d9-a0ae-943df9401a00` | `d5627d8d-72f0-4b04-938f-bf359ef85b1c` |
| Kairo | `d298fb2f-4129-41e4-9afa-20b52acef233` | `1448bad0-fbf8-4c92-a49c-e8f0e5b8fc8b` |
| Gia | `b95bbf52-c1d7-4866-8f47-5d3081aef004` | `aca27d15-d888-433a-a3a3-1b35b7ed5077` |
| Orion | `fb0aab48-b896-4dc8-a449-1e56fc5cbf01` | `a67738cd-01ac-464a-8868-07c67c2d8934` |
| Ava | `ea4260a2-d1fd-4531-ac22-af09c0663b83` | `4c04e5b4-e058-4d7d-82fd-1ccd677acd43` |
| Lucian | `6bd740fe-8c6d-46f4-9819-a5f6f47cef1f` | `23aeed91-7574-489b-9ab7-8f86a00264aa` |
| Elara | `2971d28a-7fa3-4d48-a194-939b442d39fd` | `e4e658d8-d365-466d-b87e-c94468bf52e0` |
| Gary Tan | `a1cc27a3-a501-4458-8797-8ddf351bd348` | `5cc84dfe-7cc7-4b29-8510-d37b0c7e9881` |
| Kieran | `658aa89a-f676-4d93-9169-9aa7ba8510fe` | `9ea51608-1575-4773-a39b-48b227e0fcff` |
| Sabrina | `5f6bc9fb-4ab0-4782-a956-d98e164ee519` | `b25ca9ff-b002-411f-99b1-53d34d65249c` |
| Julie | `e5f6bd8d-72a7-45d8-a52a-527413f1c234` | `f6e9f999-ff3f-4b99-ae8c-01f358008a3f` |

---

## How Agents Connect — The Full Routing Map

### 1. Conroy to Agents (Direct)

**Telegram** — Each agent has its own Telegram bot. Message the bot, the agent responds. This is the primary interface.

**Claude Code Skills** — In a Claude Code session, type `/yano`, `/alessandra`, `/kairo`, etc. to activate an agent's persona. The agent thinks in-session.

**iMessage** — Evelyn Reid is also reachable via iMessage (`EVELYN_IMESSAGE_HANDLE`).

### 2. Agent to Agent (ClaudeClaw Local)

**Mission Tasks** — Any ClaudeClaw agent can delegate work to another:
```bash
node dist/mission-cli.js create --agent research --title "Label" "Full prompt"
```
The target agent picks up the task within 60 seconds. Available targets: `main`, `research`, `comms`, `content`, `ops`, and all 14 named agents.

**Orchestrator** — The `orchestrator.ts` module handles multi-agent coordination within ClaudeClaw.

### 3. ClaudeClaw to Hermes (Local to Cloud)

**Paperclip** — The bridge between local thinking and remote execution:

| Component | URL | Port |
|-----------|-----|------|
| Paperclip (local) | `http://localhost:3100` | 3100 |
| Paperclip (public) | `https://unperforable-unperniciously-olinda.ngrok-free.dev` | via ngrok |

To dispatch work to a Hermes agent:
1. Create a Paperclip issue assigned to the target agent
2. Paperclip wakes the Cloud Run service via webhook
3. The Hermes agent picks up the task, executes, and reports back

### 4. Hermes to Hermes (Cloud to Cloud)

Hermes agents can route to each other via direct HTTP:
```
POST {paperclip_url}/api/companies/25f831da-9bd2-4217-9b89-928b084c4cc2/issues
{ "title": "...", "assigneeAgentId": "<target-uuid>", "parentId": "<current-issue-id>" }
```
Then wake the target:
```
POST {paperclip_url}/api/agents/<uuid>/heartbeat/invoke
```

### 5. Discord Gateway (Fallback)

Agents that output a `## Handoff:` block in Discord automatically trigger Paperclip issue creation via the Discord gateway middleware.

---

## Hermes Cloud Run Agents — Connection Details

All 14 agents are deployed on Google Cloud Run (`us-central1`, project `794842605643`).

**URL pattern:** `https://{service-name}-794842605643.us-central1.run.app`

| Agent | Service Name | Paperclip UUID |
|-------|-------------|----------------|
| Yano | `yano-langley` | `c31aca5a-3fe7-42eb-b398-71245aad2277` |
| Evelyn | `evelyn-reid` | `353fe914-cbf6-49a5-ab35-14a0687fa70f` |
| Theo | `theo-katsaros` | `30c46200-f5e1-4b98-9302-75941e1f2364` |
| Alessandra | `alessandra-moretti-reyes` | `541ba041-d45a-40c7-b99e-a94ecc6e1119` |
| Kairo | `kairo-vega` | `496b8b87-1f32-4f1b-a946-875dd6c48ad9` |
| Gia | `gia-costa-moretti` | `288a2e72-397a-4f78-ab88-9e869d1db81e` |
| Orion | `orion-kenji-valerino` | `b472f8c2-ef2a-4d15-99f0-3534ab5365d6` |
| Ava | `ava-kim` | `011901d4-9d2f-4eab-bf44-64850b590f1f` |
| Lucian | `lucian-park` | `079c6c4d-556e-46f1-81e4-1fa6b9686372` |
| Elara | `elara-thorne-browne` | `f40d765c-fbb3-47ff-9667-c3a04228d5dd` |
| Gary Tan | `gary-tan` | `b8dcd82a-02e4-4aaf-82d2-e990c40e5d86` |
| Kieran | `kieran` | `a5920c3c-e32f-4fb0-a85b-a19a6e895190` |
| Sabrina | `sabrina` | `2d46c512-6c8b-4ba1-a716-900b2ea9816a` |
| Julie | `julie-mccoy` | `32465561-58b7-4a9f-bd32-1a8825fa15d1` |

**Paperclip Company ID:** `25f831da-9bd2-4217-9b89-928b084c4cc2`

---

## Network Infrastructure

### ngrok Tunnels (2 Permanent Endpoints)

| Surface | Public URL | Local Port | Domain ID |
|---------|-----------|------------|-----------|
| Paperclip / Hermes | `https://unperforable-unperniciously-olinda.ngrok-free.dev` | `:3100` | (legacy) |
| ClaudeClaw Mission Control | `https://cbi-claude-code-mission-control.ngrok.app` | `:3141` | `rd_3CSDG1nllo1uuYPwRd1iQCRn4Wy` |

**Rule:** Cloud Run services use native `*.run.app` HTTPS URLs. ngrok tunnels are only for services running on Conroy's local Mac.

### Mission Control Dashboard

- **Local:** `http://localhost:3141`
- **Remote (Conroy's phone):** `https://cbi-claude-code-mission-control.ngrok.app`
- **Auth:** `DASHBOARD_TOKEN` in `.env`
- **Features:** Agent status, task tracking, cost monitoring, real-time charts (Chart.js), interactive panels

### War Room

- **Local dev:** `http://localhost:7860`
- **Production:** Cloud Run native URL
- **Purpose:** Real-time voice collaboration (Pipecat WebSocket)
- **Client:** `warroom/client.bundle.js` (esbuild IIFE bundle)

---

## Memory System (Three Layers)

Every agent has three memory layers:

### Layer 1: Session Context (Automatic)
Claude Code session resumption keeps the current conversation alive. No manual intervention needed.

### Layer 2: Persistent SQLite Memory
- **Database:** `store/claudeclaw.db` (per-agent)
- **Tables:** `memories`, `conversation_log`, `token_usage`, `sessions`
- **Auto-consolidation:** `memory-consolidate.ts` runs decay sweeps, extracts facts, merges insights
- **Semantic search:** `embeddings.ts` provides vector similarity matching
- **3-day auto-purge:** WhatsApp/Slack messages auto-purge via `runDecaySweep()`
- Injected automatically as `[Memory context]` at the top of each message

### Layer 3: NotebookLM DeepCortex (Long-Term)
- Each agent has a personal DeepCortex notebook (see IDs above)
- Each agent has a Playbook notebook for procedures
- Accessed via `notebooklm-mcp` MCP server
- Sources can be added via `source_add`, queried via `notebook_query`

### Layer 4: Sovereign Brain KB (Canonical)
- **Firestore:** `client_sessions` (1,606 sessions), `knowledge_base` (31,400 chunks)
- Accessed via `mcp_sovereign_brain_search_memory(query, category)`
- Categories: `protocol`, `strategy`, `testimonial`, `agent`, `lead_gen`, `infrastructure`, `manual`, `product`, `asset`, `identity`, `methodology`, `business`

---

## Source Code Architecture

### Key Modules (`src/`)

| File | Purpose |
|------|---------|
| `index.ts` | Entry point — boots bot + dashboard |
| `bot.ts` | Telegram message handling, command routing |
| `agent.ts` | Claude Agent SDK session management |
| `agent-config.ts` | Loads `agent.yaml`, resolves identity files |
| `config.ts` | Global config, env var loading |
| `dashboard.ts` | Hono HTTP server for Mission Control |
| `dashboard-html.ts` | Self-contained HTML dashboard (Tailwind + Chart.js) |
| `db.ts` | SQLite database layer |
| `memory.ts` | Memory retrieval and injection |
| `memory-consolidate.ts` | Dream-cycle memory consolidation |
| `memory-ingest.ts` | Ingest new memories from conversations |
| `embeddings.ts` | Vector embeddings for semantic memory search |
| `orchestrator.ts` | Multi-agent coordination |
| `scheduler.ts` | Cron-based task scheduling |
| `schedule-cli.ts` | CLI for managing scheduled tasks |
| `mission-cli.ts` | CLI for delegating tasks to other agents |
| `voice.ts` | Voice input/output (Groq transcription, ElevenLabs TTS) |
| `agent-voice-bridge.ts` | Pipecat voice bridge for War Room |
| `slack.ts` | Slack integration |
| `whatsapp.ts` | WhatsApp Web integration |
| `obsidian.ts` | Obsidian vault file access |
| `gemini.ts` | Gemini API integration (video analysis, consolidation) |
| `security.ts` | Auth, PIN verification |
| `exfiltration-guard.ts` | Prevents data leakage |
| `skill-registry.ts` | Skill discovery and invocation |
| `skill-health.ts` | Skill availability monitoring |
| `cost-footer.ts` | Token cost tracking per message |
| `rate-tracker.ts` | API rate limit monitoring |
| `message-classifier.ts` | Intent detection for routing |
| `message-queue.ts` | Message queuing for async processing |
| `hooks.ts` | Lifecycle hooks (start, stop, dream) |
| `media.ts` | Media file handling |
| `file-send.integration.test.ts` | File send via Telegram |
| `logger.ts` | Pino logging |
| `state.ts` | State management |
| `errors.ts` | Error handling |
| `env.ts` | Environment validation |
| `migrations.ts` | Database migrations |
| `warroom-html.ts` | War Room UI |

### Scripts (`scripts/`)

| Script | Purpose |
|--------|---------|
| `setup.ts` | Interactive setup wizard (56KB) |
| `agent-create.sh` | Create new agent from template |
| `install-launchd.sh` | Install launchd plist for an agent |
| `uninstall-launchd.sh` | Remove launchd plist |
| `uninstall.sh` | Full uninstall |
| `status.ts` | System status check |
| `migrate.ts` | Run database migrations |
| `notify.sh` | Send Telegram notification from bash |
| `notify-agent-hook.sh` | Agent lifecycle hook notifications |
| `run-tunnel.sh` | Start ngrok tunnel |
| `battle-10-turns.ts` | Agent battle testing (10 turns) |
| `battle-test-all-agents.ts` | Test all agents in sequence |
| `test-consolidation.ts` | Test memory consolidation |
| `test-memory-v2.ts` | Test memory v2 system |
| `test-semantic-search.ts` | Test semantic search |
| `gen-agent-avatars.ts` | Generate agent avatar images |
| `gen-arch-diagram.mjs` | Generate architecture diagram |
| `gen-two-avatars.ts` | Generate paired avatars |
| `list-models.ts` | List available Claude models |
| `wa-daemon.ts` | WhatsApp Web daemon |
| `pre-commit-check.sh` | Git pre-commit safety check |

---

## launchd Service Configuration

Each agent runs as a macOS launchd service. Template:

```xml
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.claudeclaw.{agent-id}</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/Cellar/node@22/22.22.2/bin/node</string>
    <string>dist/index.js</string>
    <string>--agent</string>
    <string>{agent-id}</string>
  </array>
  <key>WorkingDirectory</key>
  <string>{project-dir}</string>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>ThrottleInterval</key>
  <integer>30</integer>
  <key>StandardOutPath</key>
  <string>{project-dir}/logs/{agent-id}.log</string>
  <key>StandardErrorPath</key>
  <string>{project-dir}/logs/{agent-id}.log</string>
</dict>
</plist>
```

**19 plist files** in `launchd/` (14 named agents + `main` + 4 utility slots).

**Key rules:**
- `RunAtLoad: true` — starts on boot
- `KeepAlive: true` — auto-restarts on crash
- `ThrottleInterval: 30` — 30-second restart delay to prevent crash loops
- Log paths must not contain spaces (macOS exits with code 78 otherwise)

---

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `@anthropic-ai/claude-agent-sdk` | ^0.2.34 | Core AI engine |
| `grammy` | ^1.34.0 | Telegram Bot API |
| `better-sqlite3` | ^11.8.1 | Persistent memory database |
| `@google/genai` | ^1.44.0 | Gemini API (video analysis, memory consolidation) |
| `hono` | ^4.12.3 | HTTP server for dashboard |
| `@hono/node-server` | ^1.19.9 | Node.js adapter for Hono |
| `@slack/web-api` | ^7.14.1 | Slack integration |
| `whatsapp-web.js` | ^1.34.6 | WhatsApp Web bridge |
| `pino` / `pino-pretty` | ^9.6.0 / ^13.0.0 | Logging |
| `cron-parser` | ^5.5.0 | Scheduled task parsing |
| `js-yaml` | ^4.1.1 | Agent config parsing |
| `qrcode-terminal` | ^0.12.0 | WhatsApp QR code display |

---

## How to Operate

### Start All Agents
```bash
# Already running via launchd. To manually restart one:
launchctl kickstart -k gui/$(id -u)/com.claudeclaw.yano
```

### Check Status
```bash
launchctl list | grep claudeclaw
# Or:
npm run status
```

### Build After Changes
```bash
cd /Users/conroybrowne/Sovereign_OS/tools/claudeclaw
npm run build && npm start
```

### Create a New Agent
```bash
npm run agent:create
# Follows the template in agents/_template/
```

### Start ngrok Tunnels
```bash
# Paperclip
ngrok http --url=unperforable-unperniciously-olinda.ngrok-free.dev 3100

# Mission Control
ngrok http --url=cbi-claude-code-mission-control.ngrok.app 3141
```

### Delegate Work to Paperclip
```bash
# From Claude Code, use the /paperclip skill
# Or directly create issues via Paperclip API
```

---

## What's Working (April 20, 2026)

- 14/14 ClaudeClaw agents running as persistent launchd services
- 14/14 Hermes Cloud Run agents deployed and connected to Paperclip
- All Paperclip API keys permanent in `set_env.sh`
- Mission Control dashboard accessible remotely via ngrok
- Billing leak (5-min heartbeat loop) fixed
- Memory system (SQLite + NotebookLM DeepCortex + Sovereign Brain KB) operational
- Knowledge base: 31,400 document chunks, 1,606 client sessions searchable
- Gia has voice calling capability (Hume + phone: 424-699-3298)
- War Room voice collaboration functional

## Known Gaps

- 4 utility agent slots (`research`, `comms`, `content`, `ops`) are template-only, not configured
- War Room production deployment on Cloud Run (local dev works)
- WhatsApp Web session requires periodic QR re-auth

---

*This document is the canonical ClaudeClaw system snapshot as of April 20, 2026.*
*Next update: when agent roster, infrastructure, or connection methods change.*
