# LearnHarness — Auth Implementation Roadmap

**Project**: LearnHarness (Next.js + Electron learning harness)  
**Goal**: Add authentication and authorization to enable group learning sessions with role‑based access control.  
**Approach**: Auth.js (next‑auth) v5 with Google OAuth + email/password Credentials provider, SQLite user store, middleware‑based route protection, RBAC.  
**Status**: Commits pushed to remote — design approved, ready for implementation.

## 1. Design Overview (summary of Approach 1 from brainstorming)

| Concern | Solution |
|---|---|
| **User model** | SQLite `users` table: `id`, `email`, `name`, `passwordHash`, `role` (enum: `admin`, `member`, `guest`), `createdAt`, `updatedAt`. |
| **Session management** | Auth.js JWT stored in `httpOnly` cookie (web) / `localStorage` (Electron wrapper). Session persists across browser reloads and Electron restarts on same profile. |
| **Route protection** | Next.js middleware (`middleware.ts`) checks `auth()` on every request; unauthenticated → `/login`. |
| **API guards** | Helper functions `authenticated(user)` and `authorized(role)` used in `app/api/*` route handlers. |
| **RBAC** | Role enum on user record. Middleware/handler checks `user.role >= requiredRole`. |
| **Self‑hosting** | All secrets (`AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`) from `.env`; SQLite DB file bundled with app; Docker/image builds inject env at runtime. |
| **CI/CD** | GitHub Actions: `test` (typecheck + integration test spinning up in‑memory Auth.js), `lint`, `typecheck`; on `main` merge, deploy to Vercel/Railway with env vars from secrets. |

## 2. Component Map

| File(s) | Purpose |
|---|---|
| `auth.ts` (new) | Auth.js config: providers (Google, Credentials), callbacks, session strategy, SQLite adapter. |
| `middleware.ts` (new) | `import { auth } from '@/auth';` → `const { user } = await auth();` → if no user → redirect to `/login`; attach `user.role` to request context for API handlers. |
| `app/api/auth/[...nextauth]/route.ts` (new, minimal) | Exists so Auth.js can register its routes; just needs `import nextAuthHandler from 'next-auth'; GET(req)` pattern. |
| `app/(protected)/.../page.tsx` (modify existing) | Wrap pages that should only be seen by logged‑in users; conditionally render UI based on `user.role`. |
| `app/api/*/route.ts` (modify existing) | Add guard at top: `const { user } = await auth(); if (!user || user.role !== 'admin') return new Response('Forbidden', {status: 403});` |
| `src/server.ts` (or equivalent) | May need to read the new `users` table instead of/in addition to the JSON prefs file. |
| `.env.example` (new) | Lists `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, optional `DATABASE_URL` (for SQLite). |
| `Dockerfile` (modify if present) | Build step that copies `.env` into container; runtime reads env for auth. |
| GitHub Actions workflow (modify) | Add jobs: `test` (run existing tests + auth flow test), `lint`, `typecheck`; on push, deploy to preview with env from secrets. |

## 3. Data Flow (simplified)

1. **User visits `/`** → middleware checks auth cookie → if missing, redirects to `/login`.
2. **`/login`** renders a page with "Sign in with Google" + "Email/password" buttons.
3. **Google OAuth** → Auth.js callback → user record created/updated in SQLite (upsert). JWT signed and set as `httpOnly` cookie.
4. **Subsequent API calls** → middleware validates cookie → `user` object available in request context → handler checks `user.role` before performing the operation.
5. **Logout** → Auth.js `/api/auth/signout` clears the cookie; user redirected to `/`.

## 4. Learning Objectives for the Individual

1. Integrate Auth.js into a Next.js app‑router project.
2. Write middleware that protects routes and enriches the request context with the authenticated user.
3. Design a simple RBAC model and see how it propagates from DB → middleware → API handlers → UI.
4. Manage secrets in CI/CD — GitHub Actions secrets, environment‑driven config, Docker env injection.
5. Self‑host the full stack (Next.js + SQLite + Electron) on a laptop, observing how the auth flow works offline or across a LAN.
6. Experiment with having an AI agent generate the initial `auth.ts` and middleware, then review/fix it together (agentic‑dev use‑case).

## 5. Implementation Phases (high‑level)

| Phase | Deliverables |
|---|---|
| **P0 — Scaffolding** | Create `auth.ts`, `middleware.ts`, `.env.example`, minimal `app/api/auth/[...nextauth]/route.ts`. Add Auth.js dependency. |
| **P1 — OAuth + Email‑Password** | Google OAuth flow works; Credentials provider login creates/updates user in SQLite. All routes under `/` protected by middleware. |
| **P2 — RBAC & API Guards** | Role enum (`admin`, `member`, `guest`) functional. API handlers check `user.role` and return 403 if insufficient. UI shows different actions per role. |
| **P3 — CI/CD Integration** | GitHub Actions workflow with `test` job that spins up in‑memory Auth.js and runs a login‑as‑admin integration test. Deploy job on `main` merge. |
| **P4 — Electron Parity** | Verify that the same auth context (JWT cookie / user object) is available in the Electron main process via preload script. Optional: add a local "admin UI" that runs in the Electron tray. |

## 6. Success Criteria (what "done" looks like)

- [ ] A user can log in via Google OAuth **or** email/password; session persists across page reloads.
- [ ] Unauthenticated requests to `/` or any `app/api/*` route are redirected to `/login` or return 403.
- [ ] An `admin`‑role user can access protected API endpoints; a `member` or `guest` gets 403.
- [ ] `.env.example` documents all required env vars; local development works with a `.env` file.
- [ ] GitHub Actions `test` job passes on every PR; `deploy` job runs on `main` push.
- [ ] The Electron desktop app can launch and the auth flow works (cookie transfer from Next.js to Electron renderer).

## 7. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| **OAuth callback loop or missing provider config** | Start with Google OAuth only; add Credentials provider after OAuth is verified. Test locally with `npm run dev` before CI. |
| **SQLite not available in Electron sandbox** | Use `better-sqlite3` with `nodeIntegration: true` in Electron preload, or persist the DB file in the Electron app data path (out of renderer scope). |
| **Cookie not shared between Next.js web and Electron** | Use the same `AUTH_SECRET`; configure Auth.js `session: { strategy: 'jwt' }` and ensure the `httpOnly` cookie domain is set to the app's base (or use a custom preload script in Electron to read `document.cookie`). |
| **Secrets leaked in repo** | `.env*` is git‑ignored. All secrets come from GitHub Actions secrets or runtime env; never commit real values. |
| **RBAC too permissive / too restrictive** | Start with two roles (`admin`, `member`). Add `guest` later if needed. Document role matrix in `CLAUDE.md`. |

---
*Plan last updated: {{DATE}}. Keep this file in sync with `AGENTS.md` (guardrails), `CLAUDE.md` (project context), and `ROADMAP.md` (milestone breakdown).*