## Overview

aivd.ai is a paid AI image and video generator run by Pikbo Labs LLC. Its hosted MCP server lets an assistant look up the video models on the site and what a clip costs there. The server only reads: the video itself is made on the website, and every answer covers aivd.ai's own models and prices.

## Tools

- `list_video_models`: models with their durations, resolutions, sound and cheapest clip
- `compare_video_models`: 2 to 5 models side by side
- `estimate_video_cost`: cost of one clip in credits and US dollars
- `get_video_workflow_guide`: suggested model and prompt structure for a use case

Models listed include Kling 3.0, Veo 3.1, Hailuo 2.3, Seedance 2.0 and Wan 2.6.

## Pricing

The MCP server is free to call. Generating video on aivd.ai takes paid credits: <https://aivd.ai/pricing>

## Connection

- **Endpoint:** `https://aivd.ai/api/mcp` (Streamable HTTP, no auth)
- **Discovery file:** <https://aivd.ai/.well-known/mcp.json>
