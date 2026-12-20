# Tianji Ziwei MCP

MCP server (TypeScript, MIT) that draws Ziwei Doushu (紫微斗数, a system of Chinese astrology) charts and looks up Tianji Yangzhai (《天纪》阳宅) house hexagrams. The calculations follow fixed rules, with no AI model or outside API involved.

## Basic Info

- **Name:** Tianji Ziwei MCP
- **Category:** Art & Culture
- **Repository:** https://github.com/xuejinwei97/tianji-ziwei-skill (MIT)
- **Web app:** https://tianji-ziwei-a26.pages.dev
- **Transport:** local stdio, or the hosted Streamable HTTP endpoint `https://tianji-ziwei-a26.pages.dev/mcp` (no sign-in)

## Features

- `ziwei_chart`: a Ziwei Doushu chart with natal, decade and year layers over the 12 palaces. It changes the year at the Lunar New Year, keeps early and late Zi hours apart, warns about China's daylight saving time of 1986 to 1991, and marks star brightness.
- `yangzhai_hexagram`: one of the 64 King Wen hexagrams for a house, from a family member's role and the facing direction, cross-referenced with the Ziwei palaces.
- The hosted endpoint offers the same two lookups, plus a 2027 zodiac year summary.
- The same engine also ships as a CLI, an SDK and an agent skill.

## Setup

Run it locally with no account:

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

Or add `https://tianji-ziwei-a26.pages.dev/mcp` as a remote MCP server.
