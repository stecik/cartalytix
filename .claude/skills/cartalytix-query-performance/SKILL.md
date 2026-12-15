---
name: cartalytix-query-performance
description: Use when optimizing or reviewing SQLAlchemy queries, N+1 behavior, slow lists, aggregates or repeated API calls in Cartalytix.
---

# Measure the complete operation

Trace route or job through serialization and UI consumption. Identify the owner filter, page size, joins and repeated DB or HTTP calls. Check repeated work in loops and hidden lazy loads. A single query may still scan or multiply far too many rows.

| Symptom | Check or change |
| --- | --- |
| Per-row lookup | Batch IDs, use a projection or `selectinload` for mapped collections. Consider `joinedload` for mapped scalar relations. Check actual mappings first. |
| Incorrect or slow totals | Restrict by owner and relevant IDs early, aggregate before joining independent collections, preserve currencies, exclusions and stable pagination. |
| Expensive sort or filter | Inspect plans against representative isolated data. Match composite indexes to predicates and ordering. Count rows read and transferred. |
| Repeated UI requests | Inspect Vue Query keys, invalidation and list-to-detail fan-out. Reuse an existing response when sufficient. |

Use full table names, no SQL aliases. Avoid loading entire collections for a count. Keep network waits outside DB transactions.

Example — follow `backend/tests/test_overview_stats.py::test_stats_query_count_is_bounded`. Seed one then many visible records plus foreign data. Capture `before_cursor_execute` only around equivalent requests with fresh sessions and comparable cache state. Detach in `finally`. Assert both returned data and a justified bound, accounting for batch sizes. Compare plans on isolated PostgreSQL when planner behavior matters. Report observed counts and unrelated slowdowns separately. Never invent measurements.
