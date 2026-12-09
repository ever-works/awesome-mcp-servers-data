# BrewPage

Hosted remote MCP server for publishing: HTML pages, static sites, Markdown, files, JSON and key-value data go online as shareable HTTPS links. Free, no account or key needed.

## Basic Info

- **Name:** BrewPage
- **Category:** Cloud & DevOps MCP Servers
- **Source URL:** https://brewpage.app
- **Hosted endpoint:** `https://brewpage.app/mcp` (Streamable HTTP)
- **npm package:** `brewpage-mcp` (local stdio server)
- **Public MCP and OpenAPI repo:** https://github.com/kochetkov-ma/brewpage-openapi
- **Tags:** `hosting`, `web-hosting`, `publishing`, `html`, `markdown`, `json`, `file-sharing`, `remote`, `no-auth`, `free`

## Features

- 13 tools: `publish`, `list_publications`, `read_publication`, `update_publication`, `publication_settings`, `delete_publication`, `read_page_data`, `write_page_data`, `delete_page_data`, `domains`, `account`, `notifications`, `get_guide`.
- Publish an HTML page, a multi-file static site, Markdown, a file, a JSON document or key-value data and get a shareable HTTPS link back; update in place keeps the link.
- A published page or site can save what its visitors enter (form answers, votes, guestbook messages); the publisher reads that data through the MCP tools.
- Anonymous publishing needs no account or API key; optional OAuth sign-in connects a free BrewPage profile that manages all pages.

## Setup

Remote MCP over Streamable HTTP at `https://brewpage.app/mcp`, no install and no key, or run `npx -y brewpage-mcp@3.8.2` locally. Publications are temporary: you set how long each one stays, and an unlisted link can be opened by anyone who has it. Docs: https://brewpage.app/llms.txt. Terms: https://brewpage.app/terms
