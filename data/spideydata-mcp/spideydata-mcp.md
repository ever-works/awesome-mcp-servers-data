# SpideyData MCP Server

Hosted MCP server that gives an AI agent SpideyData's web data APIs through two tools: `find_capabilities` looks up an operation and `call_capability` runs it.

## Basic Info

- **Name:** SpideyData MCP Server
- **Category:** SEO
- **Setup guide:** https://kieapi.com/api-docs/mcp
- **Endpoint:** `https://kieapi.com/mcp` (Streamable HTTP, API key)
- **Repository:** https://github.com/spideydata/spideydata-mcp (MIT; setup docs and registry metadata, the service itself is hosted)
- **MCP Registry:** `io.github.spideydata/spideydata-mcp`

## Features

- Search results from Google, Bing, Yahoo, DuckDuckGo, Baidu and Ecosia, Google Trends queries and keyword ideas.
- Backlinks, brand mentions, and Semrush and Similarweb research data (both in beta).
- Page fetching, browser rendering, site crawling and data extraction.
- Public Reddit posts and comments, YouTube subtitles and comments, and Google Maps places.

These are SpideyData's own APIs, not the official Reddit, Semrush, Similarweb or Google ones. Its terms limit use to public content and leave compliance with each site's terms to the user.

## Pricing

The free plan has 1,000 credits a month. By default it leaves out the API Market products, such as the search, SEO and Reddit APIs. Paid plans are $39 (45,000 credits) and $149 (200,000 credits) for 30 days, and top-ups start at $5. Payment is in USDT.

## Setup

Create a Team API key, then add `https://kieapi.com/mcp` as a remote MCP server with the key in the `Authorization: Bearer` header.
