# Alertadata

Remote MCP server for public data collected from the original sources: job postings from employers' own career pages, public tenders and contract awards from official procurement portals, and an official economic calendar with central bank rates, yield curves and FX reference rates.

## Basic Info

- **Name:** Alertadata
- **Category:** Research & Data
- **Website:** https://alertadata.com/
- **Endpoint:** `https://alertadata.com/mcp` (Streamable HTTP)
- **Repository:** https://github.com/alertadata/alertadata-mcp (MIT; documentation, notebooks and workflow templates, the server itself is hosted)
- **MCP Registry:** `com.alertadata/alertadata`

## Features

- Free tools, no token: list the datasets with their prices, describe a dataset's filters and fields, and read rows from the free public samples.
- Paid tools, with the user's own Apify token: count and search job postings, tenders and awards, and economic calendar events, then page through the results.
- Other Alertadata datasets, such as company registry records, are in the catalog with a link to Apify but can't be searched through the MCP server.

## Pricing

The free tools need no account. Full data is billed per record to the user's own Apify account, from $1 per 1,000 records, and the first 10 records of every run are free.

## Setup

Add `https://alertadata.com/mcp` as a remote MCP server. For the paid tools, send an Apify API token in the `Authorization: Bearer` header.
