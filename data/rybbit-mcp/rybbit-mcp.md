# Rybbit MCP

Local MCP server for Rybbit, the open-source web analytics platform. It lets Claude Code and other MCP clients query a self-hosted or cloud Rybbit instance: overview stats, metrics, sessions, users, events, errors, performance, funnels, goals and journeys. Rybbit also offers its own hosted MCP endpoint; this one runs locally over stdio with your API key.

## Basic Info

- **Name:** Rybbit MCP
- **Category:** Analytics
- **Repository:** https://github.com/nks-hub/rybbit-mcp
- **Package:** `@nks-hub/rybbit-mcp` on npm (MIT)
- **Transport:** stdio

## Features

- 43 tools for overview, metrics, sessions, users, events, errors, performance, funnels, goals, journeys and site management.
- Filters on 31 dimensions (browser, country, UTM, page, device and others) with 8 comparison types.
- Date ranges or relative time windows; time series from one minute to one year per bucket.
- Paginated results sized to about 10k characters, with a total row count.
- Authentication with an API key or with email and password.

## Setup

Requires Node.js 18 or newer. Add the server to an MCP client with `npx -y @nks-hub/rybbit-mcp` and set `RYBBIT_URL` and `RYBBIT_API_KEY`.
