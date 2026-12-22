# uistax

MCP server and CLI that give AI coding agents a short set of UI design rules, a theme, and ready-made components and screens to copy into a project.

## Basic Info

- **Name:** uistax
- **Category:** Developer Tools & IDE MCP Servers
- **Repository:** https://github.com/skmdroid/uistax-free (MIT)
- **Website:** https://uistax.com
- **npm:** `uistax`
- **Transport:** local stdio

## Features

- MCP tools: `get_rules`, `list_items` and `get_item`.
- Rules for 4-point spacing, three type sizes per screen, colour roles, and loading, empty and error states.
- Eight components and three screens (home, onboarding, settings) for React and Flutter, in the Paper theme. React Native, Android and iOS versions are announced but not available yet.
- `npx uistax init` writes the rules into `CLAUDE.md`, or into the rules files of Cursor and other agents.

## Pricing

The published set is free and MIT licensed. A paid Pro set with complete apps is planned at $99, one payment, and is not on sale yet.

## Setup

```json
{
  "mcpServers": {
    "uistax": {
      "command": "npx",
      "args": ["-y", "uistax", "mcp"]
    }
  }
}
```
