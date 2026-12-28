# DexTrading

DexTrading's hosted MCP server lets an AI assistant check on-chain traders before their trades are copied, and look up which meme coin narratives lead a chain right now. It only reads: nothing is bought or sold through it.

## Basic Info

- **Hosted endpoint:** `https://dextrading.com/api/mcp` (Streamable HTTP, no account, no API key)
- **Setup guide:** https://dextrading.com/mcp
- **Open-source client:** https://github.com/DexTradingApp/dextrading-mcp (MIT; the server itself is closed source)

## Tools

Seven read-only tools:

- `find_traders_to_copy`: the best traders to copy on a chain, each with a report card
- `trader_report_card`: one wallet's rankings, results, red flags and verdict
- `compare_traders`: 2 to 5 wallets side by side and the coins they bought in common
- `build_copy_squad`: a group of traders that buys a coin only when several of them agree
- `smart_money_buying_now`: the coins proven wallets are buying
- `narratives_now`: the meme coin narratives leading a chain now and why each coin trends
- `narrative_traders_to_copy`: the proven wallets buying one narrative's coins

Copy groups and traders to copy cover Solana, BNB Chain, Base and Robinhood Chain. Narratives also cover Ethereum. Wallet report cards and smart-money buys also cover Ethereum, Arbitrum and Optimism.

## Pricing

The MCP server is free, with a shared limit of 600 calls a minute. Copy trading itself runs on the website and costs 2% per copied trade.

## Links

- Copy trading: https://dextrading.com/copy-trade
- Narratives: https://dextrading.com/narratives
- Telegram: https://t.me/dextrading

All figures are past results, not financial advice.
