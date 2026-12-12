# Episoda Core MCP

Local MCP memory server written with the Python standard library only. It stores memories in SQLite, searches them with FTS5 and BM25, and works offline without an API key.

## Basic Info

- **Name:** Episoda Core MCP
- **Category:** Knowledge Management Memory
- **Source URL:** https://github.com/lalithbuilds/episoda-core-mcp
- **PyPI:** https://pypi.org/project/episoda-core-mcp/
- **License:** MIT
- **Tags:** `memory`, `sqlite`, `full-text-search`, `local`, `offline`, `python`

## Features

- Six tools: `memory_auto_context`, `memory_smart_search`, `memory_save`, `memory_save_block`, `memory_delete` and `memory_stats`.
- Keyword search with SQLite FTS5 and BM25, falling back to `LIKE`.
- Memories lose importance after 30 days without access, down to a floor.
- Saving the same content twice updates the existing memory, and an overlapping save returns a warning.
- Daily local backup of the database.

## Setup

- Claude Code: `claude mcp add episoda-core -- uvx episoda-core-mcp`.
- Other clients: run `uvx episoda-core-mcp` as a stdio server.
- For vector search, a knowledge graph or Obsidian import, the same author maintains EpisodAI.
