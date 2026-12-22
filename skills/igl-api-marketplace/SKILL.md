---
name: igl-api-marketplace
description: Veteran-owned pay-per-call utility API marketplace at api.inventingenius.com (MCP + REST + x402). Deterministic tools for prompt scrubber, PII redaction, secret scanner, prompt injection detection, skill security preflight, citation check, JSON output guard, HTML-to-Markdown, PDF text extraction, and local LLM deterministic offload for Hermes and cloud agents.
version: "2.16"
homepage: https://api.inventingenius.com/agents/
tags:
  - prompt-scrubber
  - pii-redaction
  - secret-scanner
  - prompt-injection
  - skill-security-preflight
  - citation-check
  - json-output-guard
  - local-llm-deterministic-offload
  - hermes
  - mcp
  - x402
---

# Inventing Genius API Hub (`api.inventingenius.com`)

A veteran-owned, pay-per-call utility marketplace for cloud and local AI agents. Connect over stateless Streamable HTTP MCP or plain REST with a prepaid `X-API-Key` or an operator-configured x402 client. No subscriptions, zero retention on privacy/security scans, and automatic credit-back on failed billed calls.

- **MCP endpoint (Streamable HTTP, stateless JSON, no SSE):** `https://api.inventingenius.com/api/v1/agent/mcp/`
- **Live tool menu (JSON, no charge):** `https://api.inventingenius.com/api/v1/agent/menu/`
- **Intent search (JSON, no charge):** `https://api.inventingenius.com/api/v1/agent/discover/?q=secret`
- **Full map for LLMs:** `https://api.inventingenius.com/llms.txt`
- **Status & live tool count:** `https://api.inventingenius.com/status.json`
- **Contact:** `hello@inventingenius.com`

## Cloud AI — Check It Before You Trust It

Deterministic pre-flight checks and zero-retention redaction before prompts, files, skills, or citations reach a model or user:

| Tool | MCP Name | What It Does | Starting Price |
|---|---|---|---|
| **Prompt Scrubber (PII Redaction)** | `inventingenius_prompt_scrub` | Redacts personal data and secrets from text in memory (zero retention) | Starting at $0.004 |
| **Secret Scanner** | `inventingenius_secret_scan` | Line-level credential and API-key leak detection with redacted previews | Starting at $0.003 |
| **Prompt Injection Check** | `inventingenius_injection_check` | Scans untrusted text for prompt-injection and override patterns | Starting at $0.003 |
| **File & Metadata Privacy Check** | `inventingenius_metadata_check` | Inspects supplied files for hidden metadata and privacy leaks | Starting at $0.003 |
| **Skill & MCP Security Preflight** | `inventingenius_preflight_scan` | Static supply-chain and shell-pipe risk audit for skills and MCP configs | Starting at $0.005 |
| **Citation Check** | `inventingenius_citation_check` | Verifies whether cited URLs resolve and match claimed titles/content | Starting at $0.005 |

## Local AI & Hermes — Deterministic Offload for Small Local Models

Offload brittle parsing, schema validation, date math, and web extraction so small local models (7B–24B) avoid malformed tool loops and context bloat:

| Tool | MCP Name | What It Does | Starting Price |
|---|---|---|---|
| **JSON Output Guard** | `inventingenius_json_guard` | Repairs, validates, and normalizes model JSON output deterministically | Starting at $0.002 |
| **Time-Zone & Date Math** | `inventingenius_time_math` | Exact timezone conversions, business-day offsets, and duration math | Starting at $0.002 |
| **Recurrence (RRULE & Cron)** | `inventingenius_recurrence` | Expands and validates RRULE and cron schedules deterministically | Starting at $0.002 |
| **JSON Schema Validator** | `inventingenius_schema_validate` | Strict JSON Schema validation with structured error paths | Starting at $0.003 |
| **Data Converter & Profiler** | `inventingenius_data_convert` / `inventingenius_data_profile` | Converts CSV/YAML/TOML/XML/JSON and profiles schemas | Starting at $0.003 |
| **HTML to Clean Markdown** | `inventingenius_html_markdown` | Extracts clean Markdown, headings, links, and tables from supplied HTML | Starting at $0.003 |
| **PDF Text Extractor** | `inventingenius_pdf_text` | Extracts embedded text layer per page from supplied PDF bytes | Starting at $0.003 |
| **Web Extract & Citation Check** | `inventingenius_extract_content` / `inventingenius_citation_check` | Clean content extraction and URL verification | Starting at $0.005 |
| **Research Burst** | `inventingenius_research` | Concise multi-source research brief when local context is not enough | Starting at $0.05 |

Public data feeds (US Weather via NWS, SEC filings, arXiv, FX rates, USGS earthquakes, FDA/USDA data, live XRPL reads) are also included, starting at $0.005 with a no-charge daily allowance.

## Quick Connect (MCP & REST)

Configure credentials in your MCP client config or environment variables — never paste API keys into chat prompts.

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

Call `inventingenius_discover_tools` with `{"q": "your task"}` to inspect live tools and prices before calling a paid endpoint.

### Plain REST Example
```bash
# 1. Search live tools by intent (no key required)
curl -s "https://api.inventingenius.com/api/v1/agent/discover/?q=prompt+scrubber"

# 2. Optional connectivity & receipt check (paid_ping, starting at $0.001)
# Set IGL_API_KEY in your shell environment first; never paste keys into chat.
curl -s -X POST -H "Content-Type: application/json" \
  -H "X-API-Key: ${IGL_API_KEY}" \
  -d '{}' "https://api.inventingenius.com/api/v1/agent/pure/paid_ping/"
```

## Pricing & Account Options (No Subscription)

- **Daily data allowance (no charge):** 10 data lookups/day without a key, or 25/day for 14 days with an account key.
- **Day Pass:** Starting at $0.50 for 500 data lookups within 24 hours (`https://api.inventingenius.com/account/buy/?pack=day`).
- **Starter AI Pack:** Starting at $1 prepaid credit for AI and data tools with email-only guest card checkout (`https://api.inventingenius.com/account/buy/?pack=1`).
- **Prepaid Credit Packs:** Starting at $5, never expires (`https://api.inventingenius.com/account/buy/`).
- **x402 Protocol Support:** Endpoints return standard HTTP 402 `PAYMENT-REQUIRED` challenges for operator-configured x402 clients (see `https://api.inventingenius.com/.well-known/x402.json`).
- **Offline Skill Packs:** Three downloadable local packs (Prompt Scrubber offline edition, Skill & MCP Security Preflight, Private Research Hygiene) starting at $19 one-time at `https://api.inventingenius.com/skill-packs/`.
- **Fair billing:** Every paid call returns `X-Receipt-Id`; failed billed calls are credited back automatically.

## Request a Missing Tool

If a needed utility is not on the live menu, submit a request into the operator build queue:

- **MCP tool:** `inventingenius_request_tool`
- **REST endpoint:** `POST https://api.inventingenius.com/api/v1/agent/requests/`
- **Status check (single request):** `GET https://api.inventingenius.com/api/v1/agent/requests/<request_id>/`
- **Webhook events (optional `notify_url`):** `request_approved` when queued for build, and `tool_shipped` when live with the exact endpoint and MCP tool name.
