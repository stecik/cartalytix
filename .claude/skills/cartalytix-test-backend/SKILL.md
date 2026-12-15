---
name: cartalytix-test-backend
description: Use when writing pytest unit, FastAPI route or database integration tests for Cartalytix.
---

# Choose the narrowest observable boundary

| Behavior | Test and evidence |
| --- | --- |
| Pure parsing, calculations, validation | Parametrize typed synthetic inputs, edge values and specific failures. Compare exact Decimal results and normalized fields. |
| Route contract | Follow `backend/tests/test_receipt_detail.py`. Explicitly re-export `client as client` and `engine as engine` from `test_api` as needed. Call `login(client)` for the owner. Check status, body, privacy and validation. |
| Mutating route | Follow `test_mixit_routes.py` for `authorized` and `HEADERS` from `test_lidl_routes`. Use the fixture's temporary key. Exercise valid and rejected requests. Reopen a Session to verify persisted effects or lack thereof. |
| Persistence or transactions | Use real SQLAlchemy and isolated fixtures. Test commit, rollback and duplicate delivery where relevant. Check PostgreSQL-specific behavior on isolated PostgreSQL. |

Mock external boundaries only. Before pytest apply `cartalytix-test` isolation rules. Verify the new test fails for the requested behavior before changing implementation. For existing behavior, demonstrate what regression it would catch.

Example — for a receipt detail change, request a seeded foreign receipt and expect 404, then a known owned receipt and expect its exact fields. Two 404s cannot establish ownership filtering. For lists measure statements across different page sizes.
