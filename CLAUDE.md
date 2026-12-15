# Cartalytix

Self-hosted PWA for importing receipts from stores and tracking spending across accounts and currencies.

- `backend/` — FastAPI, SQLAlchemy, Alembic, PostgreSQL, Celery, Redis and MCP.
- `frontend/` — Vue 3, TypeScript, Vite, Vue Query and Vue I18n.
- `experiments/` — isolated connector prototypes.

## Skills

Read the relevant [project skills](.claude/skills/) before starting. Codex uses the same files via `.agents/skills`.

- Code changes, fixes and test edits start with [cartalytix-workflow](.claude/skills/cartalytix-workflow/SKILL.md). Follow its task table.
- For standalone tasks, go directly to `cartalytix-review`, `cartalytix-test`, `cartalytix-security`, `cartalytix-write-skill`, `cartalytix-commit` or `cartalytix-release` as applicable.
- Questions and read-only checks skip implementation planning. Use `olc-skills` and `olc-powers` where relevant.

## Project rules

- Ask about ambiguity and recommend an option. Stay within scope. Report unrelated slowdowns.
- Use `caveman ultra`. Keep replies to 1–2 short sentences. Link files by absolute path with `#L<number>`.
