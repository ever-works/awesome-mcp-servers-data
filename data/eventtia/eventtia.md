# Eventtia

Official hosted MCP server for Eventtia: manage events, attendees, registrations, agendas, check-ins and payments on Eventtia from any AI assistant.

## Basic Info

- **Name:** Eventtia
- **Category:** Business Commerce MCP Servers
- **Source URL:** https://www.eventtia.com/mcp-server/
- **Hosted endpoint (OAuth sign-in with an Eventtia account):** `https://connect-mcp.eventtia.com/mcp`
- **MCP Registry:** `com.eventtia/connect`
- **Repository (docs and config, MIT):** https://github.com/Eventtia/connect-mcp-server
- **Tags:** `events`, `event-management`, `oauth`, `hosted`

## Features

- 51 tools: 26 read, 22 write and 3 delete.
- List and update events, attendee types, attendees and registrations.
- Work with agendas: sessions, workshops and speakers.
- Check attendees in and review check-in data.
- Look up payments for registrations.

## Setup

Add `https://connect-mcp.eventtia.com/mcp` as a custom connector in Claude.ai or ChatGPT, or run `claude mcp add --transport http eventtia https://connect-mcp.eventtia.com/mcp`. The server uses Streamable HTTP and OAuth 2.1 with dynamic client registration (scope `api_access`); sign in with your Eventtia account when the client asks. The server comes with every Eventtia plan. Docs: https://www.eventtia.com/mcp-server/
