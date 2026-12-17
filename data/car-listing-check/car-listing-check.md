# Car Listing Check

Hosted MCP server that checks vehicle listing content you supply (title, description, structured fields, photo count or photo URLs) for completeness and presentation and returns a 0-100 score, an A-F grade and prioritised fixes.

## Basic Info

- **Name:** Car Listing Check
- **Category:** Business Commerce MCP Servers
- **Source URL:** https://github.com/TRW123123/car-listing-check-mcp
- **Hosted endpoint (no auth):** `https://mcp.aicarvideo.com/mcp`
- **MCP Registry:** `com.aicarvideo/car-listing-check`
- **License:** MIT
- **Tags:** `automotive`, `listings`, `quality-checks`, `no-auth`, `hosted`

## Features

- 2 read-only tools over Streamable HTTP, no account or API key.
- `check_car_listing`: score, grade, per-check results and up to five prioritised fixes for a listing you paste.
- `get_car_listing_checklist`: core fields, recommended photo order, title pattern and description structure for de, us, uk or generic markets.
- No outbound requests: photo URLs are never fetched; inputs are processed in memory and not stored.

## Setup

Add `https://mcp.aicarvideo.com/mcp` to a client that supports remote MCP servers, e.g. `claude mcp add --transport http car-listing-check https://mcp.aicarvideo.com/mcp`. Free, no sign-in. Website: https://aicarvideo.com.
