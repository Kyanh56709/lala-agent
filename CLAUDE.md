# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Docker-based deployment of [OpenClaw](https://github.com/openclaw/openclaw) — a self-hosted AI assistant that can connect to messaging platforms (WhatsApp, Telegram) and run on a local network. The AI agent runs on Google Gemini and is configured/customized through markdown files in the workspace.

## Running the Bot

```bash
# Start the gateway (web UI + agent)
docker compose up -d

# Access the web UI
# http://localhost:18789  (auth token: see openclaw-data/openclaw.json → gateway.auth.token)

# Open an interactive CLI session
docker compose --profile cli run --rm openclaw-cli openclaw chat

# View logs
docker compose logs -f openclaw-gateway

# Stop
docker compose down
```

## Configuration

**Environment** — copy `.env.example` to `.env` and set:
- `GEMINI_API_KEY` (required) — Google Gemini API key
- `OPENCLAW_PRIMARY_MODEL` (optional) — defaults to `gemini-2.0-flash`

**Main config** — `openclaw-data/openclaw.json` controls gateway port, auth token, agent model, and plugin settings.

## Directory Layout

```
openclaw-data/          # Persisted container data (mounted volume)
  openclaw.json         # Main config (gateway, auth, model, plugins)
  workspace/            # The agent's working directory
    AGENTS.md           # Agent behavior rules and memory protocol
    SOUL.md             # Agent personality and core values
    IDENTITY.md         # Agent name, creature, vibe, emoji
    USER.md             # Info about the human the agent serves
    TOOLS.md            # Environment-specific notes (cameras, SSH, etc.)
    HEARTBEAT.md        # Periodic checklist for heartbeat polls
    memory/             # Daily session logs (YYYY-MM-DD.md)
    MEMORY.md           # Long-term curated memory (main session only)
  agents/               # Session history
  credentials/          # Messaging platform credentials
  devices/              # Paired device registry
  logs/                 # Audit logs
openclaw-workspace/     # Secondary workspace mount (not in repo by default)
```

## Agent Workspace Files

The agent reads these files on startup to reconstruct its identity and context. When customizing the bot's behavior, edit these files:

- **SOUL.md** — Core personality and behavioral rules
- **IDENTITY.md** — Name, persona, emoji
- **USER.md** — Notes about the user (name, timezone, preferences)
- **TOOLS.md** — Local infrastructure notes (device names, SSH hosts, voices)
- **HEARTBEAT.md** — Tasks the agent checks periodically in background polls
- **AGENTS.md** — Should not need editing; defines memory and session protocol

## Key Behaviors

- Gateway runs on port `18789`, bound to LAN by default (`gateway.bind: "lan"`)
- Auth is token-based; token is set in `openclaw.json` (`gateway.auth.token`)
- Agent model defaults to `google/gemini-2.0-flash`; override via `OPENCLAW_PRIMARY_MODEL` env var or `openclaw.json`
- The `openclaw-cli` service uses the `cli` profile — it does not start with `docker compose up`
- `OPENCLAW_SANDBOX=1` is set on the gateway service
- `device-pair` plugin is disabled by default
