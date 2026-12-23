# Pathmint

Hosted remote MCP server and x402 HTTP API that checks an x402 seller before an agent pays: a live or dead ping of the paid URL, a listing check against the live 402 price and payee, the seller's outside payment history, a Messari gate, and a seller-vet bundle. Connecting needs no key or account. Paid calls are charged per call in USDC on Base through x402, and a free probe tool is listed in tools/list.

## Basic Info

- **Name:** Pathmint
- **Category:** Security Attestation Mcp Servers
- **Website:** https://pathmint.edge.report
- **Setup guide:** https://github.com/konstantinbozukov/edge-signals-kits
- **Hosted endpoint:** `https://pathmint.edge.report/mcp` (Streamable HTTP, x402 payment per paid call)
- **MCP Registry:** `io.github.konstantinbozukov/pathmint`
- **x402 discovery:** https://pathmint.edge.report/.well-known/x402
- **OpenAPI:** https://pathmint.edge.report/openapi.json
- **Tags:** `x402`, `payments`, `verification`, `security`, `hosted`, `remote`

## Features

- Ping an x402 paid URL and report whether it is live or dead before sending USDC
- Listing check: compare a bazaar listing with the live 402 price and payee wallet
- Seller payments: outside USDC paid to one payee, the last outside payment, with self-traffic removed
- Seller-vet bundle: ping, listing check and seller payments in one TRUSTED, CAUTION or FAIL report with a score
- Pay clearance for larger payments (CLEAR, CAUTION or ABORT) and a Messari gate before paying Messari
- Free probe tool for HTTPS reachability and a 402 hint

## Setup

Add `https://pathmint.edge.report/mcp` as a remote MCP server in a client that supports Streamable HTTP, for example:

```bash
claude mcp add --transport http pathmint https://pathmint.edge.report/mcp
```

No API key or account is needed to connect. The paid tools return the address of the paid x402 endpoint: the agent pays there in USDC from its own Base wallet and gets the report back. Pathmint comes from the operator of Edge Signals, which supplies its token risk checks.

## Pricing

Pay per call in USDC on Base through x402. Examples: ping $0.01, listing check $0.02, seller payments $0.02, seller-vet bundle $0.08. The free `pathmint_probe_basic` tool checks reachability without payment.
