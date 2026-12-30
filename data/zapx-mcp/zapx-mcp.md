# ZapX MCP

Hosted remote MCP server from ZAP-Hosting, a German hosting provider for game servers (Minecraft, FiveM, Rust, Palworld and more), VPS, dedicated servers and TeamSpeak. An AI assistant can check and manage these services from a conversation.

## Features

- Show the status of all services and start, stop or restart them.
- Read console output and logs, and run console commands.
- Read and edit configs and files.
- Create, list and restore backups.
- Manage DNS records for domains.
- Change a plan, with a price preview first.
- Permissions are set per connection, and the AI client asks for confirmation before critical actions.

## Connection

- **Endpoint:** `https://zap-hosting.com/api/mcp` (Streamable HTTP)
- **Authentication:** OAuth with a ZAP-Hosting account
- **Documented clients:** Claude, Claude Code, ChatGPT, Cursor, Gemini CLI, VS Code, Windsurf and OpenCode

## Requirements

Status, server controls, plan changes, orders and cancellations work without a ZapX Pass. Console, files, backups and the tools for dedicated servers, domains and Discord bots need a ZapX Pass (any tier). Ordering through MCP is off by default and has to be allowed for the connection; it is not available in ChatGPT.

## Links

- [Website and setup guides](https://zap-hosting.com/en/mcp)
- Official MCP Registry name: `com.zap-hosting/zapx`
