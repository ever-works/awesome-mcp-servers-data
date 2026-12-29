# Health Vietnam

Zero-auth hosted Streamable HTTP MCP server for evidence-based medical reference search, 2-level medical knowledge graphs, clinical methodology lookups, and stateless health calculations across 8 live languages (`vi`, `en`, `zh`, `km`, `lo`, `my`, `th`, `id`), paired with 5 installable `SKILL.md` agent skills and a 15-language health directory.

## Basic Info

- **Name:** Health Vietnam
- **Category:** Healthcare & Life Sciences Mcp Servers
- **Source URL:** https://github.com/healthvietnam/healthvietnam.com
- **Hosted endpoint (no auth):** `https://healthvietnam.com/mcp`
- **OpenAPI 3.1 Spec:** `https://healthvietnam.com/openapi.json`
- **License:** CC-BY-4.0
- **Tags:** `healthcare`, `clinical-calculators`, `multilingual`, `no-auth`, `hosted`

## Features

- 5 read-only MCP tools over Streamable HTTP with no API key or signup required: `search_medical_guides`, `calculate_health_metric`, `get_clinical_methodology`, `list_health_topics`, and `get_medical_knowledge_graph`.
- Covers 8 live site editions (`vi`, `en`, `zh`, `km`, `lo`, `my`, `th`, `id`) plus 7 global reference gateways (15 languages total in the GitHub directory).
- Includes 16 free browser-private clinical calculators on the web (WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, FIB-4, HbA1c, lipids, blood pressure, HOMA-IR) and 5 installable `SKILL.md` skills (`npx skills add healthvietnam/healthvietnam.com`).
- Repository publishes the `SKILL.md` packs, client configs, OpenAPI 3.1 specification, and 15-language markdown directory; the hosted MCP endpoint runs on `healthvietnam.com`.

## Setup

Add `https://healthvietnam.com/mcp` to any MCP client supporting Remote Streamable HTTP (Claude Code, Cursor, VS Code), or test directly via `https://healthvietnam.com/.well-known/mcp.json`. Docs: https://github.com/healthvietnam/healthvietnam.com/tree/main/mcp.
