---
name: cartalytix-migration
description: Use when changing Cartalytix SQLAlchemy models, schema constraints, indexes, data backfills or Alembic revisions.
---

# Test the upgrade path

1. From backend inspect `src/cartalytix/models.py`, `alembic/env.py`, adjacent revisions and `uv run --no-sync alembic heads`. Use the real current head as down_revision. Avoid rewriting shipped migrations or guessing revision numbers.
2. Write an isolated upgrade test with representative pre-change rows. Follow `tests/test_accounts_and_tasks.py` and its migration_config helper. Assert preserved data, constraints, indexes and ownership. A fresh metadata.create_all skips the migrations.
3. Keep the model and revision consistent. Review generated operations manually. For example, adding a required field to populated receipts needs a valid backfill before enforcing non-null. Prefer set-based work. Assess lock duration, SQLite compatibility, defaults and reversibility. Flag data loss.
4. Run `uv run --no-sync pytest tests/test_accounts_and_tasks.py -k migration` and the new case. Verify fresh install, upgrade from previous head, safe downgrade and re-upgrade, one head and metadata parity. Built-in migration tests use temporary SQLite even with PostgreSQL configured. Verify production-specific operations separately on disposable PostgreSQL.
5. Check the actual Alembic URL before DB commands. The pytest database guards do not protect Alembic. Never run downgrade, reset or experimental migrations on shared data. Report untested dialects.
