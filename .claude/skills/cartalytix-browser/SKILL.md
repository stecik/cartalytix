---
name: cartalytix-browser
description: Use when verifying Cartalytix UI flows, layout, keyboard access, responsive behavior or rendering in Chrome or the integrated browser.
---

# Verify the rendered flow

Use the requested browser and its available control skill. Select a local test instance running the change. Verify the served branch and API target. Compose normally exposes port 8080, check `docker compose port frontend 5173` against `docker-compose.yaml` and the actual published port. For standalone Vite use the reported URL and check API_PROXY_TARGET in `frontend/vite.config.ts`.

Use synthetic data and a designated test user. Avoid real provider logins, email, sync, deletions and live account mutations. If access is blocked, exercise reachable states and record the coverage gap.

1. Reproduce the affected path through visible controls, verify the expected result and a relevant failure or recovery state.
2. For layout changes inspect narrow and desktop sizes, relevant light/dark states and longer Czech text. Check focus, Tab, Escape, scrolling, clipping, contrast and duplicate requests where applicable. Inspect actual rendering and available console/network evidence without exposing sensitive data.
3. Example — reopen a dialog after a failed save, verify keyboard focus and that a single retry succeeds, then check the parent view updates. Use isolated fixtures for writes.
4. Return browser, tested states and defects. Distinguish real backend behavior from mocks. If rendering was not observed, say so. Send defects back through regression tests, implementation, automated checks, independent review and a browser recheck.
