# MartLLM

Hosted MCP server and API for a marketplace of more than 1,300 image, video, music, speech and chat models, sold by independent sellers and partner providers. Browsing and price quotes are free; running a model takes prepaid credit.

## Basic Info

- **Name:** MartLLM
- **Category:** Media Processing MCP Servers
- **Source URL:** https://martllm.com/
- **Hosted endpoint (API key):** `https://api.martllm.com/mcp`
- **Hosted endpoint (OAuth sign-in, no key):** `https://api.martllm.com/mcp/connect`
- **Keyless read-only endpoint:** `https://api.martllm.com/mcp/public`
- **MCP Registry:** `com.martllm/mcp`
- **Tags:** `video-generation`, `image-generation`, `music-generation`, `text-to-speech`, `multimodal`, `hosted`

## Features

- One catalog of more than 1,300 models: video, image, music, speech and chat, browsable without a key. Independent sellers and partner providers serve the calls.
- OpenAI-style API at `https://api.martllm.com/v1`; video jobs start with `POST /v1/video/generations` and are polled for the result.
- `quote` returns an expected cost and a maximum (`cost_usd`, `max_cost_usd`). Passing the maximum back as `max_cost` limits that one call, not the total of a run. Failed requests are not billed.
- The keyless read-only endpoint offers `list_models`, `get_model` and `quote`.

## Pricing

Prepaid credit from $5, with no free tier. Adding credit costs 5.5% plus $0.50, less at higher account ranks.

## Setup

Add `https://api.martllm.com/mcp/connect` to a client and sign in, or add `https://api.martllm.com/mcp` with a MartLLM API key as a Bearer token. Docs: https://martllm.com/docs/mcp. Setup configs, MCP config and the Claude Code installer: https://github.com/al-global-tech/martllm. Agent skill file: https://martllm.com/SKILL.md.
