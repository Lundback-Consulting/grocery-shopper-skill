# Willys (Sweden)

Tested in Claude's built-in browser in December 2026 (pickup store chooser, search, add, basket total) while signed out. Parts marked *(confirm)* weren't tested yet: follow what the page shows, then save what you learned to `stores/willys-se.md` in the user's folder (see "Store notes" in SKILL.md).

Hemköp (hemkop.se) runs on the same platform (both are Axfood), so this file is a good starting point for Hemköp too. Hemköp offers pickup at far fewer stores: none in Västerås in December 2026.

- **Website:** https://www.willys.se
- **Country / language:** Sweden, Swedish. Search in Swedish; prices in SEK.
- **Online basket:** supported. "Hämta i butik" (pickup, from 59 kr) or "Hemleverans" (from 158 kr), depending on the store.
- **Last checked:** December 2026.

## Choosing a store for pickup
- Header **"Välj leveranstid"** opens "Välj leveranssätt". Choose **"Hämta i butik"**, then type the town in "Sök på butik".
- Example, Västerås (December 2026): Willys Västerås Erikslund, Willys Västerås Hälla (Stockholmsvägen 136) and Willys Västerås Stenby. Pickup slots are 1.5 hours, about 09:00–21:00.
- Choosing a store opens "Välj tid". Look only, then press **"Välj tid senare"**. Never book a time; the user does that at checkout.
- Signed out, the chosen store may not stick ("Sortiment visas för e-handel: …" shows another store). Ask the user to sign in and choose their store themselves before the shop. Prices are mostly the same across Willys stores.
- Cookie banner: **"Avvisa alla"**.

## Signing in
- The user signs in themselves from "Logga in" (BankID or Willys account) *(confirm)*. Never type a personnummer or password.

## Searching
- Search URL: `https://www.willys.se/sok?q=<words>` (spaces as `%20`).
- Own brands: "Garant" (also "Garant Eko" for organic) and "Eldorado" (budget). Pick Garant unless `products.md` says otherwise.
- Out-of-stock products say **"Tillfälligt slut"**.

## Adding to the basket
- Each product card has "−", a count ("0 st") and "+". The "+" button is labelled **"Öka antal till N st"**; pressing it on "0 st" adds the product.
- Header: **"Varukorg: N varor, <total> kr"**. Check it after each add.
- Never confirm anything that empties the basket ("Töm varukorgen").

## Product ids
- Product pages: `/produkt/<Name-Slug>-<id>_ST` (e.g. `/produkt/Tomater-Krossade-101285406_ST`). Store the exact name, brand, size and id in `products.md` *(confirm whether a URL with only the id works)*.

## Basket check
- Open the header "Varukorg" and compare it with the list *(confirm the basket page)*.

## Terms of use (summary, not legal advice)
- Not yet checked. Use only on the household's own account, for its own shopping.

## Loyalty
- Willys Plus member prices apply when signed in. Nothing to do.
