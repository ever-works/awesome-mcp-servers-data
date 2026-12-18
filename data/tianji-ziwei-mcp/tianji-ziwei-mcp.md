# Tianji Ziwei MCP

Zero-extra-dependency local STDIO MCP server (TypeScript, MIT) providing deterministic 3-layer Ziwei Doushu (紫微斗数) chart overlays and Tianji Yangzhai (《天纪》阳宅) 64-hexagram spatial lookups with zero external API calls.

## Basic Info

- **Name:** Tianji Ziwei MCP
- **Category:** Art & Culture
- **Repository:** https://github.com/xuejinwei97/tianji-ziwei-skill
- **Online Web App:** https://tianji-ziwei-a26.pages.dev
- **Transport:** `stdio` (JSON-RPC 2.0, MCP protocol `2024-11-05`)
- **License:** MIT

## Features

- `ziwei_chart`: Lossless 3-layer Ziwei Doushu overlay (Natal × Decadal × Yearly 12 palaces) enforcing orthodox Lunar New Year rollover, Early-Zi vs Late-Zi separation, China 1986–1991 historical DST warnings, calibrated classical brightness, borrowed stars, and sihua overlap hotspots.
- `yangzhai_hexagram`: Deterministic 8×8 = 64 King Wen hexagram lookup (family role × living direction) with proper-position status and Ziwei earthly-branch palace cross-reference.

## Setup

Run directly without login via `npx`:

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "command": "npx",
      "args": ["-y", "-p", "github:xuejinwei97/tianji-ziwei-skill", "tianji-ziwei-mcp"]
    }
  }
}
```
