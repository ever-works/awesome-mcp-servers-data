# Open Shop MCP Server

Hosted MCP server of Open Shop, an online-only store for replacement parts matched by part number: car key fobs, garage door remotes, batteries, bulbs, filters, appliance parts and accessories. The store opened in November 2026 and has each order shipped by a supplier, with a 30-day fit guarantee and 30-day returns.

## Basic Info

- **Name:** Open Shop MCP Server
- **Category:** E Commerce
- **Docs for agents:** https://buyopenshop.com/for-agents
- **Hosted endpoint:** `https://buyopenshop.com/mcp` (Streamable HTTP; no sign-in for search and fit checks)

## Features

- `find_key_fob`, `find_garage_remote` and `find_product`: find a part by car make, model and year, by FCC ID, by opener brand or by the number on the current part.
- `check_product_fit`: checks one product against the customer's car, device or part number, with the source of the fit data.
- `quote_order` and `create_checkout`: the final price shipped within the US or Canada, then a checkout link once the customer has approved the purchase.
- `get_order_status` and `submit_review`: payment and fulfillment status, and a review from the buyer after delivery.

## Setup

Add `https://buyopenshop.com/mcp` as a remote MCP server. Payment happens on the checkout page, on Stripe.
