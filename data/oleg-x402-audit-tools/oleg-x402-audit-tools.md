# OLEG x402 Audit Tools

Hosted MCP server with pay-per-call security and verification checks, paid in USDC on Base over x402: DNS, TLS, HTTP header and email authentication audits, package supply-chain and CVE lookups, static audits of Docker, Kubernetes, Terraform and CI configs, and smart-contract and token risk checks. Free sample tools preview each check.

## Basic Info

- **Name:** OLEG x402 Audit Tools
- **Category:** Security MCP Servers
- **Source URL:** https://github.com/foredstudio/oleg-x402-tools
- **Hosted endpoint:** `https://x402.fored.id/mcp` (Streamable HTTP)
- **x402 discovery:** https://x402.fored.id/.well-known/x402
- **Tags:** `security`, `dns`, `vulnerability-scanning`, `supply-chain`, `smart-contracts`, `x402`, `hosted`, `remote`

## Features

- Domain checks: DNS, TLS certificates, HTTP security headers, CORS, DNSSEC and CAA, SPF, DMARC and DKIM.
- Supply-chain checks for npm, PyPI and crates.io packages, with OSV.dev CVE lookups.
- Static audits of Dockerfiles, Kubernetes manifests and RBAC, Helm values, Terraform, GitHub Actions and GitLab CI, and nginx, SSH and Redis configs.
- On-chain checks of EVM and Solana tokens, wallets and proxy contracts, and static Solidity audits.

## Setup

Add `https://x402.fored.id/mcp` to an MCP client. No API key: each paid tool settles through x402 in USDC on Base, and the `sample_*` tools are free previews.
