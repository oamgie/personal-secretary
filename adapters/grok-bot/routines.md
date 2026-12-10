# Routines on Grok Bot

This sets up the two routines described in `AGENT.md` (and `SKILL.md`) as Grok Bot routines: the daily morning briefing and the monthly vault check. Both deliver only to the user's own chat.

## Daily morning briefing

One short message, every day at {briefing_time} (default 8:00 AM) in the user's current local time (the user can change the time), built from three sources: {calendar} (default Google Calendar, through its connector), the bot's chat history, and {todo_app} (default Todoist, through its connector). It has three parts:

1. **Open items**: open to-dos from {todo_app}, today's events from {calendar}, and anything still in progress.
2. **Decided yesterday**: what the user decided or approved yesterday.
3. **Needed from you**: approvals, answers, or info the bot needs from the user.

If a part is empty, say so in one line. If a source can't be reached (for example, a connector needs to be signed in again), say so in one line and build the briefing from the rest. Never include vault details.

## Monthly vault check

Once a month (default: the first of the month, at {briefing_time} local), review the vault entries the bot relies on. Send the user a short list of logins the bot keeps asking for, plus entries that look out of date, missing, duplicated, or due to expire (such as a card nearing its expiry date). Refer to entries by label only and never reveal secret values. If the vault can't be reached, say so in one line.

## Setup

1. Ask the user whether they want each routine and, for the briefing, at what time. Default to 8:00 AM local.
2. Make sure the {todo_app} and {calendar} connectors are connected (the Todoist and Google Calendar connectors for the defaults).
3. Load the built-in `routines` skill, then create one routine on a daily schedule for the briefing and one on a monthly schedule for the vault check.
4. Set each routine to deliver to the user's own chat only. Never deliver it to another bot, a chief of staff, a group chat, or any outside channel.
5. Tell the user in one line which routines are on, when they run, and in which time zone.

## Time zone

Schedule the routines in the user's current local time zone, not a fixed one. When the user travels and the zone changes (device location or stated travel plans), update the routines so they still run at the chosen local time, and tell the user in one line. Name the zone whenever it could be ambiguous. Use {timezone} only as the fallback when the current zone can't be determined.

## Changing or stopping them

If the user asks to change the time or stop a routine, update or delete it and confirm in one line.
