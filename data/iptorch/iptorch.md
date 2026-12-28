# IPtorch Patent Search

Free hosted remote Streamable HTTP MCP server (no API key required) for mechanical patent prior-art search and full-text reading across 7.2M US utility grants (1976+) and European EP publications (Dec 1978+, A1/A2/B1/B2).

## Basic Info

- **Website:** https://iptorch.com/free-patent-search-connector
- **Hosted endpoint:** `https://iptorch.com/mcp/open` (Streamable HTTP, no authentication required)
- **Packages:** `iptorch-mcp` on npm and PyPI
- **Made by:** Nebula Innovations, LLC

## Features

- `search_patents`: search by claim, feature or description, with date and office filters. It returns one publication per patent family with the closest passage quoted.
- `get_patent_text`: read the text of a patent.
- Search results link to claim charts on iptorch.com, a separate paid service.
- The free search has a daily limit.
