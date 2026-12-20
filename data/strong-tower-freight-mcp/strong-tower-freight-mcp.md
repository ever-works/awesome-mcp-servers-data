# Strong Tower Freight MCP

Free hosted MCP server and REST API for US trucking and freight brokerage work, by Strong Tower Consulting, LLC, a freight technology consultancy in Iowa founded in 2008. No key or account is needed.

## Basic Info

- **Name:** Strong Tower Freight MCP
- **Category:** Business Commerce MCP Servers
- **Repository:** https://github.com/stjmelliott/strong-tower-freight-mcp (MIT)
- **Hosted endpoint:** `https://strongtoweronline.com/mcp` (Streamable HTTP, no auth)
- **REST API and OpenAPI 3.1:** https://strongtoweronline.com/api

## Features

- `lookup_usdot_carrier` and `audit_carrier_fraud_risk`: a carrier's FMCSA census, authority and insurance records, and a 12-point fraud and double-brokering check built on them.
- `decode_commercial_truck_vin`: truck and trailer VINs through NHTSA.
- `get_eia_diesel_fsc`: weekly EIA diesel prices by region for fuel surcharge tables.
- `validate_freight_edi_x12` and `generate_freight_edi_x12`: check and build ANSI X12 freight messages such as 204, 990 and 214.
- `calculate_ltl_nmfc_density`, `calculate_freight_ops_math` and `query_fmcsa_state_census`: LTL density, deadhead, cost per mile and carrier counts by state.

## Setup

Add `https://strongtoweronline.com/mcp` as a remote MCP server; no sign-in is needed.
