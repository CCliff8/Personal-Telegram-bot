# Personal Agent

Personal Telegram bot (productivity assistant) that runs on Railway and uses Claude Haiku and Google Calendar/Gmail.

## Layout
- `src/personal_agent_from_scratch/`: bot code; one file per command in `skills/`
- `AGENT.md`: architecture reference (read it before changing code)
- `memory.example.md`: template for the private `memory.md`

## Run
- Python 3.11+ with `uv`: `uv sync`, then see `README.md` for environment variables

## Rules
- Never read out, print or commit `.env`, `credentials.json`, `token.json` or `memory.md`

See `README.md` for details.
