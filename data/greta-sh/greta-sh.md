# Greta.sh

Greta.sh is an AI app builder: describe a website or an app and it makes a real hosted project with a live URL. Its official hosted MCP server lets Claude, ChatGPT, Cursor, VS Code or any MCP client drive that builder.

## Connection

- Hosted endpoint: `https://mcp.greta.sh` (Streamable HTTP, nothing to install)
- Authentication: OAuth 2.1; the client opens a browser and you sign in to Greta.sh
- Claude Code: `claude mcp add greta --transport http https://mcp.greta.sh`, then `/mcp` to sign in
- Docs: https://github.com/Questera-Marketing/greta-mcp
- Website: https://www.greta.sh
- Official MCP Registry: `sh.greta/greta`

## What an agent can do

- Build a full-stack app (frontend, backend, database) or a self-growing website by chatting with the builder, and follow each build
- Start from a template in Greta.sh's marketplace of finished apps
- Deploy an app's backend and publish a website to its live address
- Grow a website: run its growth loop with a credit cap, see what it suggests to be cited by AI answer engines, queue pages, review what the publish gate held, and read what each run did and cost
- Check projects, credits and how a site is doing

## Pricing

Building, deploying and growth runs use Greta.sh credits, and every paid action states its cost. There is a free plan with 5 credits a day; paid plans start at $20/month (https://www.greta.sh/pricing). The hosted service is proprietary.
