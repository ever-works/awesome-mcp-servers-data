# Desearch MCP Server

Official MCP server for Desearch. It gives AI agents AI search, X search and web search, plus page extraction, X data tools, and public YouTube, Reddit, Threads, TikTok, Facebook and Instagram data. Bring your own Desearch API key.

## Connection

- Remote endpoint: `https://mcp.desearch.ai/mcp` with header `Authorization: Bearer <DESEARCH_API_KEY>`
- Local: `npx -y desearch-mcp-server@latest` with env `DESEARCH_API_KEY` (Node.js 20.18.1 or higher)
- API key: https://console.desearch.ai/api-keys
- Source: https://github.com/Desearch-ai/mcp-desearch (MIT)
- npm: `desearch-mcp-server`
- MCP Registry: `io.github.Desearch-ai/mcp-desearch`
- Website: https://desearch.ai
- Documentation: https://docs.desearch.ai

## What it can do

- `search` and `fetch`: web search that returns result URLs, and reading a public page as text
- `ai-search`: X posts and web results with relevant links and an optional AI summary
- `x-search`: post search on X with user, date, language and engagement filters
- People Search and Company Search: jobs billed to your Desearch balance that find people, creators or companies matching a plain-language description
- Monitors: searches that rerun on a schedule and keep only new, relevant items, with a signed webhook
