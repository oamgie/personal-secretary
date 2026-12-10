# Adapters

The adapters in this folder are optional. They are not required to use the skill.

## grok-bot

`adapters/grok-bot/` is a paste-ready Grok Bot profile. It keeps the Grok terms (vault, secure in-chat form, and built-in skill names) used on that platform.

To use it:

1. Copy `profile.example.json`. It is the only Grok Bot instructions file: its `description` holds the full bot instructions.
2. Replace every placeholder in `name` and `description`: `{user_name}`, `{user_pronouns}`, `{timezone}` (fallback time zone only), `{todo_app}` (default Todoist), `{calendar}` (default Google Calendar), `{briefing_time}` (default 8:00 AM), `{home_city}`, `{preferred_language}`, and `{assistant_name}`. Ask the user which to-do app and calendar they prefer.
3. Paste `name`, `title`, and `description` into the bot's profile fields.
4. Connect the chosen to-do app and calendar connectors (for the defaults, the Todoist and Google Calendar connectors). If the user picks another app, use the built-in `add-connector` skill to find and connect it.
5. To turn on the daily morning briefing and the monthly vault check, follow `routines.md`. It sets them up as Grok Bot routines (one daily, one monthly) that deliver only to the user's own chat.

## Other platforms

To run it as a standalone agent on another platform, use `AGENT.md` as the system prompt. To add it as a skill, put `SKILL.md` plus `rules/` in that platform's skills folder. Common conventions: `.claude/skills/personal-secretary/` or `.cursor/skills/personal-secretary/`, or reference it from `AGENTS.md` for Codex. Fill the placeholders, and map the credential store, secure input, to-do app, calendar, email, phone, and scheduled-task capabilities to what that platform offers. Run the daily morning briefing and the monthly vault check with the platform's scheduled-task, cron, or automation feature.

Do not add third-party skills, repos, or tools without the user's explicit approval.
