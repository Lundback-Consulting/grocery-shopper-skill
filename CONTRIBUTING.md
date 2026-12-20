# Contributing

Thanks for helping. This skill is maintained by **Anders Lundbäck** ([@anderslundback](https://github.com/anderslundback)) for [Lundback Consulting](https://www.lundbackconsulting.com/). Every pull request is reviewed by the maintainer before it is merged.

## Good first contributions

- **A new store.** Copy [`grocery-shopper/stores/_template.md`](grocery-shopper/stores/_template.md) to `stores/<store>-<country>.md` (for example `lidl-de.md`) and fill it in. The easiest way is to do one real basket run with Claude in its built-in browser and ask it to write down what it learned.
- **A store layout** for in-store lists, in `grocery-shopper/layouts/`, named `<chain>-<store>-<town>.md`.
- **Fixes** when a store changes its website: a new button label, search URL or sign-in step.
- **Translations and wording** in `SKILL.md` and the templates.

Mark a store file as a draft in the README table until someone has done a full test run (search, add, change quantity, check the basket).

## Rules the skill must keep

Pull requests that change these won't be merged:

- Claude **never** checks out, books a slot or pays.
- Claude **never** types a password, BankID, personnummer or card number. The user signs in themselves.
- Claude **never** empties a basket, and asks before swapping anything on the "Never swap" list.
- No scraping at scale, bypassing bot protection, or anything against a store's terms of use. It is for one household's own shopping.

## Keep personal data out

This repository is public. Before you open a pull request, check that it contains none of:

- your name, home address, postcode, phone number or email (store addresses are fine),
- account details, order numbers, loyalty card numbers, delivery slots you booked,
- your household's meal plan, larder, purchases or prices from your own folder,
- screenshots or pasted pages that show any of the above,
- API keys, tokens, cookies or session ids.

A [gitleaks](https://github.com/gitleaks/gitleaks) scan runs on every pull request and blocks it if it finds a secret. It can't spot personal details, so please look yourself too.

Tip: turn on **Keep my email addresses private** in your [GitHub email settings](https://github.com/settings/emails) so your commits use a `noreply` address.

## How to submit

1. Fork the repository and make a branch.
2. Keep each pull request to one store or one change.
3. Fill in the pull request template, including the date you tested and in which country.
4. The maintainer reviews it. Once it is merged, the download link in the README serves the new version automatically.

Questions or ideas: open an [issue](https://github.com/lundback-consulting/grocery-shopper-skill/issues).

By contributing you agree that your contribution is licensed under the [MIT licence](LICENSE).
