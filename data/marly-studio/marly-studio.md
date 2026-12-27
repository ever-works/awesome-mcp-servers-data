# Marly Studio

Hosted MCP server that turns long videos into captioned vertical clips. Agents can upload or import a video, check job status and fetch finished MP4s.

## Basic Info

- **Name:** Marly Studio
- **Category:** Media Processing MCP Servers
- **Source URL:** https://marly.studio/
- **MCP Endpoint:** `https://marly.studio/api/mcp`
- **Tags:** `video`, `video-editing`, `remote`

Marly Studio finds highlights in long videos and stream recordings and exports them as vertical MP4s with captions. The MCP server lets an agent upload a file or import a video from a non-YouTube URL, follow the job and read the results. YouTube links are handled in the web app.

- **Endpoint:** `https://marly.studio/api/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Authentication:** Scoped bearer token, created in Settings after signing in with Google
- **Pricing:** Freemium. A signed-in free account gets 3 hours of source video a week, and free exports carry a watermark. Paid plans start at $9/mo
- **Official MCP Registry name:** `studio.marly/marly-studio`
- **Documentation:** [Agent guide](https://marly.studio/help/agent.json)

Disclosure: submitted by the maker.
