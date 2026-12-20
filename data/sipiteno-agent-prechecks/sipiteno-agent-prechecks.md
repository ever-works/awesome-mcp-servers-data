# Sipiteno agent pre-checks (x402)

Hosted remote MCP server of pay-per-call pre-checks an AI agent runs before it acts: EU VAT number validation (VIES), IBAN validation, OFAC sanctions screening, x402 seller preflight and trust checks, and a transaction/signature guard. No account, no API key, no subscription; paid per call via x402 (USDC on Base). Every route has a free preview (append -preview) that returns the same result with charged: false. Operated by Sipiteno Ltd.

## Basic Info

- **Name:** Sipiteno agent pre-checks (x402)
- **Category:** Security & Compliance MCP Servers
- **Setup guide:** https://sipiteno.com/connect
- **Repository (setup docs and metadata; the service itself is hosted):** https://github.com/Sipi-bot/sipiteno-mcp
- **Hosted endpoint:** https://sipiteno.com/mcp (Streamable HTTP, no auth)

## Features

- EU VAT number validation against VIES, $0.01 per call.
- IBAN validation, $0.005 per call.
- OFAC sanctions name screening, $0.005 per call.
- Pre-checks before an agent pays or signs: x402 seller preflight and trust check, transaction/signature guard.
- list_tools_pricing is free and returns the catalog with prices.
- Free previews return the same result with charged: false.

## Setup

Add https://sipiteno.com/mcp as a remote Streamable HTTP MCP server in any MCP client. Unpaid paid-tool calls return PaymentRequired with price metadata; retry with the x402 payment. Signals, not guarantees.
