# DafTipul GTM & RAG Actors

Five hosted Apify Actors exposed as tools through one remote MCP endpoint on Apify's MCP server: Shopify and WooCommerce store leads, B2B website contact and tech-stack enrichment, ATS job posts as hiring signals, PDF to Markdown with RAG chunks, and website to Markdown with RAG chunks.

## Connection

- Endpoint (all five Actors): `https://mcp.apify.com/?tools=daftipul_studio/shopify-woocommerce-store-leads-live,daftipul_studio/b2b-website-contact-tech-enricher,daftipul_studio/multi-ats-career-jobs-hiring-intent,daftipul_studio/pdf-to-markdown-rag-extractor,daftipul_studio/fast-website-markdown-rag-crawler`
- Transport: Streamable HTTP, no install
- Authentication: Apify OAuth or `Authorization: Bearer <APIFY_TOKEN>`
- MCP Registry: `io.github.omeir831/daftipul-gtm-rag`
- Docs, client config, examples and n8n workflows: https://github.com/omeir831/appify-gtm
- Samples and guides: https://daftipul-actors.pages.dev/

## What it can do

- **Shopify & WooCommerce Store Leads** ([Actor page](https://apify.com/daftipul_studio/shopify-woocommerce-store-leads-live)): live-check a list of store domains or discover stores by keyword and country, with platform, catalog size, detected apps and public contacts.
- **B2B Website Email Finder & Tech Stack Enricher** ([Actor page](https://apify.com/daftipul_studio/b2b-website-contact-tech-enricher)): public emails labelled by role, phone numbers, social links, MX/SPF/DMARC records, mail provider and detected technologies for a list of company domains.
- **Greenhouse, Lever & Ashby ATS Jobs Scraper** ([Actor page](https://apify.com/daftipul_studio/multi-ats-career-jobs-hiring-intent)): live jobs from public Greenhouse, Lever, Ashby, Workable, SmartRecruiters and Recruitee boards, with department, workplace type and a hiring-intent category.
- **PDF to Markdown, Text & RAG Chunks Extractor** ([Actor page](https://apify.com/daftipul_studio/pdf-to-markdown-rag-extractor)): digital PDFs to Markdown plus overlapping RAG chunks that keep their page range.
- **Website to Markdown, RAG & AI-Readiness Crawler** ([Actor page](https://apify.com/daftipul_studio/fast-website-markdown-rag-crawler)): HTTP crawl of documentation or content pages to Markdown and RAG chunks, with a page index that records llms.txt and robots.txt rules for AI crawlers.

## Pricing

Runs on the user's own Apify account with pay-per-event pricing and no start fee. Dead, unreachable or filtered rows are not charged. Each run can be capped with `maxTotalChargeUsd`. Current rates are on each Actor page.
