## Overview

Mnemoverse Memory is an MIT-licensed MCP server for agent memory, backed by a hosted engine that re-ranks recall from reported outcomes.

## Features

- Tell it a recalled memory helped or misled, and it re-ranks what comes back next
- Use the same Mnemoverse account in Claude Code, Cursor, VS Code and ChatGPT. The ChatGPT plugin uses browser sign-in. For local API key setups, use a separate key per client so you can revoke each one independently.
- Remote MCP endpoint `https://mcp.mnemoverse.com/mcp` with OAuth sign-in
- npm package `@mnemoverse/mcp-memory-server`, listed in the official MCP Registry as `io.github.mnemoverse/mcp-memory-server`

## Pricing

Free, Pro, Team, and Enterprise tiers. The MCP server is MIT-licensed; the memory engine is hosted.
