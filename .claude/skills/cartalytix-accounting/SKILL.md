---
name: cartalytix-accounting
description: Use when changing receipt totals, included quantities, discounts, exclusions or spending aggregates in Cartalytix.
---

# Preserve receipt and spending semantics

Trace the affected field from normalization or manual entry through `backend/src/cartalytix/accounting.py` to route, MCP export and UI as applicable. Preserve original prices and totals. Use the shared item and receipt calculations for spending. Keep Decimal precision and currency partitions through grouping, pagination and display. Never combine currencies.

- Scope source rows by authenticated owner and relevant receipt IDs. Check join cardinality before summing. Product exclusions match owner, item name and currency. Check receipt and line exclusions and partial included quantity.
- Keep original basket weights for discount and residual allocations. Reuse cumulative rounding, linked discounts and deposits. Excluding one line must not transfer its discount to another. Check empty receipts separately.
- Example — two equal CZK 50 lines share a CZK 10 receipt discount. Exclude one line and count half the quantity of the other. Expect CZK 22.50 included, source total CZK 90.00. An EUR receipt stays separate.
- Extend `backend/tests/test_accounting.py` with exact expected amounts, then test affected detail, list, stats and MCP consumers. Check rounding at cent boundaries, re-inclusion and resync where applicable. Compare query counts when data volume grows.
