# Supported Agentic Commerce Protocols & Privacy

CinematicCard supports interoperability across:
- **MCP (2025-03-26 / 2025-06-18)** via Streamable HTTP (`/api/ucp/mcp`)
- **UCP** discovery (`/.well-known/ucp`)
- **AP2** merchant agent mandates (`/api/ap2/*`)
- **ACP** OpenAI Merchant Feed (`/stripe-product-feed.csv`) & REST checkout (`/api/acp/*`)
- **ABT-C v2** optional consumer-controlled cryptographic sealing (`abt_consumer_pubkey`)

Standard hosted checkout and ABT-C v2 sealed flows are explicitly distinguished in responses so AI clients never misrepresent standard transactions as ABT-C sealed.
