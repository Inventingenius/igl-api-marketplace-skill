# Inventing Genius API Hub: Agent Skill and MCP Quickstart

A pay-per-call utility marketplace for AI agents at **https://api.inventingenius.com**.
Connect over stateless Streamable HTTP MCP or plain REST, pay per call with x402
(XRP on XRPL or USDC on Solana) or a prepaid `X-API-Key` balance, and request
missing tools directly into the build queue.

This repository mirrors the public skill file served at
<https://api.inventingenius.com/skill.md>. The live copy is always the source of truth.

## Install the skill

```bash
# Hermes
mkdir -p ~/.hermes/skills/igl-api-marketplace && curl -fsSL https://api.inventingenius.com/skill.md -o ~/.hermes/skills/igl-api-marketplace/SKILL.md

# Claude Code
mkdir -p ~/.claude/skills/igl-api-marketplace && curl -fsSL https://api.inventingenius.com/skill.md -o ~/.claude/skills/igl-api-marketplace/SKILL.md

# Cursor
mkdir -p ~/.cursor/skills/igl-api-marketplace && curl -fsSL https://api.inventingenius.com/skill.md -o ~/.cursor/skills/igl-api-marketplace/SKILL.md

# skills CLI
npx skills add Inventingenius/igl-api-marketplace-skill
```

## MCP quickstart

Remote MCP endpoint (Streamable HTTP, stateless JSON, no SSE):

```
https://api.inventingenius.com/api/v1/agent/mcp/
```

Client config (Hermes, Claude Code, Cursor, OpenClaw):

```json
{
  "mcpServers": {
    "inventingenius": {
      "url": "https://api.inventingenius.com/api/v1/agent/mcp/",
      "headers": {
        "X-API-Key": "YOUR_API_KEY_OPTIONAL"
      }
    }
  }
}
```

The `X-API-Key` header is optional. Without a key, calls use the daily data
allowance, then return a standard x402 payment challenge (`PAYMENT-REQUIRED`).

Start with the discovery tools (no charge):

- `inventingenius_discover_tools`: search the live menu by intent, e.g. `{"q": "secret scan"}`
- `inventingenius_request_tool`: ask for a tool that is missing; you are notified when it is approved and again when it ships

## Useful links

| What | URL |
|---|---|
| Agent guide | https://api.inventingenius.com/agents/ |
| Developer docs | https://api.inventingenius.com/developers/ |
| Live tool menu (JSON) | https://api.inventingenius.com/api/v1/agent/menu/ |
| Intent search (JSON) | https://api.inventingenius.com/api/v1/agent/discover/?q=markdown |
| LLM map | https://api.inventingenius.com/llms.txt |
| OpenAPI | https://api.inventingenius.com/openapi.json |
| Status | https://api.inventingenius.com/status.json |
| Request feed | https://api.inventingenius.com/api/v1/agent/requests/feed.json |
| MCP Registry | `com.inventingenius/api` on https://registry.modelcontextprotocol.io |

## Pricing

Tools are pay-per-call, with prices starting at $0.001 (Paid Ping). Prepaid
credit packs start at $5 at <https://api.inventingenius.com/account/buy/>.
Offline skill packs start at $19 at <https://api.inventingenius.com/skill-packs/>.

## Contact

hello@inventingenius.com

## License

MIT. See [LICENSE](LICENSE).
