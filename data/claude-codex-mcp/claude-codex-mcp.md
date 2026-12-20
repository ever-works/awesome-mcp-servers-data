# claude-codex-mcp

Local stdio MCP server that connects Claude Code, Claude Desktop or another MCP client to the OpenAI Codex desktop app (or the Codex CLI) on the same computer, so Claude can ask Codex for raster images, animations, a second opinion or a side task. The work runs on the user's own ChatGPT plan, with no API key. A community project by x0doit.

## Basic Info

- **Name:** claude-codex-mcp
- **Category:** Media Processing MCP Servers
- **Repository:** https://github.com/x0doit/claude-codex-mcp (Apache-2.0)
- **Runtime:** Node.js 18 or later, no dependencies; Windows, macOS and Linux
- **Requires:** the Codex desktop app or Codex CLI, signed in with a ChatGPT account

## Features

- Images on demand: illustrations, icons, stickers and posters with exact text, saved to the path Claude picks.
- Transparency is checked on the alpha channel, with optional trimming and a checkerboard preview.
- GIF, APNG and WebP loops made from a character image, with the frames kept next to the file.
- Edits from a reference image, a checked mode that regenerates on a visible fault, and code or plan reviews sent to Codex.
- Long jobs send progress every 10 seconds; every exchange shows up as a normal Codex chat.

## Setup

`claude mcp add claude-codex --scope user -- npx -y github:x0doit/claude-codex-mcp`, or install the `.mcpb` extension in Claude Desktop from the latest release.
