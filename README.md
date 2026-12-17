# Basilisk

**Grounded, multilingual RAG for tabletop-RPG rules.** Ask a rules question in
plain language — in Ukrainian, Russian or English — and get an answer whose
citations open the exact page and passage of the source book.

This repository is the public overview of the Basilisk platform. The RAG core
is public at **[GloosaRag/basilisk-core](https://github.com/GloosaRag/basilisk-core)**;
the web platform (`basilisk-server`, `basilisk-client`) is private while the
product is in development — this page documents how it is built and what it
does.

![Chat with a grounded answer and a citation](screenshots/chat.png)

## Repository map

| Repo | Role | Visibility |
|---|---|---|
| [`basilisk-core`](https://github.com/GloosaRag/basilisk-core) | Python RAG engine: ingest → index → hybrid retrieval → cross-language fan-out → passage gate → grounded answers | **public** |
| `basilisk-server` | FastAPI HTTP boundary: OpenAPI contract, SSE streaming, accounts, tenancy + RLS, jobs, metering | private |
| `basilisk-client` | React 19 web app: chat, notebooks, source viewer, settings, i18n (uk/en/ru) | private |

## How a question travels

```
browser (React 19, typed from the OpenAPI contract)
  │  POST /api/v1/notebooks/{id}/ask/stream   (SSE)
  ▼
basilisk-server  (FastAPI)
  │  auth (JWT + refresh cookie) → tenant (workspace) → capability matrix
  │  → AI-credit reservation → ExecutionContext (workspace + authorized corpus)
  ▼
basilisk-core  (basilisk.api.RagEngine)
  │  translate query per book language (MarianMT, direct pairs)
  │  → exact vector search + BM25, RRF fusion, round-robin merge
  │  → optional Jev passage gate → grounded answer with [book, p.N]
  ▼
server streams  meta → token… → done  (SSE) and settles the usage ledger
```

The server never re-implements retrieval: it calls the core through one port
(`ports/core.py: RagCore`), and a deterministic `FakeCore` serves tests, CI
and UI work when the real core is absent.

## What the platform does

- **Grounded chat** — streamed answers with numbered citations; a citation
  opens the exact retrieved passage, and the source viewer renders the PDF
  page (with the cited region highlighted) or the document line range.
- **Notebooks** — upload PDF / DOCX / HTML / TXT / MD files, background
  ingest in an `arq` worker (progress SSE, cancel, attempts, leases), source
  versions, re-index, duplicate, archive.
- **Accounts** — e-mail + password (JWT access + refresh cookie, hashed
  secrets), OIDC sign-in, TOTP two-factor, e-mail verification, password
  reset, per-IP and per-user rate limits.
- **Tenancy and access** — a workspace is the tenant; every tenant table is
  covered by PostgreSQL **Row Level Security**; a **capability policy matrix**
  per workspace role; campaign roles (`owner`, `dm`, `co_dm`, `player`,
  `viewer`) are a separate grant table; a campaign↔notebook link carries a
  `shared` / `dm` audience, and a campaign player never reaches `dm`-only
  content through any notebook route.
- **Campaigns** — campaigns, invites (one-address, expiry, revoke), sessions
  with a planned → active → ended → archived lifecycle and one-active-session
  guarantee, events and notes (ACL), campaign notebook links.
- **Billing** — plans, an AI-credit ledger, reservations with TTL, idempotent
  charges (one idempotency key + payload hash), usage events.
- **Uploads and safety** — format by content, malware-scan hook, sandboxed
  structural checks for PDF/DOCX, S3-compatible private storage (SeaweedFS in
  dev), SSRF-guarded URL import, CSP and hardened HTTP headers in the client
  image, secret redaction in logs.
- **Contract-first API** — `openapi/openapi.json` is committed and drift-
  tested; the client's TypeScript types are generated from it and a
  compatibility baseline rejects breaking changes.

## How it is built

Details in [docs/architecture.md](docs/architecture.md). The short version:

- **Core (Python, uv).** Exact numpy cosine serving (no ANN, measured), a
  versioned index snapshot with atomic builds, multilingual-e5-small encoder,
  MarianMT query translation per book language, translation-aware BM25/RRF
  fusion, a Jev passage gate, temperature-0 grounded answers, fail-safe
  degradation everywhere, domain adapters (D&D 5e is the reference).
- **Server (Python / FastAPI, uv).** Ports and adapters; async SQLAlchemy +
  Alembic; PostgreSQL 16 with RLS (`basilisk_runtime` vs migration owner);
  Redis + `arq` worker; S3 blob port; SSE; OpenTelemetry + JSON logs;
  contract diff gate against the P00 baseline; strict mypy, ruff.
- **Client (TypeScript, pnpm).** React 19, Vite 8, TanStack Router + Query,
  Feature-Sliced Design enforced by `steiger`, Biome, Zod-validated env,
  strict CSP, Vitest + Playwright e2e (API mocked per test, CSP asserted on
  every page), i18n uk/en/ru, light/dark, PDF viewer on `pdfjs-dist`.

### Measured, not claimed (Dec 2026)

| Gate | Result |
|---|---|
| core — unit tests | 1286 tests, green |
| core — evals | 41 golden QA queries, zero-regression harness, $0 |
| server — pytest | 762 passed, 7 skipped, coverage 93.96% (gate 90%) |
| client — vitest | 324 tests |
| client — Playwright e2e | 30 tests (desktop 1440 px + mobile 360 px, CSP) |
| server — OpenAPI | committed contract + baseline compatibility diff |

Every task carries a verification note (`docs/verification/<TASK_ID>.md` in
the respective repo): commit, commands, results, negative cases, limits.

## Screenshots

| Landing | Answer with citation |
|---|---|
| ![Landing](screenshots/landing-hero.png) | ![Citation panel](screenshots/chat-citation.png) |

| Notebook workspace |
|---|
| ![Notebook](screenshots/notebook.png) |

## Status

P00–P04 gates are closed and published on `development` (core
`v0.8.0-rc.6`, server/client `v0.1.0-rc.1`). P05 (campaigns, sessions,
notebook links, events, notes) is in progress. Planned: Rules QA / Rules
Engine (P06), Co-DM memory (P07), audio library (P09), full billing (P10),
hardening and release (P11–P12).

## License

Source-available, all rights reserved — see [LICENSE](LICENSE). You may
read the documentation and code; no license is granted to use, copy, modify,
distribute or create derivative works without the author's written
permission.
