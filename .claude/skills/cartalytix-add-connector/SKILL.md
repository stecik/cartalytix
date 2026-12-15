---
name: cartalytix-add-connector
description: Use when adding a store receipt provider or onboarding a new shop to an existing Cartalytix connector family.
---

# Connect a store end to end

Use supplied evidence and confirm gaps in the authorized API contract, account identity, sign-in lifecycle, pagination and sanitized example orders. Ask for missing provider-specific facts. Check whether an existing family such as Shoptet already fits. Trace the closest sibling with `rg -in 'mixit' backend/src backend/tests frontend/src`. Keep experiments out of production imports.

**Existing family** — for compatible Shoptet stores trace `rg -in 'fermato|nejkafe|shoptet' backend/src backend/tests frontend/src`. Reuse existing parser coverage. After testing shop-specific differences in step 1 extend the fixed SHOPS map, ProviderCode and ShoptetShop, main and sync registries, and check the provider allowlist in diagnostics.py. Reuse the adapter, encrypted sign-in in shoptet_routes.py and shared form. Skip steps 2–4. In step 5 check SHOPTET_SHOPS, providerNames and addTitles. Test host mapping and cross-shop denial.

1. Define adapter, login, repeated sync and UI acceptance tests with `cartalytix-test-connector` before implementation. Use fake transport, no live logins.
2. In `backend/src/cartalytix/providers/<code>/` follow `providers/common.py` and the `sync.py` protocols. Implement page, detail and close, timeouts, safe error classification, heartbeat and credential rotation as applicable. Preserve source evidence through the existing raw document pipeline. Normalize money exactly, currency, dates, lines and discounts. Give the parser a version. Reject mismatched detail IDs. Return None only for genuinely pending orders.
3. Register `sync.py` PROVIDERS with ProviderSpec keys matching actual list, total, ID and detail shape. Reuse shared locks, scheduler and persistence. Verify duplicate imports, partial failures and user edits.
4. Add `schemas.py` ProviderCode and input models, `main.py` PROVIDERS and router registration. Mirror `mixit_routes.py` for ownership, releasing the read transaction before network waits, limiter, connection_lock, account_guard, TokenCipher and persist_credentials. Prefer revocable tokens. Preserve only required credentials encrypted under the agreed provider contract. Never log or expose secrets. Check configured and unavailable states.
5. In `frontend/src` use `cartalytix-ui`. Check `views/ConnectionsView.vue`, `components/ConnectionAccount.vue`, existing login forms, `names.ts`, `providerLogos.ts` and `i18n.ts`. Reuse matching forms. Verify connect, reconnect, failure and sync.
6. Run both affected suites and package boundary checks. Report what synthetic data proved and any outstanding live compatibility limits.
