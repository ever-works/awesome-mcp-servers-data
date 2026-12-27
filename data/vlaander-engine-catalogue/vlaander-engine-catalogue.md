# Vlaander Engine Catalogue

Remote MCP server for the catalogue of Vlaander LTD, a company in Lagos, Nigeria, that licenses the source code of its own software engines to businesses. AI agents can browse the engines, accept the licence terms, pay in USDC on Polygon PoS and download the source archive. No API key is required, and an order can be placed and paid without a person signing, so set a spending limit first. The engines cover stablecoin payments and settlement, payment-data compliance, threshold signing, satellite routing, robotics and agent orchestration.

## Basic Info

- **Name:** Vlaander Engine Catalogue
- **Category:** Business Commerce MCP Servers
- **Website:** https://www.vlaander.com/
- **Agent docs:** https://www.vlaander.com/agents/
- **Endpoint:** `https://api.vlaander.com/mcp` (Streamable HTTP, no API key required)
- **Repository:** https://github.com/Vlaander-LTD/vlaander-mcp-server (MIT; a local stdio bridge to the hosted server, the engines themselves are not open source)
- **MCP Registry:** `com.vlaander/catalog`

## Tools

- `list_engines` and `get_engine`: the engines with their stack, price, benchmarks and open findings.
- `get_licence_terms`: the current source-code licence agreement, with its version and SHA-256.
- `request_quote`: a free quote for one or more engines, valid for 24 hours.
- `create_order`: places a licence order. For the autonomous flow, an AI agent passes `accept_licence: true` with the current `licence_version` and `licence_sha256`, plus `buyer_name` and `buyer_address`, and receives a payable Polygon PoS USDC invoice and a per-order access token.
- `submit_usdc_payment`: submits the Polygon PoS transaction hash of the USDC payment, which Vlaander verifies on-chain.
- `request_instant_invoice`: pays an order through x402 instead.
- `get_delivery`: returns a short-lived signed download URL, filename and SHA-256 checksum for the source archive of a paid autonomous order.
- `get_order_status` and `get_status`: the status of an existing order, and what the agent API offers right now.
- `ask_support`: opens a ticket that a person at Vlaander answers by email.

A read-only version without the ordering tools stays available at `https://api.vlaander.com/mcp/catalog`.

## Pricing

Browsing, quotes and ordering are free to call. A perpetual source-code licence costs $1,550 to $3,500 per engine, paid once in USDC on Polygon PoS. The settlement engine (CNG) is sold as pre-production.
