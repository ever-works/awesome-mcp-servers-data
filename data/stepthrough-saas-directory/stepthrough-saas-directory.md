## Overview

Free hosted MCP server for the Stepthrough SaaS directory (ynteractive.com/content/saas), a hand-reviewed directory of business software that opened in December 2026. It is separate from the Stepthrough AI tools directory and has its own API and review queue. No account, no API key.

## Features

- `submit_saas`: submit a SaaS product for a free, hand-reviewed listing
- `check_status`: see whether a product is listed
- `list_categories`: get the exact category names

A person reviews every submission before anything is listed. Gambling, crypto and adult products are not listed.

## Pricing

Free. No account and no API key.

## Connection

- **Endpoint:** `https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/saas-mcp` (Streamable HTTP, stateless JSON answers, no auth)
- **Claude Code:** `claude mcp add --transport http stepthrough-saas https://jlofvdsritonrhigsqjf.supabase.co/functions/v1/saas-mcp`
- **REST API:** [OpenAPI](https://ynteractive.com/saas/openapi.json) · [llms.txt](https://ynteractive.com/saas/llms.txt)

## Links

- Repository: <https://github.com/rbreen983/stepthrough-saas-mcp>
- Directory: <https://ynteractive.com/content/saas>
- Official MCP registry name: `io.github.rbreen983/stepthrough-saas-mcp`
