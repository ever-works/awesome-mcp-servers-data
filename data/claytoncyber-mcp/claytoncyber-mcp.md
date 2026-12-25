## Overview

Hosted Streamable HTTP MCP server by Clayton Cybersecurity LLC (Miami, FL) providing deterministic defensive security, DevSecOps, passive DNS/email security, compliance, and passive OSINT utilities with no API key or sign-in required.

## Features

- **Focused Security Endpoints:** Scoped read-only endpoints for SecOps & AI safety (`/mcp/secops`), static DevSecOps & IaC auditing (`/mcp/devsecops`), passive OSINT (`/mcp/osint`), and privacy/data-broker compliance (`/mcp/privacy`).
- **AI, MCP & Agent Security:** Prompt-injection and hidden Unicode scanning, MCP config/OAuth/CIMD auditing, Agent `SKILL.md` poisoning checks, and A2A v1.0 Agent Card linting.
- **Cloud, IaC, CI/CD & Supply Chain:** Static auditors for AWS IAM/S3, GCP IAM/GCS, Azure NSG/RBAC, Terraform HCL, Kubernetes workloads & RBAC, Helm values, Dockerfiles, GitHub Actions, GitLab CI, SBOMs, SLSA provenance attestations, DB TLS/connections, and API gateway rate limits.
- **Email, DNS & Passive OSINT:** Passive Cloudflare 1.1.1.1 DoH SPF/DMARC/DNSSEC/CAA checks, DMARC XML parsing, RIPEstat BGP/RPKI/ASN, OpenPGP HKP/WKD, Shodan InternetDB, and IOC extraction/defanging.

## Pricing

All public diagnostic, auditing, and OSINT tools on `/mcp`, `/mcp/secops`, `/mcp/devsecops`, `/mcp/osint`, and `/mcp/privacy` are free to call without an account. The full endpoint (`/mcp`) also has tools that list the company's services and prices and can send it a request for paid work; those services are separate.

## Connection

- **SecOps Endpoint:** `https://claytoncyber.com/mcp/secops` (Streamable HTTP, no auth)
- **DevSecOps Endpoint:** `https://claytoncyber.com/mcp/devsecops` (Streamable HTTP, no auth)
- **OSINT Endpoint:** `https://claytoncyber.com/mcp/osint` (Streamable HTTP, no auth)
- **Full Endpoint:** `https://claytoncyber.com/mcp` (Streamable HTTP, no auth)
- **Claude Code:** `claude mcp add --transport http claytoncyber-secops https://claytoncyber.com/mcp/secops`

## Links

- Documentation & Client Configs: <https://github.com/claytoncybersecurity/claytoncyber-mcp>
- Official MCP Registry: `io.github.claytoncybersecurity/claytoncyber-mcp`
- Server Card: <https://claytoncyber.com/.well-known/mcp/server-card.json>
