---
name: cartalytix-workflow
description: Use when implementing Cartalytix code changes, including features, bug fixes, refactors and test-only edits. Skip standalone reviews, questions and skill authoring.
---

# One workflow per change

The implementing agent owns this loop. Reviewers, testers and delegated subtasks stay within their assignments. Do not start nested workflows.

1. **Load skills.** Read project rules and relevant SKILL.md files under `.claude/skills` (same files via `.agents/skills`). Use the table below. Load `cartalytix-test` and `cartalytix-review` for all implementations. Resolve material ambiguity with a recommendation.
2. **Specify.** Create `docs/specs/<task>.md` in the repository. Record user outcome, boundaries, acceptance cases and risks. Choose a unique task name. Do not overwrite another task.
3. **Plan.** Create `docs/plans/<task>.md` with expected touchpoints, ordered changes, tests, verification and review. Keep both documents short.
4. **Investigate.** Trace relevant code, consumers, existing components, fixtures and data flow. Check assumptions and update the two files if evidence changes the plan.
5. **Write tests.** For behavior changes run the regression or acceptance test and observe the expected failure. Fix setup errors first. For test-only work or behavior-preserving refactors, prove sensitivity with a negative control or characterization case. Keep production unchanged for test-only requests.
6. **Implement** the smallest scoped change. Respect localization, ownership and query bounds.
7. **Verify.** Run the focused case and affected suites, lint, types and builds. Diagnose failures, add missing regression coverage and return to 6. Record blockers honestly.
8. **Independent review.** Start a fresh read-only subagent using `cartalytix-review`. Give the request, spec, plan, exact diff scope including untracked files and check results. Require findings supported by evidence. If unavailable, report the missing review and retain plans.
9. **Resolve.** Verify findings. For confirmed defects add a regression case, return to 6, retest and obtain fresh review. For a clean review proceed to 10. Separate unrelated issues without expanding scope.
10. **Browser when needed.** Use `cartalytix-browser` with Chrome or the integrated browser for layout, interaction or integration risk. Reproduce any defect at step 5 and repeat through browser verification.
11. **Report** in one or two short chat sentences. State result, checks and outstanding defects, gaps or unrelated slowdowns.
12. **Clean up** only after successful verification and independent review. Remove exactly the two task files created in steps 2 and 3. Preserve unrelated documents and retain both files on incomplete work. If cleanup fails, disclose it before finishing.

| Task | Additional skills (prefix each with `cartalytix-`) |
| --- | --- |
| Python or TypeScript code and tests, including Vue scripts | coding-style |
| Bug or regression | fix-bug |
| Python unit, API or integration tests | test-backend |
| Store provider, sign-in or sync | add-connector for new providers, test-connector |
| Vue or interaction | ui, test-frontend, browser when needed |
| Persistence or query scale | migration for schema changes, query-performance |
| Spending, exclusions or MCP | accounting, mcp as applicable |
| Vulnerability checks or sensitive controls | security |
| Commit or release requested | commit, release as applicable |

Example — a UI retry bug needs a failing interaction test, the smallest fix, affected checks, independent review and a rendered retry check. A standalone diff review goes straight to `cartalytix-review` without creating documents.
