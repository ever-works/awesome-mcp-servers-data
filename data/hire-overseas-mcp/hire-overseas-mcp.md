# Hire Overseas

Hosted MCP server of Hire Overseas, Inc., a recruiting firm that places remote professionals from the Philippines, Latin America and Africa. An assistant can search its candidate pool for a role, read anonymized profiles, estimate pay and savings, and ask for an introduction, which the Hire Overseas team reviews.

## Basic Info

- **Name:** Hire Overseas
- **Category:** Productivity & Business MCP Servers
- **Repository:** https://github.com/Hire-Overseas/hire-overseas-mcp (MCP server and Claude plugin)
- **Hosted endpoint:** `https://api.hireoverseas.com/mcp` (Streamable HTTP, no key)
- **Website:** https://www.hireoverseas.com

## Features

- `search_candidates`, `get_candidate_profile` and `get_candidate_resume`: find and read candidates for a role.
- `scope_role`: turn a job description or a few sentences into a structured brief.
- `salary_benchmark` and `savings_estimate`: ballpark monthly ranges in USD and a comparison with a US hire.
- `request_intro`, `create_shortlist` and `save_search`: introductions only after the user asks, private shortlists and weekly search emails; these need an email check.
- `get_booking_slots`: open times for a call with the Hire Overseas team.

## Setup

Add `https://api.hireoverseas.com/mcp` as a remote MCP server; no sign-in is needed to search.
