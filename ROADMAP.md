# LearnHarness — Authentication Roadmap

## Overview
Add authentication (Auth.js) and authorization (RBAC) to the LearnHarness project, enabling group learning sessions with role‑based access control. Designed for a single developer (you) to plan and implement, with an eye toward future agentic development and CI/CD.

## Milestones

### M0 — Foundation (1–2 days)
- [ ] Add Auth.js (`next-auth` v5) as a dependency.
- [ ] Create `auth.ts` with providers: Google OAuth + Credentials (email/password).
- [ ] Set up SQLite user store (better-sqlite3, file‑based DB bundled with app).
- [ ] Create `.env.example` with `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, optional `DATABASE_URL`.
- [ ] Add `middleware.ts` that checks auth on every request, redirects unauthenticated to `/login`.
- [ ] Minimal `app/api/auth/[...nextauth]/route.ts` so Auth.js registers its routes.
- [ ] Verify `npm run dev` starts without errors.

### M1 — OAuth Flow (2–3 days)
- [ ] Configure Google Cloud Console OAuth client ID/secret (or use placeholder for now).
- [ ] Google OAuth login works: user redirected to Google, callback returns to `/`.
- [ ] User record upserted into SQLite on first OAuth login.
- [ ] Session cookie set as `httpOnly`; page reload keeps user logged in.

### M2 — Email/Password + RBAC (2–3 days)
- [ ] Credentials provider: email/password login works.
- [ ] On sign‑up, user record created in SQLite with `role = 'member'` by default.
- [ ] Role enum defined: `guest < member < admin`.
- [ ] Middleware attaches `user.role` to request context.
- [ ] API guard helper: `authorized(user.role, requiredRole)` returns boolean.
- [ ] Protected API routes return 403 if role insufficient.

### M3 — CI/CD (2–3 days)
- [ ] GitHub Actions workflow `.github/workflows/auth-ci.yml`:
  - `test` job: `pnpm exec typecheck`, `pnpm exec lint`, plus a tiny integration test that spins up an in‑memory Auth.js instance and simulates login/logout.
  - `deploy` job: runs on `main` push, deploys to Vercel/Railway with env vars from GitHub Secrets.
- [ ] Add GitHub Secrets: `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (and optionally `DATABASE_URL` if using a hosted DB later).
- [ ] Verify CI passes on a PR.

### M4 — Electron Parity (2 days, optional)
- [ ] Ensure the auth cookie is accessible in the Electron renderer via the same `httpOnly` mechanism (or configure Auth.js to also store a session in `localStorage` for Electron).
- [ ] Optional: add a simple "admin panel" page that only an `admin`‑role user can see, running inside the Electron app.
- [ ] Test: run `npm run desktop:dev`, log in via Google, verify the protected UI appears only when logged in as admin.

### M5 — Documentation & Handoff (1 day)
- [ ] Update `CLAUDE.md` with auth‑related context (env vars, user model, middleware usage).
- [ ] Update `AGENTS.md` with any new guardrails (e.g., "do not modify auth.ts without updating middleware").
- [ ] Write a short `PROPOSAL_AUTH.md` summarizing the design for other contributors.
- [ ] Record a 2‑minute video or GIF of the login flow for the group's demo.

## Dependencies Between Milestones
- M0 must complete before M1 (middleware needs Auth.js config).
- M1 and M2 can overlap slightly (OAuth and email/password can be tested in parallel), but RBAC depends on having a `user` object with a `role` field.
- M3 can start once M1 is stable (the integration test just needs a working auth session).
- M4 is independent but benefits from M2 having working roles.
- M5 is the final wrap‑up; all prior milestones should be "done" before documentation is finalized.

## Estimated Effort
| Milestone | Days (focused work) |
|---|---|
| M0 | 2 |
| M1 | 3 |
| M2 | 3 |
| M3 | 3 |
| M4 | 2 (optional) |
| M5 | 1 |
| **Total** | **~14 days** (spread over a few weeks, with thinking time between) |

## Notes
- All env vars are documented in `.env.example`; never commit real secrets.
- SQLite DB file lives in the project (e.g., `.data/users.sqlite`) and is git‑ignored; it is created on first run.
- The design explicitly supports both web (Next.js) and desktop (Electron) from day one, so the auth flow should work in both environments with minimal tweaks.
- If the project is later handed off to a group, the same `.env` + GitHub Secrets pattern scales: each contributor sets their own local `.env` and the CI/CD pipeline uses the shared secrets.