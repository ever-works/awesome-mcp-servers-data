# Straitly MCP

Open-source stdio MCP server for Straitly, a paid OpenAI-compatible gateway for 100+ models: search the live model catalog, read context windows and per-token prices, compare models, and run completions with a Straitly key.

## Basic Info

- **Name:** Straitly MCP
- **Category:** AI Integration MCP Servers
- **Source URL:** https://github.com/Straitly-ai/straitly-mcp
- **Website:** https://straitly.ai
- **Docs:** https://straitly.ai/docs/quickstart
- **License:** MIT (the MCP server; the gateway is a hosted service)
- **Tags:** `llm`, `models`, `pricing`, `gateway`, `openai-compatible`, `stdio`, `open-source`

## Features

- `list_models` and `get_model`: search the catalog by lab, name or ID, with context window and price per million tokens.
- `model_prices`: the maker's list price next to Straitly's price for one or more models.
- `compare_models`: 2 to 5 models side by side, with links to Straitly's comparison pages.
- `chat_completion`: run a completion on any model through `https://api.straitly.ai/v1`.
- The four catalog tools work without a key; completions need a `STRAITLY_API_KEY` and are paid per token from prepaid credits.

## Setup

- Run `npx -y straitly-mcp` (Node.js 18+), for example `claude mcp add straitly -e STRAITLY_API_KEY=sk-... -- npx -y straitly-mcp`. A Dockerfile is in the repo.
