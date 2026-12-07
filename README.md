# PriceBell

![PriceBell](./assets/logo.png)

PriceBell tracks the prices Google Shopping shows, in 33 countries. Search Google Shopping, add a product to your watchlist by its link or product ID, and PriceBell checks its price as often as you choose, keeps every price as history, lists the sellers and emails you when the price drops, reaches your target or the product is offered again. Track the same product in several countries to see where it is cheapest. Prices stay in each country's currency.

## What you need

A PriceBell account. Sign up for free at [pricebell.dev](https://www.pricebell.dev): the free plan gives 50 credits a month for up to 5 products, checked daily, with email alerts on 5 of them, the last 30 days of price history and 200 requests a month from the plugin. The first time you use the plugin, you log in to PriceBell and allow access.

## What you can ask

- "Which products on my watchlist dropped in price?"
- "Is now a good time to buy a Sony WH-1000XM5? Check its Google Shopping price history."
- "Track this Google Shopping link and email me when it goes under $280."
- "Track this product in France, Germany and the UK and tell me where it is cheapest."
- "Who sells the products on my watchlist the cheapest right now?"

## What's inside

- **PriceBell connector**: PriceBell's MCP server at `https://www.pricebell.dev/api/mcp`. It searches Google Shopping, manages your watchlist, reads price history and sellers, and compares countries.
- **google-shopping-price-tracking skill**: teaches the agent when to use each tool, which ones spend credits, and to confirm before removing a product.

## Data and privacy

The plugin talks only to PriceBell's server at `www.pricebell.dev`. It sends what you ask the agent to look up or change: search keywords, Google Shopping links and product IDs, countries, target prices and alert settings. PriceBell stores your watchlist and its price history in your account; it never sees your Google account. Read the [privacy policy](https://www.pricebell.dev/privacy-policy) and the [terms](https://www.pricebell.dev/terms).

One credit is one price check of one product in one country, so a product checked daily uses about 30 credits a month. Each alert email uses 1 more credit. Searching Google Shopping is free, up to 30 searches an hour. The agent tells you before running a tool that spends credits.

## Support

Write to [contact@pricebell.dev](mailto:contact@pricebell.dev) or visit [pricebell.dev/support](https://www.pricebell.dev/support). Full documentation: [pricebell.dev/docs](https://www.pricebell.dev/docs).
