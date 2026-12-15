---
name: cartalytix-test-frontend
description: Use when writing Vitest unit tests or Vue component and view interaction tests for Cartalytix.
---

# Test the user-visible contract

- Put `*.test.ts` in `frontend/src`. Use table-driven cases for pure formatting and locale helpers. For interactions mount the actual component with Vue Test Utils in the configured jsdom environment.
- Follow `ConnectionsView.test.ts` for Vue Query. Create a fresh QueryClient per test, disable query and mutation retries, install VueQueryPlugin and `createAppI18n("en")`. Stub fetch at the HTTP boundary with synthetic Response objects. Fail unexpected requests.
- Drive accessible controls or existing stable action attributes. Use `nextTick` for DOM updates and `flushPromises` for async requests. Control pending states with a deferred promise. Assert visible pending, error, retry and success behavior plus the intended payload and cache refresh. Avoid sleeps and snapshots as sole evidence.
- For dialog focus attach to the document as in `AppDialog.test.ts`. Check keyboard, accessible name, dismissal rules and restored focus. Unmount, clear the query client, restore timers, globals and test-owned DOM even on failure.
- Example — hold a save request pending, attempt a second submit and Escape, confirm one request and an open busy dialog, then resolve and verify the parent updates. Run `npm run test -- src/AppDialog.test.ts` from frontend for that component. Use `src/i18n.test.ts` for EN/CS placeholder and plural parity. Only a browser can establish actual layout.
