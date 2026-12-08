# IMBA Wallet Agent MCP

IMBA Wallet Agent MCP lets AI assistants and autonomous agents discover API capabilities without an API key and execute prepaid purchases of virtual Visa/Mastercard cards, travel eSIMs for 150+ countries, and 20,000+ digital gift cards using per-request Ed25519 signatures with zero crypto-withdrawal endpoints.

## Connection

- Hosted keyless docs endpoint: `https://imbawallet.com/mcp/docs` (Streamable HTTP, no API key required)
- Hosted prepaid spend endpoint: `https://imbawallet.com/mcp/spend` (Streamable HTTP, Ed25519 signed)
- Local stdio packages: `npx -y @imba_wallet/agent-mcp-docs@0.1.5` and `@imba_wallet/agent-mcp`
- OpenAPI 3.0.3 spec: https://imbawallet.com/openapi/agent.json
- Official MCP Registry: `com.imbawallet/agent-docs` and `com.imbawallet/agent`
- Source repository (MIT): https://github.com/IMBAwallet/agent-mcp
