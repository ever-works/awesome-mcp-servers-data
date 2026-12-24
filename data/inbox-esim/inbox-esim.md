## Overview

Hosted MCP server from Inbox eSIM, a travel eSIM store. An agent can look up mobile data plans for a trip, compare what different eSIM brands charge for the same country, and check a phone model before anything is bought. Plans are data only, with no phone number.

## Features

- Find eSIM plans for a country or region, with data, days and the price in US dollars
- Compare eSIM prices for one country across brands, cheapest first, each price with the date it was read
- Check whether a phone model is likely to take an eSIM
- Start the purchase of one plan and get a payment link, which the customer or an agent with its own payment method can pay
- Make one cart link for a trip to several countries or for several phones
- Look up an order's status with its order number and email

An order is paid separately, through its payment or cart link.

## Pricing

The tools are free to call. eSIMs are paid products.

## Connection

- **Endpoint:** `https://inboxesim.com/mcp` (Streamable HTTP, no sign-in)
- **Claude Code:** `claude mcp add --transport http inbox-esim https://inboxesim.com/mcp`
- **Operator:** Inbox eSIM (White Cats Software, LLC)

## Links

- Documentation: <https://inboxesim.com/mcp-docs>
- Official MCP registry name: `com.inboxesim/esim`

License: proprietary hosted service.
