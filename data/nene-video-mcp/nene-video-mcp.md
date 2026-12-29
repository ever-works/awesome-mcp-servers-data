# NENE Video MCP

Hosted Streamable HTTP MCP server for [NENE Video](https://nene.video/can-claude-make-videos), an AI video generator. It plans and previews videos inside an MCP client such as Claude or Cursor; the finished video is rendered on nene.video.

## Connection

- Endpoint: `https://mcp.nene.video/mcp`
- Transport: Streamable HTTP, no local install required
- Authentication: none
- Setup guide: https://nene.video/can-claude-make-videos
- Companion repos (MIT, setup and examples): https://github.com/tengbot/nene-video-mcp and https://github.com/tengbot/claude-motion-mcp

## Tools

- `generate_free_preview_image`: make a preview image, up to 3 an hour per IP address
- `preview_motion_storyboard`: plan a 60fps storyboard from a product URL or a script
- `generate_motion_snippet`: return a self-contained HTML/CSS/JS motion-graphics snippet
- `remake_from_videomd`: turn a video breakdown or shot list into a remake plan
- `list_nene_templates`: list the available models and templates

## Pricing

The MCP tools need no login or API key. AI video on nene.video is paid with one-time credit packs from $9.90.
