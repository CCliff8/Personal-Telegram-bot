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

## Sessions
- At start, read `STATE.md`.
- After each significant task, and on `end-sesh`, rewrite `STATE.md`: the whole current state, not a log.
- For a non-trivial feature, write a spec first (`write-feature-spec`, saved in `specs/`) and code only after approval.
- If an idea is approved but not built now, add it to `BACKLOG.md` (template in `myskills/templates/`). Before building a backlog item, check its status, the commits (`git log --grep <ID>`) and the code. When done, set it to `fatta` and put the ID in the commit message.

## Checks
Run before saying a task is done: `python3 -c "import ast,pathlib;[ast.parse(p.read_text()) for p in pathlib.Path('src').rglob('*.py')]"` (syntax only, no tests); lint: `ruff check --no-cache --select F,E9 src`. Lint errors already there on 2026-12-30: 1 (fix only if asked).

## Safety
- Never force-push.
- Never delete anything outside this project.
- Never commit or print secrets (`.env`, tokens, credential files, personal data).
