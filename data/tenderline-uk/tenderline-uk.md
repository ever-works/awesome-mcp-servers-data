## Overview

Hosted, read-only MCP server from Tenderline.uk (operated by Vivid Analytics Ltd) for UK public procurement intelligence built on official Find a Tender and Contracts Finder OCDS records.

## Features

- Search open UK public tenders by CPV classification, keywords, region, and deadline (`search_opportunities`, `cpv_lookup`)
- Inspect full tender notices including lots, value estimates, reserved participation, and framework or DPS flags (`get_tender`)
- Profile UK contracting authorities: 24-month award medians, recurring winning suppliers, open pipeline, and expiring contracts (`buyer_profile`, `recent_awards`)
- Benchmark competitors and winning suppliers across a CPV segment with 36-month competition and no-rival award shares (`find_competitors`, `market_stats`, `supplier_profile`)

The server is strictly read-only: it never submits bids, modifies workspaces, or writes external data.

## Access & Limits

Requires a Tenderline.uk account authenticated over OAuth 2.1. The Open tier exposes 8 public catalogue tools with per-person rate limits (6 functional calls/minute, 25/UTC day, 5 rows per list). Optional Pro plans add separate consent-bound read-only workspace tools.

## Connection

- **Endpoint:** `https://mcp.tenderline.uk/mcp` (Streamable HTTP, OAuth 2.1 with PKCE S256, DCR and CIMD)
- **Claude Code:** `claude mcp add --transport http tenderline https://mcp.tenderline.uk/mcp`
- **Operator:** Vivid Analytics Ltd (Tenderline.uk)

## Links

- Setup guide & documentation: <https://tenderline.uk/ai-assistant>
- Public client & skills repository (MIT): <https://github.com/vividanalyticsuk/tenderline-ai-integrations>
- Official MCP registry name: `uk.tenderline/supplier-mcp`

License: proprietary hosted service (MIT client/skills repo).
