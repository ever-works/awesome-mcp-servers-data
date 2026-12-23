# HARD

Hosted MCP server for everyday security questions. HARD is scam protection for families, made in Sydney by FLINDEV PTY LTD, and the server runs the same scam check as its browser extension and apps.

## Features

- `check_for_scam`: checks a message, email, link or phone number and returns a verdict with the reasons and what to do.
- `check_company_for_agents`: reads a company's Personal Agent Protocol card before an AI agent signs in there, and flags lookalike domains and sign-in that asks for the password.
- Lookups for company data breaches, breach settlements, data broker opt-outs, app safety, software updates and current scams.
- Three data broker removal tools for people signed in to HARD. No tool signs or pays for the user.

## Connection

- **Endpoint:** `https://api.hard.fyi/mcp` (Streamable HTTP)
- **Authentication:** none for the two checks and six lookups; the data broker removal tools ask for a HARD sign-in
- **MCP Registry:** `fyi.hard/hard`

## What it keeps

`check_for_scam` saves each check for 30 days and makes a shareable page for it. HARD says emails, phone numbers, card numbers and codes are masked on that page.

## Pricing

The checks and lookups are free, and so is the browser extension. The Personal plan is US$3.99 a month and Family US$5.99 a month, both billed yearly. Data broker removal is sold on its own for US$49.

## Links

- [Setup and tool guide](https://hard.fyi/agents/)
- [Repository](https://github.com/flindev/hard-mcp) (guide and registry manifest only; the server is hosted and its code is not published)
