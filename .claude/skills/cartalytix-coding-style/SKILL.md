---
name: cartalytix-coding-style
description: Use when writing, refactoring or reviewing Python or TypeScript code and tests in Cartalytix, including FastAPI routes and Vue scripts.
---

# Coding style

Use explicit imports and type annotations. Avoid wildcard imports. Match surrounding formatting and keep edits scoped.

## Python

- When adding missing annotations, run `uvx pyrefly infer <file>` on the target file. Review the diff against callers, correct inferred types and fill remaining gaps manually. Keep reviews read-only.
- Prefer `dict.get(key, fallback)` for optional keys. Preserve required-key validation and valid falsy values. For example, `data.get("quantity", 1)` preserves zero.
- For FastAPI parameters with a fixed set of values, reuse a matching enum or define one when appropriate. Keep free-form inputs open.
- Follow `cartalytix-test` for Ruff and ty checks.
