# Fax for Agents

Official MCP server of Fax for Agents, a fax API for AI agents. It sends and receives faxes, quotes each fax before it goes out and waits for a person's approval.

## Basic Info

- **Name:** Fax for Agents
- **Category:** Communication
- **Source URL:** https://github.com/faxforagents/mcp
- **Docs:** https://faxforagents.com/mcp/
- **npm:** https://www.npmjs.com/package/faxforagents-mcp
- **License:** MIT
- **Tags:** `telephony`, `communication`, `ai-agents`, `remote`, `stdio`, `oauth`

## Features

- `prepare_fax` and `quote_fax` build the document and return the exact price before anything is sent.
- `request_human_review` asks a person to approve the fax in the dashboard. `send_approved_fax` sends it after that.
- `get_fax_status` and `get_fax_receipt` return the delivery evidence for each fax.
- `list_inbox`, `read_inbound_fax` and `extract_fax_data` read faxes received on your fax number.
- Test keys (`ffa_test_`) are free and send nothing.

## Setup

- Hosted: connect `https://mcp.faxforagents.com/mcp/` with OAuth, or send `Authorization: Bearer <your API key>`.
- Local: `npx -y faxforagents-mcp` with `FAXFORAGENTS_API_KEY` set. Node 20 or later.

## Pricing

Test mode is free. Live faxes are paid from a prepaid wallet. In the United States and Canada a page sent is $0.039 and a page received is $0.019 (prices as of 2026-11-27, https://faxforagents.com/pricing/).
