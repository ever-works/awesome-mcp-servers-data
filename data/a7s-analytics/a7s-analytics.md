# A7s Analytics (A7s.ai)

Hosted remote MCP server for A7s Analytics (A7s.ai), a web and AI traffic analytics service that separates human visitors, AI crawlers, and AI assistant referrals using the lightweight `<2 KB` gzipped MIT-licensed browser collector script `a7s.js`. Works with Claude, Claude Code, Codex, Cursor, and other MCP clients.

## Features

- Separates human visitors, AI crawlers, and AI assistant referrals in one dataset shared across the dashboard, MCP server, and read-only HTTP Stats API.
- Lightweight `<2 KB` gzipped open-source `a7s.js` collection script (MIT) paired with hosted analytics storage and querying.
- Google Search Console query integration, conversion funnels, custom events, and native payment revenue attribution on paid plans (Stripe, Creem, Waffo, Dodo Payments).
- Companion read-only HTTP Stats API reading the same underlying analytics data.

## Connection and Security

- **Endpoint:** `https://a7s.ai/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.1 PKCE or API key
- **Permissions:** API keys and default access follow least-privilege `stats:read` read-only access. Any OAuth write or spend capabilities are listed separately on the consent screen and require explicit user approval.

## Pricing and Plans

- **Free ($0, no time limit, no credit card required):** 100,000 human pageviews/month, 5 sites, 1 seat, 30-day raw event retention, 100 MCP/HTTP API queries/month, and 1 funnel per site. AI crawlers and custom events are not billed (Free includes a 1,000,000/month fair-use cap for each); Google Search Console includes 30-day history and up to 5,000 rows/day. Native payment revenue connectors are not included on Free.
- **Indie ($9/month or $90/year):** 500,000 human pageviews/month, 15 sites, 2 seats, 365-day retention, 1,000 MCP/HTTP API queries/month, 16-month Google Search Console history, and native payment revenue attribution for Stripe, Creem, Waffo, and Dodo Payments.
- **Pro ($19+/month):** Higher usage quotas, unlimited raw event retention, and permanent archival via Cloudflare every 6 hours.

## Licensing

- **Companion public repository:** https://github.com/A7s-AI/a7s (root documentation under CC BY 4.0; `skills/` and `a7s.js` under MIT).
- **Hosted service:** The hosted SaaS backend and analytics dashboard are proprietary closed-source services operated by A7s.ai.

## Links

- [A7s Analytics (A7s.ai) Homepage](https://a7s.ai/)
- [MCP Setup Documentation](https://a7s.ai/docs/mcp)
- [Read-only HTTP Stats API Documentation](https://a7s.ai/docs/api)
- [Plans and Limits](https://a7s.ai/docs/plans-and-limits)
- [Public Demo Dashboard (no login required)](https://a7s.ai/share/demo)
- [Companion Repository (CC BY 4.0 / MIT)](https://github.com/A7s-AI/a7s)
