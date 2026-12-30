# Global B2B Compliance MCP

MCP server that looks up Brazilian Central Bank PTAX exchange rates, checks EU and Northern Ireland VAT numbers in VIES and searches US Federal Register notices. Runs locally without an API key or hosted on Apify.

## Tools

- `get_brazil_bcb_ptax`: official PTAX buy and sell rates for a currency and date range
- `validate_eu_vies_vat`: checks a VAT number in the European Commission's VIES service
- `search_us_federal_register`: finds tariff, customs, export control and other agency notices

## Setup

- **Local:** stdio server on Node.js, started with `node src/mcp_stdio.js`. No API key is needed.
- **Hosted:** through the Apify MCP server with an Apify token, $0.003 per PTAX rate or Federal Register document and $0.005 per VAT check.

When a member state's VIES service is down, the result is marked as indeterminate instead of invalid.

## Links

- Source (MIT): https://github.com/ldc861117/global-b2b-compliance-mcp
