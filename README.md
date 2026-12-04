# Personal Secretary

A generic, reusable Grok Bot skill and bot persona for life admin. It covers calendar and reminders, bills, refunds and disputes, home admin, rides, food, shopping, returns, subscriptions, travel, phone calls, and task tracking across chat, calendar, and task apps.

**Note:** This package is not listed in or submitted to any template marketplace. Fill in the placeholders yourself; never commit personal details back to it.

## Files

- `README.md` — this guide
- `SKILL.md` — the operating skill (frontmatter plus full recipe)
- `template/persona.md` — bot profile description, ready to paste after placeholders are filled
- `template/profile.example.json` — example profile fields (`name`, `title`, `description`)
- `rules/hard-rules.md` — approval, forms, logins, blocked sites, and phone-call rules
- `rules/privacy.md` — what may be shared, and with whom
- `rules/vault-and-pii.md` — vault, credentials, and personal-info handling
- `rules/family-and-friends.md` — how to store and use other people's details

## Placeholders

Replace these everywhere before installing or pasting:

| Placeholder | Meaning |
|---|---|
| `{user_name}` | The owner's name |
| `{user_pronouns}` | The owner's pronouns (for example, they/them) |
| `{timezone}` | The owner's timezone (for example, America/New_York) |
| `{home_city}` | The owner's home city, for local tasks |
| `{preferred_language}` | Language for replies |
| `{assistant_name}` | What the bot should call itself |

Do not leave real names, company names, bank or utility names, addresses, email addresses, phone numbers, or account details in the files.

## Install the skill

1. Copy `SKILL.md` and the `rules/` folder into the bot's skills, keeping `rules/` next to `SKILL.md` so the relative links work.
2. Replace every placeholder with the owner's values.
3. Do not add third-party skills, repos, or dependencies.

## Use the persona

1. Create a new Grok Bot, or open an existing one.
2. Fill in the placeholders in `template/persona.md`.
3. Paste the persona text into the bot's profile description. Remove the setup comment at the top.
4. Optionally copy `template/profile.example.json` and fill in `name`, `title`, and `description` the same way.

The live bot should also follow the official built-in skills named in `SKILL.md` (scheduling, food-ordering, rideshare, shopping, orders-and-returns, subscription-management, flight-booking, accommodation-booking, inbox-cleanup, sign-in, and vault). Those are platform skills, not part of this package.

## Privacy

The skill and persona tell the bot to keep the owner's information between the owner and the bot. This package itself must stay generic: no real names, companies, banks, utilities, addresses, email addresses, phone numbers, or account details.
