# Authentication + Authorization Proposal for LearnHarness

**Date**: {{DATE}}  
**Author**: Learning session planning (auto‑generated)  
**Status**: Approached — Approach 1 selected (Auth.js + Google OAuth + email/password)  
**Decision‑maker**: The individual planning this project alone  

## 1. Selected Approach

**Approach 1 — Auth.js (next‑auth) v5 + Google OAuth + email/password Credentials provider, SQLite user store, middleware‑based route protection, RBAC.**

This approach was chosen because it:
- Supports both OAuth (Google) and local password login out of the box.
- Works identically in Next.js web and Electron (same auth.js config, same JWT strategy).
- Has a SQLite adapter (`better-sqlite3`) so the whole auth system can be self‑hosted with zero external services — perfect for a class project that wants to learn self‑hosting and CI/CD.
- Provides ready‑made session management, email verification, password reset flows, and provider callbacks — saving dozens of hours of low‑level crypto code.
- Scales from two roles (`admin`, `member`) to a `guest` role later, without code restructuring.
- Fits the learning objectives: integrating an external auth library, writing middleware, designing RBAC, managing secrets in CI/CD, and self‑hosting the full stack.

**Rejected alternatives**:
- Approach 2 (custom JWT + SQLite) — zero dependencies but requires manual password hashing, token rotation, revocation, and email verification code. Great for a learning exercise on low‑level auth, but too much boilerplate for a "first step" when the goal is to learn agentic dev + CI/CD + devops together.
- Approach 3 (OAuth‑only, no password) — simplest code path, but excludes anyone who can't use Google OAuth (some classmates may only have institutional emails or no OAuth provider). Also makes it harder to assign provisional roles to new users.

## 2. Component Map (files that will change / be created)

| File (relative to project root) | Purpose |
|---|---|
| `auth.ts` (new) | Auth.js configuration: providers (Google OAuth, Credentials), callbacks, session strategy, SQLite adapter (`better-sqlite3`). Exports a single `auth` helper that Next.js middleware and API handlers can `await`. |
| `middleware.ts` (new) | Next.js middleware that runs on every request. Calls `auth()` from `auth.ts`; if no authenticated user, redirects to `/login`. Attaches `user.role` to the request context (`request.context.user`) so API handlers can check `request.context.user.role`. |
| `app/api/auth/[...nextauth]/route.ts` (new, minimal) | Required by Auth.js to register its routes (`/signin`, `/signout`, `/callback`). Just exports the default NextAuth handler; no custom logic needed. |
| `app/api/*/route.ts` (modify existing) | Add a guard at the top of any protected handler: `const { user } = await auth(); if (!user || user.role !== 'admin') return new Response('Forbidden', {status: 403});` |
| `app/(protected)/.../page.tsx` (modify existing) | Wrap pages that should only be seen by logged‑in users; conditionally render UI based on `user.role`. |
| `.env.example` (new, or update existing) | Documents `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, optional `DATABASE_URL`. |
| `src/server.ts` (or equivalent) | May need to read the new `users` table instead of/in addition to the JSON prefs file used today for settings. |
| `Dockerfile` (modify if present) | Build step that copies `.env` into the container; runtime reads env for auth. |
| GitHub Actions workflow (modify) | Add jobs: `test` (typecheck + integration test spinning up in‑memory Auth.js), `deploy` (on `main` push, deploy to Vercel/Railway with env from secrets). |

## 3. Data Model (SQLite `users` table)

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique user identifier. |
| `email` | TEXT | UNIQUE, NOT NULL | User's email address (also used as login name for Credentials provider). |
| `name` | TEXT | NOT NULL | Display name (from Google profile on OAuth, or user‑entered on sign‑up). |
| `passwordHash` | TEXT | NOT NULL | Bcrypt/argon2 hash of the user's password (managed by Auth.js Credentials provider). |
| `role` | TEXT | NOT NULL, DEFAULT 'member', CHECK(role IN ('guest','member','admin')) | RBAC role. `guest` = can view public content only. `member` = can participate in sessions. `admin` = can manage users, change settings, access admin APIs. |
| `createdAt` | DATETIME | DEFAULT CURRENT_TIMESTAMP | When the user record was first created. |
| `updatedAt` | DATETIME | DEFAULT CURRENT_TIMESTAMP | When the user record was last updated (Auth.js automatically updates this on login). |

**Indexes**: `UNIQUE(email)` is the only index needed; the table is tiny (dozens of users at most for a class project).

## 4. Session Management

- **Strategy**: `jwt` (Auth.js default). The user's identity is encoded in a signed JWT, stored in an `httpOnly` cookie named `next-auth.session-token` (or configurable via `session.cookie.name`).
- **Web**: The `httpOnly` cookie is set by Next.js's response; the browser automatically sends it on same‑origin requests. Middleware reads it via the `auth()` helper.
- **Electron**: The same `httpOnly` cookie is available via `document.cookie` in the renderer (if `document.cookie` access is allowed) or via a preload script that reads `context.cookies.get()` and exposes the user to the renderer via IPC. Since we use the same `AUTH_SECRET` and the SQLite DB file is bundled with the Electron app, the session persists across Electron restarts on the same profile.
- **Session lifetime**: Auth.js default is 30 days (`maxAge: 30 * 24 * 60 * 60`). Can be overridden via `session.maxAge` in `auth.ts`. On logout, Auth.js clears the cookie and invalidates the JWT.

## 5. RBAC (Role‑Based Access Control)

- **Role enum**: `guest < member < admin` (ordered by numeric comparison or explicit enum check).
- **Middleware**: Already attaches `user.role` to the request context. The middleware itself does **not** enforce role checks — that's left to individual API handlers or page components, so we can have different policies for different routes.
- **API guard helper** (recommended, but not strictly required — you can inline the check):
  ```ts
  import { auth } from '@/auth';
  
  function authorized(user: { role: string }, required: 'guest' | 'member' | 'admin'): boolean {
    const order: Record<string, number> = { guest: 0, member: 1, admin: 2 };
    return (order[user.role] ?? 0) >= (order[required] ?? 0);
  }
  ```
- **Usage in an API route**:
  ```ts
  import { authorized } from '@/lib/rbac';
  
  export async function GET(request: Request) {
    const { user } = await auth();
    if (!user) return new Response('Unauthorized', { status: 401 });
    if (!authorized(user, 'admin')) return new Response('Forbidden', { status: 403 });
    // ... real handler logic
    return Response.json({ ok: true });
  }
  ```
- **Usage in a page component**:
  ```tsx
  import { useEffect } from 'react';
  import { auth } from '@/auth';
  
  function Dashboard() {
    const { user } = useEffect(() => {
      // Note: real apps usually get user from a context or wrapper component;
      // this is a simplified example.
      return auth();
    }, []);
    if (!user) return <p>Logging in…</p>;
    if (user.role !== 'admin') return <p>Access denied — admin only.</p>;
    return <h1>Welcome, admin!</h1>;
  }
  ```

## 6. CI/CD Integration

| Job | When it runs | What it does |
|---|---|---|
| `test` | On every PR + on `main` push | `pnpm exec typecheck`, `pnpm exec lint`, plus a tiny integration test that spins up an in‑memory Auth.js instance (using `next-auth`'s `NextAuthOptions` with an in‑memory adapter), simulates a Google OAuth callback and a Credentials login, then asserts the session object has `user.role`. |
| `deploy` | On `main` push (only) | Deploys the app to Vercel (or your chosen host) using the `VERCEL_TOKEN` GitHub secret. All required env vars (`AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`) are passed from other GitHub Secrets. |
| `build` | On `main` push (if you use `npm run desktop:dist`) | Runs `electron-builder` with the `AUTH_SECRET` and provider secrets injected as environment variables; produces DMG, Windows exe, Linux AppImage. |

**GitHub Secrets needed** (add these in the repo Settings → Secrets → Actions):
- `AUTH_SECRET` — random string, generated with `openssl rand -hex 32`.
- `GOOGLE_CLIENT_ID` — from Google Cloud Console → OAuth 2.0 client ID.
- `GOOGLE_CLIENT_SECRET` — from same console → Client Secret.
- (Optional) `VERCEL_TOKEN` — if deploying to Vercel.
- (Optional) `RAILWAY_TOKEN` — if deploying to Railway.

## 7. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| **OAuth callback loop or mis‑configured Google Cloud client** | Start with a minimal Google Cloud OAuth client (authorized redirect URIs: `http://localhost:3000/api/auth/callback` for dev, `https://your‑domain.com/api/auth/callback` for prod). Test locally with `npm run dev` before pushing to CI. |
| **SQLite not available in Electron renderer sandbox** | Use `better-sqlite3` only in the main process; expose user data to the renderer via a preload script + IPC, not by letting the renderer query the DB directly. |
| **Cookie not shared between Next.js web and Electron renderer** | Use the same `AUTH_SECRET`; configure Auth.js `session: { strategy: 'jwt' }`; the `httpOnly` cookie is set on the same domain (`localhost` or your custom domain). In Electron, the preload script can read `document.cookie` and forward the session to the renderer via `window.electronAuth` or similar. |
| **Secrets leaked in repo or PR** | `.env*` is git‑ignored. All secrets come from GitHub Actions secrets or runtime env; never commit real values. If a secret is accidentally committed, rotate it immediately and remove it from git history (`git filter-repo` or `git rebase -i`). |
| **RBAC check forgotten in a new API route** | Add the guard at the top of every `app/api/*/route.ts` that needs protection, or create a higher‑order helper that wraps the handler. The CI `test` job can assert that all protected routes have the guard. |
| **`.env*` committed to repo by accident** | Add any new `.env*` to `.gitignore` immediately. Run `git rm --cached .env` if one was already added. |

## 8. Learning Objectives (for the individual)

1. Integrate Auth.js into a Next.js app‑router project (first time using the library).
2. Write middleware that protects routes and enriches the request context with the authenticated user and their role.
3. Design a simple RBAC model and see how it propagates from the DB (`users.role`) → middleware → API handlers → UI.
4. Manage secrets in CI/CD — GitHub Actions secrets, environment‑driven config, Docker env injection.
5. Self‑host the full stack (Next.js + SQLite + Electron) on a laptop, observing how the auth flow works offline or across a LAN.
6. Experiment with having an AI agent generate the initial `auth.ts` and middleware, then review/fix it together (agentic‑dev use‑case).

## 9. Revision History

| Date | Change | Author |
|---|---|---|
| {{DATE}} | Initial proposal, Approach 1 selected. | Planning session (auto‑generated) |

---
*This proposal is intended to stand alone as a design document for the group. It can be committed to the repo (as `docs/superpowers/specs/<date>-auth-proposal.md`) or kept as a planning artifact under `/home/a/.opencode/plan/`. Keep it in sync with `PLAN.md`, `ROADMAP.md`, and the actual implementation files (`auth.ts`, `middleware.ts`) as the project evolves.*