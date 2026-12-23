# ClickHouse Loom

Open-source, self-hosted MCP server that gives coding agents a shared memory linked to the code. It stores memory and the code index in ClickHouse. The repository belongs to ClickHouse, which says Loom is not an officially supported ClickHouse product.

## Features

- Lessons saved by agents are linked to the functions and files they are about.
- When the code is moved, renamed or changed, the link follows it or the lesson is marked as changed or missing.
- Code index with definitions, callers and change impact.
- Document search, decision records and run history on the same server.
- Works with Claude Code, Codex, Cursor and other MCP clients, and over HTTP, Python and TypeScript.
- Team deployments use tokens limited to namespaces and read or write roles.

## Setup

Loom Lite runs locally without Docker and needs at least 4 GiB of memory:

```bash
npx @clickhouse/loom-lite
```

It serves MCP at `http://127.0.0.1:7777/mcp`. Teams can self-host it with Docker or on Kubernetes with the Helm chart.

## Links

- [Repository](https://github.com/ClickHouse/loom)
- [Documentation](https://loom.clickhouse.com/docs)

License: Apache-2.0.
