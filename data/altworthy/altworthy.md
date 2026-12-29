# Altworthy

Find software for people moving away from Big Tech. Look up an app such as Gmail, filter alternatives by price or license and compare up to four services. Each ownership record includes a source and the date it was checked.

## Connection

- Endpoint: `https://altworthy.com/mcp`
- Transport: Streamable HTTP
- [Tool documentation](https://altworthy.com/agents)
- [Setup and client examples](https://github.com/robertkeus/altworthy-mcp)

## Example

A search for free Gmail alternatives uses `find_alternatives` with `{"app":"gmail","free":true,"limit":3}`. On 29 December 2026 this returned Forward Email, Infomaniak Mail and Proton Mail.

To check ownership, call `compare_products` with `{"products":["proton-mail","tuta"]}`. The two records identified [Proton AG](https://proton.me/legal/privacy) and [Tutao GmbH](https://tuta.com/imprint) respectively.

## Access

Ten lookup tools are free without an account or API key. The daily allowance is 1,000 products returned per person or address. Three further tools require OAuth to submit a product, propose a correction or check submission status. The service is hosted by Altworthy.
