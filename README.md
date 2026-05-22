# mcp-dev-environment

A production-grade AI agentic tooling stack built on **Claude Code** and **Claude Desktop**, integrating multiple MCP (Model Context Protocol) servers across a WSL/Windows hybrid environment.

This repo documents the full setup, architecture decisions, bugs encountered, and how they were fixed — serving as both a reference implementation and a troubleshooting guide for anyone building similar stacks.

---

## Stack Overview

| Layer | Technology |
|---|---|
| AI Runtime | Claude Code (CLI), Claude Desktop |
| Protocol | MCP (Model Context Protocol) |
| Container | Docker (`docker mcp gateway run`) |
| OS | WSL2 – Ubuntu 22.04 on Windows 11 |
| Shell | Bash (WSL) + PowerShell (Windows) |
| Auth | OAuth 2.0 / SSO flows |

---

## MCP Servers Integrated

| Server | Purpose |
|---|---|
| Gmail MCP | Read/search/draft email from Claude |
| Google Calendar MCP | Query and create calendar events |
| Zapier MCP | Multi-app automation triggers |
| ElevenLabs MCP | Text-to-speech audio generation |
| Docker MCP Gateway | Native container-based MCP host |

---

## Setup

### 1. Install Claude Desktop

Download and install from [claude.ai/download](https://claude.ai/download). Sign in with your Anthropic account.

### 2. Install Docker & verify the MCP gateway

Install Docker Desktop for your OS. After install, verify the MCP gateway command is available:

```bash
docker mcp gateway run --help
```

If this errors with "unknown command", update Docker Desktop — the MCP gateway is included in recent versions.

### 3. Copy `claude_desktop_config.json` to the correct location

| OS | Config path |
|---|---|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux (WSL host) | Use the Windows path above — Claude Desktop runs on Windows, not inside WSL |

Replace each `<your_key>` placeholder with your real API key.

### 4. Restart Claude Desktop

Close the app fully (check the system tray on Windows — it may still be running in the background) and reopen. The MCP servers should appear as connected within a few seconds.

If a server fails to connect, check the Claude Desktop logs:
- Windows: `%APPDATA%\Claude\logs\`
- macOS: `~/Library/Logs/Claude/`

---

## Architecture

```
Claude Code / Claude Desktop
        │
        ▼
  MCP Host Layer
  ┌─────────────────────────────────────┐
  │  docker mcp gateway run             │
  │  (replaces legacy socat proxy)      │
  └──────────┬──────────────────────────┘
             │
     ┌───────┼───────────┐
     ▼       ▼           ▼
  Gmail   Calendar    Zapier
   MCP      MCP        MCP
                           \
                        ElevenLabs
                           MCP
```

Claude communicates with external services entirely through the MCP layer. No direct API calls are made from Claude itself — all tool use is brokered through the registered MCP servers.

---

## Key Bugs Fixed & How

### 1. API Requests Routing Through OpenRouter Instead of Anthropic

**Symptom:** Claude Code was silently sending completions through OpenRouter, causing unexpected billing, wrong model behavior, and subtle response differences.

**Root cause:** `ANTHROPIC_BASE_URL` was set in `~/.bashrc` from an earlier OpenRouter experiment and never cleaned up. It overrode the default Anthropic endpoint globally.

**Fix:**
```bash
# ~/.bashrc — remove or comment out:
# export ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1

# Verify after sourcing:
echo $ANTHROPIC_BASE_URL   # should be empty
```

**Lesson:** Always audit your shell environment exports when debugging unexpected API behavior. `printenv | grep ANTHROPIC` is a fast check.

---

### 2. MCP Docker Disconnection (legacy `alpine/socat` proxy)

**Symptom:** MCP Docker server would connect briefly then drop. Claude Desktop showed the server as disconnected within seconds of startup. Restarting didn't help.

**Root cause:** The config was using an `alpine/socat` TCP proxy pattern — an older workaround that conflicts with how the native MCP gateway manages its socket lifecycle.

**Old config (broken):**
```json
{
  "mcpServers": {
    "docker": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "alpine/socat", "..."]
    }
  }
}
```

**Fix — use native Docker MCP gateway:**
```json
{
  "mcpServers": {
    "docker": {
      "command": "docker",
      "args": ["mcp", "gateway", "run"]
    }
  }
}
```

**Lesson:** The `docker mcp gateway run` command is the correct native approach. The `socat` pattern is a legacy workaround from before the MCP gateway was stable.

---

### 3. Claude Code OAuth Login Failure

**Symptom:** `claude login` would open the browser, complete the OAuth flow, but Claude Code would hang or throw an auth error instead of confirming login.

**Root cause:** WSL2 doesn't share the Windows browser session directly — the OAuth redirect callback was hitting a port that wasn't being forwarded back into WSL.

**Fix:**
- Used `claude login --print-url` to get the raw auth URL
- Completed OAuth in the Windows browser
- Manually passed the resulting token back via `claude config set`

**Lesson:** WSL2 OAuth flows require awareness of the localhost bridge. Port 3000/callback URLs need to either be forwarded or handled via token copy-paste.

---

### 4. ElevenLabs MCP — API Key Not Picked Up

**Symptom:** ElevenLabs MCP server connected successfully but returned auth errors on every TTS request.

**Root cause:** API key was set in the wrong config scope — it was in the Claude Desktop environment block but not passed through to the MCP server's own process environment.

**Fix:**
```json
{
  "mcpServers": {
    "elevenlabs": {
      "command": "npx",
      "args": ["-y", "@elevenlabs/mcp"],
      "env": {
        "ELEVENLABS_API_KEY": "your_key_here"
      }
    }
  }
}
```

**Lesson:** Each MCP server runs as its own subprocess. Environment variables must be declared inside that server's `env` block in the config — they don't inherit from the parent Claude Desktop process.

---

## Config Reference

See `claude_desktop_config.json` in this repo for the complete redacted config.

> **Note:** Gmail and Google Calendar MCP servers are connected via OAuth through Claude.ai's native connector system rather than local config.

---

## Environment Setup (WSL2)

```bash
# Check for rogue API base URL overrides
printenv | grep -i anthropic

# Confirm Claude Code is hitting the right endpoint
claude config list

# Verify Docker MCP gateway is available
docker mcp gateway run --help
```

---

## Lessons Learned

- **Shell environment is global.** Any `export` in `~/.bashrc` affects every tool that inherits it, including Claude Code. Audit ruthlessly.
- **MCP servers are isolated subprocesses.** They don't inherit Claude Desktop's environment. Every secret they need must be in their own `env` block.
- **WSL2 and Windows browser sessions don't share localhost.** OAuth flows that rely on callback redirects need special handling — use `--print-url` flags and manual token passing when needed.
- **The native tooling is better.** `docker mcp gateway run` exists for a reason. Legacy socat workarounds create subtle lifecycle bugs that are hard to diagnose.
- **Debugging AI tool stacks is empirical work.** The fastest path is isolating one variable at a time: check the env, check the config, check the subprocess, check the network.

---

## Related

- [Model Context Protocol spec](https://modelcontextprotocol.io)
- [Claude Code docs](https://docs.claude.com)
- [ElevenLabs MCP](https://github.com/elevenlabs/elevenlabs-mcp)
