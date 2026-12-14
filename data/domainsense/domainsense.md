# DomainSense

Hosted MCP server for domain research: live IANA RDAP and DNS-over-HTTPS lookups, side-by-side domain comparison, IANA TLD details and quarterly domain market statistics.

## Basic Info

- **Name:** DomainSense
- **Category:** Web Search MCP Servers
- **Source URL:** https://github.com/FlicLabs/domainsense-mcp
- **Hosted endpoint (no auth):** `https://domainsense.org/mcp`
- **MCP Registry:** `org.domainsense/domainsense`
- **License:** MIT
- **Tags:** `domains`, `dns`, `whois`, `no-auth`, `hosted`

## Features

- 8 tools over Streamable HTTP, no account or API key.
- Look up any domain with live RDAP registration data, DNS records and HTTPS status.
- Compare several domains at once and search the 1,435+ delegated IANA TLDs.
- Get root-zone details and RDAP bootstrap URLs for any TLD.
- Quote quarterly global registration figures (Verisign DNIB) via the market pulse tool.

## Setup

Add `https://domainsense.org/mcp` to a client that supports remote MCP servers. Lookups are free and need no sign-in. Optional paid services (domain acquisition, monitoring) check out through Stripe. Docs: https://github.com/FlicLabs/domainsense-mcp.
