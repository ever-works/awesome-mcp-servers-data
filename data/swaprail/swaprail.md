# SwapRail

MCP server that gives AI agents token swap quotes, token prices and unsigned swap calldata. It never holds funds or signs: the transaction is signed in the user's own wallet.

## Basic Info

- **Repository:** https://github.com/idioma/swaprail (MIT)
- **Website:** https://swaprail.aiutino-sfida.workers.dev
- **Hosted endpoint:** `https://swaprail.aiutino-sfida.workers.dev/mcp` (Streamable HTTP)

## Features

- Swap quotes and calldata on Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain, Avalanche and Linea through KyberSwap, and on Scroll and zkSync through SushiSwap.
- Prices for up to 20 tokens in one call.
- Calldata encoding for approvals, revokes, transfers and custom calls.
- A swap build that is checked by TxGuard, by the same maker, and withheld when the check says block.

## Pricing

Swaps carry a fee of 0.15% of the output, included in the quote. Paid calls cost $0.001 to $0.005 each in USDC on Base over x402, or $1 for 600 prepaid credits valid for 90 days.
