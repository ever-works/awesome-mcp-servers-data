## Overview

Agents connect to ChronoVM over streamable HTTP. The server lists 15 tools. A few demo and pricing tools work without an account; running a VM needs an API key, which comes with a GitHub sign-in.

## Tools

- VMs: `vm_fork`, `vm_exec`, `vm_checkpoint`, `vm_stop`, `sandbox_scale`
- Files: `chronofs_diff` compares two snapshots, `chronofs_merge` merges parallel forks
- WebAssembly: `wasm_run` runs a small isolate without starting a VM
- Without an account: `playground_wasm_erp`, `playground_swarm_merge`, `agent_swarm_cost_calculator`, `get_pricing_and_pro_upgrade`

## Pricing

The free Starter plan has a $5 credit. Builder is $29 a month, Pro $149 and Scale $999, each with included compute credit.

## Links

- Endpoint: `https://chronovm.com/mcp`
- Setup: <https://chronovm.com/docs/mcp>
- Repository: <https://github.com/apenugon/chronovm>

The Apache-2.0 repository holds the SDK, plugins, examples and documentation. The VMs run on ChronoVM's hosted service.
