# MOTSELL VPS Catalog MCP

Read-only Go stdio MCP server (`github.com/modelcontextprotocol/go-sdk v1.7.0`) for matching KVM VPS offers from the public MOTSELL catalog without an API key or account.

## Connection

- Transport: Local `stdio` binary built with Go 1.26.11+ (`go build -o motsell-vps-catalog .`)
- Authentication: None required
- Data source: `https://motsell.com/catalog.json`
- Repository (MIT): https://github.com/motsell/vps-catalog-mcp

## Tool

Exposes a single read-only tool, `find_vps_plans`:

- Required parameters: `locale` (`"en"` or `"ru"`, sets purchase page link language only) and `term_months` (`1`, `3`, `6`, or `12`)
- Optional filters: `min_cpu`, `min_ram_gb`, `min_disk_gb`, or `plan_code` (`vps-2c4g`, `vps-4c8g-80`, `vps-8c16g-160`)
- Output: Matching plans sorted by total term price in integer USD cents, catalog timestamp, source URL, and plan link (does not filter by datacenter location, check capacity, or place orders)

## Links

- GitHub: https://github.com/motsell/vps-catalog-mcp
- Public catalog JSON: https://motsell.com/catalog.json
- VPS plans overview: https://motsell.com/en/vps-vds
