# AxiVault Security & DeFi Yield x402 MCP

Zero-dependency MCP server (hosted keyless Streamable HTTP + local Python stdio) providing 10 Base USDC x402 security & DeFi intelligence oracles with free live sample previews.

## Basic Info

- **Name:** AxiVault Security & DeFi Yield x402 MCP
- **Category:** Blockchain Crypto Mcp Servers
- **Source URL:** https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit
- **Hosted endpoint (keyless Streamable HTTP):** `https://x402.0xyyf.com/mcp`
- **Docs & OpenAPI 3.1:** https://x402.0xyyf.com/docs
- **MCP Registry:** `io.github.95xp4qk8y5-code/axivault-mcp-toolkit`
- **License:** MIT
- **Tags:** `security`, `code-analysis`, `development`, `blockchain`, `defi`, `x402`

## Features

- Free `$0` `preview_x402_sample` tool on `https://x402.0xyyf.com/mcp` to test live outputs from all 10 security & DeFi oracles without an API key or account.
- Security & supply-chain gating: Cancun EVM hex bytecode disassembler & ABI probe (`evm_audit`), batch OSV/GHSA/Cargo/RustSec + FIRST.org EPSS exploitability gate (`ghsa_supply_chain_audit`), and IANA RDAP/USPTO trademark verification (`brand_check`).
- DeFi, RWA & Rollup infrastructure oracles: RWA US T-Bill & yield-bearing stablecoin peg/carry scanner (`BUIDL`, `USDY`, `syrupUSDC`, `sfrxUSD`, `sUSDe`, `sUSDS`), Rollup EIP-4844 blob vs Celestia/EigenDA/Avail DA cost calculator, CoW Swap MEV batch-auction & ERC-4337 Paymaster gas quotes, LayerZero/Across bridge outflow risk, EigenLayer/Symbiotic LRT spreads, Pendle V2 PT/YT & Polymarket CLOB scanner.
- Pre-settlement input validation & compute execution: HTTP `400` or `5xx` errors never settle x402 payment authorizations.

## Setup

- Hosted Streamable HTTP (no install, no API key): `claude mcp add --transport http axi-x402 https://x402.0xyyf.com/mcp`.
- Google Antigravity plugin: `agy plugin install https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit`.
- Local Python 3.10+ stdlib stdio: `python3 axivault_mcp.py`.
