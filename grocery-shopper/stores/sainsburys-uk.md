# Sainsbury's (UK)

- **Website:** https://www.sainsburys.co.uk
- **Country / language:** United Kingdom, English. Prices in GBP, metric units.
- **Online basket:** supported (delivery and click and collect).
- **Last checked:** December 2026. Websites change; if something below no longer matches, follow what the page shows and tell the user this file may need updating.

## Signing in
- The user signs in at https://www.sainsburys.co.uk/gol-ui/oauth/login themselves. They may get an SMS code. Never type their password.
- Sign-in lasts about a week. If you see the login page mid-shop, ask them to sign in again.
- Cookie banner: choose "Continue without accepting" or "Required only".
- A delivery postcode must be set on the account for products and prices to show.

## Searching
- Search URL: `https://www.sainsburys.co.uk/groceries/search?searchTerm=<words>` (spaces as `%20`).
- Own-brand products start with "Sainsbury's". Results are ranked by relevance, so own-brand is often not first: check the whole first page.
- Out-of-stock products have no "Add" button.

## Adding to the basket
- Each product's add button is labelled **"Add <product name> to basket"**.
- After adding, the quantity control shows **"Increase quantity of <product name> in basket"** and **"Remove <product name> from basket"**.
- The header button is labelled **"Trolley, N items, £total"**. Check it after each add.
- Removing the last item can open an **"Empty trolley"** confirmation. Never confirm it unless the user asked to empty the trolley.
- Loose produce (bananas, onions) may offer "items" or "kg": choose items.

## Product ids
- Product pages look like `https://www.sainsburys.co.uk/gol-ui/product/<name-slug>`. The numeric id appears in the product image address (`/gol/<id>/image.jpg`). Store both the exact name and the id in `products.md`.

## Basket check
- Open the trolley from the header button and compare it with the list before replying.

## Things that don't work
- Adding through the old `groceries-api/gol-services/basket/v2/basket/item` endpoint returns "unauthorized" (December 2026), and the site uses bot protection. Always use the website buttons in the browser, at a normal pace.

## Terms of use (summary, not legal advice)
- The website is for personal use, goods are for your own use and not resale, and passwords must not be shared ("Use of the website" and "Buying online" terms, checked December 2026).
- No clause banning assisted or automated use was found. Sainsbury's offers its own Alexa skill that adds to the basket. They may suspend accounts at their discretion.
- So: the user's own account, signed in by them, for their household, at a human pace, and never checking out.

## Loyalty
- Nectar prices show automatically when the user's Nectar card is linked to the account. Nothing to do.
