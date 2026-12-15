---
name: cartalytix-write-skill
description: Use when creating, improving or testing a reusable Cartalytix project skill for Claude or Codex.
---

# Test the skill on a task

1. Search `.claude/skills` for overlap. Choose one realistic request, a nearby request that should skip this skill and observable pass criteria. Check local paths and commands. Write or edit only `.claude/skills/<name>/SKILL.md`. Use lowercase hyphenated names and YAML fields `name` (same as folder) and `description` (specific “Use when …” trigger). Verify the same file through `.agents/skills`. Never maintain two copies.
2. Start a **fresh subagent** without author history. Give it the skill path, realistic task, minimal inputs and boundaries. Ask for the actual result and evidence. Withhold your rubric, expected answer and previous findings. Use synthetic data, an isolated scratch area or an in-chat artifact for simulations. No live accounts or unrelated workspace edits. A tester applies the skill once, never recursively launches testers of the same skill.
3. Evaluate the result yourself against the rubric and current repo. Check the near miss against the trigger, then verify frontmatter, references and commands. A valid file alone cannot prove behavior.
4. Correct specific gaps at their source. Keep working guidance short. Distinguish tool failures from instruction failures.
5. After **each correction**, repeat from step 2 with a new agent on the failing case. Stop when no actionable gaps remain. If delegation or evidence is unavailable, report the exact unverified part. Never claim an independent pass from a self-check.

Example for an i18n skill — ask the tester to check a synthetic dialog with mismatched placeholders. Require evidence for each finding and a clean control. A request to change only dialog spacing should skip that skill. No app spec or plan for skill-only work.
