# Bitpont MCP

Official hosted MCP server of Bitpont, an onchain trading interface for swaps, bridges, perpetual futures, options and lending across 26 networks. Agents look up token addresses and markets across venues and compare swap and bridge quotes with no wallet or API key, and can prepare actions that only go through once the user's wallet signs them.

## Basic Info

- **Name:** Bitpont MCP
- **Category:** Blockchain Crypto MCP Servers
- **Setup guide:** https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/
- **Hosted endpoint:** `https://www.bitpont.com/api/v1/mcp` (Streamable HTTP)
- **Operator:** LIMIT SRL (Romania)

## Features

- Three tools: `bitpont_searchTools` finds a capability, `bitpont_getTool` shows its exact inputs and permissions, and `bitpont_callTool` runs it. Adding `?product=bridge` (or another product) to the URL lists that product's operations directly.
- Public lookups: token addresses, markets per venue, swap and bridge quotes, funding and route checks before a payment.
- Actions that move funds need the user's wallet signature; Bitpont asks clients to keep tool approvals on.
- A local stdio version can be downloaded from the setup guide.

## Setup

Add `https://www.bitpont.com/api/v1/mcp` as a remote MCP server, then try a public search such as `bitpont_searchTools` before connecting a wallet.
