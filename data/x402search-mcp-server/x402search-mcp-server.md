## Overview

x402search MCP lets an AI agent look through x402search.com, an index of about 1,150 pay-per-call x402 APIs (December 2026). The index sends each endpoint a read-only request and marks it as verified when it answers with a valid HTTP 402 payment requirement. Overload Studio in Alberta, Canada, runs both.

It is a separate project from x402-index/x402search-mcp.

## Tools

- `search_x402_apis`: search by text, category, verification status and maximum price
- `list_x402_categories`: the six categories with counts and price ranges
- `get_x402_endpoint`: details of one endpoint, with a command to test it
- `get_x402_stats`: totals for the index

Overload Studio's own JobLockHQ APIs are featured and rank first in search results.

## Setup

Clone the repository, run `npm install` and `npm run build`, then start `node dist/index.js` as a stdio server. Needs Node.js 20 or newer. No key or wallet is needed.

## Pricing

Free. The server uses only the free index routes and never sends payments.

License: MIT.
