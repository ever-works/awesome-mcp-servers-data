## Overview

MealPrepFinder publishes the US Meal Delivery True Cost Index, covering 655 active food services and meal planning apps plus 54 verified All-in public (D3) brands with shipping and mandatory fees included. Its official remote MCP server gives AI agents 6 read-only tools for real all-in meal cost lookups, local kitchen discovery, and cook-vs-buy break-even math.

## Features

- Query unblended True Cost Index medians across prepared meals, meal kits, and local kitchens (`get_true_cost_index`)
- Search and filter 593 food services by keyword, category, diet, location, maximum price, and verified True Cost status (`find_meal_prep`)
- Look up one service's all-in cost per meal, shipping, markup %, and source link (`get_true_cost`)
- Compare multiple meal delivery services side by side (`compare_meal_services`)
- Run cook-vs-buy break-even math using live True Cost medians and user hourly value of time (`calculate_cook_vs_buy`)
- Search and compare 62 meal planning apps by free tier, monthly price, and platforms (`compare_meal_planning_apps`)

## Connection

- Endpoint: `https://mealprepfinder.com/mcp`
- Transport: Streamable HTTP on Cloudflare Edge (no install)
- Authentication: None (public read-only)
- MCP Registry: `com.mealprepfinder/true-cost-mcp`

## Pricing

Free and open. Data is licensed under CC BY 4.0 and MCP server code is licensed under MIT.

## Links

- Docs: <https://mealprepfinder.com/mcp/>
- True Cost Index: <https://mealprepfinder.com/price-index/true-cost/>
- Source repository: <https://github.com/TommyTurboTech/mealprepfinder-open-data>
