# Marketing Global

One search for Amazon, eBay and AliExpress.

**Live site:** https://guri-ai-70.github.io/Marketing-Global/

## What it does

- Type what you're looking for once, and optionally pick a category, price range and shipping priority.
- See hand-picked product ideas that match.
- Open Amazon, eBay or AliExpress live search results with one click per store.
- Jump straight to each store's deals page.

## How it's built

- One file: `index.html` (HTML, CSS and plain JavaScript). No build step, no frameworks.
- Hosted on GitHub Pages from the `main` branch.

## Editing products

Products are in the `CATALOG` list near the bottom of `index.html`. Each product has:
`name`, `price` (approximate, USD), `cat` (category), `src` (store), `ship` (`fast` or `cheap`), `why` (short description), `url`, `img`, `emoji`.

Optional: `badge`, `rating`, `reviews` - use real data from the store only.

Categories with no products are hidden on the page automatically.

## Affiliate IDs

When an affiliate program approves the site, add its ID in `const AFF = { amazon:"", ebay:"", aliexpress:"" }` in `index.html`. Check each program's required link format first.

## Disclosure

As an affiliate site, Marketing Global may earn a commission on qualifying purchases, at no extra cost to the buyer. Prices and availability are set by each store.
