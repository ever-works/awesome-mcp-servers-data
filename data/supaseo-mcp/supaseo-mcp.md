# SupaSEO MCP

MCP server for technical SEO and AI search readiness checks, run from an AI coding assistant or agent. The local tools run on the user's machine and fetch only the audited site's public pages. The optional cloud tools call SupaSEO's hosted service with a SupaSEO API key.

## Basic Info

- **Name:** SupaSEO MCP
- **Category:** SEO
- **Repository:** https://github.com/Learnmore-smart/supaseo-mcp (MIT)
- **Website:** https://supaseo.dev
- **npm:** `supaseo-mcp`
- **MCP Registry:** `io.github.Learnmore-smart/supaseo-mcp`

## Features

- Free local tools, no account or key: `supaseo_check_ai_crawlers` (robots.txt rules for AI crawlers such as GPTBot, ClaudeBot and PerplexityBot, plus `/llms.txt`), `supaseo_check_sitemap`, `supaseo_check_page_seo` (server-rendered meta tags, JSON-LD and page structure) and `supaseo_audit_site` (all checks with a 0 to 100 score).
- Cloud tools with a `SUPASEO_API_KEY`: account status, projects, AI citation tracking, competitor comparison and gaps, fix packs for coding agents, and new scans.

## Pricing

- The local tools are free. The cloud tools need a SupaSEO plan: Starter $39, Pro $99 or Agency $249 a month; Starter and Pro start with a 7-day free trial.

## Setup

```json
{
  "mcpServers": {
    "supaseo": {
      "command": "npx",
      "args": ["-y", "supaseo-mcp"]
    }
  }
}
```

Add `SUPASEO_API_KEY` to the server's environment to enable the cloud tools.
