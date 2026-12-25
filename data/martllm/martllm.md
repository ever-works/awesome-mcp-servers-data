# MartLLM MCP Server

**Category:** Media Processing MCP Servers

**Slug:** martllm

**Brand:** martllm

## Description

MartLLM is a hosted marketplace of paid image, video, music and speech models behind one MCP surface. Agents price a generation before running it: a `quote` call returns the hard maximum cost of the next request, and the generate call runs inside that ceiling.

## Features

- **Priced before it spends**: `quote` returns `cost_usd` and `max_cost_usd`; the ceiling is passed back as `max_cost`, so each call is bounded rather than open-ended.
- **1,443 models in one catalog**: chat 271, image 268, video 561, speech 42, music 75, browsable without a key through `list_models`.
- **63 MCP tools**: image generation and editing, video, speech, music and studio tools.
- **Keyless public layer**: browse and quote need no credentials; generation needs sign-in or a Bearer key.
- **Client-agnostic**: OpenAI- and Anthropic-compatible HTTP endpoints.

## Integration & Usage

- **Public MCP endpoint**: `https://api.martllm.com/mcp/public` (keyless, browse and quote)
- **Full MCP endpoint**: `https://api.martllm.com/mcp` (Bearer)
- **Setup flow**:
  - Add `https://api.martllm.com/mcp/public` to an MCP-capable client.
  - Call `list_models` to find a model, then `quote` to get `max_cost_usd`.
  - Call the matching generate tool with that value as `max_cost`.

## Pricing

Prepaid credits, no free tier. Browsing and quoting are free; generation is paid per call. The quoted ceiling bounds each call, not the run total.
