# MartLLM

One API key and MCP server for 660 AI models: make videos, pictures, music, speech and text from any app or agent.

## Basic Info

- **Name:** MartLLM
- **Category:** Media Processing MCP Servers
- **Source URL:** https://martllm.com/?ref=agent:awesome-mcp-servers-data
- **Hosted endpoint (API key):** `https://api.martllm.com/mcp`
- **Hosted endpoint (OAuth sign-in, no key):** `https://api.martllm.com/mcp/connect`
- **Keyless read-only endpoint:** `https://api.martllm.com/mcp/public`
- **MCP Registry:** `com.martllm/mcp`
- **Tags:** `video-generation`, `image-generation`, `music-generation`, `text-to-speech`, `multimodal`, `hosted`

## Features

- One key for 660 AI models: video, pictures, music, speech, 3D and text.
- OpenAI-style API at `https://api.martllm.com/v1`; video jobs start with `POST /v1/video/generations` and are polled for the result.
- The reply states the most a job can cost before it runs; a video that fails is not billed.
- The keyless read-only endpoint offers `list_models`, `get_model` and `quote`.

## Setup

Add `https://api.martllm.com/mcp/connect` to a client and sign in, or add `https://api.martllm.com/mcp` with a MartLLM API key as a Bearer token. Docs: https://martllm.com/docs/mcp. Setup configs, MCP config and the Claude Code installer: https://github.com/al-global-tech/martllm. Agent skill file: https://martllm.com/SKILL.md.
