---
name: cartalytix-review
description: Use when performing an independent Cartalytix code review or reviewing a diff, pull request or implementation against its spec.
---

# Independent review

The reviewer is read-only. Work from the request, spec, intended base and actual changes, including staged, unstaged and relevant new files. Inspect callers and tests. Distinguish introduced defects from pre-existing issues. Do not start a development workflow or delegate another review as the reviewer.

| Check | Evidence to seek |
| --- | --- |
| Correct behavior | Trace a real input to the observable output. Verify invariants, negative cases, empty data, partial failures, retries, concurrent actions, migration compatibility and regression coverage. |
| Complexity and speed | Assess scaling, overfetch, repeated serialization, unnecessary abstractions and duplicate work. Apply `cartalytix-query-performance` to DB changes. Check for N+1 including lazy relationships and UI fan-out. |
| Security | Trace ownership and scope enforcement, input validation, sensitive output, secret handling, logs and errors. Apply `cartalytix-security` to affected controls. |
| UI | Apply `cartalytix-ui`. Compare with existing components and variants. Require semantic roles in colors.css, consistent themes, translations, keyboard and pending/error states. |

Report actionable findings in severity order with file and line, triggering input, effect and the smallest correction or missing test. Separate uncertainties and unrelated slowdowns. Skip speculative polish. If clean, state what was checked and any missing evidence.

Example — a new receipt list may pass its single-owner happy path. Verify a foreign account is excluded, added joins preserve sums and statement counts remain bounded as the page fills. A green suite alone cannot answer those questions.
