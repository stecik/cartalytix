---
name: cartalytix-ui
description: Use when creating, changing or reviewing Vue components, layouts, interaction states or styles in Cartalytix.
---

# Reuse the interface first

1. Load and use `modern-web-guidance` for relevant web platform patterns first and `impeccable` for design and accessibility. Follow the installed versions and project constraints. If unavailable, identify the gap and use existing local patterns without claiming the missing checks.
2. **Before building anything**, search `frontend/src/components`, `views` and `style.css` for matching controls and their call sites. Inspect props, slots, events, states and tests. Prefer existing variants or a small shared extension. Create a component only for a demonstrated gap.
3. Reuse semantic roles from `frontend/src/colors.css`. Define any missing role there for both light and dark themes. Use names by purpose such as `--bg-selected`, never hue or screen name. No inline palette, hex literals, duplicated theme values or per-view overrides of primary buttons. Check charts and PWA palette consumers.
4. Use English source messages via `useI18n` and `t` including accessible names and errors. Keep Czech keys, placeholders and plural forms in sync in `frontend/src/i18n.ts`.
5. Test keyboard operation, focus return, accessible naming, disabled and pending behavior, error recovery, responsive overflow and both themes. Use `cartalytix-test-frontend`. Inspect the rendered result for visual or interaction changes.

Example — reuse `AppDialog` and `<AppButton type="button" variant="primary" :disabled="busy" @click="retry">{{ t("retry") }}</AppButton>` for a retry action inside a form. Verify the key and handler. AppButton defaults to secondary and a button without an explicit type can submit the form.
