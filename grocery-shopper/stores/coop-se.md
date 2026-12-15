# Coop (Sweden)

Tested in Claude's built-in browser in December 2026 (store chooser, pickup times, search, add, quantity) while signed out. Parts marked *(confirm)* weren't tested yet: follow what the page shows, then save what you learned to `stores/coop-se.md` in the user's folder (see "Store notes" in SKILL.md).

- **Website:** https://www.coop.se/handla/
- **Country / language:** Sweden, Swedish. Search in Swedish; prices in SEK.
- **Online basket:** supported. Home delivery, or pickup at the store: inside the store, by car at marked parking bays or a drive-through, or from chilled lockers. Which ones a store offers varies.
- **Fees:** the pickup fee and minimum order depend on the store and the time slot. Some stores waive the fee above 2,000 kr (2,500 kr at Coop Väst).
- **Last checked:** December 2026 (public help pages, plus the store chooser in Claude's browser).

## Choosing a store for pickup
- In the header, "Sortiment visas för: … Ändra" opens the chooser. Enter a postcode, then the **"Hämta i butik"** tab lists nearby pickup stores and how each hands over ("Hämta med bil", "Hämta i skåp" or "Hämta i butik"). The user picks the store themselves.
- Example, Västerås (December 2026): Coop Pilgatan (by car, 39 kr, two-hour slots 10–20) and Stora Coop Stenby (lockers). Home delivery was 129 kr per slot.
- Choosing a pickup store shows its times ("Välj tid"). Look only; close the panel without picking a time. The user books it at checkout.

## Signing in
- The user signs in themselves, with BankID or their Coop account *(confirm)*. Never type a personnummer or password.
- Cookie banner: **"Endast nödvändiga cookies"**.
- The user chooses their pickup store themselves, once. Note it in `settings.md`.

## Searching
- Type in the header box "Sök bland tusentals varor" and press Enter: results appear in an overlay, with "Visa alla varor (N)" linking to the full results page `https://www.coop.se/handla/sok/?q=<words>` (spaces as `+`). Opening that URL directly may be refused by the browser; typing in the box works.
- Own brand: "Coop" (also "Änglamark" for organic and "X-tra" for budget). Pick plain "Coop" unless `products.md` says otherwise.
- Prices show member prices ("Medlemspris") and offers like "3 för 26 kr".

## Adding to the basket
- Add button: **"Lägg i varukorg, <product name>"**. It works while signed out *(confirm that the basket carries over when the user signs in)*.
- After adding: **"Öka antal av <product name> i varukorgen"** (+), **"Minska antal av <product name> i varukorgen"** (−), and a number box.
- Header: **"Varukorg med N varor"**. Check it after each add.
- Never confirm anything that empties the basket ("Töm varukorgen").

## Product ids
- Product pages end in the barcode (EAN): `/handla/varor/<category path>/<name-slug>-<EAN>`, e.g. `.../krossade-tomater-7340191170414`. Store the exact name and the EAN in `products.md`.

## Basket check
- Open the header "Varukorg" button and compare it with the list before replying *(confirm the basket page)*.

## Pickup day (for the user, not Claude)
- Coop sends an SMS on the day with the pickup time. The user replies to it on arrival, from the phone number on the order, and staff bring the order out. ID may be needed for invoice payment or age-restricted items.

## Terms of use (summary, not legal advice)
- Not yet checked. Use only on the household's own account, for its own shopping.

## Loyalty
- Coop member prices and points apply when signed in as a member. Nothing to do.
