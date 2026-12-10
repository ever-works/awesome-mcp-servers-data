# QuoteMem

Long-term memory service for AI agents that runs on the user's computer, where each memory keeps the exact quote it came from. Updates keep the old version, the history and source of a memory can be looked up, and a forget withholds the fact and checks later additions against it. MIT licensed.

## Basic Info

- **Name:** QuoteMem
- **Category:** Knowledge Management Memory
- **Source URL:** https://github.com/QuoteMem/QuoteMem
- **Website:** https://quotemem.github.io/QuoteMem/
- **Packages:** `quotemem` on npm and PyPI
- **Tags:** `memory`, `agent-memory`, `knowledge-management`, `open-source`, `local`, `stdio`

## Features

- Each memory is a short statement tied by byte range to the words it came from.
- When a fact changes, the new memory replaces the old one, which is kept as a past version and linked to the new one.
- A forget takes the matching memories out of reads, withholds the words it removes and keeps a record of the fact that later additions are checked against.
- One local service shared by several agent tools, with each user's memories kept apart.
- MCP tools: search, add, history and forget.

## Setup

Add `{"command": "npx", "args": ["-y", "quotemem", "mcp"]}` to an MCP client, or run the service without Node with `uvx quotemem serve`. Facts are extracted and reviewed by a chat model and an embedding model from a provider chosen at setup.
