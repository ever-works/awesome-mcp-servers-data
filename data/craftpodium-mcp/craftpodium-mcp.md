## Overview

Craft Podium MCP Tools runs on your machine over stdio or local Streamable HTTP. It needs Node.js 20 or later and no API key. According to its README, tool inputs are processed in memory and the server makes no outbound calls while serving tools.

## Tools

- Invoices and tax: `audit_invoice_lines`, `validate_iban`, `validate_tax_id` (EU VAT formats, Russian INN and OGRN), `calculate_vat_and_margin`, `build_payment_qr_payload` (EPC SEPA and GOST)
- Documents: `generate_invoice_document`, `generate_nda_document` (English or Russian draft)
- Developer tasks: `diff_structured_csv`, `json_to_typescript`, `explain_cron_schedule`, `build_utm_url`, `check_wcag_contrast`

## Setup

Run `npx -y craftpodium-mcp`, or add that command to an MCP client.

## Links

- Repository: <https://github.com/signmark/craftpodium-mcp>
- npm: <https://www.npmjs.com/package/craftpodium-mcp>
- Documentation: <https://craftpodium.com/en/mcp/>

License: MIT.
