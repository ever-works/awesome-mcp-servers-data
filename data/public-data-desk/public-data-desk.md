# Public Data Desk

Public Data Desk is a local MCP server for AI assistants. It runs on your computer and needs no dependencies. Its free tools search official US public data sources.

## Overview

The free tools search SAM.gov contract opportunities, Grants.gov grants, USAspending awards, and the CMS NPI Registry for US healthcare providers. Optional paid tools can run Public Data Desk's public Apify tools, using the user's own Apify account and billed by Apify per result.

## Features

- Search federal contracts, grants, and awards by keyword, agency, NAICS code, state, or small-business set-aside
- Search healthcare providers by state, city, ZIP code, specialty, name, or NPI
- List hosted paid tools, prices, and required inputs
- Run a hosted tool only after the user approves the charge, with a default of 20 results and a $0.10 spending cap
- Retrieve results from an existing hosted run

## Connection

- Transport: stdio, runs locally
- Requires Node.js 18 or newer
- Command: `node /absolute/path/to/public-data-desk-examples/public-data-mcp/server/index.mjs`
- Claude Desktop can install the `.mcpb` bundle from the GitHub release

## Pricing

The contract, grant, award, and healthcare provider search tools are free and need no account. Optional paid tools use the user's own Apify account and are billed by Apify per result.

## Links

- Source: <https://github.com/Git2TheChoppa/public-data-desk-examples/tree/main/public-data-mcp>
- Official MCP Registry name: `io.github.Git2TheChoppa/public-data-desk`
- License: MIT
