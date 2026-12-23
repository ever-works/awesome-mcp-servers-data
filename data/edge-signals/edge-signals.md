# Edge Signals

Hosted remote MCP server and x402 HTTP API for AI agents that need live on-chain and market data before they act: EVM gas, token risk and graded token verdicts, wallet balances, token prices and price history, crypto news, Polymarket odds and DeFi funding signals. Connecting needs no key or account. Paid calls are charged per call in USDC on Base through x402, and free preview tools are listed in tools/list.

## Basic Info

- **Name:** Edge Signals
- **Category:** Finance Market Data MCP Servers
- **Website:** https://signals.edge.report
- **Setup guide:** https://github.com/konstantinbozukov/edge-signals-kits
- **Hosted endpoint:** `https://signals.edge.report/mcp` (Streamable HTTP, x402 payment per paid call)
- **MCP Registry:** `io.github.konstantinbozukov/edge-signals`
- **x402 discovery:** https://signals.edge.report/.well-known/x402
- **OpenAPI:** https://signals.edge.report/openapi.json
- **Tags:** `finance`, `market-data`, `crypto`, `blockchain`, `rug-check`, `x402`, `hosted`, `remote`

## Features

- Live EVM gas fees before submitting a transaction, for one chain or for Base, Ethereum, Arbitrum and Optimism together
- Token risk (honeypot and security flags) and graded token verdicts (A-F, SAFE, CAUTION or AVOID, score 0-100) before buying or approving an ERC-20
- Trade preflight bundle: gas, token verdict and optional wallet readiness, returning GO, CAUTION or BLOCK
- Wallet ETH and USDC balances, ERC-20 balances and pending nonce on Base and Ethereum
- Spot token prices and recent price history
- Crypto news brief, Polymarket odds, and DeFi funding, spread and liquidation signals
- Free market pulse tool with coarse gas bands and the paid catalog

## Setup

Add `https://signals.edge.report/mcp` as a remote MCP server in a client that supports Streamable HTTP, for example:

```bash
claude mcp add --transport http edge-signals https://signals.edge.report/mcp
```

No API key or account is needed to connect. The paid tools return the address of the paid x402 endpoint: the agent pays there in USDC from its own Base wallet and gets the data back. The server only reads data; it places no trades.

## Pricing

Pay per call in USDC on Base through x402. Examples: live gas $0.001, token risk $0.001, graded token verdict $0.01, trade preflight $0.05. The free `edge_signals_market_pulse` tool previews gas bands and lists the catalog.
