---
name: push-feature-branch
description: >-
  Push a feature branch so GitHub Actions can open the PR. Use after the work is
  committed and ready for review, or when the user asks to push / open a PR.
  Prefer Composer 2.5 Fast. Do not create the PR with gh or the GitHub API.
---

# Push feature branch

Ship the branch; **Actions opens the PR**. Do not run `gh pr create` or equivalent.

**Model:** Composer 2.5 Fast.

## Preconditions

1. Work is **committed** on a feature branch (not bare `main`/`dev` tip with unpushed chaos you did not intend).
2. Base for feature work is **`dev`** (housekeeping-only → `main` per `AGENTS.md`).
3. No secrets in the diff (`appsettings*.json`, `.infisical.json`, tokens).
4. User wants the branch **pushed** (or “open a PR” — that means push + Actions).

## Steps

1. Confirm branch name and that it **diverges from the right base** (`dev` for features).
2. `git status` / `git log` — commits look right; nothing left unstaged that should ship.
3. **`git push -u origin HEAD`** (or the branch name).
4. Tell the user the branch was pushed; **Actions will open the PR** — do not create it yourself.
5. If push is rejected, fix (rebase/lease) only with clear conflict handling; do not force-push unless the user asks.

## Stop conditions

- Stop before **`gh pr create`**, GitHub MCP create-PR, or any manual PR open.
- Stop before pushing if **secrets** or junk files are in the commit set.
- Stop and ask if the branch should target **`dev` vs `main`**.
- Stop before **force-push** unless the user explicitly requests it.

## Done when

- Branch is on **`origin`**.
- User knows Actions will open the PR; no manual PR was created by the agent.