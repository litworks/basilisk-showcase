# Architecture

Basilisk is split into three repositories with one-way dependencies:

```
basilisk-core  (Python library)          public   — github.com/GloosaRag/basilisk-core
      │  semver tag, pip "git+https://…@vX.Y.Z"
      ▼
basilisk-server (FastAPI HTTP boundary)  private
      │  committed OpenAPI contract
      ▼
basilisk-client (React web app)          private
```

A change flows **core → server → client**: the core is released as a tag, the
server pins that tag and regenerates `openapi/openapi.json`, the client
regenerates its TypeScript types from the contract. Each step is green on its
own; no repo re-implements another's job.

## Core (`basilisk-core`)

A local multilingual RAG engine with pluggable domain adapters (D&D 5e is the
reference implementation).

- **Ingest → index.** PDF/DOCX/HTML/MD/TXT are parsed, cleaned and chunked
  (page-aware, page-type tags); chunks are embedded with
  `intfloat/multilingual-e5-small` into a versioned index snapshot
  (`vectors.npy` + chunk rows + manifest with model/dimension/revision).
  Builds are atomic: a failed build leaves the previous one serving.
- **Retrieval.** Exact numpy cosine (no ANN — measured faster and correct at
  this scale), BM25 lexical side-index, RRF fusion. A query in one language
  fan-outs: it is translated (MarianMT, direct uk/ru/en pairs, no pivot) into
  every book language, each language group gets an equal share of `k`, the
  results merge round-robin, so `k` stays width-invariant.
- **Grounding.** Optional Jev passage gate, temperature-0 generation with
  citations, honest `Not found`; every stage is fail-safe (a missing model or
  a dead detector falls back to the raw-query path, never a crash).
- **Public API.** `basilisk.api.RagEngine` and typed DTOs (search, ask,
  domains, status, terms, authority) — the only entry point for the CLI and
  the server. Errors are typed; a context object carries workspace + the
  authorized corpus computed by the caller.
- **Quality.** 1286 unit tests, 41 golden-QA evals (`evals/run.py`, $0
  retrieval harness with a zero-regression gate), benchmark reports and ADRs
  in `docs/`.

## Server (`basilisk-server`)

The HTTP boundary. It owns the wire contract, streaming, accounts, tenancy,
policies, billing, uploads and background jobs — and nothing about retrieval.

- **Ports and adapters.** `ports/core.py` defines `RagCore`, the only
  boundary to the core; `adapters/basilisk_core.py` imports the real
  `basilisk` package, `adapters/fake_core.py` is the deterministic fake used
  by tests and UI work.
- **Request path.** authentication (access JWT + refresh cookie) → tenant
  resolution from workspace membership → capability check (404 on refusal,
  never 403) → core call inside a server-built `ExecutionContext` → SSE
  stream (`meta`, `token`, `done`) with provider-key management.
- **Tenancy.** A workspace is the tenant. Every tenant table has `row level
  security` with a policy keyed to the actor's workspace membership; the
  app connects as a narrow `basilisk_runtime` role while migrations run as
  the owner. Detail tables (members, invites, links) resolve their workspace
  through a narrow `SECURITY DEFINER` function to avoid recursive policies.
- **Policies.** A capability matrix for workspace roles (`owner`, `admin`,
  `member`, `viewer`) and a separate one for campaign roles (`owner`, `dm`,
  `co_dm`, `player`, `viewer`); a workspace role never grants a campaign
  capability and vice versa. Campaign↔notebook links grant an explicit
  audience (`shared` every member, `dm` only the DM side); a campaign player
  is limited to what links grant.
- **Data model (highlights).** workspaces, workspace_members, notebooks,
  sources (+ versions, revocations), jobs / job_attempts / job_events,
  conversations / messages, notes, artifacts, campaigns, campaign_members,
  campaign_invites, campaign_sessions, campaign_notebook_links, credit
  ledger / usage events / reservations, audit log — ~40 Alembic migrations.
- **Jobs.** `arq` worker on Redis: leases, attempt history, persisted event
  sequence (`GET /v1/jobs/{id}/events` SSE), cancel requests, recovery of
  dead workers' jobs on startup, bounded queues (`ingest`, `media`,
  `export`, `notification`).
- **Uploads.** Content sniffing, per-format limits, malware-scan hook,
  sandboxed structural checks (no keys, no network, no file writes, CPU/
  memory/deadline limits), private S3-compatible storage with sha256
  metadata, versioned replace (`expected_version`), SSRF-guarded URL import.
- **Contract.** `openapi/openapi.json` is committed and drift-tested; a
  baseline snapshot plus recorded old clients reject breaking changes
  (`scripts/contract_diff.py`, CI gate).
- **Observability.** request ids end-to-end, JSON logs with secret
  redaction, OpenTelemetry spans/metrics, health/ready probes, feature flags.
- **Quality.** pytest (762 passed, 7 skipped, 93.96% coverage, gate 90%),
  strict mypy, ruff, pre-commit gate, per-task evidence documents.

## Client (`basilisk-client`)

- **Stack.** React 19, Vite 8, TypeScript 6 (strict), TanStack Router +
  TanStack Query, Zod-validated env, `pdfjs-dist` for the source viewer.
- **Architecture.** Feature-Sliced Design (`app → pages → widgets →
  features → entities → shared`, imports only downward) enforced by
  `steiger`; Biome lint/format; generated API types from the server's
  contract (`openapi-typescript`) with no hand-written wire DTOs.
- **Features.** Grounded chat with SSE streaming, numbered citations that
  open the exact passage and the PDF page/region, notebook workspace with
  uploads and live ingest progress, conversation drawer, source viewer,
  settings (domain, precision, k, provider), light/dark, uk/en/ru, keyboard
  navigation and mobile 360 px layouts.
- **Safety.** Strict CSP (no inline script/style, no eval), nosniff,
  frame-ancestors none, COOP; the server is the only authority on auth and
  ACLs — the client guard is UX only.
- **Quality.** 324 Vitest unit tests, 30 Playwright e2e specs against the
  production build under the same CSP (API mocked per test), a11y checks,
  contract sync gate.

## How the work is tracked

- Every task is a GitHub issue (`[Pxx.Myy.Szz.Ttt] title`) from the Master
  technical specification, taken strictly by task ID once its dependencies and
  phase gate are closed.
- A task closes only with: the repo's full gate green (core: 1286 tests +
  evals; server: ruff, mypy, pytest with coverage; client: lint, typecheck,
  architecture check, vitest, Playwright), an evidence note
  (`docs/verification/<TASK_ID>.md`: commit, commands, results, negative
  cases, limits) and a commit that names the task.
- Branch model: topic branch → `development`; `release/prod-vX.Y.Z` → `main`.

The server and client source code, the task tracker and the detailed
technical specification are private while the product is in development.
