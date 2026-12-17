---
name: cartalytix-commit
description: Use when choosing a Cartalytix branch, drafting commit messages, organizing commits, rebasing or pushing changes.
---

# Git workflow

Work directly on `develop` by default. Reserve `main` for stable releases via `cartalytix-release`. Open a pull request only when explicitly requested or required by project rules. Check branch, upstream and worktree before switching. Preserve unrelated edits and staging. For advice or a message request return text only.

## Commit one logical change

Inspect `git status -sb`, `git diff`, `git diff --cached` and relevant new files. Keep a fix and its regression test together. Stage only intended paths or hunks. Review the staged patch, run `git diff --cached --check` and relevant tests, respect hooks and verify `git show --stat -1` and remaining status.

Use `type(scope): imperative summary` in English. Use a lowercase type, one mandatory short lowercase scope and a specific lowercase verb. Aim for 50 characters, maximum 72. Avoid trailing periods and generated attribution.

| Intent | Example |
| --- | --- |
| New capability | `feat(albert): add SMS receipt connector` |
| Defect | `fix(mixit): deduplicate imported receipts` |
| Security | `sec(auth): redact tokens from logs` |
| Faster, same result | `perf(receipts): batch discount lookups` |
| Tests alone | `test(auth): cover expired sessions` |
| Release | `chore(release): prepare vX.Y.Z` |

Other types are `refactor`, `docs`, `ci`, `build`, `chore`, `style` and `revert`. Add a blank line and a short body for non-obvious rationale, security fixes, migrations or reversions. Mark breaking changes with `!` before the colon and explain migration in a `BREAKING CHANGE:` footer. Use only verified issue references.

## Synchronize and publish

- Before integrating or pushing, verify the remote, fetch the target refs and inspect `git log --left-right --oneline <remote>/<branch>...HEAD`. For a first push verify the destination is absent and compare against the agreed base. Fast-forward when possible. Prefer rebasing private commits onto the updated base over a merge commit.
- Check upstream and publication status before rewriting only your own unpushed commits for this task. Leave older history alone. Use a follow-up commit for published or uncertain history. For a correction to the latest commit use `git commit --amend --no-edit`. For an earlier one use `git commit --fixup=<sha>` then `git rebase -i --autosquash <base>`. Choose a base before the target, verify the whole range qualifies before rebasing and recheck history, diff and tests afterward.
- Push only when requested. Review the entire outgoing range for unrelated commits. Unless told otherwise, finish all intended commits and checks locally and push the batch once to avoid redundant CI runs. Verify the remote SHA afterward. Releases, tags and deployments require separate authorization.
- On rejection fetch and reassess. Respect branch protection. Never use plain `--force`. Each forced update requires explicit user approval for that attempt, remote, branch, expected old SHA and replacement SHA. Only then use `git push --force-with-lease=refs/heads/<branch>:<expected-sha> <remote> HEAD:refs/heads/<branch>`. If the lease fails, stop, review the new tip and obtain fresh approval before any retry.
