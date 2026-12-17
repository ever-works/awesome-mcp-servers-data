# Computer Use Mini

Self-hosted MCP server in one Rust binary that lets an AI client drive the user's own signed-in Chrome through an extension, plus desktop GUI control, persistent shells and file tools on Windows, Linux and macOS, over one Streamable HTTP URL.

## Basic Info

- **Name:** Computer Use Mini
- **Category:** Browser Automation
- **Source URL:** https://github.com/joenayer/computer-use-mini
- **Docs and demo:** https://joenayer.github.io/computer-use-mini/
- **License:** MIT or Apache-2.0
- **Tags:** `browser-automation`, `desktop-automation`, `chrome`, `shell`, `filesystem`, `rust`, `open-source`

## Features

- 21 tools: browser tabs, snapshots and actions in Chrome (Manifest V3 extension, with a CDP fallback), desktop GUI observe and act, shell commands and persistent PTY sessions, file read, search, write and edit, system info and a `batch` tool.
- Agent tabs sit in their own tab group with a "Take control" button, so the user can step in for 2FA or a CAPTCHA and hand back with "Done".
- A local control center at `/ui` creates a separate capability URL per agent and sets each tool to off, read-only, scoped or full; tool calls go to an `audit.jsonl` log.
- Cloud AI apps reach it through an optional Cloudflare Quick Tunnel or the user's own named tunnel or Tailscale.

## Setup

- Install with Homebrew (`brew install joenayer/tap/computer-use-mini`), Scoop or the install script from the README, then run `mini-mcpd --gui` to pick a client, start a tunnel if needed and copy the URL.
- Local clients can use `mini-mcpd --mcp-config --client <claude|cursor|vscode|gemini>`.
