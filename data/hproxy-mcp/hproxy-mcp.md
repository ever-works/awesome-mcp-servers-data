# HProxy MCP

Hosted MCP server from the proxy provider HProxy. Its three tools are free, read-only and need no key or account.

## Tools

- `proxy_list`: public free proxies, filtered by protocol, country or anonymity grade
- `proxy_check`: a live test of up to 25 proxies per call
- `ip_lookup`: location, timezone, ASN and network for up to 50 IP addresses per call

## Connection

- Endpoint: `https://mcp.hproxy.com/mcp` (Streamable HTTP, no authentication)
- For stdio clients, the npm package `hproxy-mcp` relays messages to the hosted server

## Notes

The listed proxies are public and often go offline, and the maker advises never sending passwords or personal data through them. HProxy also sells paid proxies. The repository (client configs and the npm relay) is MIT-licensed; the service is hosted by HProxy.

[Repository](https://github.com/hproxy-com/hproxy-mcp) · [Website](https://hproxy.com)
