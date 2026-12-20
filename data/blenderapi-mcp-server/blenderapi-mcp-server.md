# BlenderAPI MCP Server

Hosted MCP server for rendering: it checks, quotes and renders a finished Blender `.blend` scene with Cycles on remote NVIDIA GPUs. It complements the MCP servers that drive a local Blender session, which build the scene.

## Basic Info

- **Name:** BlenderAPI MCP Server
- **Category:** Media Processing MCP Servers
- **Setup and tool reference:** https://blenderapi.com/mcp
- **Hosted endpoint:** `https://blenderapi.com/mcp` (Streamable HTTP, `Authorization: Bearer` API key)
- **Source:** closed source, hosted only

## Features

- 11 tools: describe, upload URL, preflight, estimate, checkout, render, status, result, notifications, share page and feedback.
- Preflight and quotes are free. Render, checkout and share calls fail without `confirm: true` and an idempotency key.
- Every render has a hard spend cap in cents, and a failed run is charged $0.
- Output is a SHA-256 checked PNG, or a ZIP for up to 60 frames, behind a time-limited download link.

## Pricing

Prepaid credit from $5, from 1 cent a frame, with a 15-cent minimum per run and a cheaper 24-hour batch mode (https://blenderapi.com/pricing).
