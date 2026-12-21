## Overview

Remote MCP server at https://vanbornlabs.com/mcp. Server card: https://vanbornlabs.com/.well-known/mcp/server-card.json.

Van Born Labs runs pay-per-call APIs that AI agents pay for over x402 (v2). No account or API key is needed. Buyers are not charged when a call fails.

## Features

- Pre-sign guards that check a request before an agent signs it:
  - EIP-7702 delegation audit: https://vanbornlabs.com/api/x402/v1/guard/eip7702-delegation-audit
  - Permit2 approval audit: https://vanbornlabs.com/api/x402/v1/guard/permit2-approval-audit
  - ERC-7984 operator audit: https://vanbornlabs.com/api/x402/v1/guard/erc7984-operator-audit
- Web, domain, email and market data endpoints
- Remote MCP server at https://vanbornlabs.com/mcp
- Machine-readable discovery: /.well-known/x402, /openapi.json, /llms.txt

## Pricing

Pay per successful call in USDC: most endpoints cost $0.01 or $0.02, the guards $0.05. Prepaid credit packs ($10, $50, $250) are also sold by card or in USDC. Informational data only. Not financial advice.

## Links

- Site: <https://vanbornlabs.com>
- Developers: <https://vanbornlabs.com/developers/>
- Discovery: <https://vanbornlabs.com/.well-known/x402>
- OpenAPI: <https://vanbornlabs.com/openapi.json>
- LLM index: <https://vanbornlabs.com/llms.txt>
- MCP server card: <https://vanbornlabs.com/.well-known/mcp/server-card.json>
