---
name: cartalytix-mcp
description: Use when adding or changing tools, OAuth grants, consent or tool permissions in the Cartalytix MCP server.
---

# Keep tool behavior and permissions aligned

- Inspect `backend/src/cartalytix/mcp_server.py` and `oauth.py` with `backend/tests/test_mcp.py`. Check for an existing tool first. Reuse typed application logic and the authenticated owner. Never accept caller-selected owner identity.
- Trace each tool through registration, annotations, advertised security schemes, TOOL_SCOPES, challenge handling and runtime scope enforcement. Keep mandatory read and any additional grant consistent. Even some non-mutating tools require an extra scope. Match destructive and idempotent hints to real behavior.
- Example — for exclusion changes follow `set_receipt_exclusion`, EXCLUSIONS_WRITE_SCOPE and the shared actor/change path. Preserve history and undo. A declared OAuth scope alone does not enforce authorization.
- When adding a grant, update discovery, validation, consent, revocation and `frontend/src/api.ts`, `components/McpScopeSwitches.vue` and EN/CS text as affected. Preserve least privilege for existing connections.
- Test through the local MCP protocol with synthetic tokens. Check advertised metadata, missing scope denial, authorized behavior, foreign IDs, revoked access, invalid inputs and no side effects on rejection. For receipt outputs preserve exact amounts and separate currencies. Check bounded pagination and statement counts. Do not exercise live user accounts.
