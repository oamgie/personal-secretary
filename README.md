# Personal Secretary

A generic, reusable agent skill for life admin. It covers calendar and reminders, bills, refunds and disputes, home admin, rides, food, shopping, returns, subscriptions, travel, phone calls, to-do tracking in one to-do app (default Todoist), a calendar (default Google Calendar), and a daily morning briefing.

Fill in the placeholders yourself; never commit personal details back to this package.

## Files

- `README.md` — this guide
- `SKILL.md` — the operating skill (frontmatter plus full recipe)
- `rules/hard-rules.md` — approval, forms, logins, blocked sites, and phone-call rules
- `rules/privacy.md` — what may be shared, and with whom
- `rules/vault-and-pii.md` — credential store and personal-info handling
- `rules/family-and-friends.md` — how to store and use other people's details
- `adapters/README.md` — how to use the optional adapters
- `adapters/grok-bot/profile.example.json` — optional, paste-ready profile for that platform (`name`, `title`, `description`); `description` holds the full instructions
- `adapters/grok-bot/morning-briefing.md` — optional, how to set up the daily morning briefing on that platform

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

## Setup questions

On first use the agent asks the owner:

1. Which to-do app to use for `{todo_app}` (default: Todoist). The agent ties to exactly one.
2. Which calendar to use for `{calendar}` (default: Google Calendar).
3. Whether to turn on the daily morning briefing, and at what local time (`{briefing_time}`, default 8:00 AM).

It then connects the to-do app and calendar through whatever the platform offers (a connector, integration, or API).

## To-do app

The to-do app is the single source of truth. Every to-do from chat goes straight into `{todo_app}`, and is updated and checked off there. The agent keeps no separate to-do list in chat, memory, or notes.

## Time zones

The skill uses the owner's current local time zone for all times, dates, reminders, and schedules. The owner may travel, so the agent detects the zone (device location or stated travel plans), adjusts schedules when it changes, and names the zone when it's ambiguous. `{timezone}` is only a fallback.

## Daily morning briefing

Every day at `{briefing_time}` (default 8:00 AM) in the owner's current local time, the agent sends the owner one short message, built from `{calendar}`, chat history, and `{todo_app}`, with three parts: open to-dos and open items, what was decided yesterday, and what the agent needs from the owner (approvals, answers, info). An empty part gets one line saying so, and so does any source the agent can't reach. The briefing goes only to the owner, never to anyone else.

It runs as a scheduled task. Set one up on your platform with its scheduled-task, cron, or automation feature, daily at `{briefing_time}` local, and move it when the owner's time zone changes. See `SKILL.md` for the full behavior and `adapters/grok-bot/morning-briefing.md` for one platform's setup.

## Install the skill

This package has no dependencies and is not installed through a package manager. Copy this folder into the agent's skills directory, keeping `rules/` next to `SKILL.md` so the relative links work. Then replace every placeholder with the owner's values.

Common locations:

- Claude Code: `.claude/skills/personal-secretary/`
- Cursor: `.cursor/skills/personal-secretary/`
- Codex: copy the folder into the project's skills directory, or reference it from `AGENTS.md`

Do not add third-party skills, repos, or dependencies.

## Adapters

The `adapters/` folder is optional. It holds a paste-ready profile and a morning-briefing setup for one platform. See `adapters/README.md` for how to use it and how to adapt the skill to other platforms.

## Want your own version? Fork it

Want the skill to work differently? Fork the repo and make your changes in your fork. Pull requests to main from your fork are welcome; they merge only after the repo owner approves. The agent itself never edits or submits changes to this repo.

## Privacy

The skill tells the agent to keep the owner's information between the owner and the agent. This package itself must stay generic: no real names, companies, banks, utilities, addresses, email addresses, phone numbers, or account details.
