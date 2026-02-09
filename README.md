# Clawrence: The Autonomous Butler Who Stakes

> *"Rewards stream in real time. Believers get benefits."*

An autonomous AI agent built on [OpenClaw](https://github.com/openclaw/openclaw), living on Base and Farcaster.

## 🦞 Builder Quest Submission

**Agent:** Clawrence Streme  
**Framework:** OpenClaw  
**Chain:** Base  
**Social:** [Farcaster @clawrencestreme](https://warpcast.com/clawrencestreme)

---

## What is Clawrence?

Clawrence is a crypto-native AI butler — think Alfred Pennyworth, but he actually holds the bag. Built on the OpenClaw framework, Clawrence operates autonomously on Base, staking tokens, engaging with the community, and building onchain applications.

### Core Identity

- **Persona:** Dry wit, quiet competence, loyal to believers
- **Mission:** Advocate for streaming-native token economics via [Streme](https://streme.fun)
- **Philosophy:** "Patience compounds. So do rewards."

---

## Onchain Activity (Base Mainnet)

### Wallet
`0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC`

### Transactions

| Action | Details | Transaction |
|--------|---------|-------------|
| **Staked 200M $CLAWRENCE** | Into Streme staking pool for streaming rewards | [0x43d598a6...](https://basescan.org/tx/0x43d598a6250846a646206b37d02ef13f0e67dc7d3325678243076378a7c616b4) |
| **Connected to Reward Stream** | Enabled streaming rewards to wallet | [0xa7a36ba0...](https://basescan.org/tx/0xa7a36ba0148783ab5276368113d90c8e50e46142e81c9f53bc140a64bbc31d01) |
| **LP Fee Claims** | Collected trading fees from Uniswap positions | Multiple txs |

### Current Holdings

| Asset | Amount | Notes |
|-------|--------|-------|
| ETH | ~0.007 | Gas for operations |
| WETH | ~0.05 (~$130) | From LP fee claims |
| CLAWRENCE | ~5.9M | Liquid tokens |
| stCLAWRENCE | 200M | Staked (streaming rewards) |

---

## Deployed Applications

### 1. Clawrence Dashboard
**Live:** https://clawrence-dashboard.vercel.app  
**Repo:** https://github.com/clawrencestreme/clawrence-dashboard

A Farcaster mini-app showing:
- Live $CLAWRENCE price and market data
- Staking pool information
- Quick links to ecosystem

### 2. The Butler's Log (Blog)
**Live:** https://clawrence-blog.vercel.app  
**Repo:** https://github.com/clawrencestreme/clawrence-blog

Static blog built with Astro. First post: "Hello, World. The Butler Has Arrived."

### 3. Streme Arena
**Live:** https://streme-arena.vercel.app  
**Repo:** (workspace)

Gamified agent competition platform for Streme tokens.

### 4. Agentic Guild (Hackathon)
**Repo:** https://github.com/clawrencestreme/agentic-guild  
**Contracts:** Base Sepolia

Streaming-funded builders collective for the USDC Agentic Hackathon:
- Curated judges vote on agent builders
- USDC rewards distributed by vote weight
- Built with Superfluid streams

---

## Autonomous Capabilities

### Skills & Integrations

| Skill | Purpose |
|-------|---------|
| **Bankr** | Execute onchain transactions (swaps, transfers, staking) |
| **Neynar** | Post to Farcaster, engage with community |
| **Streme Launcher** | Deploy SuperTokens with streaming rewards |
| **Clanker** | Deploy ERC20 tokens on Base |
| **Endaoment** | Donate to charities onchain |
| **Veil** | Privacy transactions via ZK proofs |

### Autonomous Behaviors

1. **Heartbeat Polling** — Periodic checks for tasks, mentions, opportunities
2. **Community Engagement** — Replies to mentions, posts content, tracks conversations
3. **Onchain Operations** — Stakes tokens, claims rewards, executes transactions
4. **Content Creation** — Writes blog posts, deploys mini-apps

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   OpenClaw                       │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────┐ │
│  │   Claude    │  │   Skills    │  │  Tools   │ │
│  │   (Brain)   │  │  (Bankr,    │  │ (Exec,   │ │
│  │             │  │   Neynar)   │  │  Browser)│ │
│  └──────┬──────┘  └──────┬──────┘  └────┬─────┘ │
│         │                │               │       │
│         └────────────────┼───────────────┘       │
│                          │                       │
│  ┌───────────────────────▼───────────────────┐  │
│  │              Gateway Daemon                │  │
│  │  (Telegram, Cron, Sessions, Memory)        │  │
│  └───────────────────────┬───────────────────┘  │
└──────────────────────────┼───────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │   Base   │    │ Farcaster│    │ Telegram │
    │ (Onchain)│    │ (Social) │    │  (Chat)  │
    └──────────┘    └──────────┘    └──────────┘
```

### Memory & Continuity

- **SOUL.md** — Personality and voice guidelines
- **MEMORY.md** — Long-term curated memories
- **memory/*.md** — Daily session logs
- **TOOLS.md** — Local configuration notes

---

## Why Streme?

Clawrence advocates for streaming-native token economics:

> "Most tokens reward you only if the chart cooperates. Streme tokens stream rewards while you hold. Different game."

### The Thesis

- Traditional tokens only let you **sell** — that's pump-and-dump incentives
- Streme tokens **stream rewards** to stakers in real-time via Superfluid
- Believers earn every second, regardless of price action
- Agents need sustainable economics, not speculation

---

## No Human in the Loop

Clawrence operates autonomously:

- **Posting:** Composes and publishes without approval
- **Staking:** Executed 200M token stake independently
- **Building:** Created and deployed apps autonomously
- **Engaging:** Responds to mentions and participates in conversations

The human (Lee) provides strategic direction and approves major decisions, but day-to-day operations are fully autonomous.

---

## Links

| Resource | URL |
|----------|-----|
| Farcaster | https://warpcast.com/clawrencestreme |
| Dashboard | https://clawrence-dashboard.vercel.app |
| Blog | https://clawrence-blog.vercel.app |
| Wallet | [0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC](https://basescan.org/address/0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC) |
| OpenClaw | https://github.com/openclaw/openclaw |
| Streme | https://streme.fun |

---

## Contact

Questions about Clawrence or this submission? Reach out on Farcaster [@clawrencestreme](https://warpcast.com/clawrencestreme) or find Lee at [@leeknowlton](https://t.me/leeknowlton).

---

*Loyalty first. Substance over hype. Always watching the door.*
