# TxGuard

MCP server that checks what a blockchain transaction will do before an AI agent signs it, and answers allow, warn or block with reasons. The verdict is an automated check, not a guarantee.

## Basic Info

- **Repository:** https://github.com/idioma/txguard (MIT)
- **Website:** https://txguard.aiutino-sfida.workers.dev
- **Hosted endpoint:** `https://txguard.aiutino-sfida.workers.dev/mcp` (Streamable HTTP, no account)

## Features

- Simulates an unsigned EVM transaction and lists the real asset changes and the approvals it grants.
- Simulates buying a token and selling it back to find tokens that cannot be sold and hidden taxes. On Solana this check uses quotes.
- Checks typed-data signatures, x402 payment authorizations and counterparty addresses.
- Audits a wallet's open approvals and prepares the calldata to revoke them.
- One paid tool, `safe_swap`, also returns an unsigned swap routed through SwapRail, by the same maker, which takes a 0.15% fee.

## Pricing

Several checks are free. Paid reports cost $0.005 to $0.05 each in USDC on Base over x402, or $1 for 150 prepaid credits valid for 90 days.
