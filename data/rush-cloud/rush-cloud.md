# Rush

Hosted MCP server for Rush, where a company builds its own agents and Rush runs every one, keeping a record of what each run did and what it cost. From any MCP client, hand a task to an agent that works in its own cloud sandbox and returns a pull request, a report, files or an answer.

## Basic Info

- **Name:** Rush
- **Category:** Code Execution Automation MCP Servers
- **Setup guide:** https://getrush.ai/docs/concepts/mcp-server/
- **Repository (client plugins and setup; the service itself is hosted):** https://github.com/phnx-labs/rush-mcp
- **Hosted endpoint:** `https://api.phoenix.so/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)

## Features

- Start a run with a task, an agent and an optional GitHub repository.
- Run several tasks at once and wait for one or all of them.
- Reply to a run that needs input, or stop it.
- Read a run's answer, pull request, files and cost.
- List the models, repositories, Projects, saved agents and connections the account can use.

## Setup

Add `https://api.phoenix.so/mcp` as a remote MCP server in Claude, ChatGPT, Codex, Cursor or any MCP client that supports OAuth, then sign in to Rush. There is no API key or client ID to configure.

## Pricing

Pro is $40 per member a month (40 cloud computer hours a month per member, pooled for the team, 4 runs at once) and Max is $300 per member a month (200 hours, 12 runs at once). The AI model is not included: runs use the team's own Claude or ChatGPT subscription or an API key. Rush is made by Phoenix Horizon, Inc.
