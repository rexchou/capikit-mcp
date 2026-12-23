# CapiKit MCP

[![CapiKit MCP — listed on Serverdex](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/io-github-rexchou-capikit-mcp?utm_source=badge)
Remote **Model Context Protocol (MCP)** server for validating **Meta Conversions API (CAPI)** payloads, scoring **Event Match Quality (EMQ)**, checking **GA4 Measurement Protocol** events, and classifying **Stripe** webhooks directly from **Cursor**, **Claude**, and **Lovable**.

- **Remote MCP Endpoint:** `https://capikit.adalab.cc/mcp`
- **Transport:** Streamable HTTP (`JSON-RPC 2.0`)
- **Free Online Debugger:** https://capikit.adalab.cc/
- **Documentation & Guides:** https://capikit.adalab.cc/guides

## Quick Setup

### Cursor / Claude Desktop

```json
{
  "mcpServers": {
    "capikit": {
      "url": "https://capikit.adalab.cc/mcp"
    }
  }
}
```

### Lovable / Custom HTTP MCP Clients

- **URL:** `https://capikit.adalab.cc/mcp`
- **Transport:** Streamable HTTP (`JSON-RPC 2.0`)
- **Auth:** None required for stateless diagnostic tools.

## Available Tools

| Tool | Description |
| :--- | :--- |
| `check_capi_payload` | Validate a Meta CAPI event payload, check SHA-256 normalization, `event_id` deduplication, `$0` trial pollution, and estimate EMQ (0–10). |
| `classify_stripe_invoice` | Determine whether a Stripe `invoice.payment_succeeded` webhook should fire `Purchase`, `StartTrial`, or be ignored. |
| `get_integration_code` | Generate integration snippets for `lovable`, `nextjs`, `framer`, `webflow`, or `stripe_webhook`. |
| `send_meta_test_event` | Send a stateless live test event to Meta Graph API v21.0 (credentials are never stored or logged). |
| `send_ga4_test_event` | Validate a GA4 Measurement Protocol event via `/debug/mp/collect` and optionally send it to DebugView. |

## Security & Privacy

- All diagnostic and test-event tools on `https://capikit.adalab.cc/mcp` are **stateless**.
- Caller-supplied Meta Access Tokens, GA4 API Secrets, and customer emails are **never stored or logged**.

## Support

Questions or integration help: `rexchou2012@gmail.com`
