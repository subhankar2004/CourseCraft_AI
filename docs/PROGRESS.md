# CourseCraft AI — Development Log

A running record of what was built, why, and how it was verified. It is written so it can be turned directly into the **Methods / Implementation** and **Results** chapters of the project report or paper.

- One entry per merged PR, newest at the bottom.
- Citations like **[R12]** refer to [REFERENCES.md](REFERENCES.md).
- Architectural decisions are also collected in the [Decision log](#decision-log) at the end.

---

## Summary

| #   | Date       | Issue / PR                                                                                                                        | Phase | Outcome                                                                                       |
| --- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- | ----- | --------------------------------------------------------------------------------------------- |
| 0   | 2026-10-08 | — / (direct commit)                                                                                                               | —     | SPEC, AGENTS guide, 50-issue roadmap created from report                                      |
| 1   | 2026-10-08 | [#1](https://github.com/subhankar2004/CourseCraft_AI/issues/1) / [#51](https://github.com/subhankar2004/CourseCraft_AI/pull/51)   | P0    | Monorepo template, tooling, repo conventions                                                  |
| 2   | 2026-10-09 | [#2](https://github.com/subhankar2004/CourseCraft_AI/issues/2) / [#52](https://github.com/subhankar2004/CourseCraft_AI/pull/52)   | P0    | Local infrastructure (PostgreSQL, Redis, Ollama) + env                                        |
| 3   | 2026-10-09 | [#3](https://github.com/subhankar2004/CourseCraft_AI/issues/3) / [#53](https://github.com/subhankar2004/CourseCraft_AI/pull/53)   | P0    | NestJS API skeleton: config, validation, errors, logging                                      |
| 4   | 2026-10-09 | [#4](https://github.com/subhankar2004/CourseCraft_AI/issues/4) / [#55](https://github.com/subhankar2004/CourseCraft_AI/pull/55)   | P0    | Next.js web shell: theme, layout, API client, error pages                                     |
| 5   | 2026-10-09 | [#5](https://github.com/subhankar2004/CourseCraft_AI/issues/5) / [#56](https://github.com/subhankar2004/CourseCraft_AI/pull/56)   | P0    | FastAPI AI service skeleton: config, internal-key auth, health                                |
| 6   | 2026-10-09 | [#6](https://github.com/subhankar2004/CourseCraft_AI/issues/6) / [#57](https://github.com/subhankar2004/CourseCraft_AI/pull/57)   | P0    | Shared contracts package + GitHub Actions CI; **P0 complete**                                 |
| 7   | 2026-10-10 | [#7](https://github.com/subhankar2004/CourseCraft_AI/issues/7) / [#58](https://github.com/subhankar2004/CourseCraft_AI/pull/58)   | P1    | Database schema (Prisma 7, 13 tables), migration, DB health check                             |
| 8   | 2026-10-10 | [#8](https://github.com/subhankar2004/CourseCraft_AI/issues/8) / [#59](https://github.com/subhankar2004/CourseCraft_AI/pull/59)   | P1    | Idempotent demo seed: users, 4 domains, 1 real-video course; Argon2id hashing                 |
| 9   | 2026-10-10 | [#9](https://github.com/subhankar2004/CourseCraft_AI/issues/9) / [#60](https://github.com/subhankar2004/CourseCraft_AI/pull/60)   | P1    | Authentication API: register/login/logout/me, JWT cookie sessions, global guards, rate limits |
| 10  | 2026-10-10 | [#10](https://github.com/subhankar2004/CourseCraft_AI/issues/10) / [#61](https://github.com/subhankar2004/CourseCraft_AI/pull/61) | P1    | Domains API: public catalog reads, admin CRUD with slugs and delete protection                |
| 11  | 2026-10-10 | [#11](https://github.com/subhankar2004/CourseCraft_AI/issues/11) / [#62](https://github.com/subhankar2004/CourseCraft_AI/pull/62) | P1    | Courses & lessons read API: catalog list/search/pagination, course outline, lesson reader     |
| 12  | 2026-10-10 | [#12](https://github.com/subhankar2004/CourseCraft_AI/issues/12) / [#63](https://github.com/subhankar2004/CourseCraft_AI/pull/63) | P1    | Web auth: login/register forms, session hooks, user menu, proxy route protection, 403         |
| 13  | 2026-10-10 | [#13](https://github.com/subhankar2004/CourseCraft_AI/issues/13) / [#64](https://github.com/subhankar2004/CourseCraft_AI/pull/64) | P1    | Landing page, responsive navigation, footer; `/auth/session`                                  |
| 14  | 2026-10-10 | [#14](https://github.com/subhankar2004/CourseCraft_AI/issues/14) / [#65](https://github.com/subhankar2004/CourseCraft_AI/pull/65) | P1    | Domain catalog pages: ISR, search + level filter, empty states; build-resilient caching       |
| 15  | 2026-10-10 | [#15](https://github.com/subhankar2004/CourseCraft_AI/issues/15) / [#66](https://github.com/subhankar2004/CourseCraft_AI/pull/66) | P1    | Course overview page with OG/JSON-LD; hydration and rate-limit fixes; **P1 complete**         |
| 16  | 2026-10-10 | [#16](https://github.com/subhankar2004/CourseCraft_AI/issues/16) / [#67](https://github.com/subhankar2004/CourseCraft_AI/pull/67) | P2    | AI provider factory (OpenAI/Ollama), embedding registry, prompt loader, token-usage logging   |
| 17  | 2026-10-10 | [#17](https://github.com/subhankar2004/CourseCraft_AI/issues/17) / [#68](https://github.com/subhankar2004/CourseCraft_AI/pull/68) | P2    | YouTube URL parsing (SSRF-safe) and metadata via yt-dlp; `/ingest/metadata`                   |
| 18  | 2026-10-10 | [#18](https://github.com/subhankar2004/CourseCraft_AI/issues/18) / [#69](https://github.com/subhankar2004/CourseCraft_AI/pull/69) | P2    | Transcripts: youtube-transcript-api + yt-dlp VTT fallback, cleaning, `/ingest/transcript`     |
| 19  | 2026-10-10 | [#19](https://github.com/subhankar2004/CourseCraft_AI/issues/19) / [#70](https://github.com/subhankar2004/CourseCraft_AI/pull/70) | P2    | Whisper fallback (local faster-whisper), caption-language mismatch rule                       |
| 20  | 2026-10-10 | [#20](https://github.com/subhankar2004/CourseCraft_AI/issues/20) / [#71](https://github.com/subhankar2004/CourseCraft_AI/pull/71) | P2    | Timestamp-aware chunking with exact token sizing; property-based tests                        |

---

## Entry 0 — Requirements analysis and planning (2026-10-08)

**What:** We studied the project report ([docs/report/CourseCraftAI.pdf](report/CourseCraftAI.pdf)) and turned it into:

- [SPEC.md](../SPEC.md): scope, architecture, data model, pipelines, API surface, evaluation metrics, milestones.
- [AGENTS.md](../AGENTS.md): conventions for contributors and AI coding agents.
- [docs/ISSUES.md](ISSUES.md): a 50-issue roadmap in 8 phases (P0–P7), created as GitHub issues #1–#50 with labels and milestones by `scripts/create_issues.py`.

**Key decisions:** D1–D5 (see the decision log).

**Method notes for the paper:**

- Work is split into small, verifiable increments: one issue → one branch → one pull request. Each issue has explicit acceptance criteria ("Done when").
- Development is done by one developer with an AI pair programmer (Claude Code). Every change is reviewed by the human developer before merge.

---

## Entry 1 — Monorepo template (Issue #1, PR #51, 2026-10-08)

**What:**

- A **pnpm workspace monorepo** [R30][R31] (`apps/web`, `apps/api`, `services/ai`, `packages/shared`) with root scripts for dev, build, lint, typecheck, test and format.
- Node.js 24 LTS pinned via `.nvmrc` and `engines` [R32].
- Prettier and EditorConfig.
- A `.gitignore` that keeps secrets, model weights and downloaded media out of git.
- README, a PR template, and GitHub issue forms.
- Branch and commit conventions follow Conventional Commits [R33].

**Why:** a single repository keeps the frontend, API and AI service in step. API contracts change atomically across all three in one PR [R31].

**Verification:** `pnpm install`, `pnpm format:check` and the root `lint`/`test`/`typecheck`/`build` scripts all exit 0.

**Issues met:**

- pnpm was not installed globally, and Node 25 no longer bundles Corepack. We used `npx pnpm@12.10.1` instead of changing the machine's global tools.
- Prettier merged the "Done when" lines into the preceding list items. Fixed with blank lines, and `create_issues.py --update` was added to re-sync the GitHub issues.

---

## Entry 2 — Local infrastructure (Issue #2, PR #52, 2026-10-09)

**What:**

- `docker-compose.yml` [R34] running **PostgreSQL 16** [R40] and **Redis 7** [R41], each with a named volume and a health check.
- **Ollama** [R26] is optional, behind a Compose profile.
- An init script creates a separate `coursecraft_test` database.
- `.env.example` documents every configuration variable.
- `docs/setup.md` is the setup guide.

**Why:**

- **Containers** give every developer the same database and cache versions, and reproduce the same way in CI and production [R34][R35].
- **Environment-variable configuration** follows the Twelve-Factor App methodology [R36]. Secrets never enter the codebase [R38].

**Security measures:**

- Ports are bound to `127.0.0.1`, so the dev databases are not reachable from the local network.
- Images are pinned to exact versions instead of `latest`.
- Secrets are generated with `openssl rand` and must be at least 32 characters.

**Verification:**

- Both services reported healthy.
- Both databases exist, and Redis answers `PONG`.
- Data survived a stop and start.
- With the Ollama profile, all three services were healthy.

---

## Entry 3 — NestJS API skeleton (Issue #3, PR #53, 2026-10-09)

**What:** `apps/api`, built on **NestJS 12** [R42] (TypeScript strict [R49], ESM), with the following:

| Concern             | Method                                                                                                                      | Ref        |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------- |
| Configuration       | Schema validation with **Zod** [R44] at boot. The process exits on invalid configuration (fail-fast)                        | [R36][R44] |
| Input validation    | Global `ValidationPipe` (class-validator) with whitelisting, which rejects unknown fields (mass-assignment protection)      | [R38][R39] |
| Error handling      | One error schema for all responses. Internal errors are logged, never exposed                                               | [R38]      |
| Observability       | Structured JSON logging (**pino** [R45]) with a per-request **correlation ID** (`x-request-id`). Sensitive headers redacted | [R37][R45] |
| Health checks       | `GET /api/v1/health` (`@nestjs/terminus`)                                                                                   | [R42]      |
| Cross-origin access | CORS limited to the web app's origin, with credentials                                                                      | [R47]      |
| API style           | Resource-oriented REST under a versioned prefix `/api/v1`                                                                   | [R46]      |

**Testing:** **Vitest** [R43] with 18 tests:

- 6 unit tests for configuration validation.
- 12 end-to-end HTTP tests (supertest) covering health, request IDs, the error shape, validation and CORS.

**Problems and resolutions:**

- **NestJS 12 changed its project defaults.** It now uses ESM modules, Vitest and oxlint instead of CommonJS, Jest and ESLint. We generated a reference project with the official CLI and adopted those defaults. SPEC was updated (D6).
- **`supertest/types` cannot be imported** under `nodenext` module resolution. We removed that type-only import.
- The default Vitest config merge concatenates `include` arrays. Unit and e2e configs were made independent so each runs only its own tests.

**Verification:**

- `pnpm --filter api test`, `lint`, `typecheck` and `build` all pass.
- Running the dev server: `/api/v1/health` → 200 with an `x-request-id` header, and an unknown route → 404 in the standard error shape.
- Booting with an invalid configuration exits and lists every problem.

---

## Entry 4 — Next.js web shell (Issue #4, PR #55, 2026-10-09)

**What:** `apps/web`, built on **Next.js 16** [R50] (App Router, Cache Components, Turbopack), **React 19** [R61], TypeScript strict [R49], **Tailwind CSS 4** [R51] and **shadcn/ui** [R52] on **Radix UI** primitives [R63]:

| Concern       | Method                                                                                                                                                                                                                          | Ref                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| Design system | shadcn/ui components (Button, Card, Input, Dialog, Sheet, Skeleton, Dropdown menu), toasts with Sonner [R65], Lucide icons [R64], CSS-variable design tokens                                                                    | [R52][R63][R64][R65] |
| Theming       | Light / dark / system. An **inline script in `<head>` applies the saved theme before first paint**, so there is no flash. React stays in sync through `useSyncExternalStore`. System mode follows the OS `prefers-color-scheme` | [R66][R67]           |
| Layout        | Root layout with sticky header (navigation, theme toggle, sign-in placeholder), footer, a `not-found` page and two error boundaries (`error`, `global-error`)                                                                   | [R50]                |
| Data access   | Typed `api()` client: sends cookies, maps the API's standard error body to `ApiError`, optional Zod response validation [R44]. **TanStack Query** [R62] handles server state (no retries on 4xx)                                | [R44][R62]           |
| Configuration | `NEXT_PUBLIC_API_URL` comes from the shared root `.env` and is inlined at build time; secrets can never be exposed this way                                                                                                     | [R36][R50]           |

**Problems and resolutions:**

- **Next.js 16 differs from older versions.** The generated `AGENTS.md` warns about breaking changes, so we read the docs bundled in `node_modules/next/dist/docs` before writing code. Example: error boundaries now receive `retry()` instead of `reset()`.
- **`next-themes` dropped (D9).** It renders a `<script>` from a Client Component, which React 19 warns about in the console, and the issue requires a clean console. We followed the official Next.js "preventing flash before hydration" pattern instead, which also removes a dependency.
- **A Server Component can't import a constant from a `'use client'` module** (it would receive a client reference). The theme script and constants were moved to a module without the directive (`theme-script.ts`).
- **Root `.env` not reaching the browser (D10).** Next.js only reads `.env` from the app folder. A first attempt with `@next/env`'s `loadEnvConfig` failed silently because it caches the first directory it loads. We found this with a headless-browser test: the status showed "API offline" and no request was made. Fixed by reading the root file with Node's built-in `util.parseEnv` and passing `NEXT_PUBLIC_*` values through `next.config` `env`.
- **Lucide removed brand icons** (no `YoutubeIcon`); a generic `MonitorPlayIcon` is used instead.
- shadcn now uses the `cn` package (from the shadcn-ui organisation) in place of `clsx` + `tailwind-merge`. We checked who publishes it before accepting the dependency.

**Verification:**

- Root `lint`, `typecheck`, `test` and `build` all pass. Both routes prerender as static pages.
- **Headless Chrome smoke test** (Playwright [R57], run outside the repo) with the API and web dev servers running:
  - OS light → light theme; OS dark → dark theme applied before hydration.
  - Choosing Dark in the toggle persists across a reload, and System restores the OS theme.
  - The footer shows "API online", which proves the client, CORS and env wiring work end to end.
  - `/does-not-exist` returns 404 with the custom page.
  - At 360 px width there is no horizontal overflow.
  - **There were no console errors or warnings**, apart from the browser's own expected log line for the 404 resource.

---

## Entry 5 — FastAPI AI service skeleton (Issue #5, PR #56, 2026-10-09)

**What:** `services/ai`, a **Python 3.12** [R75] service on **FastAPI** [R25] / Starlette [R73] served by **Uvicorn** (ASGI) [R72], managed with **uv** [R68]. The folders follow SPEC §5 (`ingestion/`, `processing/`, `generation/prompts/`, `rag/`, `evaluation/`).

| Concern                 | Method                                                                                                                                                                                      | Ref         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Configuration           | **pydantic-settings** [R28] model reading the shared root `.env`. Fail-fast validation with a readable list of problems. Secrets typed as `SecretStr`, so they are masked in logs and reprs | [R28][R36]  |
| Service-to-service auth | Every route except `/health` requires an `X-Internal-Key` header, checked with a **constant-time comparison** (`secrets.compare_digest`) to prevent timing attacks                          | [R76][R38]  |
| Contracts               | Pydantic models with **camelCase** JSON aliases to match the TypeScript side. Errors use **the same body as the NestJS API** (`statusCode, error, message, path, timestamp, requestId`)     | [R28]       |
| Observability           | `x-request-id` is propagated from the API (or generated and sanitised) and attached to every **JSON log line** with method, path, status and duration                                       | [R37]       |
| Health                  | Public `GET /health` reports the selected LLM/embedding provider and vector store and whether each is configured, **without network calls or secrets**                                      |             |
| API docs                | OpenAPI 3.1 [R74] / Swagger UI at `/docs`, **disabled in production**                                                                                                                       | [R74]       |
| Quality gates           | **Ruff** [R69] (lint + format, including Bandit-derived security rules), **mypy `--strict`** [R70][R77], **pytest** [R71] with a `network` marker so live-API tests are opt-in              | [R69]–[R71] |

**Problems and resolutions:**

- **Python version (D11).** The only local interpreters were 3.14 (Homebrew) and 3.9 (system). The AI libraries planned for later issues (CTranslate2/faster-whisper, RAGAS, LangChain, Pinecone SDK) publish wheels for established versions first, so the service pins **3.12** through uv. uv downloads and manages that interpreter, leaving the system Python untouched.
- `uv init` generated a packaged `src/` layout. It was replaced with an application layout (`[tool.uv] package = false`) to match SPEC and `uvicorn app.main:app`. The generated `authors` entry (personal email) was removed so it isn't published.
- **FastAPI 0.143 changed router internals.** Included routers are now `_IncludedRouter` objects, which broke a test that walked `app.routes`. It was rewritten against the **public OpenAPI schema**, where every protected operation declares the `X-Internal-Key` security scheme.
- **Starlette 1.7 deprecates `httpx`** for its test client. Switched to `httpx2`.
- The 500 handler runs outside the request middleware, after the context variable has been reset, so the request ID is also stored on `request.state`.

**Verification:**

- **24 pytest tests**, with 1 network test correctly deselected:
  - configuration defaults, coercion and fail-fast cases; secrets masked;
  - `/health` public, with no secrets;
  - internal-key reject/accept, and a check through OpenAPI that every non-public route is protected;
  - request-ID generation, propagation and sanitising;
  - 404, 422 and 500 error shapes (500 hides details);
  - docs disabled in production.
- `ruff check`, `ruff format --check` and `mypy --strict` are clean.
- `uvicorn app.main:app` with the real `.env`: `/health` → 200 with providers (`configured: false` until the keys are set) and an `x-request-id` header; `/nope` → 404 in the shared error shape; one JSON log line per request. With invalid env (`INTERNAL_API_KEY=change-me`, `LLM_PROVIDER=gemini`) the service exits and lists both problems.

---

## Entry 6 — Shared contracts and CI (Issue #6, PR #57, 2026-10-09) · P0 complete

**What:**

- **`packages/shared`**: Zod [R44] schemas, with inferred TypeScript types, for the cross-service contracts so far:
  - the **error body** used by every service;
  - the API health response (`@nestjs/terminus` shape);
  - the AI service health response.

  It is an ESM package compiled with `tsc`. A `prepare` script builds it on every `pnpm install`, so consumers always resolve real JavaScript and declaration files.

- **Consumers:**
  - The API's exception filter types its responses with the shared `ErrorResponse`, and its e2e tests validate real responses against the schemas.
  - The web app's `api()` client and footer health check use the shared types and the shared `apiHealthSchema`.
- **Contract tests:** the shared package's tests parse **real response bodies captured from the running NestJS and FastAPI services** (#3, #5). This proves both services emit the same error shape, a lightweight form of contract testing [R80].
- **Continuous integration** [R78][R79] with **GitHub Actions** [R81] (`.github/workflows/ci.yml`), on every PR and every push to `main`:
  - **Node job**: install with a frozen lockfile → format → lint → typecheck → test → build. PostgreSQL 16 and Redis 7 run as service containers, ready for #7/#27.
  - **Python job**: uv sync with `--locked` → Ruff lint and format → mypy `--strict` → pytest.
- **Root scripts:** `pnpm lint | typecheck | test` now cover JS and Python together. `:js` variants exist for the Node CI job.

**Security practices in the pipeline** [R82]:

- Third-party actions are **pinned to full commit SHAs**. The tags were resolved through the GitHub API at the time of writing.
- The token has **read-only `contents` permission**.
- Superseded runs are cancelled (`concurrency`), and every job has a timeout.
- Installs are reproducible from lockfiles (`--frozen-lockfile`, `uv sync --locked`).
- The action inputs were checked against each action's `action.yml` for the new major versions (checkout v7, setup-node v7, pnpm v6, setup-uv v10).

**Verification:**

- Locally: `pnpm install` rebuilds `packages/shared/dist` through `prepare`, and the shared package's 5 contract tests pass.
- Root `lint`, `typecheck`, `test` and `build` pass for both JS and Python.
- The compiled API (`node dist/main.js`) runs and returns the shared error shape.
- **GitHub Actions, first run on PR #57: both jobs green.** Node job (format → lint → typecheck → test → build, with Postgres and Redis service containers) took 1 min 3 s. Python job (uv → Ruff → mypy → pytest) took 17 s. [Run 37835402977](https://github.com/subhankar2004/CourseCraft_AI/actions/runs/37835402977).

---

## Entry 7 — Database schema with Prisma (Issue #7, PR #58, 2026-10-10)

**What:** the relational data model from SPEC §6 [R86], implemented with **Prisma ORM 7** [R53] on PostgreSQL 16 [R40]:

- **13 tables** cover identity (users), the catalog hierarchy (domains → courses → modules → lessons, plus videos and chunks), generation jobs, learning progress (enrollments, lesson_progress), RAG chat (chat_sessions, chat_messages) and evaluation runs. There are **7 PostgreSQL enums**.
- **Integrity in the database itself:**
  - 15 foreign keys with explicit delete rules: 12 `CASCADE` (deleting a course removes its content) and 3 `RESTRICT` (a domain, author or shared cached video that is still referenced can't be deleted).
  - Unique constraints on slugs, emails, YouTube ids, and on `(course, order)`, `(module, order)` and `(lesson, chunk index)`, so the hierarchy can't contain duplicate positions.
- **16 indexes**, including the ones the issue requires (courses by domain and by status, lessons by module, chunks by lesson, chat messages by session) plus foreign-key lookups. **Redundant single-column indexes were dropped** where a composite unique index already starts with that column, because PostgreSQL can use the leading column of a multicolumn B-tree index [R84] and extra indexes only slow writes.
- **snake_case** table and column names in SQL; camelCase in TypeScript (D16).
- **Prisma 7 setup:** `prisma.config.ts` loads the shared root `.env` with Node's `process.loadEnvFile`. The new `prisma-client` generator emits ESM TypeScript (`.js` import extensions for `nodenext`) into `src/generated/prisma` (git-ignored, regenerated on install). Connections go through the `@prisma/adapter-pg` driver adapter on node-postgres [R83].
- **`PrismaService`**: one client and connection pool per process. It connects lazily, so the API still boots and can report the database as down, and it disconnects on shutdown.
- **`/health` now pings PostgreSQL** (`SELECT 1`, 1.5 s timeout): `200` + `database: up`, or `503` + `database: down`.
- **CI** applies the migrations to the fresh PostgreSQL service container on every run (`prisma migrate deploy`) before the tests.

**Problems and resolutions:**

- **Prisma's npm `latest` tag pointed at a release candidate** (`8.0.0-rc.22`) while `@prisma/client`'s was `7.10.0`. The CLI and client must match, so the stable **7.10.0** was pinned for both (D17).
- **Prisma 7 changed the setup.** Before writing code we generated a reference project with `prisma init` and read the official v7 references it ships (config file, driver adapters, ESM, `migrate dev` no longer running `generate`/seed).
- **pnpm 12 blocked Prisma's install scripts** (engine download). `@prisma/engines` and `prisma` were added explicitly to the `allowBuilds` allowlist.
- **Human-in-the-loop safety:** recreating the init migration needed `prisma migrate reset`. **Prisma detected the AI agent and refused** to run the destructive command without the user's explicit consent. The agent stopped and presented the command, the target (the local Docker dev database, verified to contain 0 rows), the reason, and the data-loss and production warnings. **The developer approved**, and the command was rerun with the consent recorded. This is a concrete example of guardrails on AI-assisted development.
- **Terminus failures were being hidden.** The global error filter replaced Terminus' 503 body (which dependency is down) with the generic error shape. Fixed: health-check results pass through unchanged.
- **Information disclosure on a public endpoint.** The built-in Prisma indicator returned the driver's error text ("Invalid `prisma.$queryRawUnsafe()` invocation…"). It was replaced with a small indicator that logs the reason server-side and returns only "Database unreachable" [R85] (D18).
- **Stale dev server:** the Nest watch process stopped recompiling, which briefly made a fixed bug look unfixed. It was caught by checking the compiled output and process start time, and fixed by restarting.

**Verification:**

- `prisma validate` is clean.
- `migrate dev` created all 13 tables on the dev DB, and `migrate deploy` applied the same migration **cleanly to the separate, fresh `coursecraft_test` database**.
- 13 API e2e tests, including **database up** (against real PostgreSQL) and **database down** (503, sanitised message, no driver error text).
- **Real outage test** on a running server: `200 up` → stop the Postgres container → `503 down` with "Database unreachable" → start it → `200 up`.
- Root format, lint, typecheck, test (JS and Python) and build pass.

---

## Entry 8 — Seed script with demo data (Issue #8, PR #59, 2026-10-10)

**What:**

- `apps/api/prisma/seed.ts`, run through Prisma 7's `migrations.seed` hook with `tsx` [R92]. It creates:
  - an **admin** and a **student** account;
  - **4 domains** (Web Development, Data Structures & Algorithms, Database Systems, Machine Learning);
  - one fully populated, published course, **Database Fundamentals**: 2 modules × 2 lessons.
- **Real, verified source material.** The lessons use two freeCodeCamp.org lectures [R90][R91]. Their IDs, titles, durations and **chapter start times were fetched with yt-dlp** [R23] instead of being typed from memory. Each lesson's handwritten Markdown notes contain `[▶ h:mm:ss]` anchors that are exactly those chapter starts. 20 anchors in total, **all inside their video's duration**, which was checked against the database.
- **Idempotent.** Every record is upserted on a natural unique key (email, slug, YouTube id, `(course, order)`, `(module, order)`) in one transaction. Existing accounts keep their password.
- **Password hashing: Argon2id** [R88][R89] with the **OWASP minimum parameters** (m = 19 MiB, t = 2, p = 1) [R87], in a shared `src/auth/password.ts` that the auth module (#9) will reuse. It is salted per hash and stored as a PHC string. Verification never throws on malformed input.

**Credential handling:**

- The seed reads its accounts from `SEED_*` variables, validated with Zod (valid email, password ≥ 12 characters).
- For local development, the developer chose to have strong random passwords generated **directly into the git-ignored `.env`**. They were never printed, logged or committed.
- The seed refuses to run in production unless explicitly allowed.
- CI uses throwaway demo credentials for its ephemeral database.

**Problems and resolutions:**

- **Hash algorithm (D19).** SPEC planned bcrypt, but the OWASP Password Storage Cheat Sheet recommends Argon2id first, with bcrypt for legacy systems. We switched before any password existed, so there was nothing to migrate.
- `@node-rs/argon2` exposes `Algorithm` as an ambient `const enum`, which can't be used under `isolatedModules`, so its numeric value is used with a type-only import.
- `tsx` brings in `esbuild`, whose install script pnpm 12 blocks. That script is only an optimisation (the binary comes from an optional platform package), so it was **explicitly denied** in `allowBuilds` (least privilege), and `tsx` was verified to work.

**Verification:**

- Seeded **3 times** with identical counts (2 users, 4 domains, 1 course, 2 modules, 4 lessons, 2 videos). The admin's password hash was **unchanged** across re-seeds.
- Both accounts' passwords verify against their stored Argon2id hashes (checked programmatically without printing them).
- The guards work: a weak password is rejected with a clear message, and `NODE_ENV=production` refuses.
- 4 new unit tests for password hashing (PHC format and parameters, verify/reject, unique salts, malformed hash).
- **CI now migrates and seeds the fresh database twice on every run.**

---

## Entry 9 — Authentication API (Issue #9, PR #60, 2026-10-10)

**What:** `apps/api/src/auth`:

| Concern                | Design                                                                                                                                                                                                                                                                         | Ref             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Endpoints              | `POST /auth/register` (201), `POST /auth/login` (200), `POST /auth/logout` (204), `GET /auth/me`                                                                                                                                                                               | [R46]           |
| Credentials            | Argon2id via the shared `password.ts` (#8). Public sign-up **always creates a STUDENT**; a `role` field in the body is rejected (mass-assignment protection)                                                                                                                   | [R87][R39]      |
| Session token          | **JWT** [R54], HS256 with an explicit algorithm allow-list and `iss`/`aud` checks, following the JWT Best Current Practices [R96]. Lifetime from `JWT_EXPIRES_IN`                                                                                                              | [R54][R96]      |
| Transport              | **httpOnly, SameSite=Lax cookie** (`Secure` in production) [R93]: the token is unreadable from JavaScript (limits XSS token theft), and SameSite plus the JSON-only API and strict CORS defend against CSRF [R95]                                                              | [R93][R95][R97] |
| Authorisation          | **Secure-by-default global `JwtAuthGuard`**: every route needs a session unless marked `@Public()`. A global `RolesGuard` enforces `@Roles('ADMIN')`. The user is **reloaded from the database on each request**, so deleted accounts and role changes take effect immediately | [R38]           |
| Enumeration resistance | Login gives **one generic error** for an unknown email or a wrong password, and verifies against a dummy hash when the email is unknown, so **both paths take similar time**                                                                                                   | [R94]           |
| Brute force            | `@nestjs/throttler`: **5 logins per IP per minute**, 5 sign-ups per IP per hour → HTTP 429 [R98], in the standard error body                                                                                                                                                   | [R94][R98]      |
| Validation             | **Shared Zod schemas** (`packages/shared`: register, login, user) through a `ZodValidationPipe`. The web forms in #12 reuse the same rules. Emails are trimmed and lower-cased; passwords are 12–128 characters                                                                | [R44]           |
| Proxies                | New `TRUST_PROXY` setting: client IPs come from `X-Forwarded-For` **only** behind a known proxy (#48); off by default to prevent IP spoofing                                                                                                                                   |                 |

**Problems and resolutions:**

- **Passport vs a plain guard.** SPEC listed Passport-JWT. The current NestJS documentation shows a plain guard with `@nestjs/jwt`, which does the same with fewer dependencies, so we used that (D23).
- **Testing per-IP rate limits** without the tests blocking each other: the test environment enables `TRUST_PROXY=1`, and each test sends its own `X-Forwarded-For` address. That also exercises the proxy configuration production will use.
- A test helper declared `async` wrapped supertest's chainable request in a Promise (`.expect is not a function`). Fixed by returning the request directly.

**Verification:**

- **11 new auth e2e tests** against real PostgreSQL:
  - register → me → logout, with cookie flags (HttpOnly, SameSite=Lax, Path, Max-Age, no Secure in dev) and no hash in responses;
  - `/me` without a session → 401;
  - duplicate email, case-insensitive → 409;
  - self-assigned `role: ADMIN` → 400 with no user created;
  - every invalid field listed;
  - login success;
  - **wrong password and unknown email give an identical 401**;
  - **6th attempt from one IP → 429** while another IP still gets 401;
  - tampered and foreign-signed tokens → 401;
  - a deleted user's token → 401;
  - admin route: student → 403, anonymous → 401, admin → 200.
- New unit tests for env parsing (`JWT_EXPIRES_IN` → seconds, `TRUST_PROXY`) and the shared schemas (normalisation, role rejection).
- **Real server:** the seeded admin logs in (credentials read from `.env`, not printed) → `/me` returns `ADMIN` → logout 204 → `/me` 401. The CORS preflight from the web origin allows credentials.
- Root format, lint, typecheck, test (JS and Python) and build pass.

**Known limitation (documented):** JWTs are stateless, so logout clears the cookie but a copied token stays valid until it expires. Mitigated by the short configurable lifetime and the per-request user reload. A server-side revocation list or token versioning can be added later if needed.

---

## Entry 10 — Domains API (Issue #10, PR #61, 2026-10-10)

**What:** `apps/api/src/domains`, the top level of the Domain → Course → Module → Lesson hierarchy:

- **Public reads** (`@Public()`):
  - `GET /domains`: sorted by name, with the number of **published** courses;
  - `GET /domains/:slug`: the domain and its **published** courses, each with a `lessonCount`.

  Draft or generating courses are never exposed publicly; they are filtered in the database query itself.

- **Admin writes** (`@Roles('ADMIN')`):
  - `POST /domains`: the slug is generated from the name with a shared `slugify` ("Data Structures & Algorithms" → `data-structures-algorithms`). On a clash it becomes `-2`, `-3` and so on, or the request fails with 409 when an explicit slug is taken.
  - `PATCH /domains/:id`: the slug changes only when explicitly given, so published URLs stay stable.
  - `DELETE /domains/:id`: **refused with 409 while any course remains**, with a message saying how many. A race with a concurrent course insert is still caught by the foreign key's `RESTRICT` rule (D16, #7): defence in depth.
- **Status codes** follow HTTP semantics [R99]: 201 created, 204 deleted, 400 invalid, 401/403 auth, 404 unknown, 409 conflict.
- **Shared Zod contracts** (`domainSchema`, `domainDetailSchema`, `courseSummarySchema`, `createDomainSchema`, `updateDomainSchema`, `slugSchema`, `slugify`) for the admin UI (#29) and the catalog pages (#14).
- **Reusable e2e helpers** (`test/helpers.ts`): app factory, `signInAs(role)`, and marker-based cleanup, so tests never depend on an empty database or delete real data.

**Problems and resolutions (including a corrected claim):**

- While reviewing the service, I suspected `NOT: { id: undefined }` would make the duplicate-name check match nothing on create. To verify the fix, I ran a **mutation check** [R100]: I deliberately reinserted the suspected bug and re-ran the tests. The tests still passed. A direct query then showed that **Prisma 7 treats `NOT: {}` as "no filter"**, so **the original code was correct and there was no bug**. The explicit conditional was kept for readability, and the misleading code comment was corrected. Recorded here so the project history doesn't claim a fix that wasn't one.

**Verification:**

- **10 new e2e tests** against PostgreSQL:
  - the list counts only published courses and is sorted;
  - the detail shows only published courses with correct lesson counts;
  - unknown slug → 404;
  - generated slug de-duplicates (`-2`);
  - duplicate name (case-insensitive) → 409, taken explicit slug → 409;
  - every invalid field listed (including the unknown `courseCount`);
  - rename keeps the slug, and an explicit slug change works;
  - deleting an empty domain → 204, a busy one → 409 (drafts counted);
  - unknown id → 404;
  - anonymous → 401, student → 403 on all writes.
- 10 new shared unit tests (`slugify` with accents and symbols, slug rules, input schemas).
- **Real server with the seed data:**
  - `GET /domains` → the 4 seeded domains, with Database Systems = 1 course;
  - `GET /domains/database-systems` → _Database Fundamentals_, 4 lessons;
  - signed in as the seeded admin: create "Cloud Computing" → slug `cloud-computing`; deleting _Database Systems_ → 409 "still has 1 course(s)"; the demo domain deleted → 204.
- Root format, lint, typecheck, test (JS and Python) and build pass.

---

## Entry 11 — Courses and lessons read API (Issue #11, PR #62, 2026-10-10)

**What:** `apps/api/src/courses`, the read side of the learning content:

| Endpoint                                    | Access    | Design                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /courses?domain&q&level&page&pageSize` | public    | **Published only.** Filter by domain slug and level; `q` = case-insensitive match on title/description; **offset pagination** (`page`, `pageSize` ≤ 50) returning `{items, page, pageSize, total, totalPages}`. Count and page are read in one transaction for a consistent total. Deterministic order (title, then id) |
| `GET /courses/:slug`                        | public    | The course **outline**: modules and lessons ordered by their `order` columns, with lesson titles, reading time and video length, **without note bodies** (they load per lesson, keeping the page small). `totalVideoSec` counts each source video **once**, even when several lessons share it                          |
| `GET /lessons/:id`                          | signed in | Notes, key concepts, video (YouTube id, length, channel), module/course context, and **`prevLessonId`/`nextLessonId` across module boundaries** (ordered by module, then lesson)                                                                                                                                        |

- **Object-level access control:** a lesson belonging to an unpublished course returns **404 to students** (not 403, which would confirm it exists) and is **visible to admins** for the review screen (#31). This addresses OWASP API Security's top risk, broken object-level authorisation [R102].
- **Shared contracts:** `courseListQuerySchema` (query-string coercion, limits, unknown parameters rejected), `courseListSchema`, `courseDetailSchema`, `lessonDetailSchema`, for the catalog and lesson pages (#14, #15, #35).
- **Refactor:** the course-card selection and mapping (`course-summary.ts`) is shared by the Domains and Courses services, so there is one definition of what a course card contains.

**Problems and resolutions:**

- **Flaky-by-design test cleanup (D27).** The new suite failed only when run with the others: Vitest runs test files **in parallel** against one database, and each suite's cleanup deleted _all_ e2e-marked users, including the users another suite was still signed in as. Their sessions were then (correctly, per #9) rejected. Fixed with **per-suite fixture scopes** (`createE2eScope()`): every slug, YouTube id and email is built from the suite's own prefix, and cleanup deletes only that scope. This applies the xUnit "fresh fixture" principle of test isolation [R101]. The auth and domains suites were migrated too.
- Domains created _through the API_ get slugs generated from their names, so the domains tests now name them with the suite prefix, keeping them inside the cleanup scope.

**Verification:**

- **10 new e2e tests:**
  - fixtures are created **out of order** on purpose, to prove that ordering comes from the `order` columns;
  - list: domain filter, sorting, draft excluded, lesson counts;
  - pagination (2 pages);
  - search on description (case-insensitive) and title; level filter; no-match;
  - invalid query → 400 listing every problem;
  - outline order, `totalVideoSec` = 600 + 900 with a shared video counted once, no note bodies;
  - draft and unknown course → 404;
  - lesson: 401 without a session; notes, video and context; prev/next **across the module boundary** and null at both ends;
  - draft lesson: student 404, admin 200; unknown → 404.
- 7 new shared unit tests for the query schema.
- **Stability:** the full e2e suite (44 tests) passed in **3 consecutive parallel runs**, with **0 leftover fixtures** in the test database.
- **Real server, seeded data (done-when):**
  - `/courses` lists _Database Fundamentals_;
  - the outline shows 2 modules × 2 lessons and 12.5 h of distinct video;
  - **signed in as the seeded student, all 4 lessons were read by following `nextLessonId`** (module 1 → module 2 → end), each with its notes and 3–6 timestamp anchors;
  - anonymous lesson access → 401.
- Root format, lint, typecheck, test (JS and Python) and build pass.

---

## Entry 12 — Web authentication pages and session handling (Issue #12, PR #63, 2026-10-10)

**What:** the browser side of authentication in `apps/web`.

| Concern          | Design                                                                                                                                                                                                                                                                                                                                                                                                                           | Ref          |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| Forms            | `/login` and `/register` with **react-hook-form** [R103] and `zodResolver` over the **same shared Zod schemas the API uses** (#9). Inline field errors; API errors mapped back to fields (400) or shown as a form alert (401 generic, 409 duplicate, 429 rate-limited, network)                                                                                                                                                  | [R103][R44]  |
| Accessibility    | Labelled inputs, `aria-invalid` and `aria-describedby` linking each field to its error, `role="alert"` for form errors, appropriate `autocomplete` values                                                                                                                                                                                                                                                                        | [R105]       |
| Session state    | `useMe()` (TanStack Query, `GET /auth/me`, 401 → `null`) shared by every component through the cache. Login and register write the user into the cache; logout **clears the whole cache** so no previous user's data survives                                                                                                                                                                                                    | [R62]        |
| Header           | User menu: initials, name and email, Dashboard, Admin (admins only), Log out. Skeleton while loading; Sign in when signed out                                                                                                                                                                                                                                                                                                    |              |
| Route protection | `src/proxy.ts` (Next.js 16's renamed middleware) makes **optimistic checks** as the Next.js authentication guide recommends [R106]. No cookie on `/dashboard`, `/learn/*` or `/admin/*` → redirect to `/login?next=…`. On `/admin/*`, the role claim is read **without verifying the JWT** (the web app never holds the secret) and non-admins get a **real HTTP 403** page. **The API remains the authority** for every request | [R106][R102] |
| Redirect safety  | `safeNextPath()` accepts only same-site relative paths, rejecting `//host`, `/\host`, `javascript:` and control-character tricks (unvalidated-redirect prevention)                                                                                                                                                                                                                                                               | [R104]       |
| Rendering        | No cookie reads on the server, so **every page stays statically prerendered** under Cache Components; session UI streams in on the client (Next.js "authentication with Cache Components" guidance)                                                                                                                                                                                                                              | [R106]       |

**Decisions:** D29 (same-site deployment), D30 (optimistic proxy plus client session), D31 (no experimental `forbidden()`).

**Problems and resolutions:**

- **Next.js 16 changes**, read from the bundled docs before coding: middleware is now `proxy.ts`; with Cache Components, request-time reads must sit behind `<Suspense>` (the forms read `?next=`, so they're wrapped); `forbidden()` is still experimental, so a normal `/forbidden` page is served with status 403 instead.
- **Browser-test findings, all in the test harness, none in the app:**
  - Next's accessible **route announcer** repeats the page heading and uses `role="alert"`, which made text and alert locators ambiguous. The tests now target headings and in-form alerts specifically.
  - A **hydration-mismatch warning** came from Playwright hiding the text cursor (`caret-color: transparent`) during a screenshot taken before hydration. It disappeared when caret hiding was turned off, which confirms the app itself was clean.
  - Repeated runs from one IP hit **our own rate limits** (5 logins per minute, 5 sign-ups per hour). Restarting the API reset the in-memory counters, and the limiter is shown working as designed.

**Verification:**

- **13 web unit tests** (Vitest): route decisions (public, signed-out, student, admin, malformed token, prefix-vs-segment) and redirect safety (7 attack strings).
- **Real-browser test** (headless Chrome via playwright-core) against the running API and web app, **16/16 checks** with **0 console errors or warnings**:
  1. signed-out `/dashboard` → `/login?next=/dashboard`;
  2. inline Zod errors and `aria-invalid`;
  3. **register → signed in on `/dashboard`**, account menu visible;
  4. **refresh keeps the session**;
  5. duplicate email → 409 message;
  6. wrong password → generic error;
  7. **login → returns to the `?next=` path** (with its query string);
  8. student on `/admin` → **HTTP 403** page;
  9. **logout via the menu** → home with Sign in, and `/dashboard` requires login again;
  10. `?next=//evil.example` ignored;
  11. the seeded admin can open `/admin`, and the menu shows the Admin link.
- The test accounts created by the browser runs were deleted afterwards; only the seeded users remain.
- Production build: all 7 routes static, plus the proxy. Root format, lint, typecheck, test (shared 28, web 13, API 12 + 44, Python) and build pass.

---

## Entry 13 — Landing page and global navigation (Issue #13, PR #64, 2026-10-10)

**What:**

- **Landing page** (`/`), with sections taken from the project report's abstract:
  - hero with CTAs that adapt to the visitor (_Start learning free_ / _Continue learning_ + _Browse domains_);
  - **the problem** (scattered content, time lost searching, long videos);
  - **how it works** (Ingest → Structure → Learn & ask);
  - **what you get** (learning path, study notes, course-aware assistant);
  - **featured domains** from the API.

  No invented statistics or testimonials.

- **Featured domains are fetched on the server and cached** with Next.js 16 `'use cache'` + `cacheLife('hours')` + `cacheTag('domains')` [R107], so the page is a **static page that revalidates in the background** (stale-while-revalidate semantics [R108]). If the API can't be reached, the function returns a fallback with `cacheLife('seconds')`. The build then still succeeds (CI has no API) and the section recovers within about a minute.
- **Responsive navigation** [R109]: inline links from 640 px up, a slide-in **Sheet** menu on phones; `aria-current` on the active link. _Dashboard_ and _Admin_ appear only for signed-in users and admins.
- **Footer:** project summary, academic credits (Dept. of CSE, VSSUT Burla, supervisor Dr. Sucheta Panda), links to the domains page, the GitHub repository and the report PDF, the licence, and the API status.
- **New API endpoint `GET /auth/session`** (D32): always **200**, `{ user | null }`. The guard's token logic moved into `AuthService.resolveSession()`, so the guard and the endpoint share one implementation. `useMe()` now uses it.

**Problems and resolutions:**

- **Builds must not depend on a running API.** We verified both cases: with the API up, `/` is **fully static** with the domains baked into the HTML (revalidate 1 h, expire 1 d). With the API unreachable, the build succeeds and `/` becomes a **partial prerender**: a static shell plus a skeleton, with the domains streamed later.
- **Console noise for signed-out visitors.** The browser test found `401 Unauthorized` logged on every signed-out page view, because `useMe()` called `/auth/me`. That's correct HTTP, but a poor experience and it hides real errors. Fixed with the always-200 session endpoint, the same approach common auth libraries take. The #12 login-flow test was re-run as a regression check and **no longer needs any filter for expected 401s**.

**Verification:**

- **Responsive browser test** (headless Chrome) at **360, 768 and 1280 px in light and dark: 27/27 checks, 0 console errors or warnings.**
  - No horizontal scrolling at any width.
  - The hero and all 4 domain cards render.
  - The correct navigation for each width (phone menu below 640 px).
  - **The phone menu opens, navigates and closes.**
  - The hero CTA goes to `/register`.
  - The footer credits VSSUT and the supervisor.
- **#12 regression:** the login flow is still 16/16 with 0 console errors.
- New API e2e test: `/auth/session` returns `{user:null}` for no cookie and for a garbage cookie, and the user when signed in. API e2e total: 45.
- Root format, lint, typecheck, test (shared 28 · web 13 · API 12 + 45 · Python) and build pass.

---

## Entry 14 — Domain catalog pages (Issue #14, PR #65, 2026-10-10)

**What:**

- **`/domains`**: grid of domain cards (description, published-course count), with a skeleton while loading.
- **`/domains/[slug]`**: breadcrumb, heading, description and count, then the domain's **course cards** (YouTube thumbnail through `next/image`, title, description, level, lesson count) with:
  - **search** (case-insensitive and **accent-insensitive**; every word must match, across title and description) and **level filter** (`aria-pressed` toggle buttons);
  - filtering runs **client-side** over the already-loaded list (instant, no extra requests), and the **state lives in the URL** (`?q=&level=`, search debounced 250 ms), so filtered views can be shared and bookmarked;
  - **empty states**: a domain with no courses, and "no courses match" with _Clear filters_. Unknown slug → 404.
- **Incremental Static Regeneration with Cache Components** [R110]: `generateStaticParams` prerenders every known domain at build time (`cacheLife('hours')`). Domains created later are served instantly through the **App Shell** and filled in on demand (Partial Prefetching). `params` is awaited inside `<Suspense>`, as the Next.js guide requires.
- **Images:** YouTube's CDN (`i.ytimg.com/vi/**`) is allow-listed in `remotePatterns`. **First-row thumbnails load eagerly** (they are often the Largest Contentful Paint [R111]); the rest load lazily.
- Shared `DomainCards`, used by both the landing page and `/domains`.

**Problems and resolutions: making builds independent of the API (D34).** This needed four hypotheses, each tested by building with the API reachable, unreachable, and **absent (CI-like)**, and checking exit codes:

1. _Shared `cacheLife('seconds')` failure entries_ (the #13 approach) produced **"Unexpected cache miss after cache warming phase"** once a second route (`/domains`) and `generateStaticParams` used the same function. The docs explain why: entries with `expire` under 5 minutes are **excluded from prerenders**.
2. _Shared constant vs fresh object_: hypothesis **rejected** by experiment (the error remained).
3. _Throw inside `use cache` and catch in the page, deferring with `connection()`_: **failed the build**. An error thrown inside a cached function fails the prerender even when the caller catches it, and the error **loses its class across the cache boundary**, so `instanceof` checks don't work.
4. **Adopted:** cached functions **never throw**. On failure they return `UNAVAILABLE` cached with **`cacheLife('minutes')`**, which is long enough to be included in prerenders and **revalidates every minute**, so pages heal soon after the API is back. Success caches for hours. `generateStaticParams` uses a separate **uncached** build-time fetch with a placeholder param, since Cache Components needs at least one.

Result: **all three build scenarios exit 0 with no errors**. With the API up, domain pages are static (revalidate 1 h); without it, static with revalidate 1 min.

- A clean **git worktree of `main`** was used to compare builds, after a `git stash` comparison turned out invalid (untracked files stayed in place). Recorded so the method can be reproduced.
- The browser test flagged the thumbnail as the LCP element loaded lazily, so first-row images became eager. The optimizer itself was verified separately (HTTP 200, a 14 KB optimized JPEG).

**Verification:**

- **19 web unit tests** (6 new for `filterCourses`/`parseCourseFilter`: empty filter, title and description, all terms required, accents, level, combined, unknown level, length cap).
- **Browser test** (headless Chrome), **16/16 checks, twice in a row, 0 console problems**:
  - `/domains` shows 4 cards;
  - navigating into Database Systems shows the breadcrumb and the seeded course card (title, _Beginner_, _4 lessons_);
  - the **thumbnail loads, eager-loaded**;
  - search `sql` → 1 and `?q=` updates; `quantum` → the empty state; Clear filters resets the UI and URL;
  - level Advanced → 0 (`aria-pressed`), Beginner → 1;
  - a **deep link** `?level=Beginner&q=normaliz` restores the state;
  - an empty domain shows the no-courses message; an unknown domain → 404;
  - **360 px: no horizontal scroll**.
- Root format, lint, typecheck, test (shared 28 · web 19 · API 12 + 45 · Python) and build pass.

---

## Entry 15 — Course overview page (Issue #15, PR #66, 2026-10-10) · P1 complete

**What:** `/courses/[slug]`:

- **Header:** breadcrumb (Domains / domain / course); title; description; facts (level, modules, lessons, **total video time** formatted as e.g. "12h 28m", counting each source video once); thumbnail; and an **enroll CTA** that is a placeholder until #33. Signed-out visitors see _Sign in to enroll_, which returns them to the course via `?next=`; signed-in students see a disabled _Enroll_ with "Enrollment opens soon".
- **Curriculum:** an accessible **accordion** (Radix via shadcn; `aria-expanded`), first module open, each lesson with its order and reading time.
- **Sharing and search:**
  - **Open Graph and Twitter Card metadata** [R113] (title, description, absolute URL and thumbnail image via `metadataBase` from the new `NEXT_PUBLIC_SITE_URL`, canonical URL);
  - **schema.org `Course` JSON-LD** [R112], with `<` escaped as `\u003c` so database content can't break out of the script tag (Next.js JSON-LD guidance).
- **ISR**, same pattern as the domain pages: known courses prerendered (`generateStaticParams` walks the paginated course list at build), the App Shell for new ones, `UNAVAILABLE` cached for minutes when the API is down.

**Two bugs found by the regression run and fixed:**

1. **Hydration mismatch (latent since #12).** The course content streams in through a nested `<Suspense>`. When that late HTML hydrated, the client's session query had _already_ resolved, so `EnrollButton` rendered differently from the server's skeleton, and React threw _"Hydration failed"_. The fix was made **once, in `useMe()`**: a `useHydrated()` hook (`useSyncExternalStore` with a server snapshot of `false`, React's standard hydration-safe pattern [R114]) makes the hook report "pending" until hydration finishes, so server and client HTML always match. Every session-aware component benefits.
2. **Rate limit on `/auth/session` (introduced in #13).** Re-running the earlier browser suites produced `429 Too Many Requests` on page views. `@SkipThrottle()` without arguments only skips a throttler named `default`, and ours is `auth`, so session checks counted against the 20-per-minute auth limit: a user opening more than 20 pages a minute would have looked signed out. Fixed with `@SkipThrottle({ auth: true })`. A **new e2e test** (30 rapid session checks from one IP, all 200) was **mutation-checked**: it fails with the bug restored and passes with the fix.

- A browser check of the phone menu became timing-sensitive once `/domains` existed: client-side navigation now plays the close animation. The test now waits for the menu to hide, with a timeout.

**Verification:**

- **Course browser test, 16/16, 0 console problems:**
  - reached from the domain page; breadcrumb; facts (Beginner, 2 modules, 4 lessons, 12h 28m of video); description;
  - module 1 open, module 2 collapsed (`aria-expanded=false`); expanding shows its lessons; reading times;
  - **signed-out CTA → login → back to the course as the seeded student → disabled Enroll placeholder**;
  - OG image = the thumbnail; JSON-LD `@type: Course`;
  - unknown course → 404; **360 px with no horizontal scroll**.
- **Regression, all browser suites with 0 console problems:** #12 login 16/16, #13 landing 27/27, #14 domains 16/16.
- Build: **API up**, `/courses/database-fundamentals` is prerendered with OG and JSON-LD in the HTML; **API unreachable and CI-like**, exit 0 with no prerender errors (only our own `[catalog]` log lines).
- Unit tests: web 28 (new duration and plural formatting tests), shared 28, API 12 + **46** e2e. Root format, lint, typecheck, test (JS + Python) and build pass.

**Phase P1 complete (#7–#15):** schema and migrations, seed, authentication, domains and courses API, and the web auth, landing, catalog and course pages. A visitor can now sign up, browse domains, filter courses and read a course outline.

---

## Entry 16 — LLM/embedding provider factory and prompt loader (Issue #16, PR #67, 2026-10-10) · P2 begins

**What:** the foundation of the AI pipeline in `services/ai/app/generation/`, on **LangChain 1.x** [R20] (`langchain-core` 1.6, `langchain-openai` 1.7, `langchain-ollama` 1.1). Only the core and the two provider integrations are installed, not the full `langchain` package.

| Module                    | Design                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `providers.py`            | `get_chat_model(settings, operation=…)` and `get_embeddings(settings)` return **OpenAI** (`ChatOpenAI`, `OpenAIEmbeddings`) or **Ollama** (`ChatOllama`, `OllamaEmbeddings`) models depending on `LLM_PROVIDER`. **Every model name comes from configuration.** Timeouts and retries are configurable (`LLM_TIMEOUT_S`, `LLM_MAX_RETRIES`). A missing OpenAI key raises a clear `ProviderNotConfiguredError`               |
| `embedding_models.py`     | Registry of supported embedding models: **dimension** and **Pinecone index suffix** (`text-embedding-3-small` 1536-d `-te3s`, `-3-large` 3072-d `-te3l`, `nomic-embed-text` 768-d `-nomic`, `mxbai-embed-large` 1024-d `-mxbai`)                                                                                                                                                                                           |
| config validation         | The service **refuses to start if `PINECONE_INDEX` doesn't match the embedding model** (D38). Switching to Ollama while pointing at the OpenAI index would otherwise mix 768-d and 1536-d vectors and break retrieval                                                                                                                                                                                                      |
| `prompts.py` + `prompts/` | **Versioned prompt files** (D39): Markdown with front matter (`name`, `version`, `description`, `variables`) and `{{variable}}` placeholders. Single braces stay literal, so prompts can contain JSON or code. **Strict:** undeclared placeholders, unused variables, and missing or unexpected values are all errors. `name@version` will be **stored with generated content** for provenance and reproducible evaluation |
| `usage.py`                | `TokenUsageCallback` (a LangChain callback) is attached to every chat model by the factory. It logs **one JSON line per call** (operation, model, input/output/total tokens, request id) and can add to a thread-safe `UsageTotals` for a whole job (#27). It reads the standard `usage_metadata`, falling back to OpenAI's `token_usage` (D40)                                                                            |
| `/health`                 | Now also reports `embeddingDimension` (the shared TypeScript schema is updated to match)                                                                                                                                                                                                                                                                                                                                   |

**Problems and resolutions:**

- **mypy and LangChain aliases.** `OpenAIEmbeddings` accepts `api_key`/`timeout` at runtime, but its typed constructor doesn't expose those aliases, so the real field names (`openai_api_key`, `request_timeout`) are used. In tests the key is narrowed with `isinstance(..., SecretStr)`, because LangChain also accepts key-provider callables.
- **Request ids in logs (D41).** A test showed the formatter read the request id at **format** time, so a record formatted later (or on another thread) could lose it. Fixed at the root: a **log-record factory** stamps the request id onto each record **when it is created**.
- Config errors that span several fields had no field name (`- : …`); they are now labelled `CONFIG`.

**Verification:**

- **20 new Python tests**, all offline, using LangChain's fake models:
  - the factory builds OpenAI models from config (model, temperature, retries, key);
  - **switching to Ollama swaps both models with no code change**;
  - every chat model carries the usage callback;
  - a missing key fails clearly;
  - prompt parsing and strict rendering: 5 invalid-file cases, missing and unexpected values, literal insertion, path-traversal names rejected, name/filename check;
  - usage totals across calls;
  - **a JSON log line with request id, operation and token counts**;
  - the OpenAI fallback and missing usage;
  - embedding dimensions; **index/model mismatch rejected**; unknown model rejected.
- **Real service (done-when):**
  - default → `openai | gpt-4o-mini | text-embedding-3-small (1536-d)`;
  - `LLM_PROVIDER=ollama` with `PINECONE_INDEX=coursecraft-nomic` → `ollama | llama3.1:8b | nomic-embed-text (768-d)`, **with no code changes**;
  - `LLM_PROVIDER=ollama` with the OpenAI index → **refuses to start** and explains the required suffix.
- Python: 44 tests, Ruff, mypy `--strict` (27 files). JS: shared, web, API and build pass.

No real model calls are made yet; the first will be in #21 (embeddings) and #23 (notes), which need an OpenAI API key.

---

## Entry 17 — YouTube URL parsing and metadata via yt-dlp (Issue #17, PR #68, 2026-10-10)

**What:** SPEC §7.1 step 1, in `services/ai/app/ingestion/`:

- **`youtube_urls.py`: a strict parser** for `watch`, `youtu.be`, `shorts`, `embed`, `live` and `playlist` URLs, including `m.`, `music.` and `youtube-nocookie.com`. It extracts an 11-character video id or a playlist id.
  - **Rejected:** other sites, look-alike hosts (`youtube.com.evil.example`), credentials in URLs, unusual ports, non-HTTP schemes (`javascript:`, `file:`), malformed ids, channels and searches, and over-long input.
  - A watch URL carrying `list=` is treated as the single video it points to; whole playlists use `/playlist?list=`.
- **SSRF defence (D42).** yt-dlp supports over a thousand sites, so a user's URL **never reaches it**. Only **canonical URLs rebuilt from validated ids** are passed to yt-dlp, which is also restricted to the `youtube`, `youtube:playlist` and `youtube:tab` extractors (`allowed_extractors`, anchored regexes). This follows the OWASP SSRF guidance of allow-listing inputs rather than trying to filter bad ones [R116].
- **`metadata.py`: yt-dlp** [R23] with `skip_download` (nothing is downloaded):
  - per video: title, channel, duration, language, **chapters** (start and title), and a stable `i.ytimg.com/.../hqdefault.jpg` thumbnail (already allow-listed by the web app);
  - **playlists are listed flat** (no per-video resolution) and fetch one extra entry to detect truncation beyond `MAX_VIDEOS_PER_COURSE` (now shared by the API and the AI service);
  - per-video lookups run **in parallel** (4 threads, input order kept);
  - duplicates are removed;
  - **unavailable videos (private, removed, live or upcoming, no duration) are reported with a clean reason instead of failing the batch** (D43).
- **`POST /ingest/metadata`** (internal key required): `{urls[]}` or `{playlistUrl}` → `{videos, failed, truncated, maxVideos}`. **Every invalid URL is listed at once** (`urls[1]: …`). The error handler now passes lists of messages through as arrays, as the shared error contract allows.

**Problems and resolutions:**

- **A crash found by the tests:** `javascript:alert(...)` became `https://javascript:alert(...)`, and Python's `urlsplit` raises `ValueError` _lazily_ when `.port` is read on a non-numeric port. The port is now read inside the guarded block.
- **Readable failure reasons:** yt-dlp errors (`ERROR: [youtube] <id>: Private video`) are cleaned with one anchored pattern, leaving just `Private video`.
- **Typing:** yt-dlp has no inline types, so the typeshed stubs (`types-yt-dlp`) were added, keeping strict mypy meaningful rather than ignoring the module.
- `HTTP_422_UNPROCESSABLE_ENTITY` is deprecated in Starlette in favour of `…_CONTENT` (the RFC 9110 name) [R99]. The suite now runs cleanly with deprecation warnings treated as errors.
- The #5 "network tests must be opt-in" canary (a test that always fails if network tests run) was retired, now that real network tests exist.

**Verification:**

- **33 URL tests:** 13 valid video forms, 2 playlist forms, and **17 rejected inputs**, including the cloud metadata address `169.254.169.254`, `file://`, a look-alike host, credentials, an odd port, `javascript:` and script injection in the id.
- **Metadata and endpoint tests** (fake extractor):
  - canonical URL and options passed to yt-dlp; field mapping, chapters and thumbnail;
  - live, upcoming and no-duration videos rejected; clean error reasons (3 cases);
  - flat playlist listing with truncation;
  - de-duplication, order, failure collection, the cap;
  - endpoint: camelCase response, playlist, every invalid URL listed, 5 bad request shapes, wrong internal key → 401.
- **Live YouTube (`pytest -m network`): 2/2 in about 6 s**: the seed's SQL course (title, channel, over 4 h, 20+ chapters) and a 6-video freeCodeCamp playlist capped at 3 (`truncated: true`).
- **Real service with the internal key:**
  - playlist → 6 videos, `truncated: false`;
  - a mixed list with a duplicate, a `&t=` timestamp and a non-existent id → 2 videos plus `failed: "This video is unavailable"`;
  - **SSRF attempt** with `http://169.254.169.254/…` → 422, nothing fetched;
  - no key → 401.
- Python: 97 offline + 2 network tests, Ruff, mypy `--strict` (33 files). JS: all checks and build pass.

---

## Entry 18 — Transcript fetching (Issue #18, PR #69, 2026-10-10)

**What:** SPEC §7.1 step 2 (before Whisper), `services/ai/app/ingestion/transcripts.py`:

- **Source order:**
  1. **youtube-transcript-api** [R22] (v1.2): **manual English → auto-generated English → YouTube's translation to English → the original-language captions**, labelled honestly;
  2. **yt-dlp subtitle tracks** [R23] as **WebVTT** (manual, then automatic English), used when the first source is blocked, fails or finds nothing.
- **Normalisation:** `{text, start, duration}` segments; HTML entities unescaped; non-speech noise removed (`[Music]`, `[Applause]`, `(laughs)`, `♪`, `>>`); whitespace collapsed; empty segments dropped; sorted by time.
- **WebVTT parser** [R117] that handles YouTube's **"rolling" auto-captions**: each line first appears with inline word timings, then repeats in 10 ms hold cues and in the next cue. Lines matching one of the last few emitted lines are dropped, and inline tags are stripped. The same algorithm handles manual captions, where a cue's two lines form one sentence.
- **Two error types for the job pipeline:**
  - `NoTranscriptError` → **404**: no captions exist, or the video is inaccessible. Definitive; Whisper (#19) takes over.
  - `TranscriptUnavailableError` → **503** + `Retry-After: 60`: YouTube blocked or couldn't be reached. Retry later.
- **Defence in depth:** caption files are only downloaded from `https://*.youtube.com` URLs, on top of the #17 SSRF rule.
- **`POST /ingest/transcript`** (internal key): `{youtubeId}` (11-character id validated) → `source`, `language`, `translatedFrom`, `fetchedWith`, `segmentCount`, `coveredSec`, `segments`.

**Problems found by testing, and their fixes:**

1. **Mis-timed auto captions (a real bug).** YouTube's auto cues contain a line holding a single space, and the cue splitter treated "newline, whitespace, newline" as a separator. That cut each cue in two and attached its text to the _next_ cue's time, about 1.5 s late, which would have pushed every timestamp anchor in auto-captioned lessons late. Cues are now split only on **empty** lines, as the WebVTT spec defines. The fixture test now asserts the start times, and a **mutation check** confirmed it fails with the old splitter. On real data the parser's timestamps now **match youtube-transcript-api's exactly** (first five: 2.24, 3.84, 5.28, 7.40, 8.92 s; 1,640 vs 1,642 segments, the difference being noise-only segments).
2. **A misleading 503 (design fix).** For one real video the only captions were auto-generated and **labelled Hindi, but the speech was English**, written phonetically in Devanagari (YouTube mis-detection). YouTube refused to translate them (`NotTranslatable`), so the code fell through to yt-dlp, whose machine-translated track request failed, and the result was "temporarily unavailable", although YouTube was reachable. Now each translation attempt is independent, and the **original-language captions are returned with their real language** (200, `language: "hi"`, 2,204 segments). That is correct for genuinely non-English lectures, which the LLM can still turn into English notes.
3. **Recorded for #19 (GitHub issue and ISSUES.md updated):** mislabelled captions like these are unusable, so Whisper should also run when the **caption language differs from the video's spoken language** (from #17's metadata).

**Verification:**

- **26 new offline tests**:
  - noise cleaning (6 cases);
  - manual VTT (two-line cue, HTML entities, hour timestamps, NOTE block);
  - **rolling auto VTT** (no repeats, **correct start times**);
  - the decision tree with fake APIs: manual over auto; auto fallback with noise removed; translation; **refused translation → original language without calling yt-dlp**; untranslatable track; inaccessible video → 404 with no fallback; disabled → yt-dlp → none;
  - **blocked or network failure → yt-dlp VTT** (3 error kinds); `en-orig` mapping; **captions from non-YouTube hosts never fetched**; both sources failing → temporary error;
  - endpoint: shape, 404, 503 with `Retry-After`, 3 invalid ids.
- **Live YouTube (`pytest -m network`): 6/6 in about 20 s**:
  - **manual English** (the seed's SQL course: over 1,000 segments);
  - **auto English** (`kqtD5dpn9C8`);
  - **no captions → `NoTranscriptError`** (`LXb3EKWsInQ`);
  - **the yt-dlp fallback parsing real VTT** with no rolling repeats;
  - plus #17's metadata tests.
- **Real service:** the SQL course → 200, 4,514 segments covering 15,638.6 s (the full video); the mislabelled video → 200 with `hi`; no-captions video → 404.
- Python: 123 offline + 6 network tests, Ruff, mypy `--strict`. JS: all checks and build pass.

---

## Entry 19 — Whisper transcription fallback (Issue #19, PR #70, 2026-10-10)

**What:** speech-to-text for videos without usable captions, **running locally and free** (`services/ai/app/ingestion/whisper.py`):

- **Whisper** [R6] through **faster-whisper** [R24] (CTranslate2 [R119]), on the **CPU with int8 quantisation** (CTranslate2 has no Apple GPU backend). **Voice-activity detection** (Silero VAD [R120]) skips silence and music, which also reduces Whisper's known tendency to hallucinate text over non-speech audio. Each 30 s window is decoded independently (`condition_on_previous_text=False`) to avoid the repetition loops long lectures can trigger.
- **Audio only** is downloaded with yt-dlp as the **original stream, with no conversion**, so **no ffmpeg binary is needed**: faster-whisper decodes it with PyAV [R118]. It goes into a **temporary directory that is always deleted**, even when transcription fails. The **length is checked before downloading** against `WHISPER_MAX_MINUTES` (default 90). The download is retried once.
- **When Whisper runs** (D47):
  1. **no captions exist** (404 from the caption sources);
  2. **the caption language ≠ the spoken language** (`spokenLanguage` from #17's metadata), for YouTube auto-captions generated in the wrong language (found in #18).

  It never runs for inaccessible videos. If Whisper can't run in case 2 (too long, download failed), the existing captions are kept rather than failing.

- **Outcomes:** `source: WHISPER`, `fetchedWith: whisper`, the detected language, cleaned segments. Music-only audio → "no speech detected" (404). Too long → 404 with the reason. Download failure → 503 (retry).
- New settings: `WHISPER_ENABLED`, `WHISPER_MAX_MINUTES` (plus the existing `WHISPER_MODEL`: tiny, base, small or medium).

**Problems found while building it:**

1. **Dependency incompatibility.** faster-whisper 1.2.1 (the latest) calls `av.open(metadata_errors=…)`, which **PyAV 19 removed**, so every transcription crashed. Testing PyAV versions showed **18.1 is the newest compatible one**; it is pinned `>=18,<19`, with a comment to lift the pin once faster-whisper supports PyAV 19.
2. **Music-only videos.** Two candidate "no-caption" videos produced **0 segments** with low language confidence (about 0.55): they contain no speech, and VAD correctly removed everything. This confirmed the "no speech detected" path.
3. **Transient HTTP 403** from YouTube's media servers on one audio download. A format probe minutes later downloaded every format successfully, so the error was transient. It is retried once, and still surfaces as a retryable 503 if it persists.
4. faster-whisper has no type information and no stubs package, so a **targeted mypy override** for that module only keeps `--strict` everywhere else; its results are wrapped in typed dataclasses.

**Measured on the developer's MacBook (Apple M5, `base` model, CPU int8):**

| Video                                                                      | Audio | Time                       | Result                                                                                                      |
| -------------------------------------------------------------------------- | ----- | -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Tk1t3WKK-ZY` "What is a database in under 4 minutes" (**no captions**)    | 226 s | **9.1 s (~25× real time)** | 59 segments, English (p = 1.0)                                                                              |
| `jNQXAC9IVRw` "Me at the zoo" (2005 phone audio, human captions available) | 19 s  | 0.9 s                      | Near-identical to the human captions, with 2 word errors ("one of" for "in front of", "punks" for "trunks") |

**Known limitation:** for the #18 video, **YouTube's own metadata language is also `hi`**: YouTube mis-detected the whole video, not just its captions. The mismatch rule therefore can't fire automatically for such videos (it was exercised by passing `spokenLanguage: "en"` manually). A possible improvement is a **language probe**: let Whisper detect the language from a short audio sample when the captions are auto-generated and non-English.

**Verification (done-when ✅):**

- **A no-caption video produces a transcript locally:** `Tk1t3WKK-ZY` → `WHISPER`, 59 segments covering the full 226 s, through the real endpoint (19 s end to end).
- **16 new offline tests:**
  - no captions → Whisper (with cleaning);
  - an inaccessible video never reaches Whisper;
  - **the mismatch rule** in 5 cases (Hindi captions vs English speech → Whisper; same base language; unknown spoken language; YouTube translation is intentional);
  - captions kept when Whisper can't run (3 failure kinds);
  - too long → definitive; download failure → temporary; music only → "no speech"; Whisper disabled;
  - **the length guard skips before downloading**;
  - **audio deleted even when the model crashes**.
- **Live (`pytest -m network`): 7/7 in about 41 s**, including real Whisper on the no-caption video.
- **Real mismatch path:** `4ZZrP68yXCI` + `spokenLanguage: "en"` → Whisper attempted → skipped (126 min > 90) → captions kept, all visible in the logs.
- Python: 139 offline + 7 network tests, Ruff, mypy `--strict`. JS: all checks and build pass.

---

## Entry 20 — Timestamp-aware chunking (Issue #20, PR #71, 2026-10-10)

**What:** SPEC §7.1 step 3, `services/ai/app/processing/chunking.py`:

- **Whole transcript segments** are packed in order into chunks of **≤ 800 tokens**, and each chunk begins with **≤ 120 tokens repeated from the previous one**, so ideas that cross a boundary stay retrievable [R8]. Sizes come from `CHUNK_TARGET_TOKENS` and `CHUNK_OVERLAP_TOKENS`.
- **Real timestamps:** each chunk's `startSec`/`endSec` are actual caption boundaries, needed for citations and "jump to this moment" links. Each chunk also records **`overlapChars`**, how much of its text repeats the previous chunk, which retrieval will use to de-duplicate neighbours (#40).
- **Exact token sizing** with tiktoken `cl100k_base` [R29] (the tokenizer of the `text-embedding-3` models): sizes are measured on the **joined text**, not summed per segment.
- Oversized segments (rare) are split **word by word** under the same exact check, with their time span shared in proportion to length. A pathological single "word" is cut by tokens.

**Property-based testing** [R121] with **Hypothesis** [R122]. Instead of a few hand-picked cases, the generator produces hundreds of random transcripts (random words, durations and segment counts; random chunk and overlap sizes) and checks the invariants on every one:

- **no text lost:** the chunks with their overlaps removed rebuild the transcript **exactly**;
- no chunk exceeds the target, and the reported token counts are exact;
- start and end times never go backwards;
- the repeated text really is the previous chunk's ending, and is ≤ the overlap limit;
- **every chunk adds new text.**

**Bugs found by property testing (each reduced to a minimal counterexample):**

1. **Token sums overshoot.** BPE tokenisation is context-sensitive at word boundaries (`"normalization"` vs `" normalization"`), so adding up per-segment counts let chunks exceed the limit. A 2-word counterexample showed it. Fixed by measuring the joined text exactly.
2. **LangChain's token splitter only approximates its limit:** it estimates merged sizes the same way, so the oversized-segment test produced pieces over 100 tokens. It was replaced with exact word packing, and the `langchain-text-splitters` dependency was dropped (a deliberate deviation from the issue text).
3. **A flawed test oracle.** Detecting overlap by string matching gave false positives on repetitive text ("database database …"). Overlap became explicit data (`overlapChars`), which the tests now check exactly.
4. **Repeat-only chunks.** Found by a **2,000-example run** that the default 150 examples missed: with target 20 and overlap 10, carrying a 5-token segment forward left no room for the next 16-token segment, producing a chunk made entirely of repeated text. The overlap now always leaves room for the next new segment. A regression test pins the minimal case, and **CI now runs the thorough profile** (2,000 examples, about 5 s).

**Verification:**

- **The issue's acceptance case:** a deterministic **1-hour transcript** (1,200 caption segments of 3 s) → chunks start at 0.0 s and **end at exactly 3600.0 s**; every boundary is a real 3 s segment boundary; chunks are well filled (> 600 tokens each).
- **Real data:** the seed's **4 h 20 min SQL course** (4,514 caption segments, 61,784 tokens) → **91 chunks in 0.33 s**; tokens min/avg/max **564/789/800**; average overlap **112 tokens**; no repeat-only chunks; the last chunk ends at 15,638.6 s, the full video.
- 11 chunking tests (incl. the property test and the minimal regression), new config validation (overlap < chunk). The thorough profile passed 3 consecutive random runs.
- Python: 151 offline + 7 network tests, Ruff, mypy `--strict`. JS: all checks and build pass.

---

## Entry 21 — Embeddings and the pgvector store (Issue #21, PR #72, 2026-10-10)

**What:** SPEC §6 and §7.1 step 4. Chunks are embedded and stored so that the RAG chatbot (P5) can retrieve the right moment of the right lecture.

- **Vector store: pgvector instead of Pinecone** [R123] (a deviation from the report, D50). Vectors live in the project's own PostgreSQL. The Docker image changed from `postgres:16-alpine` to `pgvector/pgvector:0.8.7-pg16` (same PostgreSQL 16 data directory). Because the C library changed (musl → glibc), all indexes were rebuilt with `REINDEX DATABASE` and the data was checked afterwards (users, domains, course, lessons, email lookups).
- **Layout** (D51): schema `vector_store`, owned by the AI service, with one table per embedding model (`chunks_nomic` is 768-d, `chunks_te3s` is 1536-d). The service creates the extension, the schema and the table on first use, and **refuses to start** if an existing table's dimension doesn't match the model.
- **Course isolation** (D52): every query filters on `course_id`; search is **exact** cosine similarity (`1 - (embedding <=> q)`), with no approximate index.
- **Idempotent writes:** row id = `{lessonId}-{index}`, the same id as the API's `Chunk` row. Re-indexing a lesson deletes and inserts **in one transaction**, so there are never stale or duplicate chunks.
- **Embeddings with Ollama `nomic-embed-text`** [R124][R26], free and local (D53). The embedder adds the model's **task prefixes** (`search_document:` / `search_query:`) [R125], embeds in batches and checks every vector's dimension.
- **SQL safety:** every value is a bound parameter and table names are composed with `psycopg.sql.Identifier` [R126], so no SQL is built from strings. The type checker also enforces this (psycopg requires `LiteralString` or composed SQL).
- **Internal endpoints:**
  - `PUT /vectors/{courseId}/lessons/{lessonId}`: transcript segments → chunks (#20) → embeddings → replace. Returns the chunk records for the API to store.
  - `POST /vectors/{courseId}/search`.
  - `DELETE /vectors/{courseId}`.
  - Errors: 503 with `Retry-After` when Ollama or the database is down; 422 for invalid ids or bodies.
- **Config:** `VECTOR_STORE=pgvector`, `VECTOR_DATABASE_URL` (defaults to `DATABASE_URL`). The local `.env` now uses `LLM_PROVIDER=ollama`; no paid keys are needed. `/health` reports `pgvector` and `vector_store.chunks_nomic`.

**Verification:**

- **Real end-to-end run** on the seed's 4 h 20 min SQL course (freeCodeCamp, manual captions): transcript (4,514 segments) → **91 chunks embedded and stored in 5.3 s** on an Apple Silicon laptop (Ollama). Searches took **18–42 ms**:

  | Question                               | Top hit (score) | What is said there                                       |
  | -------------------------------------- | --------------- | -------------------------------------------------------- |
  | "how to delete rows from a table"      | 1:54:06 (0.786) | "now I'm going to show you guys how we can delete rows…" |
  | "how do I join two tables?"            | 3:09:50 (0.701) | the joins section (top 3 all within 3:00–3:10)           |
  | "what is a foreign key?"               | 0:31:09 (0.731) | the foreign-key explanation (employee → branch)          |
  | "what is a stored function or trigger" | 3:39:32 (0.642) | the triggers section (top 3 all within 3:31–3:39)        |

  The same query against another course returned no hits.

- **Prefix check** (4 topic paragraphs × 4 paraphrased questions, real `nomic-embed-text`): both with and without prefixes ranked **4/4** correctly. The mean margin over the runner-up was **0.118 with** and **0.167 without** prefixes, and absolute scores were higher with them. On this tiny set, prefixes did **not** help. They are kept because the model card requires them; the question goes to the evaluation phase (#40s). The result also shows that **`RAG_MIN_SCORE` must be calibrated per model and prefix setting** (noted for #39).
- **Tests:**
  - 17 new tests. The pgvector tests run against the **real test database** using an 8-dimension keyword embedding, so similarity is meaningful and assertable offline. They cover:
    - bootstrap is idempotent, and a dimension mismatch is refused;
    - upsert → search → delete, with ties broken by chunk order;
    - **no cross-course results**;
    - re-indexing removes stale chunks;
    - the HTTP round trip;
    - 503 and 422 mapping, and internal-key auth.
  - The tests skip when the test database is unreachable locally; CI sets `REQUIRE_DB_TESTS=1` so they fail instead.
  - One network test uses real Ollama embeddings: paraphrased questions find the right paragraph.
- **Collation regression caught by CI** (D56): the new glibc image changed `ORDER BY name`. glibc's `en_US.utf8` ignores spaces, so "Database Systems" came before "Data Structures & Algorithms", unlike JavaScript's `localeCompare` and the old musl image. CI seeds its test database, so the e2e catalog test caught it (locally the test DB holds no seed domains). The fix is a migration that sets ICU's root collation (`und-x-icu`) on `domains.name` and `courses.title`. The order now matches `localeCompare` on accents, case and spaces, and Prisma reports no schema drift.
- **CI:** the Python job now has a pgvector PostgreSQL service, and the Node job uses the same image.
- Python: 171 offline + 8 network tests, Ruff, mypy `--strict`.

---

## Entry 22 — Ingestion fixtures and integration tests (Issue #22, PR #73, 2026-10-10) · P2 complete

**What:** an offline, deterministic test base built from **recorded real data**, and one integration test covering the whole ingestion path.

- **Fixtures** (`services/ai/tests/fixtures/`, 72 KB). There is one excerpt for each transcript source the pipeline handles:
  - **manual** captions: freeCodeCamp SQL course, 175 segments;
  - **auto** captions: Programming with Mosh, Python for Beginners, 279 segments;
  - **Whisper**: "What is a database in under 4 minutes", no captions, 59 segments transcribed locally;
  - yt-dlp **metadata** for the three videos (titles, durations, 46 chapters).

  The transcripts are ≤ 10-minute excerpts (AGENTS.md rule 6), and a README credits the creators.

- **Recorder:** `pnpm ai:fixtures` re-records everything in ~30 s using the real production code (yt-dlp, youtube-transcript-api, faster-whisper). It refuses to write a fixture whose source changed (e.g. a video that gained captions).
- **Drift check:** a network test compares the caption and metadata fixtures with live YouTube, so a stale recording shows up as a test failure instead of a silent difference.
- **Integration test** (`tests/test_ingestion_pipeline.py`): `/ingest/metadata` → `/ingest/transcript` → `PUT /vectors/…` → `POST /vectors/…/search` → `DELETE`, all through the **real HTTP endpoints and the real fetcher decision tree**. Only the outside world is replayed (D57):
  - YouTube metadata and caption tracks, served from the recordings in the shapes the libraries return;
  - Whisper, replaying its recorded output;
  - the embedding model, replaced by a deterministic **feature-hashing bag of words** [R128] (D58), so searches on real lecture text are meaningful offline.
- **Two stores, one contract:** the pipeline runs against an **in-memory store** (always) and **real pgvector** (when the test database is up; required in CI). A `VectorStore` protocol now defines that contract, and `VectorIndex` depends on the protocol.

**What the integration test proves:**

- Captions are used where they exist; Whisper is called **only** for the video without captions.
- Chunk ids are deterministic, chunk timestamps are real caption boundaries covering each recording exactly, and token counts are exact and ≤ 800.
- A Python question lands in the Python lecture; a database question lands in the two database lectures.
- A 50-word passage from the middle of a chunk retrieves **that chunk with its timestamps**.
- Re-running the whole ingestion (a retried job) gives identical chunks and no duplicates. Another course sees nothing. Deleting the course removes exactly its rows.
- Unknown videos are reported in `failed`, not fatal.
- Real transcripts also pass the chunking invariants from #20, at two chunk sizes.

**Are the tests meaningful? Mutation check** [R129] (D59). Two bugs were planted on purpose:

1. Reversing pgvector's ranking (`ORDER BY … DESC`) failed the search test.
2. Removing the course filter from the in-memory store failed the isolation test.

Both were then reverted. The new tests also passed on the first run, which is why this check was done: tests that pass on the first run haven't yet shown they can fail.

**Verification:**

- **Offline:** 183 passed with the test DB (thorough Hypothesis profile). With the DB unreachable, 174 passed and 9 pgvector variants skipped, and the in-memory pipeline still covers the whole path.
- **Network:** `pytest -m network` passes all 11 tests (YouTube metadata and captions, fixture drift, Whisper, Ollama + pgvector) in 44 s.
- Ruff, mypy `--strict` (now also on `scripts/`).
- `docs/setup.md` updated for the #21 defaults (native Ollama, pgvector), and `pnpm ai:fixtures` documented.

**Phase P2 (ingestion) is complete:** issues #16–#22.

---

## Entry 23 — Lesson notes generation by map-reduce (Issue #23, PR #74, 2026-10-11) · P3 begins

**What:** SPEC §7.1 step 5, `services/ai/app/generation/notes.py`. A lesson transcript becomes readable Markdown study notes:

1. **Parts:** whole caption segments are grouped into parts of ≈ `NOTES_MAP_TOKENS` (2,500). Each transcript line gets a `[m:ss]` marker taken from a **real caption start**, at most every 15 s.
2. **Map** [R131]: each part → partial notes (prompt `lesson-notes-map`), run in parallel (`LLM_CONCURRENCY`).
3. **Collapse:** while the partial notes exceed `NOTES_REDUCE_TOKENS`, neighbouring partials are merged (prompt `lesson-notes-collapse`). This is hierarchical summarisation, as in recursive book summarisation [R132], and keeps very long lectures within a local model's context.
4. **Reduce:** one document with a fixed Markdown layout: `# title`, `## Summary`, `## Key concepts` (`- **Concept**: definition`), topic sections ending in `[▶ m:ss]`, `## Recap`.
5. **Parse** into the Pydantic `LessonNotes {title, summary, keyConcepts, notesMarkdown, readingTimeMin, anchors, promptIds, model}`.

**Reliability is enforced in code, not trusted to the model** (D60–D62):

- **Grounded anchors:** every anchor style models produce (`[▶ 4:05]`, `[4:05]`, `(▶ 4:05)`, `▶ 4:05`) is normalised. Each one is snapped to the nearest real marker within 30 s, or removed. In the map step a part can only anchor to its **own** markers. Code blocks are never rewritten. Timestamp hallucination is a known LLM failure [R7], and citations and video seeking depend on these anchors.
- **Structure by parsing:** long Markdown inside JSON is fragile with small models, so the model writes Markdown in a fixed layout and code parses it. A document missing a section, key concepts or any valid anchor is treated as a failure and **retried** (3 attempts, exponential backoff with jitter, via LangChain `with_retry` [R134]). Reading time is computed at 200 words/min, below the ~238 wpm average for non-fiction [R133], because study notes are dense.
- **Ollama context window:** `OLLAMA_NUM_CTX=8192` is set explicitly; Ollama's default is small and silently truncates long prompts. The per-request timeout (`LLM_TIMEOUT_S`) now also applies to Ollama.
- **Provenance:** every result records the `name@version` of each prompt used.

**Manual quality check** with `llama3.1:8b` (free, local) on the three recorded lectures (`docs/eval/notes-samples/`, review in its README). The prompts went through one iteration:

| Finding (prompts v1)                               | Fix                                                              | Result (v2)                 |
| -------------------------------------------------- | ---------------------------------------------------------------- | --------------------------- |
| Anchors ≈ one marker (15–20 s) late                | "the line where the speaker FIRST introduces the topic"          | NoSQL 1:59 → 1:42 (correct) |
| The channel's course advert kept as "Next Steps"   | Drop advertisements and "next steps" that point to other content | Removed                     |
| Same concept listed twice (NoSQL / Non-Relational) | "distinct concepts"                                              | Merged                      |
| Plain lists wrapped in ` ```markdown ` fences      | Prompt instruction was ignored → **unwrapped in code** (D62)     | No fake code blocks         |

- **Anchor accuracy:** spot-checked anchors point to where each topic is introduced (SQL lecture 5/5).
- **Grounding:** spot-checked facts were in the transcripts, except **one hallucination**. One run said the Python run shortcut is "F5 (Windows)", which the transcript never says. A re-run didn't repeat it. This is the limit of code-level guards: invented facts inside prose can only be measured by the faithfulness evaluation (#44).
- **Cost:** 44–185 s for 4–10 minute lectures (2 calls, ~1.8–3.8 k input tokens). Forcing all three stages (600/1,000-token windows) took 7 calls in 362 s and showed that small windows fragment the notes (23 sections for 10 minutes), which supports the 2,500-token default.

**Tests** (22, `tests/test_notes.py`):

- They use a scripted chat model that writes plausible map, collapse and reduce replies, including the anchor styles small models produce and an invented `59:59` anchor.
- **Snapshot files** (`tests/snapshots/`) pin the rendered map and reduce prompts and the final notes for the Whisper lecture, so any prompt or post-processing change shows up as a reviewable diff.
- Coverage:
  - timestamp round trips; anchor normalisation, snapping and tolerance; code blocks untouched; list-fence unwrapping;
  - parts cover every segment exactly once, with markers at real caption starts;
  - documents that break the contract are rejected;
  - map calls stay per part; the collapse path; a malformed reply is retried and succeeds; three failures give up.
- Python: 205 offline tests, Ruff, mypy `--strict`.

---

## Entry 24 — `/process/lesson`: one call per video (Issue #24, PR #75, 2026-10-11)

**What:** `POST /process/lesson` (`app/api/process.py`, `app/processing/lesson.py`) turns one video's transcript into a finished lesson. It chunks the transcript (#20), generates notes by map-reduce (#23), then embeds and stores the chunks (#21). It returns the chunk records, the notes, token usage and timing for the API's job worker (#27).

**Design decisions:**

- **Who owns the lesson id (D64).** In the pipeline (SPEC §7.1), Module, Lesson and Video rows are only written at step 8, after course structuring. So at this point no lesson id exists in the database. The API **allocates the lesson id up front** (a cuid) and creates the Lesson with it later, so chunk ids `{lessonId}-{index}` match its Chunk rows.
  - For the same reason, `module_id` and `video_id` were **removed from the vector rows**. They don't exist yet, and modules change when an admin reorders lessons (#31), so stored copies would go stale. The API joins them by `lessonId`.
  - Existing tables are migrated by an idempotent `DROP COLUMN IF EXISTS` at start-up.
- **Notes first, vectors second (D65).** Notes take minutes and can fail, while indexing takes about a second. Indexing only after the notes exist means a failed video leaves **no vectors** the chatbot could cite for a lesson that will never be created. As a compensating action [R135], `DELETE /vectors/{courseId}/lessons/{lessonId}` lets the worker remove a lesson that fails later in the job. Re-running replaces the same ids (idempotent).
- **Honest error classes (D66):**
  - **422:** empty transcript.
  - **502:** the model's output stayed unusable after 3 attempts.
  - **503 + `Retry-After`:** the chat model, embedding service or database is unreachable. Only connection, timeout and HTTP errors from Ollama/OpenAI/httpx count as "unavailable" (`PROVIDER_ERRORS`).
  - **500:** a programming error, which is never disguised as an outage (tested).
- **Correlation id:** the API's `X-Request-Id` (e.g. `job-42.video-3`) is on **every log line** of the request, including LLM calls running in parallel worker threads (LangChain copies the context into its executor; tested by asserting several threads), and is echoed back.
- **Usage reporting** per lesson (LLM calls, input/output tokens) for job cost reports. This found a small bug from #16: a call whose provider reports no token counts wasn't counted at all. It now counts with zero tokens.

**Verification:**

- **Integration tests** (18, `tests/test_process_lesson.py`) run the real app with a scripted chat model and a hashing embedding, on both the in-memory store and real pgvector. They cover:
  - the transcript → lesson round trip, and that chunks are searchable under the generated title;
  - re-running is idempotent;
  - unusable notes (502) and a model outage (503) leave **zero vectors**;
  - an embedding outage gives 503, and a bug gives 500;
  - validation, and lesson-vector deletion;
  - request-id propagation across threads.

  **Mutation check:** indexing before the notes made 3 of these tests fail.

- **Manual run against real services:** the dev server with Ollama `llama3.1:8b` + `nomic-embed-text` + pgvector, on the recorded 10-minute SQL lecture, with `X-Request-Id: manual-run-24`. Results:
  - **200 in 51.5 s**, 2 LLM calls (3,392 input / 799 output tokens), 4 chunks `cm24lesson001-0…3`, 5 anchors at real caption times, prompt ids recorded.
  - A real search ("why are computers good at storing databases?") returned the 8:45 chunk.
  - All 8 server log lines of the request (HTTP, notes, usage, Ollama calls) carried the request id.
  - The demo vectors were deleted afterwards.
- Python: 224 offline tests, Ruff, mypy `--strict`.

---

## Entry 25 — Course structuring (Issue #25, PR #76, 2026-10-11)

**What:** SPEC §7.1 step 6, `app/generation/structure.py` and `POST /process/structure`. The titles and summaries of a course's lessons (from `/process/lesson`) become a course outline: title, description, level, and modules with ordered lessons.

**Design (D67–D69):**

- **JSON mode + Pydantic.** An outline is small structured data, unlike long notes (D62), so the model replies in JSON. The provider is asked for guaranteed-valid JSON (Ollama `format="json"`, which uses grammar-constrained decoding [R136]; OpenAI `response_format=json_object`). This is a new `json_mode` option of the provider factory. Pydantic then validates the shape.
- **Lessons by number, not id.** The prompt lists lessons as 1..N and the model answers with numbers. Code maps them back to the API's lesson refs, because small models mangle long ids.
- **Deterministic repair, reported.**
  - Unknown numbers are dropped; a lesson placed twice keeps its first place.
  - A **missing lesson is inserted right after the nearest earlier lesson** that was placed.
  - Empty modules are removed, blank module titles get a default, and an unknown level becomes `null`.

  Every correction is returned in `repairs` for the admin review page (#31).

- **Retry, then fall back.**
  - Output that can't be parsed, or that misplaces more than 30% of the lessons, is retried (3 attempts, backoff).
  - If all attempts fail, the response is a plain outline in the given order (modules of 5, title from `titleHint`) with `fallback: true`. One bad answer doesn't fail a whole course job, and the admin reviews every outline anyway.
  - A model **outage** is not hidden by the fallback: it gives 503 so the job retries.

**Verification:**

- **Tests** (12, `tests/test_structure.py`) use a scripted chat model and a **10-lesson fixture**: the real chapter titles of the seed SQL course, with hand-written summaries. They cover:
  - a valid outline used as is (prompt snapshot);
  - the **repair path**: a duplicate, an unknown lesson, a missing lesson, a blank title, an empty module, a lowercase level and a number written as a string, with an exact list of repairs;
  - far-off outlines retried until a good one;
  - the fallback after 3 failures;
  - an unknown level;
  - an outage → `LlmUnavailableError` / 503;
  - a single-lesson course;
  - HTTP validation (duplicate refs → 422).
- **Property test** [R122]: for any outline the model could return (random modules, out-of-range numbers, duplicates, gaps; 2,000 examples in CI), the repair places **every lesson exactly once** with no empty module, and its count of misplaced lessons is exact.
- **Real runs with `llama3.1:8b`** (`docs/eval/structure-samples/`):
  - Three runs on the 10-lesson fixture were all valid on the first attempt (no repairs) in 11–18 s (~620 input / ~300 output tokens), with the same grouping of the first 7 lessons and varying titles.
  - All 23 real chapters (titles only) gave 8 sensible modules in 18 s.
  - **Limitation:** on shuffled input the model kept the given order instead of restoring a teaching order. Course generation passes the playlist order, and the admin can reorder (#31).
- Python: 236 offline tests, Ruff, mypy `--strict`.

---

## Entry 26 — API client for the AI service (Issue #26, PR #77, 2026-10-11)

**What:** `AiClient` (`apps/api/src/ai/`), a typed NestJS client for every internal AI endpoint (SPEC §8.2): metadata, transcript, process lesson, structure, vector search and deletes, plus a streaming method for the chat (#41). The API's `/health` now includes the AI service.

**Design:**

- **Contracts shared and checked on arrival (D70).** Zod mirrors of the Python schemas live in `packages/shared/src/ai.ts`, and every response is validated when it arrives. A drifted contract fails as a `contract` error at the boundary instead of corrupting data later. The schemas are tested against **real responses captured from the running AI service** (9 fixtures: health, metadata with a failed video, transcript, a 422 error, process lesson, structure, search, both deletes).
- **Timeouts per endpoint:** from 3 s for health up to 30 min for `/process/lesson` (map-reduce notes on a local LLM). The timeout covers the response body too (a slow body counts), but for streams it ends once the headers arrive, after which an **idle timeout** (60 s without data) takes over. Otherwise a long chat answer would be cut off mid-stream; this was found while designing, before any test, and is pinned by a test.
- **Retries only for outages (D71):**
  - **Retried:** network errors and 429/503/504, with exponential backoff and "equal jitter" [R137], honouring `Retry-After` (capped at 30 s) [R99]. Timeouts are retried only on short endpoints.
  - **Not retried:** 500 (a bug), 502 (the AI service already made 3 attempts) and 4xx (the request can't succeed). This is a deliberate narrowing of the issue's "retry on 5xx".
  - Errors carry a `kind` and `retryable`, so the job worker (#27) can decide between "retry the job later" and "mark this video failed".
- **Request ids:** every call forwards `X-Request-Id`, either the caller's (e.g. a job id) or a generated `api-<uuid>`. The AI service logs it on every line (#24).
- **SSE passthrough:** an event-stream parser following the WHATWG rules [R60]: CRLF, CR or LF line endings even when split across chunks, multi-line data, comments, ids, and discarding an unterminated last event. Cancelling (browser disconnects) aborts the upstream request.
- **No new dependency:** Node's built-in `fetch`.
- **Readiness vs liveness (D72)** [R138]:
  - `/health` is **readiness**: the database **and** the AI service must be up, and the AI service must report its LLM and vector store as configured. It returns 503 otherwise, with only a short message (details are logged).
  - The new `/health/live` is **liveness**, with no dependency checks, so a load balancer won't restart the API because the AI service is down.
  - The web footer's "API online" dot now uses `/health/live`. With `/health` it would have shown "API offline" whenever only the AI service was down.

**Verification:**

- **19 unit tests against a real local HTTP server** with scripted responses (not a mocked `fetch`). They cover:
  - headers, body and request-id forwarding; a generated id; path encoding;
  - retry after 503 with `Retry-After`; backoff bounds; outage reported as retryable;
  - no retry for 500/502/404/422, with the AI error message surfaced;
  - connection refused → `unavailable`;
  - header timeout and **slow-body** timeout;
  - a contract violation; caller cancellation;
  - a stream that outlasts the connect timeout, split oddly across chunks;
  - a non-stream response; cancellation mid-stream;
  - SSE parser edge cases.

  **Mutation check:** not releasing the connect timeout on streams, and treating 500 as retryable, each made a test fail.

- **e2e:** `/health` with the AI service up (stubbed in CI), unreachable (503 without internals), and running but unconfigured (503); liveness stays 200 while the AI service is down.
- **Live:** the running dev API reports `"ai": {"status": "up", "llm": "ollama", "vectorStore": "pgvector"}`.
- JS: shared 41 tests, API 19 + 50 e2e (and 12 unit), web lint and typecheck; Python unchanged (236).

---

## Entry 27 — Course generation pipeline (Issue #27, PR #78, 2026-10-11)

**What:** SPEC §7.1 end to end in the API (`apps/api/src/ingestion/`). A BullMQ job on Redis [R56][R41] turns a list of YouTube videos into a full draft course: METADATA → TRANSCRIPT → NOTES (one `/process/lesson` call per video: chunks, embeddings and notes, #24) → STRUCTURING → DONE. All AI calls go through `AiClient` (#26).

**Design:**

- **Resumable by construction (D73).** A new table `ingestion_job_videos` stores each video's state (PENDING → TRANSCRIBED → PROCESSED, or FAILED with a reason), its pre-allocated lesson id (#24), its metadata and its processed result until the end. Every stage only works on videos still waiting for it. A job that stops for any reason (AI service down, crash, deploy) therefore resumes where it was: nothing is fetched or generated twice. This is the idempotent, checkpointed processing style described by Kleppmann [R140].
- **Two kinds of failure (D74):**
  - **Video-level:** no transcript (404), unusable notes (502), a lesson timing out. The video is marked FAILED with its reason and the job continues.
  - **Job-level outage:** the AI service is unreachable. The attempt fails, the job goes back to QUEUED (`retrying: …`), and BullMQ retries it with exponential backoff (3 attempts, from 1 min), resuming from the saved state.
  - The job fails for good only when **every** video failed, a non-retryable job-level error occurs, or the attempts run out. Then the course becomes FAILED.
- **Transcript cache:** `Video` rows are written as soon as a transcript arrives, which is earlier than SPEC step 8 originally said. They are the cache by `youtubeId`, so a video reused by another course is never transcribed again.
- **One transaction at the end:** modules, lessons (created with their pre-allocated ids, so chunk ids match the vectors) and chunks, plus the course's title, slug (unique, from the outline title), level, thumbnail, models and `DRAFT` status, plus the job's report. The transaction first deletes any modules from an earlier attempt, so it is idempotent too.
- **Progress events:** every change is published on Redis channel `ingestion:<jobId>` as a shared, Zod-validated `IngestionEvent` (status, stage, progress 0–100, and per-video status with errors), ready for the SSE stream in #28. Progress is weighted by stage (metadata 0–5, transcripts 5–25, lessons 25–90, structuring 90–97).
- **BullMQ 6 under native ESM:** BullMQ 6 made its Redis driver optional and can't load it itself in an ES module. The API therefore hands it a shared ioredis client [R139], which it duplicates for its blocking worker connection; the API closes it on shutdown. The worker runs one job at a time (a local LLM serves one request well) and can be switched off with `INGESTION_WORKER=false`. Tests turn it off and use their own queue prefix, so parallel test files and the dev server never take each other's jobs.
- **Kept on failure:** vectors of a failed course stay (a retry reuses them) and are removed when the course is deleted. The chatbot only serves published courses.

**Verification:**

- **Integration tests** (7, `test/ingestion.e2e-spec.ts`) use real PostgreSQL, Redis and BullMQ worker, with only the AI client faked:
  - **A full course through the queue** from 4 videos (one without captions, one nonexistent): 2 lessons in 2 modules, lesson ids and chunk ids matching, the report with usage totals, staging results cleared, and the progress events (all stages, never decreasing, per-video failures including the metadata-stage one, ending DONE 100).
  - **Transcript cache across courses:** a shared video was fetched once and used by two courses.
  - **Resume after an outage:** the finished video was not processed again.
  - **Every video failing:** job and course FAILED, with the reasons.
  - **A failing final transaction leaves nothing behind:** zero modules or lessons.
  - **The processor's retry policy:** QUEUED with "retrying" before the last attempt, FAILED after it.
- **Mutation check:**
  - Disabling the cache failed the cache test, and reprocessing finished videos failed the resume test.
  - Writing outside the transaction made the run deadlock against the open transaction, which still holds the course row lock, so 4 tests failed by timeout. The bug is caught, though by the deadlock rather than by the rollback assertion.
- **Real run** (dev API worker, real AI service with `llama3.1:8b`, Whisper, `nomic-embed-text` and pgvector). Input: a 4-minute video without captions plus a nonexistent id. Result: course "Database Systems Fundamentals" (DRAFT, Beginner, 1 module, 1 lesson with 3-minute notes); the nonexistent video was recorded as failed; 3 LLM calls (2,086 / 1,154 tokens).
  - A second run of the same input **reused the cached transcript** (transcript stage instant instead of Whisper) and finished in **64 s**: METADATA 0→5 % (1.9 s), TRANSCRIPT → 25 %, NOTES → 90 % (52 s), STRUCTURING → 97 % (9 s), DONE.
  - That second run also showed that metadata-stage failures published no event. They are now published, and the test checks it. The duplicate course was deleted afterwards.
- JS: API 31 unit + 57 e2e, shared, web; all checks and the build pass.

---

## Entry 28 — Course generation API: start, status, live progress, retry (Issue #28, PR #79, 2026-10-11)

**What:** the public side of course generation (`apps/api/src/ingestion/generation.controller.ts`):

- `POST /courses/generate` (admin, **202**) → `{courseId, jobId}`.
- `GET /jobs/:id` (detail with each video's status).
- `GET /jobs/:id/events`: Server-Sent Events [R60].
- `POST /jobs/:id/retry`.

**Design:**

- **Strict URL validation in the API too (D77).** A TypeScript twin of the AI service's YouTube parser (`packages/shared/src/youtube.ts`) checks every URL, so the web form (#30) can reuse it. The job stores only **canonical URLs rebuilt from the validated ids**, de-duplicated; anything else the user typed is dropped. Each bad URL is reported with its index. Both parsers are held to the **same accept/reject table**, including look-alike hosts, credentials, odd ports, `javascript:`/`file:` URLs and the cloud metadata address [R116].
- **Live progress (D78).** One shared Redis subscriber fans events out to all viewers; a channel is subscribed only while someone watches that job. A stream sends:
  - the **`job` snapshot first**;
  - then `progress` events;
  - then `done` or `error` with the final job, and closes;
  - a `ping` every 15 s keeps idle connections open through proxies.

  The stream subscribes **before** reading the snapshot, so nothing can fall in between. Events that arrive during that window are held back until the snapshot is sent, and any older than the snapshot are dropped, so progress never goes backwards on screen.

- **Retry resumes (D79).** Only FAILED jobs can be retried (409 otherwise, and also while the old queue job is still finishing). Processed videos are kept; failed ones go back to their last completed step: TRANSCRIBED if the transcript is cached, else PENDING. Videos rejected at the metadata stage stay failed. BullMQ ignores adding a job id it still knows, so the old queue job is removed first. Every check runs **before** anything is changed.
- **Rate limit.** Generation is limited to 10 requests per hour per client (429 [R98]). The throttler configuration moved to the app module with two named throttlers, `auth` and `generate`, each applied only where intended.

**Problems found and fixed:**

1. **Parallel test files took each other's jobs (D80).** Two e2e files both ran a queue worker on the same test prefix. Each fake AI service then saw the other file's videos as nonexistent, so jobs failed "at random". Every file that runs a worker now gets its own queue prefix, set before the app module loads. This is now an AGENTS.md rule.
2. **Events could overtake the snapshot.** This was found when the parallel-file problem flooded the stream, and fixed with the hold-back described above.

   The first e2e test **could not prove the fix**: with the hold-back disabled it still passed 3/3, because the race window is too small to hit over HTTP. A deterministic unit test now fires events exactly between subscribing and reading the snapshot. Disabling the hold-back, or the stale-event filter, each fails it.

**Verification:**

- **e2e** (9 new tests) with real PostgreSQL, Redis and BullMQ, and the AI client faked. They cover:
  - 401/403; per-URL validation errors; 404 for an unknown domain; canonical, de-duplicated storage; the 429 after 10 requests;
  - a live stream watched **while the job runs** (snapshot first, progress, `done`, the subscription released);
  - an already-finished job (`job`, `done` at once);
  - 404s;
  - retry of a failed job reusing the cached transcript (fetched once, processed twice);
  - 409 for a job that hasn't failed.

  The whole e2e suite passed 66/66 three times in a row.

- **Real run (the issue's done-condition).** The seed admin signed in with `curl`, `POST /courses/generate` returned 202, and `curl -N /jobs/:id/events` showed:
  - the snapshot (NOTES 58%, transcript cached);
  - keep-alive pings while `llama3.1:8b` wrote the notes;
  - progress 90 → 97 → 100;
  - `done`: course "Database Systems Fundamentals" (DRAFT), the nonexistent video recorded as failed;
  - then the stream closed by itself after 49 s.

  The demo course was deleted afterwards. `docs/setup.md` now shows these commands.

- Shared: 81 tests (URL parity table, request schema). API: 33 unit + 66 e2e. All checks and the build pass.

---

## Entry 29 — Admin area: layout, domains and courses (Issue #29, PR #80, 2026-10-11)

**What:** the admin shell in the web app, plus one API endpoint.

- **`/admin`:** a layout with a sidebar (Courses, Domains, and Generate marked "soon" until #30). `/admin` opens the course list. Access is checked optimistically by `proxy.ts` (non-admins get the 403 page) and authoritatively by the API on every call.
- **`/admin/courses`:**
  - **every** course in any status (new `GET /admin/courses`; the public list only shows published ones), with colour-coded status badges (always with the word, never colour alone);
  - filter tabs with counts, and search over title and domain;
  - module/lesson counts and relative "updated" times;
  - for a generating course, a progress bar (`role="progressbar"`) with stage and %, polled every 3 s only while something is generating; for a failed course, the failure reason.
- **`/admin/domains`:**
  - a table with published **and** total course counts;
  - create and edit dialogs (react-hook-form + Zod) that send only the changed fields, with inline field errors and API conflicts such as "A domain named … already exists";
  - a delete dialog that is disabled while the domain has courses (the API's 409 remains the authority);
  - toasts on success.
- **Refreshing the public catalog (D81).** The public pages are cached server-side for hours (`use cache`, #14). After an admin change, a **Server Action** expires exactly the affected cache tags (`domains`, `courses`, the domain's old and new slug) with `updateTag` [R50], so the change shows at once. Server Actions are public endpoints, so the action **re-checks the caller with the API** (admin only) and accepts only known tag shapes.
- **Unit-tested logic** in `lib/admin/`: filtering and counts, when to poll, minimal PATCH bodies (an empty slug never clears it), the affected cache tags, and relative time formatting.

**Verification:**

- **API e2e:** courses in all four statuses with the newest job, plus 401/403.
- **Web:** 13 new unit tests (41 total), and the production build prerenders the admin shells.
- **A real browser run** (headless Chrome driven by `playwright-core` installed outside the repo [R57], until the Playwright suite in #47), against the real API and database. It covered:
  - sign-in and the `/admin` redirect;
  - the courses table (the real DRAFT course from #27 and the published seed course) and the Draft filter;
  - client validation; the duplicate-name 409 shown in the dialog;
  - create, then rename, then delete through the dialogs, each one checked on the **public** `/domains` page;
  - the delete blocked for a domain with courses;
  - the mobile layout.

  The only console error was the intentional 409.

**Problem found: the refresh lagged under `next dev` (D82).** The browser run showed the public page still stale right after a change, and fresh only a request or two later, even though the Server Action returned 200. A rename and a create both reproduced it. Against a **production build** (`next build && next start`) the same run showed every change on the very next request, twice in a row. So it is development-server cache behaviour, not an app bug, and AGENTS.md now notes it. (Two failed steps along the way were my own script's ambiguous locators, not the app.)

---

## Entry 30 — Generate a course from the browser, with live progress (Issue #30, PR #81, 2026-10-11)

**What:**

- **`/admin/courses/new`:** a form with a domain select, "Video URLs" (one per line) or "Playlist URL", and an optional title hint.
  - Every line is checked with the shared YouTube parser (#28) as you type ("3 videos ready, 1 duplicate ignored, 1 line to fix").
  - Errors name their line ("Line 2: not a YouTube video URL"), so the API is only called with valid, canonical URLs.
- **`/admin/jobs/[id]`:** live progress over Server-Sent Events [R60]. It is a page of its own, so it survives a refresh and the course list can link to it ("View progress", "Details and retry"). It shows:
  - a 5-step stepper (`aria-current="step"`) and an overall progress bar;
  - every video's status, with a spinner only on the one being worked on;
  - the truncation note when a playlist exceeds `MAX_VIDEOS_PER_COURSE`;
  - an automatic-retry notice during outages, and the failure reason with a **Retry** button (#28's resume);
  - when the job finishes **while watched**, a toast and a redirect to the course list. The review page that #31 adds will become the target.

  ARIA roles and states follow WAI-ARIA 1.2 [R141].

- **The browser side of SSE:** an `EventSource` with credentials, closed on purpose at the end; otherwise browsers reconnect forever. A pure, unit-tested reducer applies events on top of the snapshot.

**Design changes made while building it:**

- **The final SSE event is now `failed`, not `error` (D84).** A browser `EventSource` dispatches `error` for connection problems, so a server event with that name is ambiguous. It was renamed in the contract, API, tests and docs while the only consumer was our own code.
- **Refetch the snapshot when the picture changes (D85).** Events only update what the page already knows. A page that connects before the metadata stage would never learn the video list; the first real run showed exactly that, an empty list during transcripts. The page now re-reads the job when the stage changes or an event names an unknown video. The rule is unit-tested, and the current job is kept in a ref so the decision is made synchronously in the event handler.
- **URL hooks inside `Suspense` (D86).** `/admin/jobs/[id]` is the first route with a dynamic parameter that isn't prerendered. Under Cache Components, every client component reading the URL suspends there, including the site header's nav (#13) and the admin sidebar (#29); the dev overlay reported it. Both are now wrapped in `<Suspense>` with the same links (no active item) as the fallback, as the Next.js docs prescribe [R50], and the page prerenders as a partial shell (◐). This is now an AGENTS.md rule.
- **Redirect only after watching (D87).** Opening an already finished job used to bounce to the list within 2.5 s, so its summary could never be read. It now redirects only when the job finished while the page was open.
- React Compiler compatibility: the form uses `useWatch` rather than react-hook-form's `watch()`, which the compiler can't optimise.

**Verification (the issue's done-condition):**

- **A real playlist through every stage, in the UI.** Headless Chrome drove the form against the real local stack (Ollama `llama3.1:8b`, `nomic-embed-text`, pgvector). Input: Fireship's "100 Seconds of Code", **164 videos, truncated to the first 25** (the note appeared).
  - Client validation was checked first: no domain, and a bad line 2, both reported.
  - The stages: METADATA → TRANSCRIPT (all 25 from captions, no Whisper; reached 25% at 103 s) → NOTES (25/25 lessons, **0 failed**) → STRUCTURING (at 2,767 s) → DONE, then the redirect to the course list (at 2,822 s).
  - **Total 46 min 56 s:** about 90 s per 100-second lesson on a laptop while builds and browsers ran alongside. That's 52 LLM calls (44,931 input / 30,630 output tokens).
  - **Result:** "Web Development Fundamentals" (Intermediate, DRAFT, **6 modules, 25 lessons**).
- **The outline repair (#25) under real load.** With 25 lessons, `llama3.1:8b` misplaced 5 (20%: one lesson placed twice, four missing) and produced one empty module. The repair fixed all of it and reported each change; at 20% it stayed under the 30% retry threshold. This is the first real evidence that small models need this repair at larger course sizes.
- **The video-list fix, checked on the same live run in a fresh tab:** all 25 videos listed, live updates (2 → 3 lessons ready, 30% → 33%), no console errors.
- **A fresh load of the finished job:** the summary with all steps completed, no redirect, no console errors. The production build passes.
- **Web: 11 new unit tests** (52 total) for line parsing, the form body, the event reducer, the stepper, the snapshot rule, the "working" video and the truncation note. API: the SSE tests updated for `failed`. All checks pass.

---

## Entry 31 — Admin course review: reorder, edit, publish, delete (Issue #31, PR #82, 2026-10-11)

**What:** the human-in-the-loop step between generation and the public catalog.

- **API:**
  - `GET /admin/courses/:id`: a course in any status, with its full outline and the **AI's outline repairs** from the job report (#25), so the reviewer sees what was auto-corrected.
  - `PATCH /courses/:id`: title, description, level, domain, and a slug (409 when it's taken).
  - `PUT /courses/:id/outline`: the whole outline in its new order.
  - `POST /courses/:id/publish|unpublish`.
  - `DELETE /courses/:id`.
- **Web, `/admin/courses/[id]`:**
  - a header with status and stats, a details dialog, and Publish/Unpublish, which is disabled while the outline has unsaved changes;
  - delete, which requires typing the title;
  - the AI's repairs in a disclosure;
  - an **outline editor**: drag-and-drop with dnd-kit [R142] (pointer and keyboard), move up/down buttons, "Move to module…", inline module titles, add module, explicit Save/Discard;
  - a **lesson preview** sheet with the thumbnail, summary, key concepts and notes (formatted rendering arrives in #34).
- Course titles in the admin list open the review page, and a finished generation job now redirects to it (#30).

**Design (D88–D91):**

- **One outline endpoint, defined by its payload (D88).** The client sends the whole outline: reorder modules, move lessons across modules, rename, add (a module without an id) and remove modules (an existing module left out). Every **lesson** must appear exactly once, so content can never be lost; duplicates, missing lessons and foreign ids are all reported at once. Chunk ids don't depend on module or order (#24), so vectors and citations stay valid whatever the reorganisation.
- **Two-phase reindex (D89).** `(courseId, order)` and `(moduleId, order)` are unique, so reassigning orders in place collides midway. In one transaction, all orders are first negated (still unique), then the final values are written. Mutation check: without phase 1, both outline tests fail with unique-constraint violations. (Deferrable constraints [R40] would also work, but Prisma can't declare them.)
- **Delete vectors first (D90).** If the AI service is down the API answers 503 and **nothing** is deleted, so a course can't disappear while its chatbot vectors stay behind. Then the course goes, and everything under it cascades. A course being generated can't be edited, published or deleted (409): its job's final transaction would overwrite the changes.
- **Accessible reordering (D91).** Drag handles are buttons that work by keyboard (Space, arrows, Space), alongside explicit move buttons. dnd-kit's default screen-reader announcements read **internal ids** ("Draggable item lesson:10ebe2d7-… was moved over droppable area lesson:7a92598e-…"); the browser run surfaced this. They are replaced by title-based announcements ("lesson 3, COBOL in 100 seconds was dropped at lesson 4, Flutter in 100 seconds") and plain instructions [R141].

**Verification:**

- **API:** 12 e2e tests, covering:
  - the review read;
  - details edits (slug conflict, unknown domain);
  - reorder and cross-module moves, with chunks following their lessons;
  - adding and removing modules;
  - lost, duplicate and foreign lessons rejected with nothing changed;
  - publish into, and unpublish out of, the public API;
  - not-ready courses refused, and the generation lock;
  - delete, including "AI down → nothing deleted".
- **Web:** 5 new unit tests (57 total) for the outline operations, payload, dirty and blocking rules, and the catalog tags.
- **A real review in the browser, done-condition included** (headless Chrome, dev server). The course was the 25-lesson "Web Development Fundamentals" generated in #30; its repairs disclosure showed "6 corrections". The reviewer fixed the **AI's actual misplacements**:
  - "DevOps CI/CD" moved out of _Front-end Development_, and "CSS Variables" and "CSS Animation" moved into it;
  - _JavaScript Essentials_ moved first; _Version Control_ renamed "Git, GitHub and DevOps";
  - one lesson reordered by **mouse drag**, one by **keyboard drag**.

  Saving persisted all of it across a reload; Publish was disabled while unsaved. The lesson preview showed the real notes (2,450 characters, 7 key concepts). After the description edit and **Publish**, the public course page showed the new title order, the renamed module and the description at once.

- **"It then appears in the public catalog", checked on a production build.**
  - The domain page lists the course while it's published, drops it **immediately** after Unpublish, and lists it again immediately after Publish.
  - An earlier check had wrongly reported "not listed". It read the page before the client-side course list (#14's search and filter) had rendered, since that list renders after hydration. Waiting for the card itself fixed the check; the app was right. The dev server again showed its one-request lag (D82).
- All checks pass; the published course stays in the catalog as demo content.

---

## Entry 32 — Admin lesson notes editor (Issue #32, PR #83, 2026-10-11) · P3 complete

**What:** a way to fix the AI's mistakes by hand.

- **`PATCH /lessons/:id`** (admin): title, summary, key concepts (de-duplicated), Markdown notes.
- **`/admin/lessons/[id]`:** the editor, opened from the review page's lesson preview ("Edit notes"):
  - the fields, plus the Markdown notes **beside a live preview** (Write/Preview tabs on phones);
  - a live **anchor check** against the video length, and the expected reading time;
  - Save/Discard;
  - an **unsaved-changes guard**: the browser's prompt on reload or close, and a confirmation for the in-app back link.

**Design (D92–D94):**

- **Anchors are validated against the video (D92).** Shared helpers (`findAnchors`, `invalidAnchors`, `parseTimestamp`, `formatTimestamp`, `readingTimeMinutes`) parse the canonical `[▶ m:ss]` / `[▶ h:mm:ss]` anchors, ignoring code blocks and inline code.
  - The API refuses an anchor past the end of the video (400, one message per anchor), and the editor shows the same check before saving, with Save disabled.
  - The same parser will make anchors seek the player in #34.
  - Reading time is recomputed exactly as the pipeline does it (200 wpm, #23).
- **No re-indexing on notes edits (D93).** The chatbot retrieves **transcript** chunks, not notes (#21/#24), so editing notes can't make the vectors stale. Only the course page's cache (lesson titles and reading times) is refreshed.
- **One notes renderer (D94).** `NotesMarkdown` uses react-markdown with GitHub Flavored Markdown [R143][R144]. It renders no raw HTML and strips dangerous link protocols, so neither AI nor admin text can inject markup. The editor preview and the review page's lesson preview already use it; the lesson page (#34) will extend it with code highlighting and clickable anchors. The library was already listed in SPEC §4.

**A real correction, found while testing.** The 25-lesson course from #30 contained a factual error in "Git Explained in 100 Seconds": _"To create a Git repository … run `git add .`"_. The transcript showed the cause: YouTube's auto-captions heard "git **init**" as **"get an it"**, and `llama3.1:8b` turned the garbled phrase into a plausible but wrong command. The fix was made through the new editor (`git add .` → `git init`). This is a concrete case for the report: speech-recognition errors propagate into AI-written notes, and a human review step catches what the faithfulness metric (#44) is meant to measure.

**Verification:**

- **API:** 4 e2e tests, covering:
  - edits saved, duplicates removed, reading time recomputed (~460 words → 3 min);
  - anchors in code ignored; anchors after the end of the video rejected with the old notes kept;
  - body validation (empty notes, empty title, > 20 concepts, unknown fields);
  - admin only; 404; the generation lock.
- **Shared:** anchor tests (85 total). **Web:** 3 new unit tests (60 total) for concept parsing, the minimal PATCH body and the anchor report.
- **Browser (headless Chrome, real data):**
  - The review preview renders the formatted notes, and "Edit notes" opens the editor (4 anchors, all within 1:57).
  - An added `[▶ 2:30]` was flagged "after the end of the video (1:57)", with Save disabled.
  - The `git init` correction appeared in the live preview, was saved, and is returned by `GET /lessons/:id`. That's the data the lesson page (#35) will render, since that page doesn't exist yet.
  - The guard asked "Discard your unsaved changes?" and kept the page.
  - Back on the review page, the preview showed the corrected notes. No console errors.
- **Notes on the test runs:** two failures were in my script, not the app.
  - Next.js 16 keeps recently visited pages mounted but hidden for instant back navigation, so a loose locator matched the hidden review page's inputs.
  - The review page also returns with its preview sheet still open, which is good for the reviewer and was unexpected by the script.

**Phase P3 (generation) is complete:** issues #23–#32. Courses go from YouTube to a reviewed, published course in the browser.

---

## Entry 33 — Enrollment, progress and the next lesson (Issue #33, PR #84, 2026-10-11) · P4 begins

**What:** the learner side of the API (`apps/api/src/learning/`), implementing SPEC §7.3 (rule-based adaptive pathing):

- `POST /courses/:id/enroll`: idempotent.
- `PUT /lessons/:id/progress {status?, lastPositionSec}`.
- `GET /courses/:id/next`.
- `GET /me/courses`: each course with `progress`, `lastLesson` to continue, and `next`, most recently studied first.
- `GET /courses/:id/progress`: a new endpoint, not in the issue. The lesson page's sidebar ticks and resume position (#35/#36) and the enroll button need every lesson's status in one call.

**The rules (D95)** live in one pure function, `nextProgress`, which is unit-tested on its own:

- Any update marks the lesson IN_PROGRESS (opening sends position 0).
- It becomes COMPLETED when the user marks it, or once **90%** of the video is reached (`COMPLETION_THRESHOLD`, shared with the web app).
- **Re-watching never undoes a completion:** position updates keep COMPLETED. Only an explicit `status: IN_PROGRESS` ("mark as not complete") does.
- Positions are clamped to the video length, and `completedAt` keeps the first completion.
- **Next lesson:** the first non-completed lesson in course order (module order, then lesson order), so it crosses module boundaries. Course progress % = completed ÷ total, rounded.

This is the simplest form of _adaptive navigation support_, direct guidance [R145]. The report's related work uses reinforcement learning for this [R18]; the MVP deliberately starts rule-based and explainable.

**Other decisions:**

- **Studying a lesson enrolls automatically (D96).** Opening a lesson means taking the course, and it avoids an "enroll first" error on the lesson page. The enrollment and the progress row are written in one transaction.
- **Only published courses (D97).** Drafts are 404 for enrollment and progress, as for lessons and course pages. A course unpublished later disappears from "my courses" but keeps the learner's progress for when it returns.

**Verification:**

- **Unit:** 7 tests of the rules (open, the 90% boundary at 89.9 vs 90, mark complete keeping the first time, re-watch vs explicit undo, clamping, unknown duration, the summary).
- **e2e:** 4 tests.
  - The full SPEC flow over HTTP: enroll (idempotent) → open L2 (in progress, next still L1) → mark L1 complete (33%) → watch 95% of L2 (auto-complete, next crosses into module 2) → re-watch keeps it complete → undo → finish (`next: null`, `courseCompleted`, 100%).
  - Auto-enrollment with a clamped position; learners kept apart.
  - "My courses" ordered by activity, with the last and next lessons, and unpublished courses hidden.
  - Drafts 404, invalid bodies 400, unauthenticated 401.

  **Mutation checks:** ignoring the module order failed 2 tests, and letting a re-watch downgrade a completion failed 1.

- **Real data** (the seed student, through the real API, on the published 25-lesson course):
  - Next was the first lesson of the **reviewed** order from #31.
  - Opening it gave IN_PROGRESS; watching 96 s of its 104 s video (92%) auto-completed it (1 of 25, 4%).
  - `/me/courses` showed the course with its last and next lesson.
  - The student keeps this progress as demo data for the dashboard (#37).
- R18 (from the report) was verified on Crossref: exact title, authors, volume, pages and DOI. Its "⚠ verify" mark is removed.

## Entry 34 — Notes renderer with timestamp anchors (Issue #34, PR #85, 2026-10-11)

**What:** one component for every place that shows lesson notes, `NotesRenderer` (`apps/web/src/components/notes/`). It replaces the basic `NotesMarkdown` from #32, so the lesson editor's preview and the review page's lesson preview now use it too. `NotesToc` renders the table of contents.

- **Markdown:** react-markdown with GitHub Flavored Markdown [R143][R144]. Headings, lists, tables and blockquotes (shown as callouts) get explicit styles.
- **Timestamp chips:** every `[▶ m:ss]` anchor becomes a chip.
  - With `onSeek` (the lesson page, #35), the chip is a button ("Play the video from 2:36") that calls `onSeek(seconds)`.
  - With only a `youtubeId` (the admin previews), it links to the video at that time.
  - With neither, it is plain text.
- **Code:** highlighted by rehype-highlight [R146], which uses highlight.js grammars [R147]. Every block has a copy button (Clipboard API).
- **Table of contents:** built from the `##` and `###` headings, with each section's first timestamp. Each entry links to the heading's id.

**Design decisions:**

- **Anchors are found in the Markdown syntax tree, not with a regex over the text (D98).** A small remark plugin rewrites text nodes only. Inline and fenced code are separate node types, so an anchor inside code (for example a code sample about the notation) is left alone, and no raw HTML is ever produced. It reuses `findAnchors`/`parseTimestamp` from `packages/shared`, the same rules the API uses to validate anchors (#32).
- **One slug rule for the table of contents and the heading ids (D99).** `lib/notes/headings.ts` strips anchors, links, code and emphasis, then slugs the text (Unicode-normalised, de-duplicated as `-2`, `-3` in document order). The TOC and the remark plugin share it, so every TOC link has a target, and the tests check exactly that.
- **Highlighting without auto-detection, with our own palette (D100).** `detect: false` highlights only fenced blocks that name their language, as the notes prompt asks for. Guessing the language of a short snippet often goes wrong and costs time. The colours are a small light/dark palette in `globals.css` that follows the site theme, instead of one fixed highlight.js theme stylesheet.
- **No typography plugin; explicit element styles (D101).** The issue suggested the Tailwind typography plugin. It isn't in SPEC §4, and the chips, callouts and code blocks needed their own styling anyway, so each element gets a few utility classes. For the same reason, the tests use Testing Library [R148] on jsdom [R149] with plain DOM assertions, without the jest-dom matchers.
- **Safety stays as in D94:** no raw HTML, and dangerous link protocols (`javascript:`) are removed. Both are tested.

**Problem found and solved:** the browser check showed SQL keywords in the plain text colour, although 23 `hljs-keyword` spans were present. The palette was inside `@layer components`, and the built CSS contained only an empty `@layer components;` statement: the rules had been left out. Moved to plain (unlayered) CSS, which is safe because no utility targets `hljs-*` classes. The colours then appeared in both the dev and production CSS. The jsdom tests could not catch this, because jsdom does not load the stylesheet.

**Verification:**

- **Component tests on the real seeded notes** (11 tests, jsdom, plus 3 for the heading helpers). They import the seed data itself, so they test what a learner will see.
  - For every seeded lesson: each anchor becomes a play button, no `[▶` is left in the text, and every TOC id exists as a heading id.
  - Clicking "Play the video from 2:36" calls `onSeek(156)`.
  - The seeded table renders 6 rows, and the blockquote renders.
  - Anchors in code stay text; the YouTube-link and plain fallbacks work.
  - SQL is highlighted (`SELECT` is a keyword), and the copy button writes the code to the clipboard.
  - Raw HTML and `javascript:` links are stripped.
  - The TOC lists the four `##` sections with their times.
- **Mutation check:** removing the anchor plugin failed 7 tests.
- **In a real browser** (headless Chrome, signed in as the seed admin, the "Creating and Querying Tables with SQL" lesson in the review page's preview):
  - 6 chips link to `youtube.com/watch?v=…&t=…s`.
  - 5 code blocks have copy buttons, with 23 keywords coloured (after the CSS fix above).
  - No console errors, in light and dark mode.
- **Full checks:** format, lint and typecheck are clean; the production build passes. Tests: shared 85, API 40 unit + 88 e2e, web 74, AI 236.

## Entry 35 — Split-view lesson page with a synced player (Issue #35, PR #86, 2026-10-11)

**What:** the main learning page, `/learn/[courseSlug]/[lessonId]` (`apps/web/src/components/learn/`). It is the report's Outcome 2: the video and its study notes side by side.

- **Layout:** the YouTube player, lesson title, summary and key concepts on the left; the table of contents and the notes from #34 on the right.
  - The divider between them can be dragged, or moved with the keyboard.
  - On phones, a Video / Notes switch shows one pane at a time.
- **Sync:** each `[▶ m:ss]` chip in the notes seeks the player and plays. On a phone it first switches to the video.
- **Resume and saving:** the player starts where the learner left off, and the position is saved while they watch, through the #33 API.
- **Access:** lessons on the course page now link here. Signed-out visitors are sent to sign in first (proxy, #13).

**Design decisions:**

- **Saving the position (D102).**
  - **On open:** the page sends the resume position. This enrolls the learner and marks the lesson started (SPEC §7.3) without overwriting the saved place with 0.
  - **While playing:** at most one save per 15 s, and only when the position moved by at least 1 s. That's at most 4 requests per minute per learner, and a crash loses at most 15 s.
  - **On pause or end:** the latest position is saved at once.
  - **On leaving:** saved when the tab is hidden or the page is left, using `fetch` with `keepalive` so the request outlives the page [R153].
  - Hiding is the last event browsers reliably fire, especially on phones, so the save on hide matters more than the one on unload [R154].
  - The throttle is a pure function, unit-tested with a fake clock.
- **Where to resume (D103).** At the saved position, except under 5 s (nothing to resume) or within 10 s of the end (a finished video starts again).
  - Progress is refetched when the page opens, and the player waits for it. The start point is fixed when the player is created, so it must not come from a stale cache.
- **The player (D104).** react-youtube [R150] over the IFrame Player API [R151], in privacy-enhanced mode (`youtube-nocookie.com`) [R152]. Its options are fixed at mount, because react-youtube reloads the video when they change.
  - Two behaviours were found only in a real browser (see below) and are now handled and tested.
  - Event targets are the API's **synchronous** player.
  - Only a player whose iframe is still on the page counts, and a seek requested before the player is ready is re-applied until playback really starts.
- **The split (D105).**
  - **Desktop:** a small hand-written WAI-ARIA window splitter [R155] instead of a new dependency. It is a focusable `separator` with `aria-valuenow`; the arrow keys move it 5%, Home/End go to the limits and Enter resets. Pointer capture keeps the drag working over the iframe.
  - **Limits:** the split stays between 30% and 70%, and each browser remembers it (`localStorage`, guarded, because storage can be blocked).
  - **Phones:** both panes stay mounted and CSS hides one, so the player is never recreated and keeps its position. The switch uses toggle buttons (`aria-pressed`) instead of tab roles, because on desktop both "tabs" are visible at once.
- **Edge cases (D106).**
  - Admins previewing an unpublished course see the page, but the progress API returns 404 for drafts. The page then says progress isn't saved, and sends nothing.
  - A wrong course slug in the address is corrected.
  - Unknown lessons show "Lesson not found".
  - Embedding refusals (YouTube errors 101/150) show a "Watch on YouTube" link at the resume time.

**Problems found in the browser and solved** (all three passed the type checker; only a real browser showed them):

1. **Nothing was saved.** youtube-player's documentation describes promise-returning methods, so the code called `getCurrentTime().then(...)`. But react-youtube passes the IFrame API's own events, whose `target` is the synchronous `YT.Player`. The `.then` threw inside the interval, so no position was ever reported. Seeking still seemed to work, because `seekTo` starts playback by itself. Fixed by typing the player as the synchronous API.
2. **A chip clicked before the player was ready did nothing.** Logging showed two `ready` events: react-youtube had created a player and replaced it before use (React Strict Mode mounts twice in development; quick remounts can do the same in production). The queued seek was applied to the first player and then dropped. Now the seek stays queued until a current player reports PLAYING, and events from players whose iframe has left the page are ignored. This also removed a `Cannot read properties of null (reading 'src')` error thrown inside YouTube's script.
3. **On a phone, the chip switched to the video but didn't play.** The player was still hidden when it received the command. The seek now runs on the next animation frame, after the pane is shown.

Also: the mobile switch first had lowercase labels styled with `capitalize`, so its accessible names were "video" and "notes". Found by the browser test's exact role query, and fixed. And Node 25's built-in `localStorage` shadows jsdom's in tests, so the tests stub it.

**Verification:**

- **Unit tests** (13): the resume rule at its boundaries, the save throttle (nothing before the opening save, one per interval, flushes only when moved, a backward seek counts), and the split maths (pointer, keys, stored values).
- **Component tests** (8, jsdom, react-youtube mocked):
  - the resume start and privacy-enhanced host;
  - a seek on a ready player;
  - the queued seek across a replaced and a stale player, kept until PLAYING;
  - position ticks while playing, and a report on pause;
  - stale events ignored;
  - the embedding-error link;
  - the splitter's keys, limits and memory;
  - the phone switch keeping both panes mounted.
- **Mutation checks:**
  - Clearing the queued seek on the first `ready` (bug 2) failed 1 test.
  - Accepting events from any player failed 2.
- **Real browser** (headless Chrome, the seed student, the "Databases, Tables and Keys" lesson, on a **production build**):
  - The page opened with one save.
  - Clicking the 23:10 chip played from 1390 s.
  - Saves came about 15 s into playback (1399.8 s) and on pause (1405 s).
  - **Reloading resumed at `start=1405`**: the issue's done condition.
  - The divider moved to 40% by keyboard and 65% by drag, and was remembered after a reload.
  - On a 390 px screen the switch worked, and a chip in the notes played the video from 43:31.
  - The position reached just before navigating away was the next run's resume point, so the save on leave works.
  - A wrong slug was corrected, an unknown lesson showed "Lesson not found", and there were no console errors. (In development each save appears twice: Strict Mode runs effects twice.)
- **Full checks:** format, lint and typecheck are clean; the build passes. Tests: shared 85, API 40 unit + 88 e2e, web 95, AI 236.

## Entry 36 — Lesson navigation, sidebar tree and completion (Issue #36, PR #87, 2026-10-11)

**What:** moving through a course, the web side of SPEC §7.3.

- **Course sidebar** beside every lesson:
  - each module's lessons, with an icon and screen-reader label for completed, in progress or not started;
  - the current lesson highlighted (`aria-current="page"`) and kept in view;
  - a course progress bar.
  - On desktop it collapses to a narrow rail; on phones it opens as a sheet from a "Course contents" button.
- **Lesson page:** Previous / **Mark complete** (with "Mark as not complete") / Next under the title, toasts for a completed lesson or course, and an "Up next" card at the end of the notes.
- **Course page:** the placeholder button became a real call to action. It reads **Enroll for free**, then **Start learning** or **Continue learning** at the next lesson (with progress so far), then **Course completed** with "Review from the start".

**Design decisions:**

- **The sidebar is a route layout (D107).** It lives in `app/learn/[courseSlug]/layout.tsx`, which stays mounted while the learner moves between lessons, so it doesn't flash or lose its scroll position.
  - It reads the course outline (public endpoint) and the learner's progress through TanStack Query, using the same cache the lesson page writes when it saves. So a tick appears the moment a save returns, without another request.
  - The collapsed state is per browser. It is read with `useSyncExternalStore` [R114]: the server always renders the sidebar expanded, and the browser then applies the stored state without a hydration mismatch. An in-memory fallback keeps the toggle working when storage is blocked.
  - Unpublished courses have no public outline (admin previews), so there the sidebar is simply absent.
- **Completion feedback (D108).**
  - "Mark complete" and its undo send an explicit status, which the API honours (D95).
  - Auto-completion at 90% (SPEC §7.3) is computed by the API. The page **saves at once when playback crosses 90%** instead of waiting up to 15 s for the next throttled save (D102), so the tick and toast appear right away.
  - Toasts compare the cached status before and after each save, so both paths announce themselves: "Lesson complete · 2 of 4 done", or "Course complete!" for the last one.
  - A status change refetches the course progress, because the API's "next lesson" may have moved.
- **The course call to action is one pure function (D109).** `courseCta` maps the learner's progress to enroll → start (nothing studied yet) → continue → completed; it is unit-tested.
  - Enrolling calls `POST /courses/:id/enroll` and then **`GET /courses/:id/next`** (as the issue asks), and opens that lesson.
  - Later visits take `next` from `GET /courses/:id/progress`. That request is needed anyway to know whether the learner is enrolled, and the API computes the same rule there. One request instead of two.
- **The next lesson's data is prefetched** when a lesson opens, so "Next" usually renders at once.
- **Known limitation (D110).** The 90% rule is per _video_. The seeded course puts several lessons on two long videos (4 h 21 min and 8 h 8 min), so its lessons only auto-complete at 90% of the whole video, and "Mark complete" is the practical path there. Generated courses make one lesson per video (#28), where the rule works as intended. Per-lesson time ranges would need a schema change, so this is noted for the evaluation chapter rather than changed now.

**Problem found and solved: "destroy is not a function".** The first browser run showed the error page instead of the lesson. The sidebar's effect was written as an arrow expression, `useEffect(() => el?.scrollIntoView(...))`, so it returned what `scrollIntoView` returns.

- In current browsers that is a **promise**: Chrome 154 returns a `Promise` (checked directly), and the CSSOM View draft now declares `Promise<ScrollResult> scrollIntoView(...)` [R156].
- React took the promise for a cleanup function and threw when unmounting.
- jsdom has no `scrollIntoView` at all, so a test could not have caught it as written.
- **Fix:** a block body. The tests now stub `scrollIntoView` to return a promise, like the browser. Re-introducing the arrow form fails 2 tests with the same "destroy is not a function". The rule is recorded in AGENTS.md.

**Verification:**

- **Unit tests** (6): course order and numbering, statuses, and every call-to-action state.
- **Component tests** (11, jsdom, data hooks mocked):
  - the sidebar's statuses, current lesson, progress bar, remembered collapse, and its absence for drafts;
  - Previous disabled at the start, Next's link and label, mark and unmark, and nothing tracked in previews;
  - the three "Up next" endings;
  - the course button signed out, enrolling (calls enroll and next, then opens the lesson), continuing, and completed.
- **The issue's done condition, in a real browser** (headless Chrome, **production build**): a **newly registered student finished the seeded course from start to end**.
  - Enroll for free opened lesson 1.
  - Jumping the real video past 90% (14,077 of 15,639 s) auto-completed lesson 1 with a toast. Undo and redo worked.
  - Next and Mark complete through lessons 2–4; the last one gave "Course complete! You finished all 4 lessons".
  - The sidebar showed 4/4 at 100%, the end of the notes said "You've finished Database Fundamentals", and the last lesson had no Next button.
  - Previous, collapse kept after a reload, and the phone sheet (choosing lesson 3 closed it) all worked.
  - The course page then showed "Course completed" with a review link.
  - The seed student, partway through, saw "Continue learning" at the right lesson.
  - No console errors.
- **Full checks:** format, lint and typecheck are clean; the build passes. Tests: shared 85, API 40 unit + 88 e2e, web 112, AI 236.
- **Test data:** three `finish-<timestamp>@example.com` accounts made by these runs remain in the local development database (not in the seed).

## Entry 37 — Student dashboard (Issue #37, PR #88, 2026-10-11)

**What:** `/dashboard`, the learner's home (SPEC §10). It replaces the placeholder greeting.

- **Greeting** with the number of courses and lessons completed.
- **"Continue where you left off"**: the lesson to pick up, its course and module, the course's progress bar, and a button. The button reads "Resume at 23:12" when the lesson was left part-way; the lesson page (#35) then starts the video there.
- **My courses:** a card per enrolled course with its thumbnail, domain, next lesson, progress bar, and Start / Continue / Review.
- **Recently completed:** the last five completed lessons, newest first, with relative times ("2 hours ago"), each linking back to the lesson.
- **Empty state** for learners with no course yet, linking to the domains page. When every course is finished, the dashboard says so instead.

**API (a small vertical slice):**

- **`GET /me/completed-lessons?limit=`** (1–20, default 5) is new. `/me/courses` (#33) has no list of completed lessons with their times, and building one from per-course progress would mean a request per course. It returns completed lessons from published courses, newest `completedAt` first. A lesson marked "not complete" again drops out, because its status is checked, not just the timestamp.
- **`/me/courses` now gives `lastLesson.status`.** The dashboard has to tell "left part-way" (resume that lesson) from "just finished" (go to the next one). This is an additive change; the shared contract, API and e2e test changed together.

**Design decisions:**

- **One rule for "where to pick a course up" (D111).** `resumeLesson` returns the lesson last opened if it isn't completed, with its position (positions under 5 s don't count, as in D103); otherwise the course's next lesson (SPEC §7.3).
  - The continue card and each course card's button both use it, so they never disagree.
  - It is a pure function, unit-tested with the other dashboard choices.
- **Studied beats enrolled (D112).** `/me/courses` sorts by latest activity, and enrolling counts as activity. So a course enrolled in a minute ago, but never opened, would otherwise displace the course the learner is in the middle of.
  - The continue card therefore takes the most recently _studied_ unfinished course, and falls back to the newest unfinished course ("Ready to start") only when nothing has been studied.
  - The browser run caught exactly this case: enrolling in a second course left the card on the first.
- **Always fresh (D113).** The dashboard's queries refetch on every visit, because progress changes on other pages, tabs and devices. The page is client-rendered behind the sign-in proxy, like the lesson page. One progress-bar component now serves both the lesson sidebar and the dashboard.

**Verification:**

- **e2e** (1 new test):
  - completed lessons newest first, with module and course;
  - an undone completion and a now-unpublished course are both excluded;
  - `limit=1` works; `limit=0`, `limit=21` and unknown parameters give 400; unauthenticated gives 401.
  - `/me/courses` reports the last lesson's status.
  - **Mutation check:** dropping the status and published filters fails the test.
- **Unit tests** (6): resume part-way vs move on, the 5 s floor, studied beats enrolled, finished courses skipped, and Start / Continue / Review (the same lesson as the continue card).
- **Component tests** (4, jsdom): the empty state with its link; continue + cards + progress + recent list ("2 hours ago"); every course finished; retry on error.
- **The issue's done condition, in a real browser** (headless Chrome, both dev and a **production build**), a newly registered student:
  1. **No courses:** the empty state, linking to `/domains`.
  2. **After watching lesson 1 from 23:10 for a few seconds:** "Continue where you left off · Databases, Tables and Keys · Resume at 23:13", which opened the lesson with the player at `start=1393`.
  3. **After completing two lessons and enrolling in a second course:** "2 courses · 2 lessons completed". The card stayed on Database Fundamentals at "Relationships and Keys", 50%. The new course showed 0 of 25 with Start. Recently completed listed lesson 2 then lesson 1, "just now".
  - No console errors.
- **Full checks:** format, lint and typecheck are clean; the build passes. Tests: shared 85, API 40 unit + 89 e2e, web 122, AI 236.
- **References:** no new technology or method; the dashboard uses libraries and patterns already cited.

## Entry 38 — Responsiveness and accessibility pass (Issue #38, PR #89, 2026-10-11) · P4 complete

**What:** an audit of every page before the chat is added, the fixes it called for, and a repeatable procedure. The report is [docs/a11y/README.md](a11y/README.md); the scripts are in `scripts/a11y/`.

**Method.** Everything ran against a production build with the seeded data, in headless Chrome 154 through playwright-core. The tools were installed outside the repository, so no dependency was added.

- **Coverage:** 17 views (public, student and admin) at 360, 768 and 1280 px, plus dark mode at 1280: 68 combinations.
- **Overflow:** horizontal page scroll, and the elements past the right edge that no ancestor clips.
- **axe-core 4.14** [R157]: WCAG 2.0, 2.1 and 2.2 A/AA plus best practices, the WCAG 2.2 AA target [R105].
- **Keyboard:** a Tab walk that flags any stop without a visible focus indicator.
- **Lighthouse 13.5** [R158]: accessibility, best practices and SEO, mobile and desktop, on the three pages the issue names. The lesson page was audited signed in, by passing the session cookie as a header.

**What the first run found, and the fixes:**

1. **Contrast, 4.34:1** for small muted text on muted chips. shadcn's default `--muted-foreground` (oklch 0.556) is too light on `--muted` (#f5f5f5). Changed to oklch 0.52 for the light theme (≈ 5.0:1); dark already passed.
2. **No `h1`** on sign in and register: the card title was a `div`.
3. **Label vs visible text.** The account button's `aria-label` didn't contain its visible initials (WCAG 2.5.3). The button is now named by its content: the initials are hidden from assistive technology, and the user's name stays readable to screen readers on phones.
4. **Unfocusable scroll areas.** Wide code blocks in notes scrolled sideways but couldn't take focus, so keyboard users couldn't scroll them. The `pre` is focusable now, with a ring. The copy button is always visible on touch screens, which have no hover.
5. **Admin pages scrolled sideways on phones**, by up to 347 px. The cause is a general CSS Grid rule (D114):
   - A vertical stack written `grid gap-*` has one implicit `auto` column. Its minimum is the largest _min-content_ contribution of its items [R160].
   - A `truncate` title (`white-space: nowrap`) contributes its full text width, even inside a `min-w-0` flex item.
   - So one long video title widened the whole page.
   - **Fix:** `grid-cols-1` (`minmax(0, 1fr)`) on the stacks that hold such content, and a rule in AGENTS.md. A global default for every `.grid` was considered but rejected: cards and the lesson editor rely on explicit column placement.
6. **The domains table escaped its scroll box.** The table did scroll inside `overflow-x-auto`, but its `sr-only` "Actions" header is absolutely positioned. Its containing block lay outside the scroll box, so nothing clipped it and the page grew by 139 px. Fixed with `relative` on the scroll box.
7. **Outline rows on phones** cut lesson titles to three letters. The rows now wrap, with the title kept at least 8 rem wide.
8. **The Tab order on the lesson page skipped the header.** The first Tab went to the lesson _after_ the current one.
   - The sidebar scrolled the current lesson into view with `scrollIntoView`, and in Chrome 154 that also moved the _sequential focus navigation starting point_ [R159].
   - This is observed behaviour, not specified. The HTML Standard lets a browser move the starting point when the user indicates it (its example is a click) and requires it on fragment navigation; it says nothing about scripted scrolling, so other browsers may differ.
   - **Fix (D115):** the sidebar scrolls its own container (`scrollTop`). A test asserts `scrollIntoView` isn't called. This also removes the promise-returning call behind #36's bug.
9. **No bypass block (D116).** A "Skip to main content" link is now the first Tab stop on every page, and `main` takes the focus (WCAG 2.4.1). This matters most on the lesson page, where the sidebar's lessons come before the player.

**Results after the fixes:**

- All 68 combinations: no horizontal scroll and no axe violation.
- **Lighthouse accessibility is 100 on all six runs** (landing, course and lesson; mobile and desktop), against the issue's threshold of 90. Best practices and SEO are 100, except best practices 96 on the lesson page: a cookie warning raised inside YouTube's embedded player, which the app can't change.
- The Tab walk found a focus indicator at every stop on six pages.
- A spot check: opening lesson 23 of 25 scrolls the sidebar with the current lesson visible; the first Tab reaches the skip link, and Enter moves focus to `main`.
- **Unit and component tests** all pass (web 122), with format, lint, typecheck and build clean.

**Limits (stated in the report):**

- Automated checks find only part of all accessibility problems, and no manual screen-reader session was run.
- axe can't look inside the cross-origin YouTube iframe.
- Performance wasn't measured.

**Decision (D117):** the audit is a script, not a CI job. It needs a production build, a seeded database and Chrome. Adding it to CI would need new dev dependencies (`axe-core`, `lighthouse`) beyond SPEC §4, so for now it is re-run by hand before each phase ends; moving it into CI is an option to decide later.

## Entry 39 — Course-aware RAG answers with a grounding gate (Issue #39, PR #90, 2026-10-11) · P5 begins

**What:** `POST /rag/answer` in the AI service (`app/rag/answer.py`, `app/api/rag.py`). It answers a student's question from **one course's transcripts only** and streams the answer as Server-Sent Events [R60]. This is retrieval-augmented generation [R1] with two safeguards against answers the course can't support. It implements SPEC §7.2 steps 2–5, report Fig. 3 and Outcome 3.

- **Retrieve:** the question is embedded (nomic-embed-text, `search_query:` prefix [R124]), then an exact cosine search runs over that course's chunks only (`top_k = 6`).
- **Gate 1, score:** if the best similarity is below `RAG_MIN_SCORE`, or the course has no chunks, the fixed refusal is sent and **the LLM is not called**.
- **Generate:** only the chunks that pass the same bar become context, numbered [1]..[n] with lesson title and time range. Two versioned prompts are used: `rag-answer` (the system rules) and `rag-question` (the context plus the question).
- **Gate 2, the model:** the system prompt tells the model to reply with exactly `NOT_IN_COURSE` when the excerpts don't hold the answer. The first characters of the stream are held back until it's clear whether the reply is that sentinel. If it is, the same refusal is sent (`refusal: not_in_context`), so the sentinel never reaches the student.
- **Stream:** `token` events, then `done` (`grounded`, `answer`, `citations` [n → chunk, lesson, `startSec`/`endSec`, score], `bestScore`, `refusal`, `promptIds`, models, token usage), or `failed` if the model breaks mid-answer.
  - Retrieval runs _before_ the response starts, so an embedding or database outage is still a plain HTTP 503.
  - Refusals use the same stream shape, so the API proxy (#41) handles one format.
- **Citations** are the [n] markers the answer actually uses, in order of first use. Numbers that weren't in the context are ignored.
- **Contracts:** Pydantic models in Python and Zod schemas in `packages/shared` (`ragAnswerRequestSchema`, `ragStreamEvents`). Two streams captured from the real service are fixtures that the TypeScript tests validate.
- **Privacy:** the question text isn't logged, only its length, with the course, the outcome, the best score and the duration.

**Calibrating the grounding gate (D118).** SPEC said "start at 0.35 and tune". I measured before choosing.

- **Question set (30):** 15 in-scope questions, paraphrased rather than copied from titles, and 15 off-scope. Of the off-scope, 8 are _near_ the domain (React, SQL joins, Kubernetes, TCP, Python decorators, Dockerfiles, Java GC) and 7 are far from it.
- **Course:** the generated "Web Development Fundamentals" course (25 Fireship lessons, 30 chunks).

| Best cosine score   | min   | median | max   |
| ------------------- | ----- | ------ | ----- |
| In-scope (15)       | 0.602 | 0.776  | 0.849 |
| Off-scope, near (8) | 0.523 | 0.576  | 0.633 |
| Off-scope, far (7)  | 0.450 | 0.513  | 0.640 |

- **0.35 would never refuse anything.** nomic-embed-text gives unrelated texts a high baseline similarity: "capital of Australia" scores 0.51 and "file my income tax return" 0.64.
- **The two groups overlap,** so no single threshold is perfect:
  - At 0.665, all 15 off-scope questions are refused, but 2 genuine course questions too ("What is a base case in recursion?" at 0.602, "print a table of objects in the console" at 0.629).
- **Relative measures didn't do better here.** Both best − mean of all chunk scores and a z-score got 28/30 at their best threshold, the same as the absolute score. So the SPEC's simple, explainable absolute gate stays.
- **Decision (made by Subhankar): 0.60.**
  - Every in-scope question passes; turning away a real course question is the failure a student can't recover from.
  - 9 of 15 off-scope questions are refused with no LLM call.
  - The other 6 rely on gate 2.
  - The value is set in config, `.env.example` and the local `.env`, with a note to re-calibrate for another embedding model, since scores aren't comparable across models.

**The two gates on the real model** (llama3.1:8b [R161] through Ollama [R26]; all 30 questions; the first three runs with the gate effectively off, so gate 2 could be measured on its own):

| Run                                                           | In-scope answered | …with citations | Off-scope refused        | …without an LLM call | Excerpts copied into the answer | Sentinel leaked |
| ------------------------------------------------------------- | ----------------- | --------------- | ------------------------ | -------------------- | ------------------------------- | --------------- |
| prompts v1, gate 0.35                                         | 15/15             | 15/15           | 15/15 (all by the model) | 0                    | 1                               | 0               |
| v2 ("own words", "leave out what isn't supported"), gate 0.35 | 15/15             | 12/15           | 15/15                    | 0                    | 0                               | 0               |
| v2 + reminder at the end of the question, gate 0.35           | 15/15             | 14/15           | 15/15                    | 0                    | 0                               | 1               |
| **final** (sentinel stripped anywhere), **gate 0.60**         | **15/15**         | **13/15**       | **15/15**                | **9**                | **0**                           | **0**           |

- **Gate 2 declined every off-scope question that reached it**, including near misses such as useEffect, Dockerfiles and income tax. Gate 1 refusals are instant; model refusals took a median 1.9 s, and answers a median 8.8 s (first token about 5 s) on a laptop CPU/GPU.
- **Prompt v1** once pasted a raw excerpt block (`[1] Lesson: … what the hell does execution context mean…`) into the answer. v2 added "own words, never copy excerpts or their headers" and "leave out what you aren't sure is supported", which removed the copying but lowered citing. Repeating the key rules at the end of the user message (`rag-question@2`) brought citing back up. This matches the common observation that small models follow the most recent instruction best.
- **One new failure mode:** a full answer followed by `NOT_IN_COURSE` (the Deno question). The stream now also removes the sentinel _after_ an answer, holding back only characters that could still begin it. The answer is kept, and is grounded but uncited.
- **Honest limits:**
  - Citation compliance varies between identical runs (12–15 of 15) at temperature 0.1.
  - Some answers add small unsupported details. Example: the Deno answer says Node.js "is implemented in JavaScript".
  - The `this` answer is muddled.
  - Faithfulness and relevance are measured properly in P6 (#43–#45); citation quality is #40.

**Other decisions:**

- **D119:** only chunks that pass the gate are context, not all top-k, so weak matches can't dilute or mislead the answer. The unit tests check that a retrieved but below-bar chunk is left out.
- **D120:** the two-stage gate with a sentinel, as described above. The model's own refusal maps to the same fixed message and `grounded=false`, and the client learns _why_ (`not_indexed`, `low_score`, `not_in_context`).
- **D121:** retrieval and the gate run before the SSE response starts, and refusals stream in the same shape. Infrastructure errors keep real HTTP status codes; model errors mid-stream become a `failed` event (the name job streams use, D84).
- **D122:** prompt-injection hygiene following OWASP LLM01 [R162]. The excerpts are fenced in `<context>`. The rules say to ignore instructions inside the excerpts or the question. Only numbers that were in the context count as citations. Questions aren't logged.
- **D123:** the last 6 history turns (each capped at 1,500 characters) are sent to the model for references like "it"; retrieval uses the question alone until #40 condenses follow-ups.

**Verification:**

- **Python tests** (28 new):
  - streaming, token by token, then `done` with exact citations (chunk, lesson, times, score, prompt ids);
  - the prompt holds only this course's above-bar chunks and the rules, and another course's better match is never retrieved;
  - history ordering and the last-6 cap;
  - off-scope and unindexed courses refused with **no model call**, and a strict threshold refusing everything;
  - the model's sentinel refusal, never streamed;
  - a mid-answer model failure ending in `failed`;
  - an embedding outage giving 503 before any stream;
  - invalid bodies 422 and the missing internal key 401;
  - citation parsing (order, groups like [1, 3], invented numbers);
  - the sentinel split across tokens, and after an answer.
  - **Mutation checks:** removing the score gate failed 2 tests; removing sentinel handling failed 4.
- **TypeScript:** 2 new tests validate the captured grounded and refused streams against the shared schemas (tokens reassemble into the answer, each citation's [n] is in the answer, the refusal used no LLM call).
- **The done condition, with `curl`** against the real course: "How does Array.reduce work?" streamed a grounded answer, and "What is the capital of Australia?" got the refusal with `bestScore 0.51`, `refusal low_score`, `llmCalls 0`.
- **Full checks:** format, lint (ruff, oxlint, eslint) and typecheck (mypy --strict, tsc) are clean. Tests: AI 264, shared 87, API 40 + 89, web 122.
- **For #41:** a citation's `lessonId` is the real lesson id (generated lessons are created with the id used when indexing, #28), but `lessonTitle` is the title at indexing time, so the API should show its current title.

## Entry 40 — Follow-up questions and citation quality (Issue #40, PR #91, 2026-10-11)

**What:** multi-turn chat that stays grounded. Three changes to the RAG answer path from #39, all in `app/rag/answer.py`:

1. **Condensing follow-ups.** When there is history, the model first rewrites the newest message into a standalone question from the last 6 turns (`rag-condense` prompt). Retrieval, the gate and the answer all use that question; the history is still sent with the answer for tone. This is query rewriting for RAG [R163], a standard "advanced RAG" step [R8].
   - If the call fails, or returns nothing usable, the question is used as asked.
   - Labels and quotes are stripped, and the result is capped at 500 characters.
   - The rewrite is returned as `standaloneQuestion`, so retrieval decisions can be inspected.
2. **Passages instead of chunks.** The chunker repeats about 120 tokens between neighbours (#20). Retrieved chunks of one lesson whose time ranges overlap or touch are merged into one passage: the repeated text is found as the longest suffix of one that prefixes the next, and removed. The model doesn't read the same sentences twice, and one citation [n] covers the whole span.
   - A citation now has `chunkIds` (all chunks of its passage), next to `chunkId`.
   - `done` also lists `sources`: every passage the model was given. The UI can show "based on" even when a model forgets to cite.
3. **Cleaner citations.**
   - Markers like `[1-3]` and `[1, 3]` are understood.
   - Array literals inside code (`` `xs = [3, 1]` `` or fenced blocks) are no longer read as citations. I found this case by reasoning about the parser, before it showed up in real answers.
   - Markers pointing to no passage are removed from the final `answer` (`[2, 9]` becomes `[2]`, and `[7]` disappears), so every marker a student sees resolves to a lesson and time.

**Done condition, measured on the real model** (llama3.1:8b, demo course "Web Development Fundamentals").

- **Setup:** 15 two-turn conversations. Each first answer is real model output, then a follow-up depends on it: "Explain that again with an example", "Give me an example of the second one", "And the other one?", "What happens if I forget it?". 12 of them stay in the course; 3 drift out (Kubernetes, SwiftUI, pandas).
- **Measure:** for each follow-up, the lesson retrieved first from the raw follow-up and from the condensed question.

| Follow-ups (12 in-scope, 3 off-scope) | Raw follow-up           | Condensed, `rag-condense@1` | Condensed, `rag-condense@2`   |
| ------------------------------------- | ----------------------- | --------------------------- | ----------------------------- |
| Right lesson ranked first             | 4/12                    | 8/12                        | 10/12 (12/12 in a second run) |
| Answered and citing the right lesson  | (3 would pass the gate) | 8/12                        | 10/12                         |
| Off-scope follow-ups refused          | —                       | 2/3                         | 3/3                           |

- **`rag-condense@1`** produced some bad rewrites. "And the other one?" (after breadth-first search) became "how does it explore the grandchildren?", and "What happens if I forget it?" lost the word "recursion".
- **`rag-condense@2`** asks to _always name the main topic_, and gives two examples from **other** subjects (SQL joins, Python lists), so the evaluation questions weren't leaked into the prompt. This is few-shot prompting [R3]. The same follow-ups became "What is a depth-first search algorithm and how does it differ from a breadth-first search algorithm?" and "What happens if I forget the base case in recursion?". The issue's own example became "Can you show an example of using Array.map to create a new array…", which retrieves the Array Map lesson at 0.87 (the raw follow-up scored 0.60, and against the wrong lesson).
- **The SwiftUI follow-up exposed a gate-2 gap.** It was answered with CSS flexbox advice plus a hedge. `rag-answer@3` adds that a question about a technology, language or tool the excerpts don't mention must get `NOT_IN_COURSE`; after that, the SwiftUI and Kubernetes follow-ups were declined by the model.

**Re-tuning `RAG_MIN_SCORE` (D124).** To tune without guessing, the service ran once with the gate off (`RAG_MIN_SCORE=0`), so the model judged all 45 questions: the 30 single-turn questions from #39 and these 15 follow-ups. Embedding scores are deterministic, so every threshold can then be simulated exactly.

| Gate     | In-scope answered (27) | …and citing the right lesson | Off-scope refused (18) | …refused before generating an answer |
| -------- | ---------------------- | ---------------------------- | ---------------------- | ------------------------------------ |
| 0.50     | 27                     | 25                           | 17                     | 1                                    |
| 0.55     | 27                     | 25                           | 17                     | 8                                    |
| 0.58     | 27                     | 25                           | 17                     | 9                                    |
| **0.60** | **26**                 | **24**                       | **18**                 | **10**                               |
| 0.62     | 25                     | 23                           | 18                     | 13                                   |
| 0.65     | 23                     | 21                           | 18                     | 17                                   |

- **The model alone** (gate off) answered all 27 in-scope questions and declined 17 of 18 off-scope ones.
- **Below 0.60**, the one it got wrong (the pandas follow-up, 0.593) produces an **ungrounded answer**: it claims the pandas equivalent is `map`, citing the JavaScript `Array.map` lesson.
- **At 0.60** that case is stopped by gate 1. The cost is one in-scope miss, the recursion base-case follow-up at 0.582. Even the single-turn "What is a base case in recursion?" only reaches 0.602, so that lesson's transcript embeds weakly for this phrasing.
- **0.60 stays.** It's the only value in the sweep with no grounding violation and the fewest false refusals. Lowering it would weaken the gate (AGENTS.md). The value is recorded in SPEC §7.2.
- **Cost:** a gate-1 refusal of a follow-up still costs one model call (condensing), but no answer is generated.

**Other decisions:**

- **D125:** condense only when there is history, and fall back to the question as asked. A first question costs no extra call, and a condensing outage degrades retrieval instead of failing the chat.
- **D126:** merge only neighbouring chunks of the _same lesson_ (overlapping or touching time ranges), with overlap removal by suffix/prefix matching. No new column (`overlap_chars` isn't stored with vectors), and a citation always points to one lesson.
- **D127:** `sources` (everything given) next to `citations` (what was cited), and markers that resolve to nothing are removed. An uncited but grounded answer can still show where it came from, without guessing which sentence came from which excerpt.

**Verification:**

- **Python tests:** 15 new, 43 in the RAG file.
  - Follow-ups: the condense prompt holds the conversation; retrieval, the answer and `standaloneQuestion` use the rewrite.
  - The same follow-up without history is refused (it names no topic).
  - Condensing failure falls back to the question; an off-scope follow-up is refused without generating an answer.
  - Rewrite cleaning: labels, quotes and empty replies.
  - Passages: overlap removed, span and `chunkIds`, other lessons and distant chunks kept apart, best first, the shared text in the prompt only once.
  - Ranges, code literals, and cleaning invalid markers in the final answer.
  - **Mutation checks:** no condensing failed 3 tests, no merging 2, no overlap removal 2, no cleaning 1.
- **TypeScript:** three streams recaptured from the real service (grounded, follow-up, refused). The tests check that cited ⊆ given, every marker resolves, and the follow-up was condensed with 2 LLM calls (condense + answer) and cites the Array Map lesson.
- **Full checks:** format, lint and typecheck are clean. Tests: AI 279, shared 88, API 40 + 89, web 122.
- **Limits:**
  - 45 questions on one course is a small sample, and llama3.1:8b varies between runs (follow-up top-1 was 10/12 and 12/12 in two runs). P6 (#43–#45) measures faithfulness and relevance at scale.
  - The demo course's lessons are short (25 lessons, 30 chunks), so passage merging rarely triggers there; unit tests cover it, and long lectures will exercise it.

## Entry 41 — Chat API: sessions, streaming relay and rate limits (Issue #41, PR #92, 2026-10-11)

**What:** the API side of the course chatbot (`apps/api/src/chat/`, SPEC §7.2 steps 1 and 6).

- **`POST /courses/:id/chat {sessionId?, message}`:**
  1. checks the student may ask;
  2. saves the question;
  3. sends it to the AI service with the conversation's last 6 messages;
  4. relays the answer stream to the browser;
  5. saves the answer.
- **`GET /courses/:id/chat/sessions`** lists my conversations; **`GET …/sessions/:sid`** returns one.
- **Contracts:** `packages/shared/src/chat.ts` (`chatRequestSchema`, `chatStreamEvents`, `chatSessionSchema`, …), for the web drawer in #42.

**Design decisions:**

- **All checks before the stream starts (D128).** In order: the per-user rate limit, then a published course, then enrollment (403 "Enroll in this course…"), then a `sessionId` that belongs to this student _and_ course (anyone else's is 404, so its existence isn't revealed), then the body (Zod).
  - Only then does the response become `text/event-stream`.
  - So every error a client can act on is a normal HTTP status, and the AI service is never called for a rejected request (the e2e test checks this).
  - Inside the stream, the order is `session` (ids for continuing the conversation), `token`…, then `done` (the saved assistant message) or `failed`, with `ping` every 15 s (the job stream's interval, #28).
  - Nest's `@Sse` only supports GET, so this POST endpoint writes the stream itself.
- **What is stored (D129).**
  - The question is saved first, so it survives an AI failure.
  - The answer is saved only when complete (`content`, `grounded`, and citations `{n, lessonId, chunkIds, startSec, endSec, score}`). A failed or abandoned answer leaves no half message.
  - Lesson titles are **not** stored. Titles are looked up when a message is sent or read, because admins can rename lessons (#32); #39 noted that the AI's `lessonTitle` is the title at indexing time.
  - Citations to lessons outside the course (or deleted since) are dropped.
- **Disconnects stop the model (D130).** When the response closes before it ended, an `AbortController` cancels the AI request. The model stops generating for a student who left, and nothing more is saved.
- **Per-user limits in Redis (D131).** Each question runs an LLM for seconds, which makes it the API's most expensive endpoint, so unbounded use is a denial-of-service and cost risk [R165].
  - The existing throttler counts per IP, in memory, with named limits shared by every guarded controller. Chat instead uses fixed-window counters per user in Redis [R164] (5/min, 60/h, `INCR` + `EXPIRE NX` in one transaction) and **one answer at a time**.
  - The one-at-a-time lock is `SET NX EX 180`, released by a compare-and-delete script, so an expired lock taken by a newer answer is never freed by mistake.
  - Refusals are 429 with `Retry-After`. Redis keeps the limits correct across API instances (#48) and restarts.
- **No retry and a longer connect timeout for answers (D132).** `AiClient`'s stream limits went from 30 s with 1 retry to **120 s with no retry**. The AI service condenses and retrieves _before_ replying (#40), and a cold local model can take a while to load; a retry would run the LLM twice for one question. The student can simply ask again.

**Verification:**

- **e2e (8 tests, real HTTP, the AI stream scripted as a fake `AiClient`):** this is the issue's done condition.
  1. **The full stream:** `session`, `token`s, then `done` with the saved message. Citations show the **current** titles, and another course's lesson is dropped. Both messages are in the database, with `chunkIds` kept. The AI received `{courseId, question, history: []}`.
  2. **A follow-up in the same conversation** sends the history oldest first. The session list shows the title and 4 messages. After a lesson is renamed, the stored conversation shows the new title.
  3. **A refusal** is saved with `grounded=false` and no citations.
  4. **AI failure** before or during the stream gives `failed`, keeping only the question.
  5. **A student leaving mid-answer** aborts the AI request and frees the slot.
  6. **Access:** 401 signed out, 403 not enrolled, 404 for a draft course, 400 for an invalid body (blank, too long, unknown field), 404 for someone else's conversation (POST and GET). None of these reached the AI service.
  7. **A second question while one is streaming** gets 429 "still being answered" with `Retry-After`.
  8. **The limiter on a fixed clock:** 5 per minute, then 429 with `retryAfterSec 50`, and the next minute is allowed again.
  - **Mutation checks:**
    - skipping enrollment failed 1 test;
    - sending no history 1;
    - not releasing the lock 3;
    - not aborting on disconnect 1;
    - using indexed titles 2.
- **Real chain** (curl → API → AI service → llama3.1:8b, as the seed student on the demo course):
  - "How do CSS variables work?" streamed 130 tokens, then a grounded answer citing "CSS Variables in 100 Seconds" (0:00–1:55).
  - The follow-up "Can JavaScript change it at runtime?" in the same conversation was grounded, with 2 citations.
  - The session list showed one conversation with 4 messages.
  - Asking 6 times within a minute gave 200, 200, 200, 429, 429, 429 (5 per minute, counting the 2 earlier questions).
- **Full checks:** format, lint and typecheck are clean. Tests: API 40 unit + 97 e2e, web 122, shared 88, AI 279.
- **Also:** `start_project.txt` (the from-scratch run guide, at the repo root) is committed with this PR; its chat example now uses this endpoint.
- **CI found a race in an existing endpoint.** `POST /jobs/:id/retry` (#30) read the job _after_ queueing it, so with the in-process worker on a fast runner the response could already show the video `PROCESSED` instead of the restarted `TRANSCRIBED`, and the #30 e2e test failed once on CI. The response is now read before the job is queued: the job as restarted. All 97 e2e tests then passed three runs in a row.

## Entry 42 — The course chat drawer (Issue #42, PR #93, 2026-10-11) · P5 complete

**What:** students can ask the course while they study (SPEC F11). The full path now works: web drawer → API (#41) → AI service (#39–#40) → back as a stream with citations.

- **"Ask this course"** is a floating button that opens a side sheet: on every lesson page, and on the course page for enrolled students (visitors don't see it; the Enroll call to action covers them).
- **While answering:** a typing indicator ("Thinking…"), then the answer streams with a live cursor. A Stop button aborts it.
- **Answers** render as Markdown (no raw HTML) with inline [n] markers linked to their sources, plus source chips "Lesson title · m:ss".
- **Refusals** are styled distinctly ("Not covered in this course"), so a student never mistakes one for an answer.
- **Errors** are worded for students: not enrolled, offline, rate-limited (with the wait time, and no retry button), or a failed answer ("Try again" resends the question).
- **Conversations:** a list of earlier conversations, reopening one, and **New chat**. The open conversation is remembered per course for the tab, so following a citation to another lesson, or reloading, continues it.

**Jumping to the right moment.**

- A citation links to `/learn/<course>/<lesson>?t=<seconds>`. The lesson page reads `?t=` (validated and clamped by a pure, tested `linkedTime()`), starts the player there instead of the saved position, and seeks if `t` changes on a lesson that's already open.
- A citation of the lesson already open doesn't navigate at all. The page seeks its own player, so repeated clicks always work.
- **Caught in the real browser run: imprecise targets (D133).**
  - The demo course's "Graph Search" lesson has chunks overlapping in time (0:00–3:10, 3:01–6:19, 5:49–9:01, 8:30–10:31).
  - #40's passage merging joined them into one passage starting at 0:00, so every citation of that lesson would have opened at the beginning, whichever part answered the question.
  - Each passage now also carries **`seekSec`**, the start of its _best-matching_ chunk, and links open there; the span stays for context.
  - This touched all four layers: the AI passage and citation (`seek_sec`), the shared contracts, the API's stored citations (older rows fall back to `startSec`), and the web links.
  - The same question then cited "Graph Search … · 8:30", and the player opened at 510 s.

**Design decisions:**

- **D134:** the SSE parser moved from the API to `packages/shared`, so the API and the browser read streams with one implementation (its tests moved with it).
  - The web client uses `fetch` with a stream reader, not `EventSource` (which can only GET).
  - Async iteration of `ReadableStream` isn't in Safari, so chunks are read through `getReader()`.
  - 429 becomes a typed `ChatLimitError` carrying `Retry-After`.
- **D135:** the conversation is remembered per course in `sessionStorage` (per tab, guarded when storage is blocked) and restored when the drawer opens. If the conversation is gone, it quietly starts a new one. Lesson pages remount on navigation, which first lost the conversation in the browser test.
- **D136:** each drawer instance generates its own ids (`useId`). The browser test found two textareas with the same id: Next 16 keeps the previous lesson's page hidden in the DOM (Activity), so the label pointed at the hidden one.
- **D137:** the drawer is a Radix sheet: a modal dialog, with the focus trapped inside and returned to the trigger on Escape [R166].
  - The conversation log is `role="log"` with `aria-busy` while streaming, so screen readers hear the finished answer instead of every token.
  - The drawer's own scroll follows the answer (never `scrollIntoView`, per #38).
  - Enter sends, Shift+Enter starts a new line (not while composing with an IME).
  - Chips keep the time visible when a long title is cut, and are named "Source n: Lesson · m:ss".
  - The drawer is full width on phones.

**Verification:**

- **Web tests:** 19 new.
  - **The `askCourse` stream client:** events split across chunks, `ping`s and comments, `failed`, an interrupted stream, 429 with `Retry-After`, 403.
  - **`linkedTime`:** 9 cases.
  - **`ChatAnswer`:** markers with and without a citation, code left alone.
  - **`CourseChat`:**
    - thinking → streaming → done, with chip and inline links at `seekSec`;
    - a follow-up keeps the session;
    - a citation of the open lesson is handled in place (default prevented) and the sheet closes;
    - refusal style, failure + Try again, the rate-limit message;
    - history reopen, restore on a new page, New chat clearing it.
  - **Mutation checks:** linking to the span start failed 2 tests, ignoring `onCite` 1, no persistence 2.
- **API e2e:** expectations updated for `seekSec`; 97 pass. **AI:** the passage test checks `seek_sec` is the best chunk's start; 43 RAG tests. **Shared:** streams recaptured from the real service; 91 tests.
- **The done condition, in a real browser** (headless Chrome, the seed student, the demo course, the real model):
  1. On the "CSS Grid" lesson, "How can you traverse a graph more efficiently…" showed "Thinking…", streamed, and ended with a cited answer: chip "Graph Search Algorithms in 100 Seconds … · 8:30", `?t=510`.
  2. **Clicking it opened that lesson with the player at `start=510`**, and the conversation was still there.
  3. A question about the open lesson cited it, and **clicking seeked the video to exactly 349 s, the cited moment, without reloading**.
  4. An off-topic question showed the refusal style. The Conversations list and reopening worked.
  5. The launcher appeared on the course page for the enrolled student and not for a visitor. No console errors.
- **Accessibility (axe, light/dark at 1280 px and 390 px):** no violations with the drawer closed or open, no horizontal overflow, full width on a phone, Tab stays inside the drawer, and Escape returns focus to "Ask this course".
- **Full checks:** format, lint and typecheck are clean; the build passes. Tests: web 141, shared 91, API 37 unit + 97 e2e, AI 279.

## Entry 43 — Cognitive Load Index and the simplify loop (Issue #43, PR #94, 2026-10-11) · P6 begins

**What:** how hard each lesson's notes are to read, as one number (SPEC §9, report Table 3), and an automatic rewrite when notes are too heavy.

- **`app/evaluation/cognitive_load.py`** computes the **Cognitive Load Index** (0 light .. 100 heavy) from three parts:
  - **readability:** the Flesch-Kincaid grade [R12], via textstat [R27];
  - **average words per sentence;**
  - **concept density:** distinct key terms (the lesson's key concepts, bold terms and inline code) per 100 words. This is the number of new elements a reader must hold at once, the intrinsic load of cognitive load theory [R10].
- **The formula:** each part is scaled to 0..1 between a "light" and a "heavy" bound and clamped, then:
  `CLI = 100 · (0.35·FK + 0.25·sentence length + 0.40·density)`.
  - The bounds are FK grade 6..16, 10..30 words per sentence, and 2..12 terms per 100 words.
  - FK and sentence length overlap (the FK formula contains sentence length), so together they weigh 0.60, while density, the only part about how much is taught at once, gets 0.40.
- **Only prose is measured:** code blocks, headings and timestamp anchors are excluded; list items and table rows each count as a sentence; and a paragraph wrapped over several lines stays one paragraph.
- **The simplify loop** (`NotesGenerator`, inside `/process/lesson`):
  - Notes above `CLI_MAX` (60) are rewritten **once** with a versioned prompt, `lesson-notes-simplify`: short sentences, plain words, fewer new terms at once, the same structure, every anchor and code block kept, no new facts.
  - The rewrite is parsed and anchor-grounded like any notes.
  - It is **kept only if it is lighter, keeps every original anchor, and keeps ≥ 60% of the words**; anything else means content was lost, not simplified.
  - A rewrite that fails (bad output three times, or the model unavailable) never fails the lesson.
  - The metrics travel with the notes: `cognitiveLoad {fleschKincaid, avgSentenceLen, conceptDensity, index, words, simplified, simplifyAttempted, originalIndex}`.
- **`POST /eval/cognitive-load`** measures notes as they are. The API calls it when an admin edits a lesson's notes or key concepts. It's best effort: if the AI service is down, the edit is saved and the stored value is **cleared**, since it would describe other text.
- **API and web:**
  - Generated lessons store the metrics in `Lesson.cognitiveLoad` (the column existed since #7).
  - The admin course detail returns them, checked against the shared schema on the way out.
  - The review page shows a badge per lesson ("CLI 15↓" when simplified, amber above 60, with a screen-reader label), a course summary in the header ("cognitive load avg 17 · 0 of 2 above 60"), and a **Readability** panel in the lesson preview (the index, its three parts, and what the loop did).

**How the formula was set (D138).** I measured before fixing the weights.

- **All 29 real lessons:**

| Notes                             | n   | CLI min | median | max  | FK grade | words/sentence | key terms/100 words |
| --------------------------------- | --- | ------- | ------ | ---- | -------- | -------------- | ------------------- |
| Generated (demo course, Fireship) | 25  | 13.4    | 21.1   | 31.6 | 7.4–12.5 | 9.9–18.6       | 1.1–5.1             |
| Handwritten seed notes            | 4   | 34.5    | —      | 51.7 | 7.4–9.1  | 9.9–12.1       | 7.8–16.5            |

- **Reference texts:** a dense textbook paragraph on normal forms scores 78.7, and a plain beginner text scores 0.2.
- **Reading the results:**
  - All 29 lessons are within the SPEC target (≤ 60), so the loop rarely fires on short beginner videos, as intended.
  - The densest notes are the handwritten ones, because they pack many bold terms into few words; density, not grade level, separates them.
- **Problem found by the tests:** the first prose extractor treated each _line_ as a sentence. A wrapped paragraph was cut into fragments, which halved the average sentence length, so the dense sample scored only 50.8. Wrapped lines are now joined into one paragraph, and the real (one-line-per-paragraph) notes score exactly as before.

**The loop on the real model (D139).** I generated a two-video course (Big-O, RegEx) with `CLI_MAX` temporarily at **15**, so that the loop would run on real notes.

| Lesson                             | First version | Rewrite                                      | Kept                                    |
| ---------------------------------- | ------------- | -------------------------------------------- | --------------------------------------- |
| Big-O Notation in 100 Seconds      | 22.9          | 15.1                                         | **the rewrite** (lighter, nothing lost) |
| Regular Expressions in 100 Seconds | 19.5          | 22.3                                         | **the original** ("not lighter")        |
| (one earlier attempt)              | —             | output without any valid anchor, three times | **the original** (failed safely)        |

- All three outcomes happened with llama3.1:8b. "Simplifying" doesn't always simplify, which is exactly why the rewrite is measured before it's kept.
- On the review page the course showed "cognitive load avg 17 · 0 of 2 above 60", the badges "CLI 15↓" and "CLI 20", and the Readability panel for the Big-O lesson with grade 8.8, 14.3 words/sentence, 1.3 terms/100 words, "Simplified automatically from 23". No page errors.
- The AI service was then restarted with the normal `CLI_MAX=60`.

**A pre-existing bug found while testing (D140, not fixed here).** The first test course also had a 30-minute lecture, and it **failed: "AI service unreachable: Headers Timeout Error"**.

- **Cause:** the API calls the AI service with Node's built-in `fetch` (undici), which gives up waiting for response headers after **300 s by default**, whatever the `AiClient`'s own limit (30 min for `/process/lesson`).
- **Effect:** a lecture whose notes take more than 5 minutes always fails, even though the AI service finished (it logged 200 after 847 s and 1,194 s). The demo playlist's 100-second videos never came close, which is why #30 didn't show it.
- **A second gap it exposed:** when the API gives up on a request, or restarts mid-job (hot reload restarted it here, and BullMQ re-ran the stalled job), the AI service keeps working on the abandoned request, competing for the local model.
- **The fix needs `undici`** (to give `fetch` a dispatcher without the 300 s limit), a dependency outside SPEC §4. So it is reported to Subhankar for a decision instead of being added here.

**Verification:**

- **Python tests** (13 new):
  - the index on sample texts (dense > 70, plain < 20), and shorter sentences lowering it;
  - weights summing to 1, and clamping;
  - prose extraction (code, headings, anchors, links, lists, tables, quotes, wrapped paragraphs) and key terms;
  - the loop: one rewrite kept when lighter, with its prompt id recorded; rejected when it drops an anchor, keeps < 60% of the words, isn't lighter, or the output is unusable three times; never run without a limit or below it;
  - the endpoint: 200, 401 without the internal key, 422 for empty notes.
  - **Mutation checks:** no anchor check failed 1 test, no word-share check 1, no paragraph joining 6.
- **API e2e:**
  - Generated lessons carry the metrics in the admin course detail.
  - An edit re-measures, a title-only edit doesn't, and an AI outage saves the edit but clears the value.
  - **Mutation checks:** not storing failed 1 test, not re-measuring 1.
- **Web:** 3 component tests (badge labels including "above the target of 60", the details panel in its three states, the course summary).
- **Shared:** the `process-lesson` fixture was recaptured from the real service with `cognitiveLoad` (index 11.2 for "Git Explained"), and the demo vectors it created were deleted.
- **Full checks:** format, lint and typecheck are clean; the build passes. Tests: AI 292, web 144, shared 91, API 37 + 98 e2e.

## Entry 95 — Fix: long lectures failed with "Headers Timeout Error" (Issue #95, PR #96, 2026-10-11)

**The bug** (found while testing #43, D140):

- A course with a 30-minute lecture failed with "AI service unreachable: Headers Timeout Error", although the AI service finished the notes (it logged 200 after 847 s and 1,194 s).
- **Cause:** the API called the AI service with Node's built-in `fetch`, whose HTTP client (undici) stops waiting for response headers, or between body chunks, after **300 s by default** [R167]. That is far below `AiClient`'s own limit for `/process/lesson` (30 minutes, enforced with an AbortSignal).
- **Effect:** any lesson whose notes took more than 5 minutes failed, was retried, and failed again. The demo playlist's 100-second videos never came close, so #30 didn't show it.

**The fix (D142, the `undici` dependency approved by Subhankar):**

- `AiClient` sends through its own undici `Agent` with `headersTimeout` and `bodyTimeout` turned off; connecting still fails fast (10 s). Each endpoint's own timeout decides, as SPEC §8.2 always said.
- The client uses the npm undici's `fetch` with that `Agent`, the same library version on both sides, instead of mixing it with the copy bundled inside Node.
- The pool is closed on application shutdown, so the process and the tests can exit.
- Tests can still pass their own `fetch`.

**Verification:**

- **Unit tests** (4 new):
  - A reply whose headers, or whose body, arrive late **fails under a short undici limit**: the bug reproduced in miniature, giving "Headers Timeout Error" and a body timeout.
  - The **default client waits** for both.
  - undici's timers are coarse (a 300 ms limit fires after about 1 s, checked directly), so the test replies 2 s late.
  - **Mutation check:** a 300 ms default limit failed the 2 default-client tests. They can't prove the absence of a _300 s_ limit without waiting 5 minutes; the real run below does.
- **The real failed job, retried** through the running API with the fix: the 30-minute lecture's `/process/lesson` took **374 s**, past the old 300 s limit. **The job succeeded** and both lessons were processed.
- **Full checks:** format, lint and typecheck are clean; the build passes; all tests pass.

**Still open (not this fix):** when the API abandons a request (its own timeout, or a restart mid-job, after which BullMQ re-runs the stalled job), the AI service keeps generating for it, competing for the local model. Cancelling AI-side work needs the request to stream or poll, so it's noted for P7.

---

## Entry 98 — Fix: generation stuck at Transcripts when YouTube blocks captions (Issue #98, PR #99, 2026-12-08)

**The bug** (reported from the admin generation page):

- A job for "Data Structures and Algorithms in 15 Minutes" (`oz9cEqFynHU`) stayed at step 2 (Transcripts), 5%, showing "A service was unavailable; retrying automatically: could not reach YouTube captions (IpBlocked)".
- **Evidence** (AI service log, then the two sources called directly from the same machine):
  - youtube-transcript-api listed the tracks but its download failed with `IpBlocked`.
  - yt-dlp read the video info, but the caption file itself returned **HTTP 429 Too Many Requests**.
  - The **audio stream**, served from another host, **downloaded fine** (15.8 MB in 60 s).
- **Cause:** YouTube rate-limits caption downloads from one IP. `TranscriptFetcher.fetch()` turned this into `TranscriptUnavailableError` (503, retry later) and never tried Whisper, which only ran when a video had _no_ captions or the wrong caption language. The retries hit the same block, and every retry kept the IP throttled.

**The fix (D143):**

- When the captions can't be fetched, the fetcher transcribes the audio with the Whisper fallback (#19).
- When Whisper can't help (audio download fails, the video is longer than `WHISPER_MAX_MINUTES`, no speech, or Whisper is disabled), the original "unavailable" error is kept with Whisper's reason appended. The job retries as before, since the captions may come back; a blocked video never becomes a definitive "no transcript".

**Verification:**

- **Unit tests** (5 new, written first; the main one failed before the fix): blocked captions use Whisper; download failure, skipped video and music-only audio stay temporary; no Whisper stays temporary. Existing caption, mismatch and endpoint tests are unchanged and pass.
- **The real stuck job,** retried through the admin API with the fix: the captions were still blocked, so the service logged "captions blocked; transcribing the audio with Whisper". Whisper (`base`) transcribed the 16 min 19 s video in **44 s** (language `en`, probability 1.00), and the job went Transcripts → Notes → **SUCCEEDED** in about 6.5 minutes.
- **Full checks:** format, lint and typecheck are clean; all AI tests pass.

**Also found:** PR #96 (#95's undici fix) had been merged into #94's branch 18 seconds after #94 was merged into `main`, so it never reached `main`. PR #97 brings the same commit to `main`.

---

## Decision log

Lightweight architecture decision records [R48]. Each one gives the context, the decision, and what follows from it.

| ID   | Date       | Decision                                                                                                                                                                                           | Rationale                                                                                                                                                                                                 |
| ---- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1   | 2026-10-08 | AI pipeline runs as a separate **Python FastAPI** service                                                                                                                                          | The transcript tools, Whisper [R6] and RAGAS [R9] are Python-native. Figure 2 of the report already shows the AI pipeline as its own block. NestJS stays the only public API and the only database writer |
| D2   | 2026-10-08 | **One Pinecone namespace per course**                                                                                                                                                              | Retrieval can only return chunks from the course being studied. This is the "course-aware" property and limits hallucination [R1][R7]                                                                     |
| D3   | 2026-10-08 | Chunks keep **video timestamps** (`startSec`, `endSec`)                                                                                                                                            | Answers and notes can cite and seek to the exact moment in the video, which enables the split-view sync                                                                                                   |
| D4   | 2026-10-08 | RAG **grounding gate**: refuse when the best retrieval score < `RAG_MIN_SCORE`                                                                                                                     | If retrieval finds nothing relevant, the LLM is never called, so it can't hallucinate an answer [R7][R8]                                                                                                  |
| D5   | 2026-10-08 | **Cognitive Load Index** = weighted Flesch-Kincaid grade, sentence length and concept density                                                                                                      | Turns the report's "cognitive load" metric into something measurable with established readability formulas [R11][R12], motivated by cognitive load theory [R10]                                           |
| D6   | 2026-10-09 | API uses NestJS 12 defaults: **ESM + Vitest + oxlint** (replacing Jest/ESLint in the original SPEC)                                                                                                | Follow the framework's supported defaults instead of retrofitting older tooling                                                                                                                           |
| D7   | 2026-10-09 | **Fail-fast, schema-validated configuration**                                                                                                                                                      | A misconfiguration is found at startup, not at the first request. Placeholder secrets can't reach production [R36][R38]                                                                                   |
| D8   | 2026-10-09 | Dev infrastructure ports bound to **localhost only**                                                                                                                                               | Defence in depth: dev databases use weak default credentials [R38]                                                                                                                                        |
| D9   | 2026-10-09 | Own ~60-line theme store + inline pre-paint script instead of `next-themes`                                                                                                                        | Avoids React 19's console warning for scripts rendered by Client Components. Follows the official Next.js 16 guide. No flash, and one less dependency [R50]                                               |
| D10  | 2026-10-09 | Web reads the shared root `.env` via `node:util` `parseEnv` and exposes only `NEXT_PUBLIC_*` through `next.config` `env`                                                                           | Keeps one `.env` for the whole monorepo [R36]. `@next/env` caches the first directory it loads, so it can't be used for this. Real environment variables still take precedence                            |
| D11  | 2026-10-09 | AI service pinned to **Python 3.12**, managed by uv                                                                                                                                                | The planned ML/AI dependencies publish wheels for established Python versions first. uv makes the interpreter reproducible without touching the system Python [R68]                                       |
| D12  | 2026-10-09 | AI service mirrors the API's **error shape, camelCase JSON and `x-request-id`**                                                                                                                    | One error format and one correlation ID across services make debugging and the API's AI client (#26) simpler [R37]                                                                                        |
| D13  | 2026-10-09 | Internal-key auth uses **constant-time comparison**; only `/health` is public; OpenAPI docs off in production                                                                                      | Prevents timing side channels [R76] and reduces exposed surface. Protection is checked automatically through the OpenAPI schema                                                                           |
| D14  | 2026-10-09 | `packages/shared` is a **compiled ESM package** (built on `prepare`), not raw TypeScript                                                                                                           | The NestJS API runs compiled ESM under Node, which can't import `.ts` from a workspace package. One build artefact works for Node, Next.js and Vitest                                                     |
| D15  | 2026-10-09 | CI actions **pinned by commit SHA**, least-privilege token, lockfile-frozen installs                                                                                                               | Supply-chain hardening recommended by GitHub [R82]: a moved or compromised tag can't change what runs                                                                                                     |
| D16  | 2026-10-10 | **snake_case** SQL names via `@@map`/`@map`; camelCase in TypeScript                                                                                                                               | Follows PostgreSQL convention (unquoted identifiers, friendlier raw SQL and BI tools) without changing the application code                                                                               |
| D17  | 2026-10-10 | Pin **Prisma 7.10.0** (CLI and client), not the `8.0.0-rc` that npm marked `latest`                                                                                                                | Stable release; the CLI and client versions must match. Upgrade deliberately later                                                                                                                        |
| D18  | 2026-10-10 | Custom database health indicator returning a **generic "Database unreachable"**                                                                                                                    | `/health` is public; driver errors can reveal internals. Details go to the server log only [R85]                                                                                                          |
| D19  | 2026-10-10 | Passwords hashed with **Argon2id** (m=19 MiB, t=2, p=1), not bcrypt                                                                                                                                | OWASP's first recommendation [R87]; Argon2 won the Password Hashing Competition and is standardised in RFC 9106 [R88][R89]. Switched before any password existed                                          |
| D20  | 2026-10-10 | Seed course uses **real videos with yt-dlp-verified chapter timestamps**                                                                                                                           | Demo data that behaves like real data: anchors seek to real moments, and no fabricated video IDs                                                                                                          |
| D21  | 2026-10-10 | Seed credentials only via `SEED_*` env (generated into `.env`, never printed); production guard                                                                                                    | Secrets never enter code, git or chat logs [R38]; demo accounts can't be created in production by accident                                                                                                |
| D22  | 2026-10-10 | **Secure-by-default** global auth guard with an explicit `@Public()` opt-out                                                                                                                       | Forgetting a decorator can't expose a route; public routes are a visible, reviewable choice [R38]                                                                                                         |
| D23  | 2026-10-10 | JWT in an **httpOnly SameSite=Lax cookie**, `@nestjs/jwt` + plain guard (no Passport), user reloaded per request                                                                                   | Keeps the token away from JavaScript; CSRF mitigated by SameSite, JSON-only bodies and strict CORS [R93][R95]; fewer dependencies; instant effect of deletions and role changes                           |
| D24  | 2026-10-10 | Request validation for auth uses the **shared Zod schemas** via a `ZodValidationPipe`                                                                                                              | One definition of the rules for API and web forms, which can't drift apart [R44]                                                                                                                          |
| D25  | 2026-10-10 | `TRUST_PROXY` off by default; per-IP login/register rate limits                                                                                                                                    | Prevents IP spoofing through `X-Forwarded-For`, and slows brute-force and sign-up abuse [R94][R98]                                                                                                        |
| D26  | 2026-10-10 | Public catalog shows **published** courses only (filtered in the query); slugs stable unless explicitly changed; domain delete blocked while courses exist                                         | No draft leaks; shareable URLs don't break; no orphaned or accidentally deleted content (application check + FK RESTRICT)                                                                                 |
| D27  | 2026-10-10 | **Per-suite e2e fixture scopes**; cleanup never by a global pattern                                                                                                                                | Test files run in parallel on one database; isolation keeps them deterministic and safe on a seeded database [R101]                                                                                       |
| D28  | 2026-10-10 | Unpublished lessons → **404 for students**, visible to admins; outline excludes note bodies                                                                                                        | Object-level authorisation without revealing that drafts exist [R102]; smaller course payloads                                                                                                            |
| D29  | 2026-10-10 | Web and API must be served from the **same site** in production (one domain, `/api` → API)                                                                                                         | Lets the web proxy see the httpOnly session cookie for route protection; also keeps cookies first-party. Implemented in #48/#50                                                                           |
| D30  | 2026-10-10 | **Optimistic** route checks in `proxy.ts` (cookie presence, unverified role claim) + client-side session via `useMe()`                                                                             | Follows the Next.js 16 guidance: no secret in the web tier, no DB/API calls in the proxy, static pages preserved; the API enforces all real authorisation [R106]                                          |
| D31  | 2026-10-10 | No experimental Next.js APIs (`forbidden()` / `authInterrupts`); plain `/forbidden` page with status 403                                                                                           | Stability for a graded project; the same user-facing result                                                                                                                                               |
| D32  | 2026-10-10 | `GET /auth/session` always returns 200 (`user: null` when signed out); `/auth/me` keeps 401                                                                                                        | Clean browser consoles for anonymous visitors; strict semantics preserved for API clients; one shared resolution function                                                                                 |
| D33  | 2026-10-10 | Server-side catalog data via `'use cache'` + explicit `cacheLife` (`hours`, or `seconds` on failure)                                                                                               | Static, fast pages that refresh in the background [R107][R108]; builds and CI don't need a running API                                                                                                    |
| D34  | 2026-10-10 | Cached catalog reads **never throw**; on failure return `UNAVAILABLE` with `cacheLife('minutes')`; uncached build-time fetch for `generateStaticParams`                                            | Builds succeed without an API (CI); avoids prerender failures and cache-warming misses; pages recover within about a minute (found by four tested hypotheses, Entry 14)                                   |
| D35  | 2026-10-10 | Course search and filter run **client-side** with state in the URL                                                                                                                                 | Instant results over a small, already-loaded list; shareable and bookmarkable filtered views; pages stay static                                                                                           |
| D36  | 2026-10-10 | `useMe()` is **hydration-safe** (pending until hydrated via `useSyncExternalStore`)                                                                                                                | Session-aware client components can sit inside late-streamed Suspense boundaries without hydration mismatches [R114]; fixed centrally instead of per component                                            |
| D37  | 2026-10-10 | Course pages publish **Open Graph/Twitter metadata and schema.org Course JSON-LD**                                                                                                                 | Rich link previews and search-engine understanding of courses [R112][R113]; escaped against script injection                                                                                              |
| D38  | 2026-10-10 | Embedding-model registry; **startup check that `PINECONE_INDEX` matches the embedding model**                                                                                                      | Mixing vector sizes in one index silently breaks retrieval; fail fast with a clear fix instead                                                                                                            |
| D39  | 2026-10-10 | **Versioned Markdown prompts** with strict `{{variable}}` rendering; `name@version` stored with outputs                                                                                            | Prompts are reviewable and diffable; no silently blank variables; generated content is traceable to the exact prompt (reproducible evaluation)                                                            |
| D40  | 2026-10-10 | Token usage logged per call via a LangChain callback, with job totals                                                                                                                              | Cost visibility and control (SPEC §11) without touching call sites                                                                                                                                        |
| D41  | 2026-10-10 | Request id captured at **log-record creation** (record factory)                                                                                                                                    | Correct correlation even when records are formatted later or on another thread [R115]                                                                                                                     |
| D42  | 2026-10-10 | **User URLs never reach yt-dlp**: strict parse → canonical URL from the id; yt-dlp limited to YouTube extractors                                                                                   | yt-dlp can fetch over a thousand sites; allow-listing prevents server-side request forgery through the ingestion API [R116]                                                                               |
| D43  | 2026-10-10 | Unavailable videos are **reported per video**, not fatal to the batch                                                                                                                              | One private or removed video shouldn't block a whole course; admins see why in the job (#27/#30)                                                                                                          |
| D44  | 2026-10-10 | Transcript order: manual EN → auto EN → translation → original language (labelled) → yt-dlp VTT; **404 = no captions, 503 = retry later**                                                          | Best available text with honest labelling; the job pipeline can tell "use Whisper" apart from "try again later"                                                                                           |
| D45  | 2026-10-10 | Own WebVTT parser with rolling-caption de-duplication; split cues on **empty lines only** (per the spec)                                                                                           | YouTube auto-captions repeat lines and contain whitespace-only lines; correct timing is essential for timestamp anchors and citations [R117]                                                              |
| D46  | 2026-10-10 | Whisper runs **locally** (faster-whisper, CPU int8, VAD, `base` default); audio downloaded without conversion; length checked first                                                                | Free and private (matches the free-models plan and the report's Future Work); fast enough on Apple Silicon (~25× real time); no ffmpeg dependency                                                         |
| D47  | 2026-10-10 | Whisper when there are **no captions** or the **caption language ≠ spoken language**; otherwise keep captions                                                                                      | Captions are cheaper and usually accurate; Whisper fixes the two failure cases seen on real data. If Whisper can't run, keep what exists instead of failing                                               |
| D48  | 2026-10-10 | Chunks = whole segments packed to ≤ 800 tokens with ≤ 120-token overlap, **sizes measured exactly** on joined text; overlap recorded per chunk                                                     | Real timestamp boundaries for citations; strict size guarantees (summing or approximate splitters overshoot); explicit overlap enables de-duplication in retrieval                                        |
| D49  | 2026-10-10 | **Property-based tests** (Hypothesis), thorough profile (2,000 examples) in CI                                                                                                                     | Found four defects that example tests missed, each reduced to a minimal case [R121][R122]                                                                                                                 |
| D50  | 2026-10-10 | **pgvector** in the project's PostgreSQL instead of Pinecone (deviation from the report); `VECTOR_STORE` keeps Pinecone switchable                                                                 | Free, no external account or network round trip, one database to back up; course-sized collections (hundreds of chunks) need no dedicated vector service [R123]                                           |
| D51  | 2026-10-10 | Schema `vector_store` owned by the AI service; one table per embedding model; dimension checked at start-up                                                                                        | Keeps the API the only writer of application tables (`public`); a vector column has a fixed dimension, so mixing models would corrupt search                                                              |
| D52  | 2026-10-10 | **Exact** cosine search filtered by `course_id`; no ANN index yet                                                                                                                                  | Per-course scans are small (≈ 100 rows per long lecture) and give perfect recall; HNSW [R127] can be added if courses grow                                                                                |
| D53  | 2026-10-10 | Embeddings from **Ollama `nomic-embed-text`** (768-d, local) with the model's task prefixes                                                                                                        | Free; quality comparable to `text-embedding-3-small` per its paper [R124]; prefixes required by the model card [R125] (their effect is measured in #40s)                                                  |
| D54  | 2026-10-10 | Vector row id = `{lessonId}-{index}` = API `Chunk.id`; lesson re-index is one delete + insert transaction                                                                                          | Idempotent pipeline retries; citations map straight back to chunk rows; no stale vectors after re-processing                                                                                              |
| D55  | 2026-10-10 | Vector-store tests run against **real PostgreSQL** with a keyword embedding; CI fails (not skips) without the database                                                                             | Mocks would not catch SQL, dimension or transaction bugs; a deterministic "semantic" embedding makes ranking assertable offline                                                                           |
| D56  | 2026-10-10 | Sorted catalog text (`domains.name`, `courses.title`) uses the **ICU root collation** (`und-x-icu`) via a migration                                                                                | libc collations differ between images (musl vs glibc) and silently change ordering; ICU is identical across platforms and matches the browser's `localeCompare`                                           |
| D57  | 2026-10-10 | Integration tests **replay recorded real data** at the library boundary (yt-dlp, youtube-transcript-api, Whisper) and run all of our own code, incl. HTTP endpoints                                | Catches integration bugs that unit tests with hand-made inputs miss; deterministic and offline; recordings are refreshed by one command and checked for drift by a network test                           |
| D58  | 2026-10-10 | Offline embedding = **feature-hashed bag of words** (256-d, CRC32); vector-store tests run on in-memory **and** pgvector stores behind one `VectorStore` protocol                                  | Lexical similarity makes retrieval assertions meaningful on real text without a model [R128]; the same contract test on both stores keeps the fake honest                                                 |
| D59  | 2026-10-10 | New test suites get a quick **mutation check** (plant a bug, expect a failure)                                                                                                                     | A test that has never failed may not test anything; cheap evidence that the suite detects ranking and isolation bugs [R129]                                                                               |
| D60  | 2026-10-11 | Notes by **map → collapse → reduce** over transcript parts of ≈ 2,500 tokens; collapse only when partials exceed 5,000 tokens                                                                      | Fits an 8k-context local model at any lecture length; parallel map calls; small windows measurably fragment the notes [R131][R132]                                                                        |
| D61  | 2026-10-11 | Timestamp anchors are **grounded in code**: normalised, snapped to a real caption marker within 30 s (per part in the map step) or removed                                                         | Models invent and misplace timestamps [R7]; citations and video seeking (#34, #35) need anchors that always exist in the video                                                                            |
| D62  | 2026-10-11 | The model writes **Markdown in a fixed layout** that code parses into `LessonNotes`; broken structure is retried (3 attempts, backoff); list-only code fences are unwrapped                        | JSON-wrapped Markdown is fragile with small models; computed fields (reading time) are exact; behaviours the model ignores despite instructions are fixed deterministically                               |
| D63  | 2026-10-11 | `OLLAMA_NUM_CTX` set explicitly (8,192) and the HTTP timeout applied to Ollama                                                                                                                     | Ollama's default context silently truncates long prompts; a hung local model must not block a job forever                                                                                                 |
| D64  | 2026-10-11 | The **API allocates `lessonId`** before processing; vector rows store course, lesson and YouTube ids only (no module/video ids)                                                                    | Lesson rows are written after structuring (step 8); chunk ids must still match. Modules change on reorder, so storing them in vectors would go stale                                                      |
| D65  | 2026-10-11 | `/process/lesson` generates **notes before indexing**; `DELETE /vectors/{courseId}/lessons/{lessonId}` as the compensating action                                                                  | A failed video leaves no citable vectors; later failures can be undone without touching other lessons [R135]                                                                                              |
| D66  | 2026-10-11 | Only provider connection/timeout/HTTP errors map to **503**; unusable output → **502**; anything else stays a **500**                                                                              | The job worker retries outages but not bugs; misclassifying a bug as an outage would retry it forever and hide it                                                                                         |
| D67  | 2026-10-11 | Course outline as **JSON** (provider JSON mode) validated by Pydantic; lessons referred to by **number** and mapped back to refs in code                                                           | Structured data that small models can produce reliably with constrained decoding [R136]; numbers avoid mangled ids                                                                                        |
| D68  | 2026-10-11 | Outlines are **repaired deterministically** (every lesson exactly once, no empty modules) and each repair is reported                                                                              | Small mistakes shouldn't cost another LLM call; the admin sees exactly what was corrected; a property test guarantees the invariant for any input                                                         |
| D69  | 2026-10-11 | Retry outlines that misplace > 30% of lessons; after 3 failures return a plain outline in the given order (`fallback: true`); outages still give 503                                               | One bad answer shouldn't fail a course job, but an outline that far off isn't worth repairing; outages are transient and should be retried by the job                                                     |
| D70  | 2026-10-11 | AI contracts as Zod schemas in `packages/shared`, **validated on arrival** and tested against responses captured from the real service                                                             | A Python/TS drift fails loudly at the boundary; real fixtures catch details hand-written ones miss (e.g. offset timestamps, nullable fields)                                                              |
| D71  | 2026-10-11 | The AI client retries **outages only** (network, 429/503/504, backoff with equal jitter, `Retry-After`); 500/502/4xx are final; errors carry `kind` + `retryable`                                  | Retrying bugs or already-retried model failures wastes minutes per call; jitter avoids synchronized retries [R137]                                                                                        |
| D72  | 2026-10-11 | `/health` = **readiness** (DB + AI service); `/health/live` = **liveness** (no dependencies)                                                                                                       | A dependency outage should take the API out of rotation, not restart it [R138]                                                                                                                            |
| D73  | 2026-10-11 | Per-video job state in `ingestion_job_videos`; each stage only handles videos still waiting for it, so any retry **resumes**                                                                       | Long jobs on a local LLM meet outages and restarts; redoing finished videos would waste minutes each [R140]                                                                                               |
| D74  | 2026-10-11 | Video-level failures skip the video; AI outages fail the **attempt** and BullMQ retries the job (3 attempts, backoff from 1 min); the job fails only if every video failed                         | One bad video shouldn't sink a course, while an outage is temporary and affects every video                                                                                                               |
| D75  | 2026-10-11 | `Video` rows are written when a transcript arrives (the cache), not at the end; modules, lessons and chunks are written in **one** transaction                                                     | Caching needs the row early; the course must appear complete or not at all                                                                                                                                |
| D76  | 2026-10-11 | BullMQ gets a shared **ioredis** client (BullMQ 6 can't load a driver under native ESM); the worker is switchable (`INGESTION_WORKER`) and tests use their own `QUEUE_PREFIX`                      | ESM compatibility; parallel test files and the dev server must not consume each other's jobs                                                                                                              |
| D77  | 2026-10-11 | The API validates generation URLs with a **TypeScript twin** of the AI parser (same test table) and stores only canonical URLs rebuilt from ids                                                    | Defence in depth at the public boundary; one rule set for web form, API and AI service; user-typed text never reaches the job or yt-dlp [R116]                                                            |
| D78  | 2026-10-11 | SSE through **one shared Redis subscriber**; snapshot first, early events held back and stale ones dropped; ping every 15 s; the stream closes when the job ends                                   | One connection regardless of viewers; a client must never miss an update or see progress go backwards                                                                                                     |
| D79  | 2026-10-11 | Retry only FAILED jobs, resuming each failed video from its last completed step; all checks before any change                                                                                      | Reuses cached transcripts and finished lessons; a half-applied retry would leave a "queued" job that never runs                                                                                           |
| D80  | 2026-10-11 | Every e2e file that runs a queue worker uses its own `QUEUE_PREFIX` (set before the app module loads)                                                                                              | Workers in parallel files otherwise consume each other's jobs, which looked like random failures                                                                                                          |
| D81  | 2026-10-11 | Admin changes refresh the cached public catalog through a **Server Action** (`updateTag` on exactly the affected tags) that re-checks the caller with the API                                      | Read-your-own-writes for the admin without giving up hours-long caching for visitors; Server Actions are public endpoints, so authorisation is checked inside [R50]                                       |
| D82  | 2026-10-11 | Cache freshness is verified against a **production build**; `next dev` may serve one stale response after `updateTag`                                                                              | Measured: production showed changes on the next request (2/2 runs), dev lagged; judging caching on the dev server would chase a non-bug                                                                   |
| D83  | 2026-10-11 | Admin screens are client components on TanStack Query; polling only while a course is generating                                                                                                   | Per-user, uncacheable data; no cookie reads in Server Components (AGENTS.md); no needless traffic when idle [R62]                                                                                         |
| D84  | 2026-10-11 | The final SSE event of a failed job is `failed`, not `error`                                                                                                                                       | `error` is a browser EventSource's own connection-error event; reusing the name makes clients guess                                                                                                       |
| D85  | 2026-10-11 | The progress page re-reads the job snapshot when the stage changes or an event names an unknown video                                                                                              | Events are deltas; a page that connected early would never learn the video list (seen on the first real run)                                                                                              |
| D86  | 2026-10-11 | Client components that read the URL render inside `<Suspense>` with a URL-independent fallback                                                                                                     | Required under Cache Components on routes with non-prerendered params; keeps the shared layout prerendered [R50]                                                                                          |
| D87  | 2026-10-11 | The job page redirects only when the job finished while the page was open                                                                                                                          | A finished job's page is a useful summary; bouncing away made it unreadable                                                                                                                               |
| D88  | 2026-10-11 | One `PUT /courses/:id/outline` defines the whole outline (reorder, move across modules, rename, add/remove modules); every lesson exactly once                                                     | One atomic, validated operation instead of many partial calls; content can never be lost; chunk ids are independent of placement                                                                          |
| D89  | 2026-10-11 | Two-phase reindex in one transaction (negate all orders, then assign final values)                                                                                                                 | Unique `(parent, order)` constraints collide during in-place reordering; Prisma can't declare deferrable constraints [R40]                                                                                |
| D90  | 2026-10-11 | Delete a course's vectors **before** the course (503, nothing deleted, if the AI service is down); no edits while generating                                                                       | No orphaned vectors and no half-deleted courses; the generation job would overwrite concurrent edits                                                                                                      |
| D91  | 2026-10-11 | Reordering by drag (pointer and keyboard), move buttons and a "Move to module" select; screen-reader announcements use titles                                                                      | Drag-only UIs exclude keyboard and screen-reader users; dnd-kit's default announcements expose internal ids [R141][R142]                                                                                  |
| D92  | 2026-10-11 | Timestamp anchors are parsed by one shared helper and validated against the video length (API refuses, editor warns)                                                                               | An anchor past the video end can't seek; the same parser drives the lesson page's clickable anchors (#34)                                                                                                 |
| D93  | 2026-10-11 | Editing notes does not re-index vectors                                                                                                                                                            | Retrieval uses transcript chunks, not notes, so notes edits can't make the chatbot's data stale                                                                                                           |
| D94  | 2026-10-11 | One Markdown renderer for notes (react-markdown + GFM, no raw HTML) used by the editor, the review preview and later the lesson page                                                               | Consistent rendering everywhere; AI- or admin-written text can't inject markup [R143][R144]                                                                                                               |
| D95  | 2026-10-11 | Progress rules in one pure function: open → IN_PROGRESS; mark or ≥ 90% watched → COMPLETED; re-watching never downgrades, explicit status does; positions clamped                                  | One testable place for SPEC §7.3; learners never lose a completion by scrubbing back through a video                                                                                                      |
| D96  | 2026-10-11 | Studying a lesson enrolls the user automatically (one transaction with the progress write)                                                                                                         | Opening a lesson means taking the course; avoids an "enroll first" dead end on the lesson page                                                                                                            |
| D97  | 2026-10-11 | Enrollment and progress only for published courses; unpublished courses are hidden from "my courses" but keep progress                                                                             | Drafts must not leak to learners; republishing restores the learner's history                                                                                                                             |
| D98  | 2026-10-11 | Timestamp anchors become chips in a remark plugin over the Markdown syntax tree (text nodes only), reusing the shared anchor parser                                                                | Anchors inside code stay literal, no raw HTML is produced, and the web app and the API agree on what an anchor is                                                                                         |
| D99  | 2026-10-11 | One heading-slug rule shared by the table of contents and the heading ids, de-duplicated in document order                                                                                         | Every TOC link has a target; one place to test                                                                                                                                                            |
| D100 | 2026-10-11 | rehype-highlight with `detect: false` and an in-house light/dark palette (plain CSS, outside `@layer`)                                                                                             | Only fenced blocks with a language are highlighted (no wrong guesses); colours follow the site theme [R146][R147]                                                                                         |
| D101 | 2026-10-11 | No Tailwind typography plugin or jest-dom; explicit element styles and plain DOM assertions                                                                                                        | Neither is in SPEC §4; chips, callouts and code blocks need custom styles anyway [R148][R149]                                                                                                             |
| D102 | 2026-10-11 | Lesson position: the resume position sent on open; at most one save per 15 s while playing; the latest at once on pause, end, hide or leave (`fetch` keepalive)                                    | Bounded load (≤ 4 requests/min) and at most 15 s lost; hiding is the last reliable event on phones [R153][R154]                                                                                           |
| D103 | 2026-10-11 | Resume at the saved position unless under 5 s or within 10 s of the end; progress refetched before the player is created                                                                           | A finished video starts again; the start point can't come from a stale cache                                                                                                                              |
| D104 | 2026-10-11 | react-youtube in privacy-enhanced mode, options fixed at mount; synchronous `YT.Player` from events; only connected players count; a queued seek is re-applied until playback starts               | No tracking cookies before play; robust to the player being replaced before use (found in the browser) [R150][R151][R152]                                                                                 |
| D105 | 2026-10-11 | Hand-written WAI-ARIA window splitter (30–70%, remembered per browser); on phones a Video/Notes switch with both panes mounted                                                                     | No new dependency; keyboard-accessible; the player is never recreated [R155]                                                                                                                              |
| D106 | 2026-10-11 | Draft previews (admins) render without saving; wrong course slugs are corrected; embed refusals link to YouTube                                                                                    | The progress API has no data for drafts (D97); every failure mode leaves a way forward                                                                                                                    |
| D107 | 2026-10-11 | The lesson sidebar is a route layout for the course, reading the outline and progress from the shared query cache; collapsed state via `useSyncExternalStore` over `localStorage`                  | Stays mounted between lessons; ticks update from the page's own saves; no hydration mismatch [R114]                                                                                                       |
| D108 | 2026-10-11 | Mark complete / not complete send explicit statuses; crossing 90% saves at once; toasts from the cached status before vs after a save; status changes refetch progress                             | Immediate, consistent feedback for both completion paths; the "next lesson" stays right                                                                                                                   |
| D109 | 2026-10-11 | Course call to action from one pure function (enroll → start → continue → completed); enrolling then `GET /next`; later visits use `next` from the progress request                                | Testable states; one request per visit, the same rule as the API                                                                                                                                          |
| D110 | 2026-10-11 | Keep the 90% auto-completion per video; lessons sharing a long video rely on Mark complete                                                                                                         | Generated courses are one lesson per video; per-lesson ranges would need a schema change (noted for evaluation)                                                                                           |
| D111 | 2026-10-11 | One "where to pick a course up" rule (last lesson if unfinished, with its position; else the next lesson), shared by the continue card and course cards                                            | The two never disagree; pure and unit-tested                                                                                                                                                              |
| D112 | 2026-10-11 | The continue card prefers the most recently studied unfinished course over one only just enrolled in                                                                                               | Enrolling counts as activity in `/me/courses`; it must not displace the course in progress                                                                                                                |
| D113 | 2026-10-11 | New `GET /me/completed-lessons` and `lastLesson.status` in `/me/courses`; dashboard queries always refetch                                                                                         | One request for the recent list; resume vs move on needs the status; progress changes elsewhere                                                                                                           |
| D114 | 2026-10-11 | Vertical `grid gap-*` stacks that can hold non-wrapping content use `grid-cols-1`; scroll boxes with `sr-only` content are `relative`                                                              | An implicit `auto` grid column can't shrink below min-content [R160], and absolutely positioned descendants escape a scroll box that isn't their containing block                                         |
| D115 | 2026-10-11 | The lesson sidebar scrolls its own container, never `scrollIntoView`                                                                                                                               | `scrollIntoView` moved Chrome's sequential focus starting point, so Tab skipped the header [R159]                                                                                                         |
| D116 | 2026-10-11 | A "Skip to main content" link first on every page; `main` focusable; light `--muted-foreground` 0.556 → 0.52                                                                                       | WCAG 2.4.1 bypass blocks and 1.4.3 contrast for small muted text [R105]                                                                                                                                   |
| D117 | 2026-10-11 | The accessibility audit is a script run by hand before each phase ends, not a CI job                                                                                                               | It needs a production build, a seeded database and Chrome; CI would need new dev dependencies beyond SPEC §4                                                                                              |
| D118 | 2026-10-11 | `RAG_MIN_SCORE` 0.35 → 0.60 for nomic-embed-text, calibrated on 30 real questions (in-scope 0.60–0.85, off-scope 0.45–0.64); absolute best score kept over relative measures                       | 0.35 never fired; 0.60 keeps every in-scope question and refuses 9/15 off-scope without an LLM call; chosen by Subhankar                                                                                  |
| D119 | 2026-10-11 | Only chunks scoring ≥ `RAG_MIN_SCORE` become context                                                                                                                                               | Weak matches can't dilute or mislead the answer                                                                                                                                                           |
| D120 | 2026-10-11 | Second gate: the model replies `NOT_IN_COURSE` when the excerpts don't answer; mapped to the fixed refusal, never streamed (also stripped after an answer); refusal reasons in `done`              | Catches off-scope questions that pass the score gate (6/6 in the real run) [R1]                                                                                                                           |
| D121 | 2026-10-11 | Retrieval and gate before the SSE response; refusals stream in the same shape; `failed` for mid-answer model errors                                                                                | Real HTTP errors for outages; one stream format for the API proxy [R60]                                                                                                                                   |
| D122 | 2026-10-11 | Excerpts fenced in `<context>`, instructions inside them ignored, only in-context citation numbers accepted, questions not logged                                                                  | Prompt-injection and privacy hygiene [R162]                                                                                                                                                               |
| D123 | 2026-10-11 | Last 6 history turns (≤ 1,500 chars each) go to the model; retrieval uses the question alone until #40                                                                                             | References like "it" resolve in the answer; condensing follow-ups is #40's scope                                                                                                                          |
| D124 | 2026-10-11 | Keep `RAG_MIN_SCORE` = 0.60 after a gate-off sweep of 45 questions (incl. follow-ups)                                                                                                              | The only value without a grounding violation (≤ 0.58 let an off-scope follow-up get an ungrounded answer); 26/27 in-scope answered                                                                        |
| D125 | 2026-10-11 | Condense follow-ups (only with history) into a standalone question naming its topic; `rag-condense@2` with two few-shot examples from other subjects; fall back to the raw question                | Follow-up top-1 retrieval 4/12 → 10–12/12; no extra call for first questions [R3][R163]                                                                                                                   |
| D126 | 2026-10-11 | Merge neighbouring/overlapping chunks of one lesson into a passage, removing the chunker's repeated text                                                                                           | No duplicated context; one citation spans the passage; no schema change                                                                                                                                   |
| D127 | 2026-10-11 | `done` lists `sources` and `citations` (with `chunkIds`); invalid markers removed; code isn't parsed for citations; `rag-answer@3` refuses questions about technologies the excerpts don't mention | Every visible marker resolves; uncited answers still show their basis; caught a SwiftUI follow-up answered with CSS                                                                                       |
| D128 | 2026-10-11 | Chat checks (rate limit, published course, enrollment, own session, body) all run before the SSE response; events `session`, `token`…, `done`/`failed`, `ping`                                     | Actionable errors keep HTTP status codes; rejected requests never reach the AI service                                                                                                                    |
| D129 | 2026-10-11 | Save the question first and the answer only when complete; store citations without titles and resolve current lesson titles on read; drop citations outside the course                             | Questions survive AI failures; no half answers; renamed lessons show correctly                                                                                                                            |
| D130 | 2026-10-11 | A client disconnect aborts the AI request                                                                                                                                                          | The model stops working for a student who left                                                                                                                                                            |
| D131 | 2026-10-11 | Per-user chat limits in Redis: 5/min, 60/h (fixed windows) and one streaming answer at a time (SET NX lock, compare-and-delete release); 429 + Retry-After                                         | Bounds the most expensive endpoint; correct across instances and restarts [R164][R165]                                                                                                                    |
| D132 | 2026-10-11 | `AiClient` stream: 120 s connect timeout, no retry                                                                                                                                                 | Condensing and retrieval happen before the AI replies; a retry would run the LLM twice                                                                                                                    |
| D133 | 2026-10-11 | Citations carry `seekSec` (start of the passage's best-matching chunk); links open there, the span stays for context                                                                               | Merged overlapping chunks started at 0:00, so links missed the relevant moment (found in the browser run)                                                                                                 |
| D134 | 2026-10-11 | One SSE parser in `packages/shared` for API and web; the web reads `POST` streams with `fetch` + `getReader()`; 429 → `ChatLimitError` with `Retry-After`                                          | No duplicate parser; `EventSource` can't POST; Safari lacks async-iterable streams                                                                                                                        |
| D135 | 2026-10-11 | The open conversation per course in `sessionStorage`, restored when the drawer opens                                                                                                               | Following a citation (a new page) or reloading continues the conversation                                                                                                                                 |
| D136 | 2026-10-11 | `useId()` for the drawer's form ids                                                                                                                                                                | Next keeps the previous page hidden in the DOM, which duplicated fixed ids (found in the browser run)                                                                                                     |
| D137 | 2026-10-11 | Drawer = modal sheet (focus trap, Escape returns focus); `role="log"` with `aria-busy` while streaming; own-scroll following; full width on phones                                                 | Accessible chat without a token-by-token screen-reader flood [R166]                                                                                                                                       |
| D138 | 2026-10-11 | CLI = 100·(0.35·FK grade 6..16 + 0.25·words/sentence 10..30 + 0.40·key terms/100 words 2..12), each clamped; prose only (no code, headings, anchors; wrapped paragraphs joined)                    | Readability and sentence length overlap, density is the only intrinsic-load part; set on 29 real lessons (13–52) and reference texts (0.2 vs 78.7) [R10][R12][R27]                                        |
| D139 | 2026-10-11 | Simplify once above CLI_MAX; keep the rewrite only if lighter, every anchor kept and ≥ 60% of the words; failures keep the original                                                                | On the real model a rewrite was kept (22.9 → 15.1), one was heavier (rejected) and one lost every anchor (failed safely)                                                                                  |
| D140 | 2026-10-11 | Report, don't silently fix, the 300 s undici headers timeout on `/process/lesson` (needs the `undici` dependency)                                                                                  | Long lectures fail although the AI finishes; a dependency outside SPEC §4 needs the owner's decision                                                                                                      |
| D141 | 2026-10-11 | `POST /eval/cognitive-load`; an admin edit re-measures (best effort, clearing the value on failure)                                                                                                | The stored index always describes the notes as they are; reusable by #46                                                                                                                                  |
| D142 | 2026-10-11 | `AiClient` uses the `undici` package's `fetch` with an `Agent` whose header/body timeouts are off (connect 10 s); per-endpoint AbortSignal timeouts decide                                         | Node's default 300 s limits cut off lessons that take longer than 5 minutes (a 374 s lesson now succeeds) [R167]                                                                                          |
| D143 | 2026-12-08 | When YouTube blocks caption downloads (IpBlocked, HTTP 429), transcribe the audio with Whisper; if Whisper can't help, keep the retryable "unavailable" error                                      | Caption and audio downloads are served by different hosts: on the stuck job the captions returned 429 while the audio downloaded; retrying the captions only kept the IP throttled                        |
