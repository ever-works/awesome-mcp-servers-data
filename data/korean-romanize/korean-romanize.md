# Korean Romanize

Free hosted MCP server that converts Korean Hangul text (addresses, place names, menus, signage) to the official Revised Romanization of Korean (2000). No API key, no signup.

## Basic Info

- **Name:** Korean Romanize
- **Category:** Translation
- **Website:** https://korean-romanize.pages.dev/home
- **Hosted endpoint:** `https://korean-romanize.pages.dev/mcp` (Streamable HTTP, no auth)

## Features

- One tool, `romanize`: Hangul in, Revised Romanization out.
- Handles addresses, place names, menus and signage, including road-name suffixes (for example `teheran-ro`).
- Open endpoint: no key, no account, no rate-limited trial. A free HTTP API and an x402 endpoint ($0.002 USDC per call on Base) serve the same conversion.
- Source: https://github.com/GeunwooH/korean-romanize (MIT).

## Example

`tools/call romanize {"text": "서울 강남구 테헤란로"}` returns `seoul gangnamgu teheran-ro`.

## Setup

Add `https://korean-romanize.pages.dev/mcp` as a remote (Streamable HTTP) MCP server in Claude, ChatGPT, Cursor or any MCP client that supports remote servers. No sign-in is needed.
