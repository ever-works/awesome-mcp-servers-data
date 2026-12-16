# Mirvio Cloud Video & Audio Tools MCP

Hosted stateless Streamable HTTP MCP server for cloud video and audio ad creative processing. Exposes 8 MCP tools covering 9 cloud operations (smart reframe, video compression, metadata replacement, Creative Mesh Hook x Body x CTA batching, Audio Mesh, thumbnail extraction, audio split, video join, and audio join) plus 12-network paid video ad spec pre-flight and remake planning.

## Basic Info

- **Name:** Mirvio Cloud Video & Audio Tools MCP
- **Category:** Media Processing MCP Servers
- **Source URL:** https://mirvio.ai/mcp
- **Hosted endpoint:** `https://mirvio.ai/api/mcp` (Streamable HTTP)
- **Official MCP Registry:** `ai.mirvio/cloud-video-tools`
- **Tags:** `video`, `audio`, `media-processing`, `advertising`, `remote`, `creative-ops`

## Features

- `get_capabilities` and `get_account`: inspect all 9 cloud operations, cost schedule, and remaining quota.
- `create_upload` and `confirm_upload`: issue signed upload URLs (up to 2 GB paid / 250 MB free) and confirm uploads.
- `submit_jobs`: queue batch cloud jobs across `reframe`, `compress`, `metadata`, `creative_mesh`, `audio_mesh`, `thumbnails`, `audio_split`, `video_join`, and `audio_join`.
- `get_job_status` and `get_download_url`: poll batch progress and retrieve signed download URLs (failed/canceled jobs refund quota).
- `prepare_swipeharbor_remake_plan`: generate a 12-network safe-zone and hook-variation remake checklist.

## Setup

Connect a Streamable HTTP client to `https://mirvio.ai/api/mcp` with `Authorization: Bearer <token>` from `https://mirvio.ai/account`. New accounts include 5 free cloud outputs without a credit card.
