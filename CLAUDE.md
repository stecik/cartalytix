# Cartalytix

Self-hosted PWA for importing receipts from stores and tracking spending across accounts and currencies.

- `backend/` — FastAPI, SQLAlchemy, Alembic, PostgreSQL, Celery, Redis and MCP.
- `frontend/` — Vue 3, TypeScript, Vite, Vue Query and Vue I18n.
- `experiments/` — isolated connector prototypes.

## Project rules

- Ask about ambiguity and recommend an option. Stay within scope. Report unrelated slowdowns.
- Use `caveman ultra`. Keep replies to 1–2 short sentences. Link files by absolute path with `#L<number>`.
- Work on `develop` by default. Reserve `main` for stable releases.

## Project skills

Read the relevant skills before starting. Start code changes, fixes and test edits with `cartalytix-workflow` and follow its task table. For standalone tasks go directly to the relevant skill. Questions and read-only checks skip implementation planning. Use `olc-skills` and `olc-powers` where relevant.

Edit skills in `.claude/skills/`. Codex uses the same files via the `.agents/skills` symlink.

| Task | Skills |
| --- | --- |
| Implement changes or fix bugs | [cartalytix-workflow](./.claude/skills/cartalytix-workflow/SKILL.md), [cartalytix-fix-bug](./.claude/skills/cartalytix-fix-bug/SKILL.md) |
| Write or review Python and TypeScript | [cartalytix-coding-style](./.claude/skills/cartalytix-coding-style/SKILL.md) |
| Add a store or test a connector | [cartalytix-add-connector](./.claude/skills/cartalytix-add-connector/SKILL.md), [cartalytix-test-connector](./.claude/skills/cartalytix-test-connector/SKILL.md) |
| Change receipt totals, discounts or spending | [cartalytix-accounting](./.claude/skills/cartalytix-accounting/SKILL.md) |
| Change MCP tools or OAuth grants | [cartalytix-mcp](./.claude/skills/cartalytix-mcp/SKILL.md) |
| Migrate data or optimize queries | [cartalytix-migration](./.claude/skills/cartalytix-migration/SKILL.md), [cartalytix-query-performance](./.claude/skills/cartalytix-query-performance/SKILL.md) |
| Change the UI or verify it in a browser | [cartalytix-ui](./.claude/skills/cartalytix-ui/SKILL.md), [cartalytix-browser](./.claude/skills/cartalytix-browser/SKILL.md) |
| Write backend or frontend tests | [cartalytix-test-backend](./.claude/skills/cartalytix-test-backend/SKILL.md), [cartalytix-test-frontend](./.claude/skills/cartalytix-test-frontend/SKILL.md) |
| Run tests, lint, type checks or builds | [cartalytix-test](./.claude/skills/cartalytix-test/SKILL.md) |
| Review changes or check security | [cartalytix-review](./.claude/skills/cartalytix-review/SKILL.md), [cartalytix-security](./.claude/skills/cartalytix-security/SKILL.md) |
| Commit, rebase, push or release | [cartalytix-commit](./.claude/skills/cartalytix-commit/SKILL.md), [cartalytix-release](./.claude/skills/cartalytix-release/SKILL.md) |
| Create, improve or test a skill | [cartalytix-write-skill](./.claude/skills/cartalytix-write-skill/SKILL.md) |
