# Vlaander Engine Catalogue

Read-only remote MCP server for the catalogue of Vlaander LTD, a company in Lagos, Nigeria, that licenses the source code of its own software engines to businesses. The engines cover stablecoin payments and settlement, payment-data compliance, threshold signing, satellite routing, robotics and agent orchestration.

## Basic Info

- **Name:** Vlaander Engine Catalogue
- **Category:** Business Commerce MCP Servers
- **Website:** https://www.vlaander.com/
- **Agent docs:** https://www.vlaander.com/agents/
- **Endpoint:** `https://api.vlaander.com/mcp/catalog` (Streamable HTTP, no key)
- **Repository:** https://github.com/Vlaander-LTD/vlaander-mcp-server (MIT; a local stdio bridge to the hosted server, the engines themselves are not open source)
- **MCP Registry:** `com.vlaander/catalog`

## Tools

- `list_engines` and `get_engine`: the engines with their stack, price, benchmarks and open findings.
- `get_licence_terms`: the current source-code licence agreement.
- `request_quote`: a free quote for one or more engines, valid for 24 hours.
- `get_status` and `get_order_status`: ordering status, and the status of an existing order.

This endpoint does not place orders. A second endpoint, `https://api.vlaander.com/mcp`, adds tools that place orders and submit USDC payments.

## Pricing

The catalogue is free to read. A perpetual source-code licence costs $1,550 to $3,500 per engine, paid once in USDC on Polygon. The settlement engine (CNG) is sold as pre-production.
