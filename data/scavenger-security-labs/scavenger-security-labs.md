# Scavenger Security Labs

Scavenger Security Labs provides live pre-trade on-chain security audits for AI agents over Streamable HTTP MCP and HTTP x402 v2 (Base Mainnet USDC, `eip155:8453`).

## Connection

- Hosted endpoint: `https://api.leanupjs.org/mcp`
- Transport: Streamable HTTP
- Authentication: None required for `initialize`, `tools/list`, `/docs`, `/example`, and `/openapi.json`; per-call `tools/call` settles via x402 v2 Base USDC
- Documentation: https://api.leanupjs.org/docs
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=scavenger
- Glama connector: https://glama.ai/mcp/connectors/org.leanupjs.api/scavenger-security-labs

## Tools

- `solana_rug_check` ($0.05 USDC): live Solana Mainnet RPC + DexScreener audit returning mint/freeze authority status, top-10 holder concentration, pool liquidity, FDV/liquidity skew, and 0–100 risk score.
- `evm_hook_check` ($0.02 USDC): live EVM bytecode disassembly and selector inspection across Base (8453), BSC (56), Ethereum (1), and Arbitrum (42161) for EIP-1967/1167 proxies, EIP-3009 `transferWithAuthorization` support, blacklists, and fee-on-transfer hooks.
