# PlugMCP directory MCP

PlugMCP directory MCP lets an agent search the PlugMCP directory of MCP servers and agent skills from inside its client. It returns ranked results with health and auth signals and the install config for that client.

## Connection

- Hosted endpoint: `https://plugmcp.ai/mcp-server`
- Transport: Streamable HTTP
- Local option: `npx -y plugmcp-mcp` (stdio)
- Authentication: none required; an optional free API key from https://plugmcp.ai/app raises rate limits
- Setup documentation: https://plugmcp.ai/directory-mcp
- Source: https://github.com/plugmcp-ai/plugmcp-mcp (MIT)
- Official MCP Registry: ai.plugmcp/directory

## Tools

- `search_servers`, `recommend_servers`, `get_server`, `compare_servers`
- `get_install` for the exact config or command for a client
- `whats_new`, `list_categories`
- `search_skills`, `get_skill` for agent skills
