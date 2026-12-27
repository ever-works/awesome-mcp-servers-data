# OddsSocket

OddsSocket is a sports odds API covering 764 bookmakers in 54 countries over REST and WebSocket. Its hosted MCP server lets an AI assistant list bookmakers and sports, find events, read current odds, compare prices across bookmakers and look for arbitrage.

## Connection

- Hosted endpoint: `https://api.oddssocket.com/mcp`
- Transport: Streamable HTTP
- Authentication: an OddsSocket API key as `Authorization: Bearer <key>`
- Setup documentation: https://oddssocket.com/docs/mcp/
- Code examples (MIT): https://github.com/oddssocket/oddssocket-examples
- Official MCP Registry: com.oddssocket/odds

## What it can do

8 read-only tools, including:

- `list_books`: bookmakers with their status and event counts
- `list_sports`: sports covered now, with live and pre-match event counts
- `list_events`: events one bookmaker offers
- `search_events`: events by team or league text across the bookmakers in the key
- `get_odds`: current markets and decimal odds of one event at one bookmaker
- `compare_odds`: odds of every bookmaker in the key for one event and market, with the best price
- `find_arbitrage`: arbitrage in one sport across the bookmakers in the key, with profit % and indicative stakes

## Pricing

Free plan: two bookmakers over REST, 100 requests a day, no card. Paid plans: https://oddssocket.com/pricing/

OddsSocket is an independent odds data provider and is not affiliated with any bookmaker.
