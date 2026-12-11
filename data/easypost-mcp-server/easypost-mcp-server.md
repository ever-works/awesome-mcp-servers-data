# EasyPost MCP Server

Official EasyPost MCP server. Run your shipping from Claude, ChatGPT, or your own agent: compare rates, buy and insure labels, track packages, book pickups, file insurance claims, and pull reports, all on your live EasyPost account.

## Basic Info

- **Name:** EasyPost MCP Server
- **Category:** Business & Commerce MCP Servers
- **Source URL:** https://docs.easypost.com/guides/mcp-guide
- **MCP Endpoint:** `https://app-api.easypost.com/mcp` (Streamable HTTP)
- **Auth:** Sign in with EasyPost in ChatGPT and Claude, or send a production API key as a Bearer token from any other client
- **Tools:** 36
- **Tags:** `shipping`, `logistics`, `ecommerce`, `tracking`, `remote`, `oauth`

## What You Can Ask

- "Which of my shipments from the past week are still in transit?"
- "Get rates for a 2 lb box to this address and buy the cheapest one that arrives by Friday."
- "Quote a 3 lb package to London with customs for two cotton t-shirts."
- "Which day do I need to ship from 94104 for it to reach 10001 by Monday?"
- "Schedule a UPS pickup for this label tomorrow afternoon."
- "Do I have any open insurance claims, and what does EasyPost need from me?"
- "What carrier adjustments did I get last month?"

## Tools

### Rates, labels and addresses

| Tool | What it does |
| --- | --- |
| `create_shipment` | Quote rates for a domestic or international shipment, with customs details, tax IDs such as IOSS, and duties and taxes on rates that include them. Quoting never buys a label. |
| `buy_shipment` | Buy the rate you approved and get the label, tracking code, and any customs forms. Add insurance in the same step. |
| `get_shipment` | Pull up one shipment by ID or tracking number, with its label and rates. |
| `list_shipments` | List shipments for a date range, for your account and its child accounts. |
| `create_and_verify_address` | Check that an address is deliverable before you ship. |
| `get_address` | Look up a saved address. |
| `list_carrier_accounts` | See which carrier accounts are connected. |
| `carrier_metadata` | Look up carrier services, package types, and shipment options. |

### Tracking

| Tool | What it does |
| --- | --- |
| `get_tracker` | See where a package is, with its latest scans. |
| `list_trackers` | See what is in transit, filtered by status or carrier. |
| `create_tracker` | Track a package you did not ship through EasyPost. |

### Delivery dates and rate rules

| Tool | What it does |
| --- | --- |
| `smartrate_delivery_date` | Get the delivery date of each rate on a shipment for a planned ship date. |
| `smartrate_transit_time` | See how reliably each service delivers within a set number of days on that route. |
| `smartrate_delivery_date_by_zip` | Estimate the delivery date by service between two ZIP codes, with no shipment needed. |
| `smartrate_ship_date_by_zip` | Find which day to ship, and with which service, to arrive by a given date. |
| `list_luma_rulesets` | See the Luma rate shopping rules on your account. |
| `luma_pick_rate` | See which rate a Luma ruleset picks for a shipment, and why. |

### Pickups and end of day

| Tool | What it does |
| --- | --- |
| `create_pickup` | Quote a carrier pickup for packages that already have labels. |
| `buy_pickup` | Book the pickup at the quoted price. |
| `cancel_pickup` | Cancel a scheduled pickup. |
| `pickups` | See scheduled pickups. |
| `create_scan_form` | Create an end-of-day scan form, so the carrier scans one sheet instead of every package. |
| `scan_forms` | Look up past scan forms. |

### Insurance, claims and refunds

| Tool | What it does |
| --- | --- |
| `insure_shipment` | Add insurance to a label you already bought. |
| `insurances` | Look up standalone insurance policies. |
| `create_claim` | File a claim for a lost, damaged, or stolen insured package, with supporting files. |
| `claims` | Check claim status and history. |
| `list_claim_messages` | Read the follow-up thread on a claim. |
| `create_claim_message` | Answer a question on a claim or send the file it asked for. |
| `cancel_claim` | Cancel a claim that has not been decided. |
| `create_refund` | Refund an unused label. |
| `refunds` | Check refund status. |

### Reports and account

| Tool | What it does |
| --- | --- |
| `create_report` | Build a report of shipments, carrier adjustments, payments, refunds, cash flow, insurance, or trackers for a date range. |
| `reports` | Get a report's totals, a preview of its rows, and a download link. |
| `whoami` | See which account is connected and its postage wallet balance. |
| `list_payment_methods` | See the cards and bank accounts that refill the wallet, shown by brand and last four digits. |

## Built-in Safeguards

- Labels and pickups are bought only when the price matches the quote you approved.
- Retrying a label purchase that timed out returns the same label, so a dropped connection does not buy twice.
- Purchases, refunds, cancellations, and claim replies are flagged, so MCP clients can ask you before they run.
- Responses never include carrier credentials or API keys.

## Setup

- **ChatGPT and Claude:** add EasyPost from the [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ace74f020f48191b8c3a4a8f341b807) or [Claude](https://claude.com/marketplace/connectors/easypost) directory and sign in with your EasyPost account. No API key needed.
- **Cursor, Claude Code, Codex, VS Code, the OpenAI Responses API, n8n and other clients:** add `https://app-api.easypost.com/mcp` as a remote server with the header `Authorization: Bearer <EasyPost production API key>`. The [guide](https://docs.easypost.com/guides/mcp-guide) has the config for each client.

## Good to Know

- EasyPost MCP runs on your live account, so labels are real and paid from your postage wallet. Test API keys are not supported.
- Address verification, tracker creation, SmartRate, and Luma calls are billed as they are in the EasyPost API.
- SmartRate and Luma tools cover US domestic shipments.
- Batches and webhooks stay on the EasyPost API.
