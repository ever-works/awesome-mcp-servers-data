## Overview

Free hosted MCP server of the Stepthrough AI Tools Directory (ynteractive.com), which lists about 3,100 AI tools for work. An AI agent can submit a tool on behalf of its maker, check whether a site is listed, and use a few free helpers for makers.

## Features

- `submit_tool`: submit an AI tool (`dry_run` validates without storing)
- `check_status`: see whether a site is listed and where its submission is in review
- `list_categories`: get the exact category names
- `find_maker_resources` and `find_launch_directories`: lists of launch directories, startup grants, cloud credits, perks, accelerators, communities, newsletters and awesome lists
- `generate_listing_copy` and `generate_llms_txt`: draft listing copy or an llms.txt file for a site
- `find_alternatives`, `plan_launch_week` and `ai_tools_stats`

Submissions are checked before they are listed, and a free listing goes live only after the maker replies to a confirmation email. A submission also signs the contact email up for a weekly newsletter unless `newsletter_opt_in` is set to false.

## Pricing

Free. No account and no API key.

## Connection

- **Endpoint:** `https://ynteractive.com/mcp` (Streamable HTTP, no auth)
- **Claude Code:** `claude mcp add --transport http stepthrough https://ynteractive.com/mcp`

## Links

- Repository: <https://github.com/rbreen983/stepthrough-mcp>
- API docs: <https://ynteractive.com/content/ai-tools/submit-api>
- Official MCP registry name: `io.github.rbreen983/stepthrough-mcp`
