# Zabbix MCP Server

Self-hosted MCP server for the complete Zabbix API (Zabbix 5.0 to 8.0): query and manage hosts, items, triggers and problems, investigate incidents, render graphs, forecast capacity and generate PDF reports. OAuth 2.1 and bearer tokens, read-only by default.

## Basic Info

- **Name:** Zabbix MCP Server
- **Category:** Monitoring
- **Source URL:** https://github.com/initMAX/zabbix-mcp-server
- **License:** AGPL-3.0
- **Maintainer:** initMAX s.r.o.
- **Tags:** `zabbix`, `monitoring`, `observability`, `self-hosted`, `oauth`, `python`, `streamable-http`, `pdf-reports`

## Features

- 250+ tools: one per Zabbix API method (`host_get`, `item_get`, `trigger_get`, `problem_get`, `event_acknowledge`, ...) and extensions such as `problem_active_get`, `problem_history_get`, `graph_render`, `anomaly_detect`, `capacity_forecast` and `report_generate`.
- Works with Zabbix 5.0 to 8.0; several Zabbix servers behind one MCP endpoint.
- OAuth 2.1 and bearer tokens with scopes, per-token read-only flag and IP allowlist; a Zabbix server is read-only until writes are switched on.
- Admin web portal: tokens, users, Zabbix servers, settings, an audit log and a wizard that prints the configuration for the common MCP clients.

## Setup

Self-hosted: install with `deploy/install.sh` (systemd service) or `docker compose`, put the URL and an API token of your Zabbix into `config.toml`, then connect your client over Streamable HTTP (`/mcp`), SSE or stdio. Installation guide: https://github.com/initMAX/zabbix-mcp-server/blob/main/INSTALL.md
