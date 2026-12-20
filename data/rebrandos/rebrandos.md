# ReBrandOS

Hosted MCP server for agencies and freelancers who write social media posts in ChatGPT or Claude.

## Basic Info

- **Name:** ReBrandOS
- **Category:** Social
- **Source URL:** https://www.rebrandos.com/docs/mcp
- **MCP Endpoint:** `https://ops.rebrandos.com/mcp`
- **MCP Registry name:** `com.rebrandos/rebrandos`

## Overview

An agency sets up each client's brand book once, and Claude or ChatGPT reads it through the MCP server before drafting a post. The client approves the draft on a link without an account, and ReBrandOS schedules and publishes it to Instagram, Facebook, TikTok, YouTube, LinkedIn personal profiles, X, Threads, and Pinterest. The server uses Streamable HTTP with OAuth 2.1.

## Setup

Claude Code:
```
claude mcp add --transport http rebrandos https://ops.rebrandos.com/mcp
```

Setup steps for other clients are in the docs: https://www.rebrandos.com/docs/mcp

## Pricing

Freemium. The free plan has one brand and 10 AI posts a month, and you don't need a card. Paid plans start at $24 a month, billed yearly.
