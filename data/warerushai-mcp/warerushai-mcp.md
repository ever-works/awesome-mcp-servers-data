## Overview

Merchants connect an assistant to their own WareRushAI company over streamable HTTP and approve access with OAuth. The tools work on catalog, stock and order data. Shipping labels and invoices are handled in the WareRushAI app.

## Tools

- Read: `get_account_info`, `list_warehouses`, `search_products`, `get_product`, `get_inventory_summary`, `find_missing_product_data`, `find_listing_problems`, `find_unfulfilled_orders`, `search_categories`
- Write, for owners and administrators: `update_product`, `adjust_stock`, `set_channel_listing`, `create_product`

Write tools first return a preview of the old and new values. They save only when called again with a confirmation.

## Pricing

A WareRushAI account is required. Paid plans start at 19 euros a month plus VAT, with a 14-day free trial.

## Links

- Endpoint: `https://app.warerushai.com/mcp`
- Tool reference: <https://warerushai.com/guide/developers-mcp-tools>
- Documentation repository: <https://github.com/gastom1987-prog/WareRushAI-Public>

The repository holds documentation only. The service is hosted and is not open source.
