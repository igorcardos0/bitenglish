# BitEnglish

**A free, mobile-first PWA for learning English vocabulary through pixel-art mini-games.**

Built as a single full-stack **Next.js** app (App Router) on **Vercel**, with **Supabase** (Postgres with row-level security, Auth and Realtime) for data and authentication. No voice features: everything is visual and text based.

## Highlights

- **Mini-games and levels** driven by a validated JSON content pack (schema, validator and import script in [`content/`](content)).
- **Accounts, classes, chat and admin area**, all enforced in the database with RLS policies and tested with pgTAP.
- **Installable PWA** with offline support (service worker) and retention reminders.
- **Design system as code:** DTCG design tokens, generated CSS, WCAG contrast checks and brand-asset checks (`pnpm design:check`).
- **Quality gates:** unit and component tests (Vitest + Testing Library), end-to-end tests on mobile Chromium and WebKit (Playwright), database tests (pgTAP) and a Lighthouse budget.
- **Security pipeline in CI:** secret scanning (gitleaks), workflow linting (actionlint, zizmor), dependency audit and OSV-Scanner, SAST (Semgrep), client-bundle secret check and the Supabase Security Advisor.

## Stack

Next.js (App Router, Turbopack), React, TypeScript, Supabase (Postgres, RLS, Auth, Realtime), Vitest, Playwright, pgTAP, pnpm, GitHub Actions, Vercel.

## Run locally

Requirements: **Node.js 24**, **pnpm 12** (exact version in `packageManager`) and **Docker** (only for the local Supabase). The Supabase CLI is a dev dependency, so no global install is needed.

```bash
pnpm install                  # install dependencies (locked)
cp .env.example .env.local    # placeholder values
pnpm db:start                 # starts local Supabase in Docker and prints URL and keys
# copy to .env.local: API_URL -> NEXT_PUBLIC_SUPABASE_URL,
# PUBLISHABLE_KEY -> NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY, SECRET_KEY -> SUPABASE_SECRET_KEY
pnpm dev                      # http://localhost:3000
```

If an environment variable is missing or invalid, `pnpm dev`, `pnpm build` and `pnpm start` stop and list the problems. The full catalog is in [`docs/infra/env.md`](docs/infra/env.md).

For end-to-end tests, install the Playwright browsers once:

```bash
pnpm exec playwright install chromium webkit
```

## Main scripts

| Script | What it does |
|---|---|
| `pnpm dev` / `build` / `start` | Development server, production build (validates env first), serve the build |
| `pnpm verify` | Local gate before delivering: format check → lint → typecheck → tests → build |
| `pnpm test` | Unit and component tests |
| `pnpm test:e2e` | Playwright E2E on `mobile-chromium` (Pixel 7) and `mobile-webkit` (iPhone 14) |
| `pnpm design:check` | Design tokens in sync, WCAG contrast and brand assets |
| `pnpm db:start` / `stop` / `reset` | Local Supabase lifecycle (reset reapplies migrations and seed) |
| `pnpm db:test` | Database tests (pgTAP) |
| `pnpm db:types` | Generates `supabase/types/database.ts` from the local database |

## Project layout

```text
.
├── src/
│   ├── app/          # routes (App Router): marketing, auth, app, admin, api
│   ├── components/   # UI and game components
│   ├── lib/  hooks/  # domain logic and hooks
│   └── styles/       # tokens.css (generated from the design tokens)
├── public/           # brand assets, icons, service worker
├── design/tokens/    # DTCG tokens and build
├── supabase/         # config, migrations, seed, pgTAP tests, generated types
├── content/          # content pack (JSON), schema and validator
├── tests/            # e2e and load tests
├── docs/             # plan, design, data, security, QA, infra
└── .github/workflows/
```

## Documentation

- [`docs/techlead/PLANO.md`](docs/techlead/PLANO.md): project plan and decision records (`docs/techlead/adr/`)
- [`docs/infra/env.md`](docs/infra/env.md): environment variables and environments
- [`docs/infra/vercel-supabase.md`](docs/infra/vercel-supabase.md): Vercel and Supabase setup and free-plan limits
- [`docs/seguranca/threat-model.md`](docs/seguranca/threat-model.md): threat model

Project documents are written in Portuguese.

## Author

Igor Cardoso, [github.com/igorcardos0](https://github.com/igorcardos0)
