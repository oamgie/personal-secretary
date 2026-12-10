# Personal Secretary

A generic, reusable personal secretary for life admin: calendar and reminders, bills, refunds and disputes, home admin, rides, food, shopping, returns, subscriptions, travel, phone calls, to-do tracking in one to-do app (default Todoist), a calendar (default Google Calendar), a daily morning briefing, and a monthly vault check.

There are two ways to use it. Pick one.

## Option 1: Use it as an agent

Spin up a standalone Personal Secretary bot.

1. **Pick the file.**
   - **Grok Bot:** copy `adapters/grok-bot/profile.example.json`. Its `description` holds the full instructions in Grok Bot terms.
   - **Any other AI tool:** use `AGENT.md` as the system prompt. It carries every rule, so it works on its own.
2. **Fill the placeholders.** Replace every placeholder in the table below with the owner's values.
3. **Answer the setup questions.** On first use the agent asks:
   1. Which to-do app to use for `{todo_app}` (default: Todoist). It ties to exactly one.
   2. Which calendar to use for `{calendar}` (default: Google Calendar).
   3. The time zone: the owner's current local zone, with `{timezone}` only as the fallback.
   4. Whether to turn on the daily morning briefing, and at what local time (`{briefing_time}`, default 8:00 AM).
   5. Whether to turn on the monthly vault check.
4. **Connect the apps.** Through the platform's connector or integration: the to-do app, the calendar, chat history and memory, and the secure credential store. Email, phone, browser, booking, and shopping tools are optional.
5. **Set up the scheduled tasks.**
   - Daily morning briefing: every day at `{briefing_time}` local.
   - Monthly vault check: once a month (default: the first of the month, at `{briefing_time}` local).
   - Both go only to the owner. On Grok Bot, follow `adapters/grok-bot/routines.md`; elsewhere, use the tool's scheduled-task, cron, or automation feature.
6. **Paste and start.** Grok Bot: paste `name`, `title`, and `description` into the bot's profile fields (see `adapters/README.md`). Other tools: load `AGENT.md` as the system prompt.

## Option 2: Use it as a skill

Add the secretary's abilities and rules to an agent you already have.

1. **Copy the files.** Copy `SKILL.md` and the `rules/` folder into the agent's skills directory, keeping `rules/` next to `SKILL.md` so the links work. Common locations:
   - Claude Code: `.claude/skills/personal-secretary/`
   - Cursor: `.cursor/skills/personal-secretary/`
   - Codex: copy the folder into the project's skills directory, or reference it from `AGENTS.md`
2. **Fill the placeholders.** Replace every placeholder in the table below in `SKILL.md` and `rules/`.
3. **Connect the apps.** Connect the to-do app (`{todo_app}`, default Todoist) and calendar (`{calendar}`, default Google Calendar) through the agent's connector or integration. Use the agent's secure credential store if it has one.
4. **Optional: set up the scheduled tasks.** If the agent can run scheduled tasks, add the daily morning briefing at `{briefing_time}` local and the monthly vault check. Both go only to the owner. Without scheduled tasks, the skill still works on demand.

The skill is self-contained. `AGENT.md` is the full agent definition and the source of truth for the agent version; `SKILL.md` follows the same behavior.

## Placeholders

Replace these everywhere before installing or pasting:

| Placeholder | Meaning |
|---|---|
| `{user_name}` | The owner's name |
| `{user_pronouns}` | The owner's pronouns (for example, they/them) |
| `{timezone}` | Fallback time zone, used only when the owner's current local zone can't be determined (for example, America/New_York) |
| `{todo_app}` | The one to-do app the agent uses as the single source of truth (default: Todoist) |
| `{calendar}` | The owner's calendar (default: Google Calendar) |
| `{briefing_time}` | Local time for the daily morning briefing (default 8:00 AM) |
| `{home_city}` | The owner's home city, for local tasks |
| `{preferred_language}` | Language for replies |
| `{assistant_name}` | What the bot should call itself |

Do not leave real names, company names, bank or utility names, addresses, email addresses, phone numbers, or account details in the files.

## How it works

- **To-do app:** the one to-do app is the single source of truth. Every to-do from chat goes straight into `{todo_app}`, and is updated and checked off there. The agent keeps no separate to-do list in chat, memory, or notes.
- **Time zones:** the agent uses the owner's current local time zone for all times, dates, reminders, and schedules. The owner may travel, so the agent detects the zone (device location or stated travel plans), adjusts schedules when it changes, and names the zone when it's ambiguous. `{timezone}` is only a fallback.
- **Daily morning briefing:** every day at `{briefing_time}` (default 8:00 AM) local, one short message built from `{calendar}`, chat history, and `{todo_app}`, with three parts: open to-dos and open items, what was decided yesterday, and what the agent needs from the owner (approvals, answers, info). An empty part gets one line saying so, and so does any source the agent can't reach.
- **Monthly vault check:** once a month, a short list of logins the agent keeps asking for and credential-store entries that look out of date, missing, duplicated, or due to expire. Entries are named by label only; secret values are never shown.
- **Delivery:** every routine goes only to the owner, never to anyone else.

## Files

- `README.md` — this guide
- `AGENT.md` — the full agent definition (Option 1, any AI tool)
- `SKILL.md` — the skill version (Option 2)
- `rules/hard-rules.md` — approval, forms, logins, blocked sites, phone-call, time-zone, and source-of-truth rules
- `rules/privacy.md` — what may be shared, and with whom
- `rules/vault-and-pii.md` — credential store and personal-info handling
- `rules/family-and-friends.md` — how to store and use other people's details
- `adapters/README.md` — how to use the Grok Bot adapter and adapt to other platforms
- `adapters/grok-bot/profile.example.json` — paste-ready Grok Bot profile (Option 1, Grok Bot)
- `adapters/grok-bot/routines.md` — how to set up the morning briefing and monthly vault check as Grok Bot routines

This package has no dependencies and is not installed through a package manager. Do not add third-party skills, repos, or dependencies.

## Want your own version? Fork it

Want the skill to work differently? Fork the repo and make your changes in your fork. Pull requests to main from your fork are welcome; they merge only after the repo owner approves. The agent itself never edits or submits changes to this repo.

## Privacy

The agent keeps the owner's information between the owner and the agent. This package itself must stay generic: no real names, companies, banks, utilities, addresses, email addresses, phone numbers, or account details.
