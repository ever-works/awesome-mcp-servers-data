# Shelf Travel

Free, read-only remote MCP server for day-by-day travel plans in South Korea and 21 other countries: 270 Korea courses across 24 regions and 73 cities abroad, with estimated travel times and costs, duty-free rules, official and booking links, and shareable itinerary links.

## Basic Info

- **Website:** https://tripshelf.pages.dev/
- **Repository:** https://github.com/CYSCYS14/seoulshelf-mcp (MIT docs, SDK and examples)
- **Hosted endpoint:** `https://tripshelf.pages.dev/mcp/all` (Streamable HTTP)
- **Authentication:** None

## Tools

- `seoulshelf_search_courses`: Finds ready-made day-by-day itineraries across 24 regions of South Korea
- `seoulshelf_get_course_detail`: Returns one Korea itinerary with every stop, start and end times, travel mode, opening hours, official links and a cost breakdown
- `tripshelf_search_courses`: Finds day-by-day itineraries in 21 other countries and 73 cities
- `tripshelf_get_course_detail`: Returns one international itinerary in detail
- `get_duty_free_rules`: Duty-free allowances, customs declarations, restricted items, entry forms and tax refund rules for 17 countries and regions
- `get_booking_links`: Stays, tours and tickets in a course, with official and booking links
- `build_itinerary_link`: Builds a link to a plan with custom dates, group size, language or stops

## Notes

Costs are estimates in South Korean won for 2 travellers sharing one room and exclude flights. Some links returned by `get_booking_links` are affiliate links and are flagged with `affiliate: true` in the tool output. The hosted server source is not public; the repository holds MIT-licensed docs, SDK and examples.

## Setup

Add `https://tripshelf.pages.dev/mcp/all` as a remote Streamable HTTP MCP server. No account or API key is needed.
