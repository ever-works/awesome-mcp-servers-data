# NuboTrip Global Travel Dossier MCP

Free, read-only remote MCP server by NuboTrip for trip preparation: visa rules, official arrival card portals, roaming and eSIM cost estimates, arrival basics and flight delay compensation. It covers 11 passports and 14 destinations.

## Basic Info

- **Website:** https://nubotrip.com/
- **Repository:** https://github.com/YANW-RGB/nubotrip-global-visa-arrival-mcp (MIT)
- **Hosted endpoint:** `https://nubotrip.com/mcp` (Streamable HTTP)
- **Authentication:** None

## Tools

- `check_visa_entry`: Visa status, official arrival card portal, maximum stay, lead time and fee for a passport and destination
- `compare_roaming_cost`: Roaming passes of carriers such as Verizon, AT&T, T-Mobile and Vodafone UK against a local 5G eSIM
- `get_arrival_survival_kit`: Plugs and voltage, customs rules, emergency numbers, tax-free shopping, tipping and taxi phrases
- `check_flight_delay_rights`: Compensation eligibility under EU261, UK261 and US DOT rules, with guidance for other routes

## Notes

NuboTrip earns referral commissions, and answers can include partner booking links next to the official portal. Check visa rules on the official portal before you travel.

## Setup

Add `https://nubotrip.com/mcp` as a remote MCP server. No account or API key is needed.
