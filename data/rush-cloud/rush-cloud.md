# Rush

Hosted MCP server for Rush, where a company builds its own agents and Rush runs every one, keeping a record of what each run did and what it cost. From any MCP client, hand a task to an agent that works in its own cloud sandbox and returns a pull request, a report, files or an answer.

## Basic Info

- **Name:** Rush
- **Category:** Code Execution Automation MCP Servers
- **Setup guide:** https://getrush.ai/docs/concepts/mcp-server/?utm_source=everworks-mcp-servers
- **Repository (client plugins and setup; the service itself is hosted):** https://github.com/phnx-labs/rush-mcp
- **Hosted endpoint:** `https://api.phoenix.so/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)

## Features

- Start a run with a task, an agent and an optional GitHub repository.
- Run several tasks at once and wait for one or all of them.
- Reply to a run that needs input, or stop it.
- Read a run's answer, pull request, files and cost.
- List the models, repositories, Projects, saved agents and connections the account can use.

## Setup

Add `https://api.phoenix.so/mcp` as a remote MCP server in Claude, ChatGPT, Codex, Cursor or any MCP client that supports OAuth, then sign in to Rush. There is no API key or client ID to configure. A new account gets $1 of free usage; after that, runs are paid from prepaid credits.
