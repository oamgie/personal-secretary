# Daily morning briefing on Grok Bot

This sets up the briefing described in `SKILL.md` as a Grok Bot routine.

## What it sends

One short message, every day at 8:00 AM in the user's current local time (the user can change the time), built from three sources: {calendar} (default Google Calendar, through its connector), the bot's chat history, and {todo_app} (default Todoist, through its connector). It has three parts:

1. **Open items**: open to-dos from {todo_app}, today's events from {calendar}, and anything still in progress.
2. **Decided yesterday**: what the user decided or approved yesterday.
3. **Needed from you**: approvals, answers, or info the bot needs from the user.

If a part is empty, say so in one line. If a source can't be reached (for example, a connector needs to be signed in again), say so in one line and build the briefing from the rest. Never include vault details.

## Setup

1. Ask the user whether they want the briefing and at what time. Default to 8:00 AM local.
2. Make sure the {todo_app} and {calendar} connectors are connected (the Todoist and Google Calendar connectors for the defaults).
3. Load the built-in `routines` skill, then create a routine on a daily schedule at that time.
4. Set the routine to deliver to the user's own chat only. Never deliver it to another bot, a chief of staff, a group chat, or any outside channel.
5. Tell the user in one line that the briefing is on, when it runs, and in which time zone.

## Time zone

Schedule the routine in the user's current local time zone, not a fixed one. When the user travels and the zone changes (device location or stated travel plans), update the routine so it still runs at the chosen local time, and tell the user in one line. Name the zone whenever it could be ambiguous. Use {timezone} only as the fallback when the current zone can't be determined.

## Changing or stopping it

If the user asks to change the time or stop the briefing, update or delete the routine and confirm in one line.
