# Execution Plan — From Design to Portable Camera Advisor

## 1. Purpose and current checkpoint

This document owns delivery order, work-package boundaries, acceptance gates, and evidence outputs.
It does not own product requirements (`PLAN.md`), algorithm mathematics (`Algorithm_Plan.md`),
fine-tuning policy (`Fine_Tuning_Plan.md`), runtime graph semantics (`LANGGRAPH_DESIGN.md`), or
permanent engineering rules (`AGENTS.md`).

Current branch truth:

| Capability | State | Evidence | Next blocking action |
|---|---|---|---|
| Root design package | In review | Seven root design documents | Reconcile all five critic lenses and owner feedback |
| Prior catalog import | Present, not accepted on this branch | `data/curated/`, `data/sources/`, source policy | Validate schemas, lineage, rights, freshness, and recommendation readiness |
| Application source | Absent by owner decision | No `src/` tree | Wait for design approval, then begin Phase 1 |
| Tests and commands | Absent | No test or Make targets | Materialize only with their owning Phase 1 work package |
| Learned artifact | Absent | Algorithm design only | Build after deterministic product vertical |
| Preview | Not runnable | No application/container | Phase 1 acceptance |

No command in this plan is available unless its row says `Available`. Planned commands are stable
future interfaces, not claims that code exists.

## 2. Canonical phase model

| Phase | Outcome | Exit evidence |
|---|---|---|
| 0 — Design | One coherent, reviewable reconstruction contract | Owner accepts the root design package and open decisions |
| 1 — Local product | A useful loopback-only deterministic camera advisor | Real browser → FastAPI → domain → SQLite journey passes |
| 2 — Learned and agentic product | Measured learned ranking and bounded semantic agents improve named user outcomes | Offline artifacts, comparative evals, safe serving, visible evidence |
| 3 — Hardening | The system satisfies approved pilot/production security, privacy, reliability, and operations controls | Exact-candidate hardening and release evidence |
| 4 — Portability | The same contracts can be deployed on approved Azure, AWS, Google Cloud, Cloudflare, or Vercel topologies | Provider-specific conformance, cost, rollback, and operations evidence |

Phases are gates, not calendar days. Later work never retroactively turns an earlier fixture into
production evidence.

## 3. Delivery rules

### 3.1 Work packages

Each work package:

1. creates one observable product or algorithm capability;
2. owns explicit files and typed contracts;
3. adds a permanent test able to falsify the capability;
4. normally completes with focused validation in less than 20 minutes;
5. never runs a second overlapping stateful/container validator; and
6. ends with a reviewed, locally committed checkpoint.

Twenty minutes is an engineering-flow target, not a reason to waive correctness. If a package
exceeds it, finish or safely stop the bounded operation, identify the source of delay, and split the
next package at a contract boundary. Docker/browser/system validation runs at vertical gates, not
after every small edit.

### 3.2 Canonical future repository map

```text
src/camera_advisor/
  contracts/       shared identities and public typed contracts
  catalog/         facts, sources, offers, readiness, repository ports
  recommendation/  hard gates, packages, features, utility, ranking, claims
  agents/          four optional semantic Agent contracts and adapters
  orchestration/   LangGraph state, nodes, transitions, checkpoint projection
  learning/        offline datasets, trainers, evaluation, artifacts
  platform/        SQLite, HTTP, model-gateway, telemetry, deployment adapters
  api/             FastAPI composition and transport
  web/             static accessible HTML, CSS, and JavaScript served by FastAPI
tests/{unit,integration,acceptance}/
data/{curated,sources,fixtures,rejected}/
artifacts/
docs/{architecture,decisions,runbooks,reports}/
```

An implementation may add cohesive modules beneath these owners. It may not introduce an alternate
topology without updating the design decision first.

## 4. Phase 0 — Design

### User-visible outcome

A reviewer can understand the product, algorithms, runtime graph, delivery sequence, controls,
limitations, and decisions before code biases the architecture.

### Owned artifacts

- `Top.md`: executive entry point and honest current state.
- `PLAN.md`: product/system contract.
- `AGENTS.md`: enforceable contribution rules.
- `Execution_Plan.md`: delivery order and gates.
- `Algorithm_Plan.md`: deterministic and learned recommendation mathematics.
- `Fine_Tuning_Plan.md`: semantic-model improvement path.
- `LANGGRAPH_DESIGN.md`: executable orchestration design.
- imported `data/`: reference input only; not yet accepted authority.

### Acceptance checklist

- One canonical FastAPI/static-web/SQLite/local-file architecture appears everywhere.
- One learned-ranking boundary appears everywhere: offline contextual Bradley–Terry base weights,
  deterministic request salience/fusion/scoring/ranking.
- Agent, Tool, Service, adapter, critic, artifact, proposal, and hard gate are unambiguous.
- Current versus planned capabilities are never mixed.
- The five review lenses have explicit findings and dispositions.
- Examples cover a request, successful result, review result, hard-gate dominance, score
  reconstruction, accepted/rejected learned proposal, and source lineage.
- Advanced algorithms, statistics, feedback, fine-tuning, hardening, and cloud portability are
  sequenced with prerequisites and falsification gates.
- The owner records approval or requested changes before Phase 1.

No automated acceptance command exists in Phase 0. Documentation review is the intended gate.

## 5. Phase 1 — Local product

Phase 1 deliberately optimizes for the shortest credible user-value loop: one Python package, one
FastAPI process, static assets on the same origin, SQLite for local operational state, reviewed JSON
catalog snapshots, and one Docker image whose process listens on container `0.0.0.0:8000` while its
host port is published only as `127.0.0.1:8000`.

The numbered Phase 1 headings below are milestone workstreams. Their lettered checkpoints are the
atomic work packages governed by the normal 20-minute flow target in section 3.1.

### First authorized change card

**Prerequisite:** the owner records Phase 0 approval. Imported data remains quarantined and is not
loaded by the walking skeleton.

**Chosen toolchain:** Python 3.12; `uv` for project management and a fully resolved `uv.lock`;
FastAPI/Pydantic v2; SQLAlchemy 2 and Alembic; LangGraph behind the orchestration package; pytest and
pytest-asyncio; Ruff and mypy; Playwright for real-browser acceptance; pip-audit plus repository
secret scanning; Docker BuildKit with a digest-pinned `python:3.12-slim` runtime. The first change
records exact Python/tool versions and image/dependency hashes in `.python-version`, `pyproject.toml`,
`uv.lock`, and the Dockerfile rather than freezing mutable version numbers in prose.

**Initial files:** those four lock/runtime files, `Makefile`, the minimal
`src/camera_advisor/api/` composition, static `src/camera_advisor/web/` page, and
`tests/integration/api/test_health_and_static.py`. The test is written first and must fail because
the app does not exist, then pass through the real ASGI boundary. The first stable command and
marker are `make test-walking-skeleton` and `WALKING SKELETON PASSED`.

The same slice introduces `make startup-check` as the sole fast cumulative local regression target.
Every later atomic package runs its focused command first and `make startup-check` once before its
checkpoint; nested or overlapping cumulative runners are prohibited.

**Non-goals:** catalog import, recommendation logic, LangGraph execution, learned artifacts, live
models, public bind, authentication, and cloud deployment.

### Milestone workstream 1.1 — Repository and walking skeleton

- **1.1a toolchain:** create the pinned manifests/lock, package layout, concise Make interface, and
  static/type/test harness.
- **1.1b HTTP vertical:** add strict configuration, `/health`, the static page/assets, Host/Origin
  controls, and the real ASGI integration test.
- **1.1c persistence:** add the initial Alembic migration, disposable SQLite database, foreign keys,
  WAL/busy-timeout policy, and migration tests.
- **1.1d lifecycle:** add the serving-only Docker image, `/ready`, graceful `SIGTERM`, bounded
  startup/shutdown, and no-orphan process acceptance.
- Keep internal errors redacted and inputs bounded from the first commit.
- Planned command: `make test-walking-skeleton`.
- Planned marker: `WALKING SKELETON PASSED`.

### Milestone workstream 1.2 — Catalog authority

- **1.2a admission contracts:** source policy, rights status, exact-model identity, typed units,
  unknowns, offers/clocks, field lineage, and quarantine schemas/tests.
- **1.2b import/read model:** deterministic manifest validation and one atomic digest-bound SQLite
  catalog projection with fresh/upgrade/rollback tests.
- **1.2c browse vertical:** bounded deterministic browser/API search, filter, detail, and provenance
  over the broader browse projection.
- **1.2d readiness:** distinct journey-qualified recommendation projection with honest exclusions
  and populated current-new offer evidence.
- Planned command: `make test-catalog`.
- Planned marker: `CATALOG ACCEPTANCE PASSED`.

### Milestone workstream 1.3 — Deterministic advisor

- **1.3a intake/gates:** strict questionnaire, normalization, readiness, eligibility, and hard-gate
  browser/API parity.
- **1.3b packages:** compatibility, journey-role enumeration, required accessories, deterministic
  offer selection, exact totals, capacity failure, and package evidence.
- **1.3c utility:** feature projection, explicit baseline salience/fusion, contributions, tie-break,
  exactly-three rank or typed noncompletion.
- **1.3d findings/explanation:** invariant findings, closed deterministic templates, claim
  validation, terminal formatting, and the corresponding browser states.
- Build each browser slice with its domain/API behavior; do not leave the visible journey until the
  end of the workstream.
- Return exactly three complete systems or one typed non-success outcome.
- Planned command: `make test-recommendation`.
- Planned marker: `DETERMINISTIC RECOMMENDATION PASSED`.

### Milestone workstream 1.4 — LangGraph composition and persistence

- **1.4a graph kernel:** implement strict state/stage, guarded nodes, declared edges, bounded per-body
  and feature fan-out, joins, cancellation, and terminal completeness.
- **1.4b run store:** implement the single `RunStorePort`/SQLite saver, allowlisted projection,
  payload-free receipt, compare-and-swap, explicit retention/purge/operator deletion, migration,
  corruption, and crash/rehydration tests.
- **1.4c request effects:** implement idempotent exact retry, conflicting-key rejection, total/node
  deadlines, typed cancellation, and one narrative-repair budget.
- **1.4d composition:** wire the no-model graph through the real FastAPI/SQLite boundary and prove
  finite success/review/failure termination.
- Planned command: `make test-orchestration`.
- Planned marker: `LANGGRAPH ORCHESTRATION PASSED`.

### Vertical gate 1.5 — Local product acceptance

- Run a non-intercepted keyboard-accessible browser journey for all three target journeys plus
  insufficient-budget, stale/unknown data, timeout, and malformed-response cases.
- Build the Docker image once; start, inspect, and stop it without orphan processes.
- Planned commands: `make test-product`, `make preview-start`, `make preview-status`,
  `make preview-stop`.
- Planned marker: `LOCAL PRODUCT ACCEPTANCE PASSED`.

Phase 1 exit claim: a useful deterministic local advisor. It does not claim learned quality,
camera-expert approval, public security, or production readiness.

## 6. Phase 2 — Learned and agentic product

Phase 2 is product and algorithm work, not broad infrastructure hardening. Detailed formulas and
falsification tests live in `Algorithm_Plan.md`; semantic-model training lives in
`Fine_Tuning_Plan.md`.

### Work package 2.1 — Identifiable feature policy

Improve and version the eight source-backed camera-system dimensions. Require within-journey
variation, exact derivation evidence, parity between training and serving, and explicit proxy labels.

### Work package 2.2 — Pairwise learned ranking

Create grouped synthetic persona rankings, train the deterministic contextual Bradley–Terry model,
compile an immutable fixture artifact, and compare against uniform and explicit baseline policies.
Serving loads global base weights; deterministic code applies request salience, hard gates, score,
and rank. Planned command: `make test-learned-ranking`.

### Work package 2.3 — Sensitivity and abstention

Use grouped bootstrap sensitivity, candidate inclusion, rank-one stability, and rank-three/four
margin evidence. Unsupported or unstable cases return typed review; they never receive fabricated
confidence. Planned command: `make test-abstention`.

### Work package 2.4 — Visible learned-policy experience

Show artifact/dataset/version, exact final weights, supported universe, limitations, and “why this
ranking changed.” Prove at least two controlled preference changes alter a relevant score or rank
without changing hard-gated candidates or catalog truth. Planned command: `make test-learned-product`.

### Work package 2.5 — Explicit feedback and offline adaptation

Design and test targeted feedback, exposure, missingness, and offline-adaptation contracts with
synthetic, expert, or separately governed offline evidence. Missing stays missing. Durable
in-product collection remains disabled until the applicable Phase 3 identity, tenant, consent,
retention/deletion, access, and incident controls pass. New governed data may then produce only a
draft artifact through offline evaluation; no request updates serving state and no artifact
self-promotes.

### Work package 2.6 — Advanced recommendation research

Progress only when each prior hypothesis passes: constrained Plackett–Luce/listwise learning,
hard-gated slate utility, normalized-entropy information gain, adaptive elicitation, grouped
calibration/conformal abstention, causal exposure logging, cross-fitted IPS/SNIPS/DR, overlap/ESS,
MNAR sensitivity, conservative contextual-bandit research, critic ensembles, and learned
model/no-model routing. Each subphase has an explicit baseline, data requirement, metric, and stop
condition in `Algorithm_Plan.md`.

### Work package 2.7 — Semantic agents and fine-tuning

Begin with evaluated no-model/prompt baselines. Add optional intake interpretation, evidence-bound
tradeoff critique, and grounded explanation only when they change a named user outcome. Progress to
SFT, then qualified-pair DPO, then RFT only with a validated non-gameable grader. Keep providers
behind one gateway and preserve all deterministic authority. See `Fine_Tuning_Plan.md`.

Phase 2 exit requires product-visible comparative evidence. Synthetic data cannot support causal,
representative-user, fairness, calibrated-population, or production-quality claims.

## 7. Phase 3 — Hardening

Phase 3 begins only after the local product and learned boundaries are coherent. It includes:

- identity provider, authentication, tenant model, server-side authorization, session lifecycle,
  audit access, and abuse/rate controls;
- privacy notice, consent, classification, retention/deletion/correction, residency, provider terms,
  and derived-artifact deletion effects;
- threat model, secret/dependency/image/IaC scanning, security tests, key rotation, and incident
  response;
- PostgreSQL evaluation if SQLite concurrency/recovery evidence no longer meets requirements;
- observability, SLOs/error budgets, capacity/overload, cost budgets, backup/restore, disaster
  recovery, deployment promotion, canary, rollback, and operational runbooks;
- representative camera-expert/user evaluation, data-refresh operations, drift, fairness/slice
  review, and authenticated artifact promotion.

Phase 3 accepts one exact candidate. “Uses a secure framework” or “passes a scanner” is not evidence.
Planned command: `make hardening-check`; before approvals it must fail with named missing controls.

## 8. Phase 4 — Portability

Portability is proven per topology; it is not inferred from Docker alone.

| Target | Expected role | Required adapter/evidence |
|---|---|---|
| Azure | Full container/API/data deployment | Container Apps or approved compute, managed database/storage, identity/secrets, network, telemetry, rollback |
| AWS | Full container/API/data deployment | ECS/App Runner or approved compute, managed database/storage, IAM/secrets, network, telemetry, rollback |
| Google Cloud | Full container/API/data deployment | Cloud Run or approved compute, managed database/storage, IAM/secrets, network, telemetry, rollback |
| Cloudflare | Worker-fronted containerized HTTP application or edge/web front | Container/Worker routing, `linux/amd64`, ephemeral-disk replacement, managed persistence, placement, cache/security policy, lifecycle and recovery conformance |
| Vercel | Stateless FastAPI or OCI-container HTTP application, optionally with separate web services | Function/container limits, `$PORT`, scale-to-zero/SIGTERM behavior, managed persistence, networking constraints, same-origin routes and recovery conformance |

Provider-neutral contracts cover configuration, secrets, identity claims, storage, database,
telemetry, model gateway, artifact store, migrations, health, and graceful termination. Each target
must pass the same functional contract suite plus provider-specific security, latency, cost,
failure/recovery, deployment, and rollback tests. Cloud access, spend, region, and data-residency
choices remain human-approved.

The candidate compute routes are documented by
[Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview),
[AWS App Runner](https://docs.aws.amazon.com/apprunner/latest/dg/service-source-image.html),
[Google Cloud Run](https://docs.cloud.google.com/run/docs/container-contract),
[Cloudflare Containers](https://developers.cloudflare.com/containers/), and
[Vercel container-image Functions](https://vercel.com/kb/guide/docker). These links justify an
evaluation target, not a portability claim; Phase 4 must pin the reviewed provider capabilities and
limits at implementation time because they change independently of this repository.

Phase 4 may use different compositions, but it may not fork product logic, schemas, algorithms, or
tests by provider. Planned command shape: `make portability-check TARGET=<approved-target>`.

## 9. Review and evidence gates

Run five independent lenses at Phase 0 exit, Phase 1 acceptance, every material Phase 2 artifact,
Phase 3 candidate, and each Phase 4 topology:

| Lens | Primary question | Blocking examples |
|---|---|---|
| Product/executive delivery | Does this solve a valuable user problem with honest evidence? | no visible outcome, misleading scope, missing decision owner |
| New-contributor readability | Can a capable newcomer reconstruct and change it safely? | conflicting architecture, hidden command, undefined term |
| Google-scale implementation | Are ownership, failure, data, capacity, and evolution boundaries coherent? | duplicated authority, unsafe coupling, unbounded work |
| OpenAI agent systems | Do models add bounded value through evaluated proposals? | agent theater, hidden provider effect, authority leak |
| Research/statistics | Are learning and uncertainty claims identified and falsifiable? | leakage, circular labels, unsupported causal/calibration claim |

Each review records input checkpoint, findings, severity, owner, disposition, evidence, and remaining
human decision. A critic advises; it cannot approve source rights, privacy, business value, model
risk, residual risk, or release.

## 10. Change and rollback discipline

- Update the document that owns the changed decision before implementation diverges.
- Keep migrations and public contracts backward compatible within an active compatibility window.
- Artifacts are immutable; activation is a separate pointer/configuration decision.
- A learned-policy rollback selects the last-known-good deterministic policy without editing data.
- A semantic-agent rollback selects `no_model` without altering the recommendation core.
- A Phase 4 rollback restores the last-known-good provider deployment; it does not create provider-
  specific product behavior.
- Never describe a planned, generated, skipped, mocked, or unexecuted check as passed.
