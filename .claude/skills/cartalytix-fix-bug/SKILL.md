---
name: cartalytix-fix-bug
description: Use when fixing a Cartalytix bug, regression, failing test or inconsistent API, sync or UI behavior.
---

# Reproduce before repairing

Use within `cartalytix-workflow` for implementation. A diagnosis-only request remains read-only.

1. Establish expected and observed behavior, minimal input and first divergent step. Trace the data across the affected boundaries. Check the actual environment, recent diff, owner, currency, dates and cache state where relevant. Sanitize reproductions.
2. Write a deterministic regression test at the narrowest boundary that exposes the failure. Run it against the original code. Require the expected failure and a nearby valid control. A setup error or an already-green test needs investigation. If the defect cannot be reproduced, state the missing evidence before making a speculative change.
3. Correct the root cause with the smallest scoped change. Keep the failing assertion intact. Preserve neighboring behavior and avoid unrelated rewrites. If only a workaround is possible, disclose the limitation.
4. Rerun the same case, related cases and affected suites. Return to independent review. Repeat for any new defect. Never declare a fix solely from a manual retry.

Example — duplicate imports may come from unstable external IDs or overlapping pages. Reproduce the actual failing sequence using synthetic provider data. Assert both the final counts and that distinct orders survive. Avoid masking duplicates in the view.
