<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# No guessing

All design authority belongs to the human. **Never guess a design or implementation decision.** If anything is ambiguous — naming, behavior, data shapes, UX, defaults, scope boundaries, prompt wording — STOP and ask with the ask-user-question tool before proceeding. If you are "a little unsure," you are unsure: ask. A wrong guess is far more expensive than a question. Ask early, ask specific, one question per call.

Concretely: first investigate and plan rigorously (asking the user design questions along the way), get the plan approved by the user, and only then implement. Implementation should be mechanical execution of an approved plan — not interpretation.

# LearnHarness Plan — Agent Guardrails

> This file sets the operating rules for any AI agent (Claude Code, custom agents, etc.) that works on the plan files or associated LearnHarness code. Keep it in sync with the top‑level repo's `AGENTS.md` and `CLAUDE.md`.

## General Directives

1. **No guessing** — if any design decision, naming, data shape, UX, or scope boundary is ambiguous, STOP and ask with the `ask-user-question` tool before proceeding. A wrong guess is far more expensive than a question.

2. **Design before code** — all new features start with a classification (spike/bounded/architectural). Present the design in chat, get human approval, then implement. Do not write implementation code until approval is recorded.

3. **One thing per task** — keep changes focused. If a change touches auth, database, and UI, split into separate phases/prs. Do not combine unrelated refactoring with auth work.

4. **Secrets safety** — never hard‑code keys, client IDs, or secrets. All environment variables must come from `.env` files (git‑ignored) or GitHub Actions secrets. If a new env var is needed, add it to `.env.example` and document it in `CLAUDE.md`.

5. **Type‑first** — prefer TypeBox or TypeScript types over runtime checks. Run `pnpm exec typecheck` before committing any new or modified file.

6. **One source of truth for user model** — the `users` table in SQLite (or whatever DB is chosen) is the single source of truth for who can do what. Do not duplicate role information in localStorage or session cookies without also checking the DB.

## Plan‑Specific Conventions

| Convention | Description |
|---|---|
| **File locations** | New auth files go under the project root (`auth.ts`, `middleware.ts`, `.env.example`). Plan‑side docs live in `/home/a/.opencode/plan/`. |
| **Naming** | `auth.ts` exports a single `auth` function (Auth.js `getSession` / `auth` helper). `middleware.ts` exports a Next.js middleware handler. |
| **Testing** | Any new handler or route must have a corresponding test under `tests/` (or an inline `it()` in the PR). The CI `test` job must pass before a PR is considered ready. |
| **Rollback** | If a change breaks the auth flow, the quickest rollback is to revert `auth.ts` and `middleware.ts` to the last committed version and redeploy. The SQLite DB file can be deleted to reset state. |

## Checklist Before Marking a Task "Done"

- [ ] Design was presented in chat and approved by the human.
- [ ] All new/changed files have TypeScript types that pass `pnpm exec typecheck`.
- [ ] `pnpm exec lint` passes with no new errors.
- [ ] Tests pass (`pnpm exec test` or the CI `test` job).
- [ ] `.env.example` documents any new environment variables.
- [ ] The human has explicitly approved the changes (recorded in the conversation or in a TODO).
- [ ] No secret values (client IDs, secrets) are present in the diff.

## Common Pitfalls (and how to avoid them)

| Pitfall | Fix |
|---|---|
| **Cookie not shared between Next.js and Electron** | Use the same `AUTH_SECRET`; configure Auth.js `session: { strategy: 'jwt' }` and ensure the `httpOnly` cookie domain is set to the app's base (or use a custom preload script in Electron to read `document.cookie`). |
| **SQLite not available in the Electron renderer** | Use `better-sqlite3` in the main process only; expose user data via IPC (preload script) rather than letting the renderer query the DB directly. |
| **Auth.js routes conflict with existing Next.js routes** | Place the Auth.js route file at `app/api/auth/[...nextauth]/route.ts` — Next.js app router will delegate to Auth.js automatically. Do not create a conflicting route at the same path. |
| **RBAC check forgotten in a new API route** | Add the guard at the top of every `app/api/*/route.ts` that needs protection, or create a higher‑order helper that wraps the handler. |
| **`.env*` committed to repo** | Add any new `.env*` to `.gitignore` immediately. Run `git rm --cached .env` if one was already added. |

## How to Add a New Agent‑Facing File

1. Place the file in the appropriate location (see table above).
2. Add its path to `.gitignore` if it contains secrets or runtime state.
3. Run `pnpm exec typecheck` to verify types.
4. Run `pnpm exec lint` to verify style.
5. Update this `AGENTS.md` if the new file introduces a new guardrail or convention.
6. Inform the human so they can record approval.

---
*Last updated: {{DATE}}. Keep this file in sync with the repo‑root `AGENTS.md` and `CLAUDE.md`, and with the plan's `ROADMAP.md` and `PLAN.md`.*