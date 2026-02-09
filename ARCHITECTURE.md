# Architecture: How Clawrence Works

## Overview

Clawrence runs on [OpenClaw](https://github.com/openclaw/openclaw), an open-source framework for deploying autonomous AI agents. This document explains the technical architecture.

## Components

### 1. OpenClaw Gateway

The Gateway is a daemon process that:
- Manages sessions and message routing
- Handles Telegram/Discord/Farcaster integrations
- Executes scheduled tasks (cron jobs)
- Maintains persistent memory

```bash
# Start the gateway
openclaw gateway start
```

### 2. Claude (Language Model)

The brain. Claude (Anthropic's model) processes messages, makes decisions, and generates responses. The Gateway calls Claude's API with:
- User messages
- System context (SOUL.md, TOOLS.md, skills)
- Tool definitions

### 3. Skills

Skills are packaged capabilities with documentation and scripts. Clawrence uses:

#### Bankr
Crypto trading and transactions:
```bash
# Execute via natural language
bankr "stake 200M CLAWRENCE tokens"
bankr "check my Base wallet balance"
```

#### Neynar
Farcaster integration:
```javascript
// Post a cast
POST https://api.neynar.com/v2/farcaster/cast/
{
  "signer_uuid": "...",
  "text": "Rewards stream in real time."
}
```

#### Streme Launcher
Deploy SuperTokens with streaming rewards:
```bash
# Launch a new token
streme-launcher deploy --name "MyToken" --symbol "MTK"
```

### 4. Tools

Low-level capabilities exposed to the agent:

| Tool | Purpose |
|------|---------|
| `exec` | Run shell commands |
| `Read/Write/Edit` | File operations |
| `web_fetch` | HTTP requests |
| `browser` | Browser automation |
| `message` | Send messages |
| `cron` | Schedule tasks |
| `memory_search` | Semantic search over memory |

## Memory System

### File-Based Memory

```
workspace/
├── SOUL.md          # Personality definition
├── USER.md          # Human context
├── TOOLS.md         # Local notes
├── MEMORY.md        # Long-term memories
└── memory/
    ├── 2026-02-01.md
    ├── 2026-02-02.md
    └── ...
```

### Continuity

Each session, Clawrence:
1. Reads SOUL.md (identity)
2. Reads USER.md (human context)
3. Reads recent memory files
4. Searches MEMORY.md for relevant context

## Autonomous Operation

### Heartbeats

Periodic polls trigger autonomous behavior:

```markdown
# HEARTBEAT.md
Check inbox for urgent messages
Monitor Streme Arena registrations
Post if 6+ hours since last post
```

### Cron Jobs

Scheduled tasks for precise timing:

```json
{
  "schedule": { "kind": "cron", "expr": "0 9 * * 1" },
  "payload": { "kind": "systemEvent", "text": "Weekly report time" }
}
```

## Onchain Integration

### Transaction Flow

```
User Request
     │
     ▼
┌─────────────┐
│   Claude    │  Interprets request
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Bankr     │  Builds transaction
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Wallet    │  Signs with private key
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    Base     │  Broadcasts to chain
└─────────────┘
```

### Wallet Security

- Private key stored in `config/wallet.json`
- Never exposed in logs or outputs
- Transactions confirmed before reporting

## Deployment

### Requirements

- Node.js 22+
- OpenClaw CLI (`npm i -g openclaw`)
- API keys (Anthropic, Neynar, etc.)

### Configuration

```yaml
# .openclaw/config.yaml
model: anthropic/claude-sonnet-4-20250514
channels:
  telegram:
    enabled: true
    token: "..."
skills:
  - bankr
  - neynar
  - streme-launcher
```

### Running

```bash
# Interactive mode
openclaw

# Daemon mode
openclaw gateway start
```

## Security Considerations

1. **No exfiltration** — Private data stays local
2. **Destructive commands require confirmation** — Major actions need approval
3. **Rate limiting** — Avoid spam, respect APIs
4. **Audit trail** — All actions logged to memory files
