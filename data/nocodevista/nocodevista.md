# NoCodeVista Zero-Ops AI Web Cloud

Hosted MCP server of the NoCodeVista website builder. AI agents create a website from a prompt or deploy a static `.zip` bundle, then manage its forms, leads and webhooks.

## Features

- Create a website from a prompt, or deploy a static site as a `.zip` file
- Automatic HTTPS and CDN, with `llms.txt`, `robots.txt` and a sitemap generated for each site
- Built-in forms that save leads, with tools to list them and update their status
- Signed webhooks to services such as Slack, Discord, Zapier and n8n
- A guest key without sign-up, for a 7-day preview that can be claimed later

## Connection

- Streamable HTTP endpoint: `https://api.nocodevista.com/mcp`, with an API key or OAuth
- Local stdio bridge: `npx -y @nocodevista/mcp`

The bridge is open source (MIT); the hosting service is not.

## Pricing

The free plan gives a `nocodevista.co` address and shows a NoCodeVista badge. Pro costs $99 per website a year and adds a custom domain and badge removal.

## Links

- Website: <https://nocodevista.com/ai-web-cloud>
- Repository: <https://github.com/bharatsewani1993/nocodevista-mcp-server>
