# LearnHarness — Claude Code Project Context

> **Auto-generated at**: {{DATE}}
> **Purpose**: This file provides the canonical context for anyone (or any AI agent) starting work on this repo. Keep it updated whenever the project structure, tooling, or shared conventions change.

## Project Overview

- **Name**: LearnHarness
- **Version**: 0.8.0 (from `package.json`)
- **Description**: An agent harness for learning: adaptive teaching, practice, and a persistent knowledge graph. Available as a desktop (Electron) app and a web app (Next.js).
- **License**: AGPL-3.0-only
- **Author**: Amos Blomqvist <amosblomqvist@users.noreply.github.com>
- **Homepage**: https://github.com/amosblomqvist/learnharness

## Quick Start

| Mode | Command |
|---|---|
| **Web (Next.js dev)** | `npm run dev` — starts Next.js at `http://localhost:3000` |
| **Electron desktop** | `npm run desktop:dev` — runs Electron + Next.js in dev mode |
| **Production build** | `npm run build` then `npm run start` (or use `npm run desktop:dist`) |
| **Tests** | `npm test` (Jest + tsx) |
| **Type check** | `npm run typecheck` |
| **Lint** | `npm run lint` |

## Directory Conventions

| Directory | What lives here |
|---|---|
| `app/` | Next.js App Router pages and API routes (file‑based routing). |
| `src/` | Source modules shared between web and Electron (utils, constants, etc.). |
| `lib/` | Small, engine‑agnostic helpers (e.g., date formatting, storage wrappers). |
| `plugins/` | Plugin catalog and authoring scripts; each plugin is a self‑contained module. |
| `components/` | Reusable React components (mostly Radix‑based UI). |
| `docs/` | Long‑form Markdown reference (architecture, getting‑started, etc.). |
| `electon/` | Electron main process and preload scripts. |
| `.env*` | Runtime environment variables (never committed). |

## Technology Stack (at a glance)

| Layer | Technology |
|---|---|
| **Framework** | Next.js 16 (App Router), React 19, React DOM 19 |
| **Styling** | Tailwind CSS 4, radix-ui components, class-variance-authority |
| **Auth (planned)** | Auth.js (next-auth) v5 — Google OAuth + Credentials (email/password), SQLite user store |
| **Database (planned)** | SQLite (file‑based, bundled with the app) — can be swapped for PostgreSQL later |
| **UI** | shadcn‑ui primitives via `class-variance-authority` + Tailwind |
| **State / Graph** | Custom knowledge‑graph layer in `src/agent/`: propositions, reasoning chains |
| **Testing** | Jest + tsx, tests live under `tests/` |
| **CI/CD** | GitHub Actions (`.github/workflows/`); secrets stored per‑environment |
| **Packaging** | `electron-builder` for macOS DMG, Windows exe, Linux AppImage |

## Conventions & Guardrails

- **No guessing** — see the top‑level `AGENTS.md`: if anything is ambiguous, stop and ask with the `ask-user-question` tool before proceeding.
- **Design before code** — all new features start with a brainstorming/bounded/architectural classification. Write a short design in chat, get human approval, then implement.
- **Secrets** — never hard‑code keys. Use `.env` files (git‑ignored) and inject via GitHub Secrets in CI/CD. The expected vars are listed in `.env.example` (create one if you add new vars).
- **Type‑first** — prefer `typebox` or TypeScript types over runtime checks. Run `pnpm exec typecheck` before committing.
- **One thing per PR** — keep changes focused. If a change touches auth, database, and UI, split into separate PRs.

## Current Known Gaps (roadmap items)

1. **Authentication** — not yet integrated. See `PROPOSAL_AUTH.md` for the planned approach (Auth.js + Google OAuth + email/password, SQLite store).
2. **Authorization / RBAC** — role‑based access will be added alongside auth.
3. **CI/CD pipelines** — basic workflow exists; add jobs for auth‑related integration tests.
4. **Electron + web auth parity** — ensure the same `auth` context is available in both the web renderer and the Electron main process.

## How to Add New Environment Variables

1. Add the variable to `.env.example` (and add the file to `.gitignore` if not already).
2. Set the value in the local `.env` for development.
3. Add the variable to the appropriate GitHub Action secret (e.g., `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`).
4. Deploy/re‑deploy the target platform (Vercel, Railway, or your own Docker host) so the variable is available at runtime.

## Debug Tips

- **“Next.js dev not starting?”** — check that `node_modules` are installed (`pnpm install`) and that no other process is on port 3000.
- **“Type errors after adding a lib?”** — run `pnpm exec typecheck`; often a missing `@types/...` package or an `export` fix is needed.
- **“Electron won’t launch?”** — ensure `DEVELOPER_DIR` is set if signing/ notarizing, or run `npm run dev` first to warm the Next.js cache.

---

*This file is maintained alongside `AGENTS.md` (human‑oriented guardrails) and `PROPOSAL_AUTH.md` (auth design proposal). Keep them in sync whenever the project scope changes.*