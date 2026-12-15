---
name: cartalytix-test-connector
description: Use when writing adapter, normalization, login and sync tests for a Cartalytix store provider.
---

# Test one store without contacting it

| Layer | Follow in backend/tests | Assertions |
| --- | --- | --- |
| HTTP adapter | `test_mixit_adapter.py` | Use synthetic `httpx.MockTransport` or the provider's existing transport seam. Check pagination, IDs, response shape, timeouts, rate limits, expiry and sanitized errors. |
| Normalization | `test_albert_normalization.py` or the adapter suite | Compare exact Decimal totals, taxes or deposits where applicable, item quantities, discounts, currency, dates and stable identifiers. Distinguish pending orders from malformed data. |
| Login routes | `test_mixit_routes.py` | Exercise owner versus foreign connection, wrong provider, account replacement, encrypted credential persistence and absence of secrets in responses and diagnostics. |
| Sync | `test_lidl_sync.py`, `test_exclusion_sync.py` | Use a fake provider with actual enqueue and sync logic and an isolated database. Check stored rows, run status, recovery, idempotency and preserved user edits. |

Example — repeat the same external ID on overlapping pages, run sync twice and inspect both receipt and item counts. The same ID on a different connection must remain independent. Check the actual provider's policy for duplicate pages and changed payloads before asserting status.

Use `cartalytix-test` for service isolation. Run the relevant adapter, route and sync tests plus `tests/test_package_boundaries.py`. Never depend on live credentials, captured personal receipts, real email or SMS.
