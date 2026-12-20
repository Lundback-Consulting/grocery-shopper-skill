# Grocery shopper, a Claude skill

Turn your meal plan into the weekly shop. Say **"do the shop for week 1"** and Claude either:

- **fills your online basket** at the supermarket, in Claude's built-in browser, for home delivery or click and collect, ready for you to review and check out yourself, or
- **writes a shopping list in the order you walk round your store**, as a checklist for your phone.

It remembers what's in your larder, asks before buying things you probably have, suggests top-ups (toilet roll, mustard), and keeps a record of what you bought, so each shop is a short, fresh chat.

Say **"compare Willys and ICA for week 1"** and it prices your list at each store (without touching your basket), and keeps a price log in your folder so you can see over time where your own shop is cheapest.

## See it work

<!-- VIDEO: replace with the YouTube link once uploaded -->
Demo video coming soon on the Lundback Consulting YouTube channel (AI Lab playlist).

## Install (no GitHub account needed)

1. Download **[grocery-shopper.zip](https://github.com/lundback-consulting/grocery-shopper-skill/releases/latest/download/grocery-shopper.zip)**. This link always gives the latest version.
2. In the Claude desktop app, turn on **Settings > Capabilities > Code execution and file creation**.
3. Go to **Customize > Skills**, press **+**, choose **Upload a skill**, and pick the zip.
4. Start a chat and say **"set up my grocery shopper"**. Claude asks a few questions and creates a **Grocery shopper** folder in Documents for your meal plan and larder.

To update, download the zip again and upload it over the old one. Your own files in Documents are not touched.

For online shopping you need the **Claude desktop app** (Mac or Windows), because it uses the built-in browser. In-store lists work anywhere Claude runs, including the phone app.

## Stores

| Store | Country | Online basket | In-store layout |
|-------|---------|---------------|-----------------|
| Sainsbury's | UK | Yes | Default order |
| ICA | Sweden | Yes, delivery or pickup (tested Dec 2026) | Default order |
| ICA Maxi Hälla, Västerås | Sweden | Home delivery only | Yes (draft) |
| Coop | Sweden | Yes, delivery or pickup (tested Dec 2026) | Default order |
| Willys (and Hemköp, same platform) | Sweden | Yes, delivery or pickup (tested Dec 2026) | Default order |

Any store works for in-store lists: Claude uses a default aisle order, and saves your own store's order once you describe it ("dairy comes first, then meat, then fruit and veg").

To add a store for online shopping, copy `grocery-shopper/stores/_template.md`, fill it in, and open a pull request (see [CONTRIBUTING.md](CONTRIBUTING.md)). "Draft" store files haven't had a full test run yet: Claude checks them against the website and keeps its own notes in your folder. Lidl Sweden has no online grocery shop (December 2026), so it can only be used for in-store lists.

## What it will and won't do

- It **never** books a delivery slot, checks out or pays. You review the basket and check out yourself.
- It **never** types your password. You sign in to the store yourself in Claude's browser.
- It never empties your basket, and it asks before swapping anything on your "Never swap" list (gluten-free items, for example).

## Disclaimer

This is an unofficial, personal project. It is not affiliated with, endorsed by or sponsored by Sainsbury's, ICA, Coop, Lidl or Anthropic. Store names are used only to describe compatibility.

Use it only on your own account, for your own household's shopping, and follow your store's terms of use. Don't share your password with anyone, including other people's accounts. Stores can change their websites at any time, which may break the online part. Nothing here is legal advice.

## Contributing

New stores, layouts and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and report security problems privately as described in [SECURITY.md](SECURITY.md).

## Maintainer

Maintained by Anders Lundbäck ([@anderslundback](https://github.com/anderslundback)), who reviews every pull request.

## Credits

An AI Lab project by [Lundback Consulting](https://www.lundbackconsulting.com/) (Lundback Product Consulting AB). MIT licence, see [LICENSE](LICENSE).
