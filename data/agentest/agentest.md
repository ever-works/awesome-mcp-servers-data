# agentest

Offline pytest plugin and stdio MCP server that checks recorded AI agent traces against fixed rules, with no LLM judge: unearned success claims, unauthorized tool calls, prompt injection and PII leaks.

## Basic Info

- **Name:** agentest
- **Category:** Testing Debugging Tools
- **Source URL:** https://github.com/srpadmanabhuni/agentest
- **Docs:** https://srpadmanabhuni.github.io/agentest/
- **PyPI:** https://pypi.org/project/agentest-ai/
- **License:** Apache-2.0
- **Tags:** `testing`, `evaluation`, `ai-agents`, `opentelemetry`, `python`, `stdio`, `open-source`

## Features

- Judges OpenTelemetry GenAI traces, or native logs of several agent frameworks, and returns `pass`, `fail` or `n/a` for each check with the evidence behind it.
- Optional A2A AgentCards and MCP `tools/list` files unlock more checks.
- The same trace always gives the same verdict: no model is called and no network is used.
- MCP tools: `agentest_check_trace`, `agentest_list_checks`, `agentest_explain_check` and `agentest_convert_log`.
- Writes JUnit, SARIF, JSON, HTML or Markdown reports for CI.

## Setup

- Install with `pip install "agentest-ai[mcp]"`, then let the client start `agentest mcp` over stdio, or run it with `uvx --from "agentest-ai[mcp]" agentest mcp`.
