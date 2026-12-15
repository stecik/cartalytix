---
name: cartalytix-commit
description: Use when drafting a Cartalytix Git commit message, splitting commits or committing a scoped change.
---

# Follow recent Cartalytix history

Read the intended diff, including staged changes (`git diff --cached`), and `git status --short`. Write one English Conventional Commit per logical change. Keep the fix and its regression test together.

`type(scope): imperative summary` — lowercase type, optional short stable scope (provider, auth, receipts, ui, deps), lowercase verb, no trailing period. Aim for 50 characters, maximum 72. Avoid vague titles and generated attribution.

| Intent | Example |
| --- | --- |
| New capability | `feat(albert): add SMS receipt connector` |
| Defect | `fix(mixit): deduplicate imported receipts` |
| Faster, same result | `perf(receipts): batch discount lookups` |
| Tests alone | `test(auth): cover expired sessions` |
| Release | `chore: release 1.8.0` |

Use `refactor` for restructuring, `docs` for documentation, `ci` for workflows, `build` for tooling, `chore` for other maintenance. Add a blank line and a short body for non-obvious rationale, security fixes, migrations or reversions. Mark breaking changes with `!` and explain migration in a `BREAKING CHANGE:` footer. Use only verified issue references.

For a message request return text only. If asked to commit, inspect the exact staged patch, exclude unrelated work without disturbing its staging, run `git diff --cached --check`, respect hooks and verify `git show --stat -1`. No implicit amend, tag or push.
