# Adspy

Hosted MCP server for ad research. Claude, ChatGPT, Claude Code or Codex search brands' public Meta and Google ads and read their organic TikTok, YouTube and Instagram posts, with the available AI analysis of each creative. It does not show competitor spend, conversions or ROAS.

## Basic Info

- **Name:** Adspy
- **Category:** Marketing
- **Website:** https://www.adspy.sh/
- **Setup guide:** https://www.adspy.sh/connect
- **Hosted endpoint:** `https://www.adspy.sh/mcp` (Streamable HTTP; OAuth 2.1 in the browser, or an API key)
- **Source:** closed source, hosted service; there is no public repository
- **Pricing:** paid. Starter $19 a month, Pro $39, Scale $99; no free plan; the first subscription starts with a 3-day free trial, card required (https://www.adspy.sh/pricing)

## Features

- Search public ads by brand, product or phrase across Meta and Google; TikTok ads (Europe, UK, Switzerland, Turkey, Brazil) and Pinterest ads (EU, Norway, Turkey, Brazil) on the plans that include those sources.
- Read an ad's hook, angle, format, call to action and transcript where analysis is available.
- Read a brand's organic TikTok, YouTube and Instagram posts: public counts, posts far above the account's usual views, and the posts that later ran as ads. Instagram posts are read in Claude or Codex for now.
- Shared collections, notes and exports.

## Setup

Add `https://www.adspy.sh/mcp` as a custom connector in Claude or ChatGPT and sign in, or run `claude mcp add --transport http --scope user adspy 'https://www.adspy.sh/mcp'` in Claude Code. The setup guide has the steps for Codex and other MCP clients.
