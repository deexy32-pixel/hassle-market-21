# HASSLE MARKET 21

Telegram Mini App interface for the Hassle 2 community market, focused on server 21.

## Current frontend

- Responsive dark interface for mobile browsers and Telegram Mini Apps.
- Telegram WebApp SDK initialization and viewport expansion.
- Search field and category filters for items, cars, clothing, accessories, cases, and other goods.
- Catalog, favorites, and project information tabs.
- Price integrity notice: no fabricated prices or listings are shown.

## Run and deploy

This is a static site. Open `index.html` locally for a preview, or deploy the repository to a static hosting provider such as Vercel. No build step is required; the site root is the output directory.

For Telegram, host the site over HTTPS and configure its URL as the Mini App URL for the bot using BotFather.

## Next work

1. Verify permitted official HASSLE Market data access and server-21 coverage.
2. Connect Telegram announcement sources only where reading and reuse are permitted.
3. Add a backend/database for normalized listings, source links, image URLs, timestamps, and price history.
4. Add Telegram bot notifications for watched items and price changes.

Every live price must retain its source and observation time. Asking prices must not be presented as confirmed sale prices.
## Catalog data file

The frontend reads `data/products.json` at runtime. The file is intentionally separate from the UI so a future verified source adapter can replace or refresh the dataset without editing the page. The dataset currently mixes examples transcribed from user screenshots with community case-price estimates for server 21. Community estimates are not confirmed sales or live prices. The Old Team News post explicitly warns that prices change daily. Records preserve `source_type`, `source_url`, `price_min`, `price_max`, `observed_at`, and `image_url` where available; unknown observation dates remain null. Never present these values as current official market averages.

## Required verified feed fields

For each imported listing, preserve `server`, `listing_id`, `name`, `category`, `deal_type` (`buy` or `sell`), numeric price where available, currency, original image URL where permitted, source URL, seller label if public, and observed timestamp. Keep game-derived average prices separate from marketplace asking prices. Do not scrape authenticated/private endpoints or bypass access controls; use an official API, export, or written permission from the marketplace operator.
