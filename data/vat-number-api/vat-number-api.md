# VAT Number API

Hosted MCP server that checks European VAT numbers. The `check_vat` tool validates the format and checksum (FR, GB, XI, NO, CH, AU) and queries the live EU VIES registry, returning the company name and address when the member state provides them. It is read-only.

## Connection

- Streamable HTTP endpoint: `https://vatnumberapi.com/mcp`.
- Tool: `check_vat`, input a VAT number with its 2-letter country prefix, e.g. `DE811907980`.
- Free tier: 20 checks per day. Pro: 9 EUR per month for higher volume with an API key.

[Website](https://vatnumberapi.com/) · [llms.txt](https://vatnumberapi.com/llms.txt) · [Client repository](https://github.com/ricco020/vat-number-mcp)
