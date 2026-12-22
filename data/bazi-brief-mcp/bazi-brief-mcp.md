# BaZi Brief MCP

MCP server (TypeScript, MIT) that calculates traditional Chinese Four Pillars (BaZi, 四柱八字) charts from true solar time. The calculations are deterministic, with no AI model and no network access.

## Basic Info

- **Name:** BaZi Brief MCP
- **Category:** Art & Culture
- **Repository:** https://github.com/bazibrief/bazi-brief-mcp (MIT)
- **Website:** https://bazibrief.com/
- **npm:** `bazi-brief-mcp`
- **Transport:** local stdio; a Cloudflare Worker entry for self-hosting over Streamable HTTP is included

## Features

- One tool, `calculate_bazi_true_solar_time`, takes a birth date, clock time, longitude, IANA time zone and gender.
- Corrects the clock time for longitude, the equation of time and the historical time zone and daylight saving rules of that date.
- Takes the year and month pillars from the Sun's position, so the year changes at Li Chun and not at the Lunar New Year.
- Shows the clock-time pillars next to the corrected ones and reports whether the hour or day pillar changed.
- Returns hidden stems, Ten Gods, pinyin and visible five-element counts. It does not compute luck cycles or yearly readings.

Each result also carries a link to the same chart on bazibrief.com, where a longer written report is sold. The website and its reports are not open source.

## Setup

No API key is needed.

```json
{
  "mcpServers": {
    "bazi-brief": {
      "command": "npx",
      "args": ["-y", "bazi-brief-mcp"]
    }
  }
}
```
