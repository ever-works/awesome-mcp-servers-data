# ComputeFirst

Hosted remote MCP server with free, versioned, deterministic tools for AI agents: CSV and JSON transforms, dates and time zones, exact math, units, encodings, URLs and IP addresses. No key needed.

## Basic Info

- **Name:** ComputeFirst
- **Category:** Data Processing MCP Servers
- **Source URL:** https://github.com/321zz321/computefirst-skill
- **Hosted endpoint:** `https://computefirst.net/mcp` (Streamable HTTP)
- **Official MCP Registry:** `io.github.321zz321/computefirst`
- **Tags:** `data-transformation`, `csv`, `json`, `datetime`, `timezone`, `math`, `conversion`, `utilities`, `remote`, `free`

## Features

- A catalog of 885 deterministic tools, each with a pinned version, a published input/output contract and examples.
- Agents search the catalog by task, read a tool's contract, then execute it by id and version; `execute_batch` runs several steps in one call.
- Covers CSV and JSON reshaping, ISO dates, durations and IANA time zones, exact decimal and integer math, unit conversion, base64/hex/UTF-8 encodings, URL and IP parsing, and more.
- Tools work only on the input you send (URL tools parse and build URLs without fetching them); the same input to the same tool version returns the same output.

## Setup

Remote MCP over Streamable HTTP at `https://computefirst.net/mcp`, no install and no API key; anonymous use is rate-limited per network per day (see the docs). The repository holds the Agent Skill, a Claude Code plugin and MCP client configs. HTTP API docs: https://computefirst.net/docs. Terms: https://computefirst.net/terms
