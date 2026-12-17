# SeedTopic MCP

Official MIT-licensed, zero-dependency Python 3.10+ stdio MCP server (`v0.2.0`) for SeedTopic. Enables AI agents (Claude Desktop, Claude Code, Cursor, and any MCP client) to run zero-credit subreddit rule and 3-tier deletion-risk pre-checks, inspect logged-out public visibility, and submit compliant Reddit posts, comments, and OP replies via the SeedTopic Customer REST API. Includes an offline zero-key `--demo` mode (`--demo --self-check`) for instant local evaluation with zero network calls.

## Basic Info

- **Name:** SeedTopic MCP
- **Category:** Social Media
- **Website:** https://seedtopic.com/en/home
- **MCP Documentation:** https://seedtopic.com/api-docs?lang=en#mcp
- **Free Subreddit Rule Pre-Check:** https://seedtopic.com/tools/subreddit-precheck?lang=en
- **Repository:** https://github.com/Pocketaigc/seedtopic-mcp
- **Transport:** stdio (zero-dependency Python 3.10+ stdlib or non-root Docker)

## Features

- **7 MCP tools (5 read-only + 2 write):** `seedtopic_get_account`, `seedtopic_list_catalog`, `seedtopic_list_orders`, `seedtopic_get_order`, `seedtopic_preview_order`, `seedtopic_create_order`, and `seedtopic_cancel_order`.
- **Offline zero-key `--demo` mode:** Test all 5 read-only tools locally with 10 built-in 14-day subreddit survival baselines and zero API key; write tools safely return `DEMO_MODE_READ_ONLY`.
- **0-credit rule and deletion-risk pre-checks:** Validate target subreddit posting rules, flair options, and 3-tier L1 risk advisories before publishing.
- **Idempotent publishing & logged-out verification:** Enforces `Idempotency-Key` and preview version locks with 48h/7d/14d/30d logged-out retention tracking.

## Setup

Run directly in offline demo mode (no API key required):

```bash
uvx --from git+https://github.com/Pocketaigc/seedtopic-mcp@v0.2.0 seedtopic-mcp --demo --self-check
```

For live production use, set `SEEDTOPIC_API_KEY` from your SeedTopic account and run `seedtopic-mcp` without `--demo`.
