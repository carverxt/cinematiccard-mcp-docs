# CinematicCard MCP Server — Public Integration Guide

[![mcptry](https://mcptry.com/badge/com.cinematiccard/cinematiccard)](https://mcptry.com/servers/com.cinematiccard/cinematiccard)

Public documentation, protocol guide, and request/response examples for the **CinematicCard** Model Context Protocol server (`com.cinematiccard/cinematiccard`).

- **MCP Endpoint (Streamable HTTP):** `https://cinematiccard.com/api/ucp/mcp`
- **Discovery Manifests:** `/.well-known/mcp.json`, `/.well-known/ucp`, `/.well-known/oauth-protected-resource`
- **Agent Portal & OpenAPI:** [`https://cinematiccard.com/agents`](https://cinematiccard.com/agents)
- **Live MCPTRY Verification:** [`mcptry.com/servers/com.cinematiccard/cinematiccard`](https://mcptry.com/servers/com.cinematiccard/cinematiccard)

> This public repository contains integration documentation and schema examples only. Proprietary CinematicCard backend source code and infrastructure configuration remain private.

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http cinematiccard https://cinematiccard.com/api/ucp/mcp
```

### Generic Streamable HTTP Config (`mcp.json`)
```json
{
  "mcpServers": {
    "cinematiccard": {
      "type": "streamable-http",
      "url": "https://cinematiccard.com/api/ucp/mcp"
    }
  }
}
```

## Available MCP Tools (10)

| Tool | Read-Only | Purpose |
| --- | --- | --- |
| `search_catalog` | Yes | Search live greeting card themes (built-in, Pet Lovers, Card Factory) |
| `lookup_catalog` | Yes | Inspect full product pricing, rules, and theme metadata |
| `get_product_options` | Yes | Resolve selectable product tiers and conditional options |
| `preview_cart` | Yes | Compute an itemized pre-checkout quote with zero charge |
| `recommend_designs` | Yes | Recommend matching card themes by occasion, audience, or subcollection |
| `check_complimentary_eligibility` | Yes | Check global one-per-customer `$0` first-card eligibility |
| `upload_customer_photos` | No | Stage photos securely to temporary `photoToken`s or browser upload URL |
| `create_checkout_session` | No | Create a complimentary or hosted-checkout order (supports ABT-C v2) |
| `get_checkout` | Yes | Inspect settlement and checkout status by `order_id` |
| `get_order_status` | Yes | Retrieve shareable playback URL, thumbnail URL, and view metrics |

See [`docs/tools.md`](docs/tools.md), [`docs/quickstart.md`](docs/quickstart.md), and [`docs/protocols.md`](docs/protocols.md) for detailed schemas and examples.
