# Headshot Photo Check

Hosted MCP server with technical checks and crop recommendations for professional profile and application photos: resolution, aspect ratio, lighting, contrast, color balance, coarse blur and background, with a 0-100 score and prioritised tips.

## Basic Info

- **Name:** Headshot Photo Check
- **Category:** Media Processing MCP Servers
- **Source URL:** https://github.com/TRW123123/bewerbungsfoto-check-mcp
- **Hosted endpoint (no auth):** `https://mcp.profilfoto-ki.de/mcp`
- **MCP Registry:** `de.profilfoto-ki/headshot-check`
- **License:** MIT
- **Tags:** `image-analysis`, `photos`, `quality-checks`, `no-auth`, `hosted`

## Features

- 2 read-only tools over Streamable HTTP, no account or API key.
- `check_headshot_photo`: one image via public HTTPS URL or base64 (JPEG, PNG, WebP, up to 8 MB); returns score, verdict, per-criterion tips and crop recommendations.
- `get_headshot_photo_requirements`: static crop, resolution and lighting recommendations plus a checklist for LinkedIn, XING or job applications.
- No face recognition, biometric identification or personal-attribute judgments; images are analysed in memory and not stored.

## Setup

Add `https://mcp.profilfoto-ki.de/mcp` to a client that supports remote MCP servers, e.g. `claude mcp add --transport http headshot-photo-check https://mcp.profilfoto-ki.de/mcp`. Free, no sign-in. Website: https://profilfoto-ki.de.
