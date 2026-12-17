# Refto

MCP server built into Refto, a macOS app that keeps a local library of reference images, videos, audio, PDFs and web pages: agents can search and inspect saved items, and, when allowed, tag and organize them. Read-only by default, and no tool can delete items.

## Basic Info

- **Name:** Refto
- **Category:** File Management MCP Servers
- **Website:** https://refto.one/
- **Agent docs:** https://refto.one/app/docs/for-agents
- **Platform:** macOS 15 or later on Apple silicon; Windows is in development
- **Price:** 15-day free trial, then a one-time licence; the app is closed source
- **Tags:** `macos`, `file-management`, `images`, `search`, `design`, `local-first`, `stdio`

## Features

- Search the open library with on-device text and visual search, and read item details and source URLs.
- Three switches in Settings, all off by default: MCP read access, library changes (tags, ratings, notes, folders, new items) and built-in tools (compress, convert, remove background, upscale, erase), which save results as new versions.
- The first write from an agent asks the user to allow it once, always or decline; connected agents can be revoked in Settings.
- A `refto` command-line tool shares the same tools and permissions.

## Setup

- Turn on MCP in Settings, Agent. Clients start the bundled stdio bridge `/Applications/Refto.app/Contents/MacOS/Refto mcp`, or use the local HTTP endpoint on `127.0.0.1` with a bearer token. Settings, Agent, Connect AI Apps writes the config for several clients.
