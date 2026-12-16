# Magic Hour

Official OpenAPI-backed MCP server for Magic Hour AI video, image, and audio generation and editing, with a hosted Streamable HTTP endpoint and local server support.

## Basic Info

- **Name:** Magic Hour
- **Category:** Media Processing MCP Servers
- **Source URL:** https://github.com/magichourhq/magic-hour-mcp
- **Website:** https://magichour.ai
- **API Docs:** https://docs.magichour.ai
- **Hosted endpoint (OAuth or Bearer API key):** `https://mcp.magichour.ai/`
- **Server card:** `https://mcp.magichour.ai/.well-known/mcp/server-card.json`
- **Tags:** `video`, `image-editing`, `audio`, `generative-ai`, `hosted`, `oauth`

## Features

- Generates MCP tools from the Magic Hour OpenAPI spec for image-to-video, text-to-video, lip sync, AI image editing, talking photos, face swap, and audio workflows.
- Supports both OAuth sign-in via Magic Hour (`https://magichour.ai`) and Bearer API key authentication (`Authorization: Bearer <magic_hour_api_key>`).
- Includes built-in async polling tools (`wait_for_*_project`), presigned media uploads (`video_assets_generate_presigned_url`), and read-only workflow guides (`workflow_guide_retrieve`).
- Pairs with the open-source [Magic Hour agent skills cookbook](https://github.com/magichourhq/skills) for multi-step media production workflows.

## Setup

Add `https://mcp.magichour.ai/` as a custom connector in Claude, or connect in Claude Code with `claude mcp add --scope user --transport http magic-hour https://mcp.magichour.ai/ --header "Authorization: Bearer YOUR_MAGIC_HOUR_API_KEY"`. See the [user guide](https://github.com/magichourhq/magic-hour-mcp/blob/main/user.md) for Codex CLI and local setup.
