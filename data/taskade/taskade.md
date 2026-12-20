# Taskade

Official Taskade MCP server at https://www.taskade.com/mcp. OAuth sign-in. Works on every Taskade plan, Free included.

## Basic Info

- **Name:** Taskade
- **Category:** Project Management MCP Servers
- **Repository:** https://github.com/taskade/mcp (MIT)
- **Docs:** https://www.taskade.com/docs/mcp
- **Hosted endpoint:** `https://www.taskade.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in with a Taskade account, no API key)
- **Local package (stdio):** `npx -y @taskade/mcp-server`, with a personal access token in `TASKADE_API_KEY`

## Features

- Plan a project and update tasks in your Taskade workspace.
- Ask an AI agent, and create or run an automation.
- Copy an App Kit, and edit a Taskade Genesis app or ask Taskade EVE to build one.

## Setup

Add `https://www.taskade.com/mcp` as a remote MCP server in a client that supports Streamable HTTP with OAuth, then sign in with your Taskade account. For a client that runs only stdio servers, run `npx -y @taskade/mcp-server` and set `TASKADE_API_KEY` to a personal access token.
