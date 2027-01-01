# Peeve MCP Server

Official hosted MCP server of Peeve, an AI customer support agent for software products that replaces your help desk or syncs hand-offs into Zendesk. With it, an AI assistant works in Peeve as the person who signed in, with that person's role: what the role cannot do in the dashboard, the assistant cannot do either.

## Basic Info

- **Name:** Peeve MCP Server
- **Category:** Customer Support
- **Docs:** https://docs.peeve.ai/mcp/overview
- **Hosted endpoint:** `https://mcp.peeve.ai/mcp` (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration)
- **Website:** https://peeve.ai/

## Features

81 tools in three areas:

- Hand-offs (17): read the inbox, reply to customers, resolve, assign and send to a helpdesk.
- Conversations (25): read sessions and contacts, look up customer history, work leads, read analytics and feedback.
- Workspace (39): settings, keys, team, notifications and audit logs.

Connectors are set up in the dashboard only, and no tool can delete the workspace or an account.

## Setup

Add `https://mcp.peeve.ai/mcp` as a remote MCP server in your client and sign in when it asks. Steps per client: https://docs.peeve.ai/mcp/connect

## Pricing

From $40 a month, with a 14-day free trial and no card (https://peeve.ai/). Zendesk sync starts on the Growth plan.
