# PackOpt

Hosted MCP server for packing and shipping. It picks the carton for an order by 3D bin packing, compares carrier dimensional-weight and cubic rates, plans pallet and container loads, and screens orders against the empty-space limit of the EU Packaging and Packaging Waste Regulation (PPWR Article 24). The solving is deterministic: no AI model is involved in it.

## Basic Info

- **Name:** PackOpt
- **Category:** Business Commerce MCP Servers
- **Website:** https://packopt.xyz
- **Hosted endpoint:** `https://packopt.xyz/mcp` (Streamable HTTP; no key needed for sandbox calls, an optional Bearer key for live calls)
- **Repository:** https://github.com/bittee/packopt-mcp (MIT; client configs, plugin files and skills, while the solver and server are hosted and closed source)

## Features

- `pack_order` and `optimize_box_fleet`: choose the carton for an order, and the best small set of stock box sizes for a shop.
- `compare_carrier_dim`: dimensional-weight and cubic rates for UPS, FedEx, USPS, DHL, Royal Mail, InPost, Nova Poshta and custom carriers.
- `calculate_pallet_tihi` and `pack_mixed_pallet`: pallet layer layouts and mixed-SKU pallet, container and trailer load plans.
- `audit_ppwr_compliance` and `audit_order_batch`: check one order or a CSV of orders for the EU empty-space limit and shipping savings.
- `lookup_sku_dimensions`: product dimensions from the workspace, or typical retail packaging sizes.
- Also a REST API (OpenAPI 3.1) and a browser workbench.

## Pricing

Freemium. The free developer tier includes 100 live API and MCP calls a month, unlimited single-order packing in the workbench and 3 batch CSV audits a day. A Box-Fleet Audit Blueprint is $49 once, Pro API $79 a month and the 3PL Fleet Suite $199 a month.

## Setup

Add `https://packopt.xyz/mcp` as a remote MCP server; add a free `pk_free_` key as a Bearer token for live solves.
