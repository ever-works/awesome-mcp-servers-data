# SwipeHarbor MCP

Hosted MCP server for the SwipeHarbor ad library. It searches native and video ads from NewsBreak, Taboola, Outbrain, MGID, RevContent, SmartNews, Dianomi, YouTube and Rumble by keyword, advertiser or landing page domain, and returns the ad text, the dates it was seen, the redirect chain, the landing page and timed transcripts of Rumble video ads.

## Basic Info

- **Name:** SwipeHarbor MCP
- **Category:** Marketing
- **Source URL:** https://swipeharbor.com/mcp
- **Hosted endpoint:** `https://swipeharbor.com/mcp` (Streamable HTTP)
- **Tags:** `advertising`, `ads`, `marketing`, `research`, `remote`, `oauth`

## Features

- `search_ads`: search the nine networks, newest first or by how long an ad ran.
- `get_ad_evidence` and `get_funnel`: one ad in full, with its redirect hops and landing page.
- `compare_ads`: two to four ads side by side.
- `research_groups`: group ads on one network by advertiser or destination domain.
- Saved ads, collections and watchlists for advertisers or keywords.

## Setup

Add `https://swipeharbor.com/mcp` to an MCP client and sign in with OAuth, or use a Bearer token from the SwipeHarbor account. MCP access is part of the paid Pro plan.
