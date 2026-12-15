# ICA (Sweden)

Tested live in Claude's built-in browser in December 2026 (search, add, quantity, product ids, basket total). Parts marked *(confirm)* weren't tested yet: follow what the page shows, then save what you learned to `stores/ica-se.md` in the user's folder (see "Store notes" in SKILL.md).

- **Website:** https://www.ica.se/produkt/ (ICA's online shop). Each store's shop is at `https://handlaprivatkund.ica.se/stores/<store id>`.
- **Country / language:** Sweden, Swedish. Search in Swedish; prices in SEK.
- **Online basket:** supported. Each ICA store decides whether it offers home delivery, pickup or both, and sets its own prices, fees and times.
- **Last checked:** December 2026.

## Choosing a store for pickup
- Not every store offers pickup ("Hämta"). To see which do: open `https://handla.ica.se/?chooseStore=true`, choose "Hitta butik efter ort", pick the town, then the **"Hämta i butik"** tab. Each "Välj butik" link holds the store id.
- Example, Västerås (December 2026): pickup at ICA Kvantum Västerås (1003869), ICA Supermarket Ettan (1003764) and Maxi ICA Stormarknad Erikslund (1004187, drive thru or lockers, 59–69 kr). Maxi ICA Stormarknad Hälla (1003947) offered home delivery only.
- Pickup times and fees: `https://handlaprivatkund.ica.se/stores/<store id>/delivery/collection`, then "Välj utlämningsställe". Look only; never book a time. The user books it at checkout.
- Save the chosen store id in `settings.md`.

## Signing in
- The user signs in themselves (BankID or ICA account) from "Logga in"; it goes to `ims.icagruppen.se`. Never type a personnummer or password.
- Signed in, the header shows "Konto". Signing in gives Stammis prices, stock status and times.
- Cookie banner: **"Avvisa alla"** keeps only necessary cookies.

## Searching
- Search URL (works without signing in): `https://handlaprivatkund.ica.se/stores/<store id>/search?q=<words>` (spaces as `%20`).
- Own brand: "ICA" (also "ICA Basic" for budget and "ICA I love eco" for organic). Pick plain "ICA" unless `products.md` says otherwise.
- The first results may be paid "Utvald" products from other brands: look past them.
- Offers show as e.g. "4 för 45 kr".
- Out-of-stock products have no add button *(confirm)*.

## Adding to the basket
- Add button: **"Lägg till <product name> i varukorg"**.
- After adding: **"Öka antalet av <product name> i varukorgen"** (+), **"Minska antalet av <product name> i varukorgen"** (−), and a number box "Antal av … i varukorgen".
- Header: **"Varukorg <total> kr - Öppna varukorg för snabbvisning"**, and "Totalt antal varor i varukorgen N". Check it after each add.
- Loose fruit and veg: there are both single pieces (e.g. "Lök gul ca 180g", priced per kg) and bags (e.g. "Gul lök 1kg Klass 1 ICA"). Prefer a bag of the right size; use pieces for small counts (1 lemon).
- Never confirm anything that empties the basket ("Töm varukorgen").

## Product ids
- Product pages: `/stores/<store id>/products/<name-slug>/<id>`. A URL with any slug and the id opens the product, e.g. `/stores/<store id>/products/x/<id>`. Ids looked the same across stores but check prices per store. Store the exact name and id in `products.md`.

## Basket check
- Open the header "Varukorg" button for the quick view and compare it with the list *(confirm whether a full basket page URL exists)*.

## Substitutions
- ICA's pickers may replace out-of-stock items; checkout usually lets the user allow or refuse replacements ("ersättningsvara") *(confirm)*. Remind the user to refuse them for "Never swap" items.

## Terms of use (summary, not legal advice)
- Not yet checked. Use only on the household's own account, for its own shopping. Don't share passwords or BankID.

## Loyalty
- Stammis prices and points apply when signed in. Nothing to do.
