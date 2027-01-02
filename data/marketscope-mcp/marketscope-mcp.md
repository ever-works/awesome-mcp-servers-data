# MarketScope MCP

Hosted Streamable HTTP MCP server for querying live commercial market data across five datasets: SaaS pricing pages, Apple App Store apps, Google Play Store apps, Chrome Web Store extensions, and international digital product listings.

## Tools

- Query 31,600+ commercial SaaS products with pricing tiers, traffic ranks, payment providers, and competitors
- Search 5.3M+ Apple App Store apps and 2.57M+ Google Play Store apps with ratings, IAP pricing cues, and reviews
- Search 310,000+ Chrome Web Store extensions and user reviews
- Explore digital products and trending movers across marketplaces such as Gumroad, AppSumo, and Shopify

## Connection

- Streamable HTTP endpoint: `https://marketscope.windseed.app/mcp`
- Official MCP Registry: `io.github.WooodHead/market-intel`
- Works without an API key for the free tier (2 calls/day, up to 5 rows/call)
- Optional header `Authorization: Bearer <api_key>` unlocks larger 50-row responses and deeper fields

## Pricing

Free tier requires no account or key (2 calls/day). Paid options include a $19 Credit Pack and a $19/mo Pro plan for higher call limits and fuller exports.

## Links

- Website: <https://marketscope.windseed.app>
- Pricing: <https://marketscope.windseed.app/#pricing>
- OpenAPI 3.1: <https://marketscope.windseed.app/openapi.json>
- Repository: <https://github.com/WooodHead/marketscope-mcp>
