# VN Seller ND 117 & Technical SEO AI Auditor

Hosted MCP server on Cloudflare Workers, with the same checks as a zero-dependency Node.js CLI and a GitHub Action. It audits the technical SEO of a public website and helps sellers on Vietnamese marketplaces check their numbers.

## Basic Info

- **Name:** VN Seller ND 117 & Technical SEO AI Auditor
- **Category:** SEO
- **Repository:** https://github.com/thanvantuan/llms-txt-seo-auditor (MIT)
- **Hosted endpoint:** `https://radar-day-gia.radardaygia.workers.dev/mcp` (Streamable HTTP, no sign-in)

## Features

- `audit_website_seo_ai`: checks HTTPS, title, meta description, headings, canonical, Open Graph, JSON-LD, `robots.txt` rules for AI crawlers, `sitemap.xml` and `/llms.txt` on a live URL.
- `calculate_marketplace_net_profit` and `estimate_sku_nd117_break_even`: landed cost and margin for goods bought on 1688 in China, and break-even prices for one product in VND.
- `reconcile_shopee_nd117_csv`: removes duplicate orders and flags problems in Shopee or TikTok Shop settlement CSV exports under Decree 117.
- `check_einvoice_xml_summary`: reads seller, buyer and tax lines from a Vietnamese e-invoice XML.
- `get_upgrade_checkout_urls`: links to the maker's paid packs ($9 SEO fix pack and e-invoice batch tool, also sold per call over x402).

## Setup

Add `https://radar-day-gia.radardaygia.workers.dev/mcp` as a remote MCP server, or run it locally with `npx -y --package=github:thanvantuan/llms-txt-seo-auditor llms-seo-mcp`.
