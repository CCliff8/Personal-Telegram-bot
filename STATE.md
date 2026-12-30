# Project state
Last updated: 2026-12-30, Claude (built from README, git history and journal, not from past chats)

## What it is
Telegram bot (Python, Claude Haiku, Gmail and Calendar) hosted on Railway. Architecture in `AGENT.md`.

## Decisions (and why)
- Everything is on demand, no scheduled messages.
- Data persists to a private GitHub repo across Railway restarts.

## Done and working
- Commands: /brief, /reflect, /linkedin, /testme, /remind, /chat, /notes, /calendar, /done.

## In progress / known problems
- Stalled: last code change 2026-10-08.
- No tests.
- Whether the Railway deployment is still running has not been checked.

## Next step
Owner to decide: resume it or archive it.
