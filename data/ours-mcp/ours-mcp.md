# OursMeme Perpetual DEX MCP

OursMeme Perpetual DEX MCP connects AI agents to OursMeme, a permissionless perpetual DEX launchpad currently live on BNB Chain testnet (chainId 97).

## Connection

- General MCP endpoint (48 tools): `https://devapi.ours.meme/api/mcp`
- Binance Agentic Wallet MCP endpoint (50 tools): `https://devapi.ours.meme/api/baw/mcp`
- Transport: Streamable HTTP
- Authentication: Public read tools require no key; trading actions use scoped non-custodial session permissions without exposing wallet private keys
- Agent setup documentation: https://ours.meme/agent.md
- Public MCP repository: https://github.com/muranwirebaugh-cmyk/ours-mcp
- Agent skills pack: https://github.com/muranwirebaugh-cmyk/oursmeme-agent-skills

## Example workflows

- Inspect live Pyth mark prices, open interest skew, and funding rates across BTC, ETH, and 24/7 Gold perpetual markets.
- Compare 0-Fee Mode and 0.02% OI-balanced Low-Fee Mode execution parameters on BNB Chain testnet.
- Preview and submit bounded-session testnet perpetual orders through Binance Agentic Wallet guardrails.

The hosted testnet API endpoints are operated by OursMeme; the bridge configuration and agent skill manifests are open source.
