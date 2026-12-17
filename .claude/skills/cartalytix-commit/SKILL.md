---
name: cartalytix-commit
description: Use when drafting Cartalytix commit messages, organizing commits, rebasing or pushing changes.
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

For a message request return text only. If asked to commit, inspect the exact staged patch, exclude unrelated work without disturbing its staging, run `git diff --cached --check`, respect hooks and verify `git show --stat -1`.

## Keep history clean

- Check the upstream and publication status before rewriting history. Limit rewrites to this task's unpushed commits. If a fix targets a published commit or its status is uncertain, make a follow-up commit.
- Prefer `git commit --amend --no-edit` for a correction to the latest unpushed commit. For an earlier unpushed commit, prefer `git commit --fixup=<sha>` followed by `git rebase -i --autosquash <sha>^` to fold it into its target. Keep independent changes separate.
- When integrating upstream changes, prefer rebasing local commits onto the fetched upstream when safe. Verify the resulting history and rerun affected checks. Never rewrite shared history or force-push without explicit authorization.
- Push only when requested. Review the outgoing range and push all intended commits together in one branch push unless told otherwise. This avoids redundant CI runs. Verify the remote tip matches the intended commit. Tags require separate authorization.
