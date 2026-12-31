# NerdKit MCP

Local MCP server with four offline tools: strips secrets from Chrome HAR files, finds hotspots in PostgreSQL EXPLAIN JSON plans, estimates GPU memory for local LLMs, and checks MCP client configuration files.

## Tools

- `redact_har_secrets`: removes cookies, authorization headers and tokens from a HAR capture and keeps the timings
- `analyze_postgres_explain`: reads an `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` plan and flags slow steps
- `calculate_llm_vram`: estimates GPU memory for a model at several quantization levels
- `lint_mcp_config`: checks `mcp.json` or `claude_desktop_config.json` for hardcoded secrets, duplicate server names and Windows `npx` problems

## Setup

- **Install:** clone the repository and point the client at `node server.mjs` (Node.js 18 or later, no dependencies)
- **Transport:** stdio, with no network calls
- **Authentication:** none
- **Pricing:** free and open source (MIT)

## Links

- Repository: https://github.com/JangYS0/nerdkit-mcp
- Browser version of the tools: https://global-utils.com/en/mcp-inspector
