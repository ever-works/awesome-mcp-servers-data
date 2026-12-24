## Overview

Magent exposes 844 deterministic clinical tools to AI agents over the Model Context Protocol: 842 peer-reviewed clinical calculators plus 2 medical code lookup tools covering ICD-10-CM, RxNorm and LOINC. Responses include primary-source clinical citations and structured output. Magent is not a medical device.

## Access

- Hosted Streamable HTTP endpoint: `https://api.magentlab.com/mcp`
- Local stdio client: `npx -y @magentlab/mcp`
- `initialize` and `tools/list` are free; paid `tools/call` requests use x402 v2.

## Pricing

$0.005 USDC per paid tool call on Base via x402. No subscription or API key.

## Links

- Docs: <https://magentlab.com/docs/mcp>
- Website: <https://magentlab.com>
- Repository: <https://github.com/Marciola/magent-mcp>
- npm: <https://www.npmjs.com/package/@magentlab/mcp>
- Official MCP Registry: `com.magentlab/magent`

The public repository holds the MIT-licensed MCP metadata and client configuration. The service itself is hosted.
