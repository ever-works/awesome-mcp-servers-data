# SafeToCall

SafeToCall is a read-only check an AI agent runs before it sends a transaction to an EVM contract on Ethereum (1), Base (8453), Arbitrum One (42161), OP Mainnet (10), Polygon PoS (137), BNB Smart Chain (56) or Robinhood Chain (4663).

## Connection

- Hosted endpoint: `https://safetocall.xyz/mcp`
- Transport: Streamable HTTP
- Authentication: none for the free MCP route (rate-limited, condensed answer); a paid key or x402 v2 (Base USDC) returns the full signed answer over HTTP
- Documentation: https://safetocall.xyz/llms.txt
- OpenAPI: https://safetocall.xyz/openapi.json
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=xyz.safetocall
- Glama connector: https://glama.ai/mcp/connectors/xyz.safetocall/safetocall

## Tools

- `check_contract_before_send(chain_id, address)`: reports whether the contract was upgraded recently, whether a timelock change is queued, who can change it, and token sell and tax results. Answers `no_flags_found`, `caution` or `stop`, with reasons and a `not_checked` list that is never empty.

## Notes

- `no_flags_found` is not a safety guarantee, and the check is not an audit.
- Answers are signed (EIP-191) and can be checked with `POST https://safetocall.xyz/v1/verify` (free).
- The server never signs or sends transactions.
