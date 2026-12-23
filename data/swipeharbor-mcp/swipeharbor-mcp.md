# SwipeHarbor MCP

Hosted MCP server for the SwipeHarbor ad library, with 13 tools. It searches native and video ads from NewsBreak, Taboola, Outbrain, MGID, RevContent, SmartNews, Dianomi, YouTube and Rumble by keyword, advertiser or landing page domain, and returns the ad text, the dates it was seen, the redirect chain, the landing page and timed transcripts of Rumble video ads.

## Basic Info

- **Name:** SwipeHarbor MCP
- **Category:** Marketing & Sales MCP Servers
- **Source URL:** https://swipeharbor.com/mcp
- **Hosted endpoint:** `https://swipeharbor.com/mcp` (Streamable HTTP)
- **Documentation repository:** https://github.com/Media-Atlas-Team/swipeharbor-mcp
- **MCP Registry:** `com.swipeharbor/swipeharbor`
- **Tags:** `advertising`, `ads`, `marketing`, `research`, `remote`, `oauth`

## Features

- `search_ads`: search the nine networks, newest first or by how long an ad ran.
- `get_ad_evidence` and `get_funnel`: one ad in full, with its redirect hops and landing page.
- `compare_ads`: two to four ads side by side.
- `research_groups`: group ads on one network by advertiser or destination domain.
- `get_brand_dossier`: one advertiser across the networks, with its formats and redirect chains.
- `find_scaling_prospects`: rank active advertisers by the channels and formats they use.
- Saved ads, collections and watchlists for advertisers or keywords.

The SwipeHarbor website also covers Meta, AppLovin / Axon, MSN and Yahoo ads. The MCP server's search lists only the nine networks above.

## Setup

Add `https://swipeharbor.com/mcp` to an MCP client and sign in with OAuth, or use a Bearer token from the SwipeHarbor account. MCP access is part of the paid Pro plan, $79.99 a month or $799.90 a year.
