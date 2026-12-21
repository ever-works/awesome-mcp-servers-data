# Exit Reality

Hosted MCP server that prices the sell side of Solana tokens. A buy quote is not an exit: a token can quote a 0.0% sell and still be unsellable, or sell at a steep discount the moment you are the seller. Exit Reality quotes the buy, then the sell of the exact tokens received, reads the mint account for Token-2022 exit risks, and returns a verdict, round-trip cost, both legs, policy and a size sweep. It reads quotes and mint data and places no trades.

## Basic Info

- **Name:** Exit Reality
- **Category:** Blockchain Crypto Mcp Servers
- **Source URL:** https://github.com/5xbb/exitreality-mcp
- **Website:** https://exitreality.archlinuxonthinkpad.workers.dev/
- **License:** MIT for the stdio bridge in the repository; the pricing engine is a hosted service
- **Tags:** `solana`, `crypto`, `rug-check`, `x402`, `remote`, `defi`

## Features

- Nine MCP tools: `exit_quote`, `exit_batch`, `exit_pressure`, `launch_exit`, `launch_board`, `free_trial`, `prepay`, plus free `exit_radar` and `wallet_scan`.
- Reads the mint for Token-2022 exit risks a swap quote cannot see: transfer fee, transfer hook, permanent delegate, pausable transfers.
- Verdicts: `clean`, `costly`, `sell_taxed`, `sell_risk`, `no_exit`, `no_entry`, with round-trip cost at the size traded.
- Every paid body is signed; the canonical form and public key are published for verification.

## Setup

- Hosted (no install): connect any MCP client to `https://exitreality.archlinuxonthinkpad.workers.dev/mcp` (Streamable HTTP). `initialize`/`tools/list`, `exit_radar` and `wallet_scan` are free; new clients get a 10-call trial; paid calls are 0.005 USDC via x402 v2 on Solana (`launch_board` is 0.01 USDC), or 10 calls for 0.05 USDC paid by a plain wallet transfer.
- Optional stdio bridge: see the repository README.
- Official MCP registry: `io.github.Felixdunn/exit-reality`.
