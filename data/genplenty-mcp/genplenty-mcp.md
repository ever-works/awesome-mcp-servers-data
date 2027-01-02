# GenPlenty MCP

A hosted server for generating images and video from a coding agent. The user can review the cost of a proposed job before it runs.

## Connection

- Endpoint: `https://genplenty.com/api/mcp`
- Transport: Streamable HTTP
- Authentication: GenPlenty account via OAuth with PKCE
- [Setup for Claude Code, Codex and Cursor](https://github.com/CreativeValue/genplenty-mcp)

## Example workflow

1. Use `find_models` to choose a model for a product illustration.
2. Request a quote with `prepare_generation` and review the credit estimate.
3. After approval, `submit_generation` starts a paid generation.
4. Use `get_generation` to check progress and `get_output` to retrieve the result. The generated image can serve as the first frame of a video.

## Pricing

Model lookup and quotes are free. Approved generation jobs spend credits from a [paid plan](https://genplenty.com/pricing).

[Product website](https://genplenty.com/)
