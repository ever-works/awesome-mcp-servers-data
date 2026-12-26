# SpecBridge

Hosted MCP server for industrial suppliers that sell to the US government. It cross-references manufacturers' part numbers with 13-digit National Stock Numbers (NSNs), using public federal data such as DLA FLIS, SAM.gov and USAspending.gov.

## Tools

- `lookup_nsn_or_oem_part`: look up an NSN, part number or CAGE code
- `lookup_cage_manufacturer`: a manufacturer's parts, NSNs and open bids
- `match_sku_catalog_to_rfqs`: match a list of SKUs to open solicitations
- `list_open_federal_solicitations`: filter open hardware solicitations
- `analyze_bom_procurement_risk`: benchmark cost, sole-source risk and export-control flags for a bill of materials
- `verify_carrier_dot`: check a motor carrier's USDOT registration
- `submit_surplus_rfq`: send a quote request to surplus dealers; unlike the others, this one submits data

## Connection

- Endpoint: `https://nsnbridge.com/mcp` (Streamable HTTP)
- Authentication: `X-API-Key` header

## Pricing

14-day free trial without a card, then paid plans from $49 per month.

## Notes

SpecBridge is an independent commercial service, not affiliated with the DoD, DLA or GSA. Its terms describe the data as a research aid to verify against the official sources.

[API and MCP page](https://nsnbridge.com/developers)
