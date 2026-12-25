# MartLLM

Hosted marketplace of paid image, video, music and speech models over MCP: 1,443 models, where a quote call returns the hard maximum cost of the next request and a generation runs inside that ceiling.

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

- One catalog of 1,443 models: 561 video, 268 image, 271 chat, 75 music, 42 speech, browsable without a key.
- OpenAI-style API at `https://api.martllm.com/v1`; video jobs start with `POST /v1/video/generations` and are polled for the result.
- `quote` returns `cost_usd` and `max_cost_usd`; the ceiling goes back as `max_cost`, so each call is bounded. It bounds each call, not the run total. A video that fails is not billed.
- The keyless read-only endpoint offers `list_models`, `get_model` and `quote`.


## Setup

Prepaid credits, no free tier: browsing and quoting are free, generation is paid. Add `https://api.martllm.com/mcp/connect` to a client and sign in, or add `https://api.martllm.com/mcp` with a MartLLM API key as a Bearer token. Docs: https://martllm.com/docs/mcp. Setup configs, MCP config and the Claude Code installer: https://github.com/al-global-tech/martllm. Agent skill file: https://martllm.com/SKILL.md.
