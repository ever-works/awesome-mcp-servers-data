# RocketRide

Open-source (MIT) platform for building, testing and running AI agents, alone or as multi-agent systems, on a C++ engine. It has a built-in MCP server, so a coding agent such as Claude Code or Cursor can build and run agents and pipelines on it, next to the CLI, the SDKs and an IDE extension. Any model can be used.

## Basic Info

- **Name:** RocketRide
- **Category:** AI Agents & Orchestration MCP Servers
- **Repository:** https://github.com/rocketride-org/rocketride-server (MIT)
- **Docs:** https://docs.rocketride.ai
- **Hosted MCP endpoint:** `https://api.rocketride.ai/mcp` (OAuth sign-in); a self-hosted engine serves the same tools

## Features

- Build agents with memory, tools and other agents on a visual canvas or in code.
- Run the engine locally with the IDE extension or Docker, with no account, or use the hosted service.
- Python and TypeScript SDKs and a CLI drive the same engine as the MCP server.
- Observability for each run.

## Setup

`claude mcp add --transport http rocketride --scope user https://api.rocketride.ai/mcp`, then run `/mcp` in Claude Code to sign in. For a self-hosted engine or an API key, follow the coding-agents start page in the docs.
