---
name: verify-ui
description: >-
  Smoke-check PcBuilder catalog/admin UI after frontend or API wiring changes
  (list/detail/create/bulk). Use when the user asks to verify UI, smoke-test pages,
  or confirm bulk-edit still works. Prefer Composer 2.5 Fast; use computer use when
  a real browser pass is needed.
---

# Verify UI

**Model:** Composer 2.5 Fast (+ computer use for a live browser pass).

## Preconditions

1. Know which **pages/routes** changed (or default: the feature just touched).
2. App reachable (`npm run dev` / API up) **or** rely on existing Vitest coverage if offline.
3. Do **not** invent a second table/dialog pattern while “fixing.”

## Steps

1. Identify routes in `Frontend/src/App.tsx` for the feature.
2. Run targeted **`Frontend/test`** (e.g. list/bulk tests) for that area.
3. If computer use: open list → filters/URL params → create/detail → **bulk edit** → soft-delete confirm path; note failures with repro.
4. Check **en / zh-HK** keys for new copy if UI strings changed.
5. Report pass/fail; fix only clear breakages in scope.

## Stop conditions

- Stop before redesigning UX or adding a **new admin pattern**.
- Stop before changing **compatibility rules** (use `compat-change`).
- Stop if the environment cannot run; say what’s blocked.

## Done when

- Targeted tests green (or failures listed with file/test names).
- Browser smoke done **or** explicitly skipped with reason.