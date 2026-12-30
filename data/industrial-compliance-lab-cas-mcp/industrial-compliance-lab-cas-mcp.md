# Industrial Compliance Lab CAS MCP

MCP server that looks up CAS numbers in a small offline list covering EU REACH SVHC, California Prop 65 and US TSCA 6(h), and checks the accreditation scope of CPSC-accepted labs. Runs locally or hosted on Apify.

## Tools

- `lookup_cas_multireg`: validates a CAS number and returns its status per region, with optional PubChem data
- `check_cpsc_lab_scope`: searches the CPSC directory of accepted labs and flags missing test scopes

## Setup

- **Local:** stdio server on Node.js, started with `npm run mcp`. No API key is needed.
- **Hosted:** through the Apify MCP server with an Apify token, $0.005 per CAS lookup and $0.025 per lab check.

## Limits

The CAS list is an offline snapshot of 30 common substances (2026 Q4). The README asks users to confirm each status with ECHA, OEHHA or the US EPA before filings, safety data sheets or customs certification.

## Links

- Source (MIT): https://github.com/ldc861117/industrial-compliance-lab-cas-mcp
- Apify Actor: https://apify.com/andy_lyu/cpsc-efiling-labscope-cas-multireg-mcp
