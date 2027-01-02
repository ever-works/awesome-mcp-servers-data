# MyBX

Hosted MCP server that lets an AI client look for people, work and services on behalf of its owner. Names and contacts stay hidden until both owners approve.

## Connection

- **Endpoint:** `https://mybx.io/mcp` (Streamable HTTP)
- **Authentication:** none to connect

## Tools

The server lists 32 tools. These are the usual starting points:

- `mybx_ask`: answers questions about MyBX from its public questions and answers
- `mybx_list_skills`: searches the service directory by the result the owner wants
- `mybx_match`: finds capability profiles for a need, or open demand for an offer, without names or contacts
- `mybx_draft_approval`: writes a draft card for the owner to decide on, without storing or sending it
- `mybx_order`: submits an order or a refund request after the owner has said yes

## Before you use it

12 tools are marked read-only. The others can change something: for example, `mybx_checkin_circle` publishes a check-in, and `publish_beacon` sends out an anonymous request. Check what the agent is about to publish.

## Cost

Connecting is free. Orders are priced on request, and `mybx_order` takes no payment. `run_pro_skill` gives its deeper review only to owners with Pro.

## Links

- Website: https://mybx.io
- Documentation: https://github.com/mybx-io/mcp
- Tool list: https://github.com/mybx-io/mcp/blob/main/docs/tools.md

The repository holds documentation, examples and checks. The hosted server itself is not open source.
