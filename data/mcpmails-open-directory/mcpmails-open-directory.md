# MCPMails Open MCP & Agent Skills Directory

**URL:** https://mcpmails.com/directory  
**Repository:** https://github.com/FlicLabs/awesome-mcp-and-skills  
**Category:** mcp-server-directories-lists  
**Zero-Auth MCP Endpoint:** `https://mcpmails.com/mcp/directory`

## Description

Free, zero-paywall open directory of 470+ MCP servers, Agent Skills (`SKILL.md`), plugins, and HTTP x402 APIs (over 85% submitted by independent third-party builders). Every listing is indexed in machine-readable JSON (`/directory/feed.json`, `/directory/verified.json`), RSS 2.0 (`/directory/feed.xml`), `llms.txt` (`/directory/llms.txt`), and a zero-auth Streamable HTTP MCP server (`https://mcpmails.com/mcp/directory`).

## Features

- **470+ Live Listings (>85% External Community Projects):** Covers 245+ MCP servers, 185+ Agent Skills, 34+ HTTP x402 APIs, and plugins across 12+ categories.
- **Zero-Auth Directory MCP Server (`https://mcpmails.com/mcp/directory`):** Exposes `directory_search`, `directory_get_entry`, `directory_submit`, and `directory_verify_badge` over Streamable HTTP.
- **Open-Source Mirror & Audit CLI:** Mirrored in `FlicLabs/awesome-mcp-and-skills` (`data/entries.json` + `mcp-ledger-blitz` preflight manifest auditor).
- **Free Owner Verification & Embeddable Badges:** Owners confirm listings via website footer badge (HTML, React/Next.js JSX, or compact SVG), GitHub README badge, or an invisible `<meta name="mcpmails-verify">` tag.

## Pricing

- Free to browse, search, submit, and query via REST/JSON/RSS/MCP.
