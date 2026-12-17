# Alfred Please

Hosted Remote MCP server (Streamable HTTP, 5 tools) for searching saved X threads, web articles, and spoken Instagram Reel transcripts from Claude, ChatGPT, and Codex. Includes an open Public Library without signup and invite-only personal vaults (free during the beta).

## Basic Info

- **Name:** Alfred Please
- **Category:** Knowledge Management Memory
- **Setup guide:** https://alfredplease.app/guides/connect-saved-posts-to-claude-and-chatgpt-mcp
- **Open Public Library (no signup):** https://alfredplease.app/?lang=en#library
- **Hosted endpoint:** `https://beaming-stoat-552.convex.site/mcp` (Streamable HTTP `2025-03-26`, OAuth 2.1 PKCE `S256` + RFC 7591 DCR or personal Bearer token)
- **Server card:** `https://alfredplease.app/.well-known/mcp/server-card.json`

## Features

- Compact two-step retrieval over your personal vault: `alfred_recent` and `alfred_search` return lightweight summaries first, then `alfred_get` loads full X threads, spoken transcripts, notes, and media URLs on demand.
- Deterministic lexical scoring across title, summary, author, raw text, spoken transcript, tags, and personal notes over up to 400 recent personal saves.
- On-demand visual video frame analysis via `alfred_analyze_video` (cached per item) and inbox triage (`inbox` / `reviewed` / `archived`, tags, notes) via `alfred_update_item`.
- Capture via iOS Shortcut, web link paste, or commenting `@alfredpleasee` on Instagram.

## Setup

Add `https://beaming-stoat-552.convex.site/mcp` as a remote HTTP MCP connector in Claude, ChatGPT (Developer Mode), or Codex. Personal Remote MCP vaults are invite-only during the first-100 beta (default 10 saves/day and 3 on-demand video analyses/day); see the setup guide and `https://alfredplease.app/llms-full.txt` for full details.
