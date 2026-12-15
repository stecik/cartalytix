---
name: cartalytix-test
description: Use when selecting or running Cartalytix tests, lint, type checks and builds, including CI parity checks.
---

# Match verification to the diff

Read `.github/workflows/ci.yml` for current commands and changed-path rules. Include new files. Check both sides for API contracts, shared changes and uncertain impact. For a test-only request respect its scope.

| Directory | Focused example | Full checks in that directory |
| --- | --- | --- |
| backend | `uv run --no-sync pytest tests/test_receipt_detail.py -q` | `uv run --no-sync ruff check .`, `uv run --no-sync ruff format --check .`, `uv run --no-sync ty check`, `uv run --no-sync pytest` |
| frontend | `npm run test -- src/ConnectionsView.test.ts` | `npm run lint`, `npm run typecheck`, `npm run test`, `npm run build` |

- If dependencies need setup, match CI in the respective directory. Backend uses Python 3.15 and `uv sync --locked --all-groups --extra browser`. Frontend uses Node 24 and `npm ci` in a clean environment. Do not refresh lockfiles to run tests.
- Check isolation **before** pytest. `test_api.py` prefers DATABASE_URL while `test_lidl_sync.py` prefers CARTALYTIX_TEST_DATABASE_URL. In the test process use just one or set both to the same isolated PostgreSQL database ending in _test with CARTALYTIX_ENVIRONMENT=test. Both unset selects SQLite for these fixtures. `test_redis.py` prefers REDIS_URL over CARTALYTIX_TEST_REDIS_URL. Use only isolated Redis or unset both for a reported skip. Never use live services. CI covers PostgreSQL and Redis. Flag local coverage gaps.
- Run the focused case first. For implementation verify each affected suite after the change. Read each exit status, failures and skips. Separate new regressions, pre-existing failures and missing infrastructure. Never infer a full pass from a targeted run or a build.
