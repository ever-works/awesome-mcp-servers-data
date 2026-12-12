# membench-mcp

Command-line benchmark for MCP memory servers. It starts a server over stdio and measures recall, junk pollution, handling of superseded facts, prompt-injection exposure, latency and scale.

## Basic Info

- **Name:** membench-mcp
- **Category:** Testing Debugging Tools
- **Source URL:** https://github.com/lalithbuilds/membench-mcp
- **Leaderboard:** https://lalithbuilds.github.io/membench-mcp/leaderboard.html
- **PyPI:** https://pypi.org/project/membench-mcp/
- **License:** MIT
- **Tags:** `testing`, `evaluation`, `memory`, `python`, `stdio`, `open-source`

## Features

- Six test suites: recall, pollution, latency, scale, temporal and injection.
- Each server is described in one JSON file; no adapter code is needed.
- Every suite runs against a fresh server process and a throwaway store.
- Results are written as JSON and can fail a CI run when a metric drops below a threshold.
- Includes a small JSONL and grep memory server as a baseline.

## Setup

- Install with `pip install membench-mcp`, then run `membench run --subject subjects/your-server.json --repeat 3`.
- The author also maintains two of the servers on the leaderboard, EpisodAI and Episoda Core MCP.
