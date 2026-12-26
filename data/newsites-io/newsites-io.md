# NewSites.io

Hosted MCP server for searching newly launched websites from the last 30 days. Each result carries the domain, page title, a one-line description, category, language, launch date and domain registration date.

## Tools

- `search_new_websites`: search by words, category, platform, front-end framework, domain extension, language or launch date
- `list_filter_values`: the values a search accepts
- `account_quota`: the plan and the searches left

All three are read-only.

## Connection

- Endpoint: `https://api.newsites.io/mcp` (Streamable HTTP)
- Sign-in: OAuth, or an API key as a bearer token
- Needs a NewSites.io account with a verified email address; a free account works

[MCP page](https://newsites.io/mcp-server) · [Setup guide](https://github.com/ABTdomain/newsites-mcp)
