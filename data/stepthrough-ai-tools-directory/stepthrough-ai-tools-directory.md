## Overview

Free hosted MCP server for the Stepthrough AI Tools Directory (ynteractive.com), a hand-reviewed directory of nearly 3,000 AI tools for work. An AI agent can submit a tool for a free listing on behalf of its maker, check whether a site is listed, and use a few free helpers for makers. No account, no API key.

## Features

- `submit_tool`: submit an AI tool for a free, hand-reviewed listing (`dry_run` validates without storing)
- `check_status`: see whether a site is listed and where its submission is in review
- `list_categories`: get the exact category names
- `find_maker_resources` / `find_launch_directories`: free lists of launch directories, startup grants, cloud credits, perks, accelerators, communities, newsletters and awesome lists
- `generate_listing_copy`: draft directory listing copy for a tool
- `generate_llms_txt`: draft an llms.txt file for a site
- `ai_tools_stats`: aggregate directory and submission statistics

A person reviews every submission before anything is listed.

## Pricing

Free. No account, no API key, no paid tier needed to submit.

## Connection

- **Endpoint:** `https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/mcp` (Streamable HTTP, no auth)
- **Claude Code:** `claude mcp add --transport http stepthrough https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/mcp`
- **REST API:** [OpenAPI](https://ynteractive.com/openapi.json) · [llms.txt](https://ynteractive.com/llms.txt)

## Links

- Repository: <https://github.com/rbreen983/stepthrough-mcp>
- API docs: <https://ynteractive.com/content/ai-tools/submit-api>
- Official MCP registry name: `io.github.rbreen983/stepthrough-mcp`
