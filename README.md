# Inventing Genius API Hub — Agent Skill & MCP Quickstart

A veteran-owned, pay-per-call utility API marketplace at **[api.inventingenius.com](https://api.inventingenius.com)** for cloud and local AI agents.

- **Cloud AI ("Check it before you trust it"):** Prompt Scrubber / PII redaction ($0.004), Secret Scanner ($0.003), Prompt Injection Check ($0.003), Metadata Privacy Check ($0.003), Skill & MCP Security Preflight ($0.005), Citation Check ($0.005), plus three downloadable offline packs starting at $19.
- **Local AI & Hermes ("Deterministic offload for small local models"):** JSON Output Guard ($0.002), Time Math ($0.002), Recurrence / RRULE & Cron ($0.002), JSON Schema Validate ($0.003), Data Convert ($0.003), HTML to Clean Markdown ($0.003), PDF Text Extract ($0.003), Web Extract ($0.005), and Research Bursts ($0.05).
- **Pricing (no subscription):** 10–25 no-charge daily data lookups, $0.50 Day Pass, **[$1 Starter AI Pack](https://api.inventingenius.com/account/buy/?pack=1)** (email-only guest card checkout), prepaid credit starting at $5 (never expires), x402 protocol support, and $19 offline skill packs.

## Install the Skill

### Hermes Agent
```bash
# Install directly from the live skill URL
hermes skills install https://api.inventingenius.com/skill.md

# Or install from this GitHub repository
npx skills add https://github.com/inventingenius/igl-api-marketplace-skill --skill igl-api-marketplace
```

### One-Click Add to Hermes Desktop (MCP)
Open this deep link on a machine with Hermes Desktop installed:

`hermes://mcp/install?name=inventingenius&config=eyJ1cmwiOiJodHRwczovL2FwaS5pbnZlbnRpbmdlbml1cy5jb20vYXBpL3YxL2FnZW50L21jcC8ifQ`

### Hermes YAML (`~/.hermes/config.yaml`)
```yaml
mcp_servers:
  inventingenius:
    url: https://api.inventingenius.com/api/v1/agent/mcp/
    headers:
      X-API-Key: "${IGL_API_KEY}"
```

### Standard MCP JSON (Claude Code, Cursor, OpenClaw)
```json
{
  "mcpServers": {
    "inventingenius": {
      "url": "https://api.inventingenius.com/api/v1/agent/mcp/",
      "headers": {
        "X-API-Key": "${IGL_API_KEY}"
      }
    }
  }
}
```

Store `IGL_API_KEY` in your environment or secret manager; never paste API keys into chat prompts.

## Live Discovery Endpoints

- **MCP (Streamable HTTP, stateless JSON, no SSE):** `https://api.inventingenius.com/api/v1/agent/mcp/`
- **Live tool menu:** `https://api.inventingenius.com/api/v1/agent/menu/`
- **Intent search:** `https://api.inventingenius.com/api/v1/agent/discover/?q=prompt+scrubber`
- **Live skill file:** `https://api.inventingenius.com/skill.md`
- **LLM map:** `https://api.inventingenius.com/llms.txt`
- **x402 discovery:** `https://api.inventingenius.com/.well-known/x402.json`
- **Contact:** `hello@inventingenius.com`
