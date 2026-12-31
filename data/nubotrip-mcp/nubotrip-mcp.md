# NuboTrip

Free, zero-auth, read-only remote MCP server and 2026 travel intelligence dataset covering bilateral visa rules, official digital arrival cards, roaming vs 5G eSIM benchmarks, arrival survival kits, and EU261/UK261 flight delay compensation across 11 passports and 14 destinations.

## Connection

- **Endpoint:** `https://nubotrip.com/mcp` (alias: `https://nubotrip.com/api/mcp`, Streamable HTTP)
- **Discovery Manifest:** `https://nubotrip.com/.well-known/mcp.json`
- **Authentication:** None required (free read-only access)
- **Repository:** https://github.com/YANW-RGB/nubotrip-global-visa-arrival-mcp
- **Website:** https://nubotrip.com/

## Tools

- `check_visa_entry`: Bilateral visa status, official government arrival card portal, max stay, lead time, and overstay check across 11 passports and 14 destinations
- `compare_roaming_cost`: Compares major carrier roaming passes (Verizon, AT&T, T-Mobile, Rogers, Vodafone UK, Telstra, China Mobile, SoftBank) against local 5G eSIM benchmarks
- `get_arrival_survival_kit`: Power plug and voltage specs, customs rules, emergency SOS numbers, tax-free shopping thresholds, tipping etiquette, and local taxi phrases
- `check_flight_delay_rights`: Statutory cash compensation eligibility under EU261, UK261, US DOT automatic cash refund rules, and APAC travel insurance guidance
