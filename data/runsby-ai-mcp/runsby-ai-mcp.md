## Overview

RunsBy.ai is an open CC BY 4.0 ledger tracking 244 AI businesses with dated, source-linked revenue figures and RunsBy Autonomy Levels (A0 Human-run to A5 Self-running). Its official MCP server lets Claude, ChatGPT, Cursor, Cline, and other MCP clients query live revenue benchmarks, autonomy grades, and business comparisons directly.

## Features

- List and inspect businesses graded on A0 to A5 autonomy levels (`list_levels`, `get_level`, `level_counts`)
- Search 244 tracked AI businesses by category, autonomy level, MRR range, pricing model, AI model provider, or verification status (`search_ai_businesses`)
- Look up verified open-dashboard revenue separately from founder-reported figures (`get_business_revenue`)
- Pull live aggregate revenue benchmarks by category, autonomy level, pricing model, and model provider (`get_revenue_benchmarks`)
- Compare 2 to 5 AI businesses side by side (`compare_ai_businesses`)

## Connection

- Endpoint: `https://www.runsby.ai/mcp`
- Transport: Streamable HTTP (no install) or zero-dependency Python 3.8+ stdio script
- Authentication: None (public read-only)
- MCP Registry: `ai.runsby.www/runsby-mcp`

## Pricing

Free and open. Data is licensed under CC BY 4.0 and MCP server code is licensed under MIT.

## Links

- Docs: <https://www.runsby.ai/mcp/>
- Source & local stdio server: <https://github.com/TommyTurboTech/runsby-open-data>
- Autonomy standard: <https://www.runsby.ai/standard/>
