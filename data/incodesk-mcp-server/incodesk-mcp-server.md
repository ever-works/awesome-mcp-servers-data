# IncoDesk MCP Server

Hosted MCP server for importers buying from Chinese suppliers, by ChinaBrandPath (Jinhua Wozan Technology Co., Ltd.). The tools are fixed calculations and lookups, with no account needed. IncoDesk is also a desktop app for Windows and macOS that keeps supplier quotes on the computer.

## Basic Info

- **Name:** IncoDesk MCP Server
- **Category:** Business Commerce MCP Servers
- **Repository:** https://github.com/yinghang815-create/incodesk-mcp (MIT)
- **Hosted endpoint:** `https://incodesk.com/api/mcp` (Streamable HTTP, no auth)
- **Website:** https://incodesk.com/

## Features

- `verify_china_supplier_uscc`: checks an 18-digit Chinese company code (USCC) and its region.
- `lookup_hs6_tariff` and `get_daily_tariff_policy_radar`: HS6 headings with duty and VAT rules, ECB exchange rates and current US, EU, UK and Mexico tariff measures.
- `calculate_true_landed_cost`: EXW, FOB, CIF and DDP landed cost per unit and shipment.
- `audit_lcl_forwarder_quote` and `audit_customs_documents`: flag hidden charges in a freight quote and mismatches between invoice, packing list and bill of lading.
- `plan_china_sea_freight_route` and `calculate_aql_sampling_plan`: transit times by route and pre-shipment inspection sample sizes.
- `get_china_ground_fulfillment_options`: booking links for ChinaBrandPath's own verification and sampling services.

## Setup

Add `https://incodesk.com/api/mcp` as a remote MCP server; no sign-in is needed.
