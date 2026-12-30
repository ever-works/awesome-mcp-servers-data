# JEV Perspective & Video Safety Gate MCP

MCP server for content moderation that returns scores in the format of Google's Perspective API, which shuts down on December 31, 2026, and screens short videos. Runs locally with offline rules or hosted on Apify.

## Tools

- `moderate_text_perspective_compat`: scores a text or a batch, with Perspective-style `attributeScores` for toxicity, insult, threat, spam and other attributes
- `gate_video_safety_batch`: screens videos of up to 300 seconds from their metadata, captions and transcripts

## Setup

- **Local:** stdio server on Node.js 20 or newer, started with `node src/mcp_stdio.js`. No API key is needed for the built-in rules.
- **Optional model:** a Gemini key or an OpenAI-compatible gateway adds an LLM check.
- **Hosted:** through the Apify MCP server with an Apify token, from $0.002 per text and $0.015 per video.

## Limits

Without a model key the scores come from fixed local rules, not from a trained model. The README says the tool guarantees no platform approval and is not legal advice.

## Links

- Source (MIT): https://github.com/ldc861117/jev-perspective-video-safety-gate-mcp
- Apify Actor: https://apify.com/andy_lyu/jev-perspective-video-safety-gate-mcp
