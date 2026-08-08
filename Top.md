# Camera Agent Advisor — Executive Delivery Brief

## 1. Product and value thesis

Camera Agent Advisor is intended to reduce a difficult purchase decision to a defensible shortlist
of complete camera systems. A user describes budget, shooting goals, experience, portability and
performance priorities, owned equipment, and upgrade horizon. The target product returns exactly
three eligible body, lens, and required-accessory packages with current-new price, carried weight,
material trade-offs, uncertainty, and field-level evidence.

The value is not “using AI.” The value is helping a buyer compare complete, feasible systems without
manually reconciling compatibility, volatile offers, specifications, and competing priorities. The
product should make every consequential fact and calculation challengeable, show what is unknown,
and abstain when its evidence is inadequate.

The initial business question is deliberately narrow:

> Can a transparent local product produce a useful, source-aware three-system comparison for the
> travel/family, wildlife/sports, and hybrid/content-creation journeys?

Only evidence from the running product and its automated acceptance can answer that question.
Synthetic learning evidence may prove plumbing and reproducibility; it cannot prove customer value,
camera-expert quality, causal lift, fairness, or production readiness.

The proposed Phase 1 directional value gate—pending Product and Camera SME approval before Phase 0
closes—compares at least 12 fixed briefs and eight target-user sessions with a timed manual baseline
using the same source pack. Mechanical validity must be 100%; at least 80% of briefs must offer two
or more SME-judged viable systems; median time to a confident evidence-backed shortlist must fall by
at least 50% and remain at or below 15 minutes; and at least 80% of participants must correctly
identify the leading option's material limitation and evidence, with decision-helpfulness at least
4/5. This small study is a go/no-go product signal, not population or causal evidence.

## 2. Honest current checkpoint

This branch is a reconstruction starting point, not a working application. Its present contents and
claim limits are:

| Area | What is present now | What is not yet evidenced |
|---|---|---|
| Executive and engineering direction | Seven draft root design documents | Reconciled, owner-accepted final control set |
| Catalog inputs | Imported prior-branch JSON under `data/curated/` and `data/sources/`, plus source policy | Schema validity, rights approval, freshness, internal consistency, or recommendation readiness |
| Application | Nothing runnable | FastAPI package, static web experience, API, orchestration, and recommendation behavior |
| Persistence | Data files only | SQLite schema, migrations, repository adapter, transaction and recovery proof |
| Learning and agents | Design material only | Trainer, immutable artifact, router, critics, evaluation, or serving integration |
| Quality evidence | No project tests or reports | Unit, contract, integration, browser, security, accessibility, and acceptance results |
| Runtime and operations | No Dockerfile, Makefile, or project scripts | Container build, startup, health, shutdown, preview, timing, or rollback evidence |
| Security and release | Local design constraints only | Authentication, authorization, privacy approval, public deployment, or release acceptance |

The imported data is useful input, not trusted product truth merely because it is versioned. The
seven root documents are working reconstruction controls and remain subject to cross-document review.
There is currently no URL to open and no project command that can truthfully report a passing build.

## 3. Decisions already made

These choices govern the reconstruction unless their accountable owner approves a recorded change:

| Decision | Rationale and boundary |
|---|---|
| Recommend complete systems | Price, weight, compatibility, and utility belong to the body plus lenses and required accessories—not the body alone. |
| Deterministic authority | Code owns eligibility, compatibility, package construction, arithmetic, hard constraints, score reconstruction, rank application, and claim validation. Models cannot override these controls. |
| Honest unknowns | Missing is neither false nor zero. Unsupported or stale material facts exclude the affected candidate or produce a typed review/abstention outcome. |
| Separate inventory scopes | Browsable identities, comparison-rich records, recommendation-ready bodies, eligible packages, and evaluated candidates are distinct counts. |
| One-process local MVP | The MVP will use one FastAPI process serving framework-free HTML/CSS/JavaScript and a same-origin JSON API. SQLite and versioned local files will sit behind repository ports. |
| One-container boundary | Uvicorn listens on `0.0.0.0:8000` inside the container; Docker publishes it only as host `127.0.0.1:8000`. One entrypoint must support health, migration, graceful shutdown, and later deployment portability. |
| Offline learning | Training emits an immutable, evaluated artifact. Serving reads an approved artifact and never trains, promotes, or mutates policy during a request. |
| Bounded agent roles | The orchestrator owns order and effects. Optional agents exchange typed proposals, never call peers, and cannot create facts or authoritative rank. |
| No public-release implication | Authentication and authorization do not yet exist. Loopback acceptance is not deployment, security approval, or release. |

The initial topology is intentionally smaller than the earlier Next.js/PostgreSQL concept:

```text
Browser
  -> FastAPI static page and same-origin JSON API
  -> recommendation orchestration
  -> deterministic eligibility, package, scoring, critic, and formatting boundaries
  -> repository ports
       -> versioned files for immutable inputs/artifacts
       -> SQLite for the imported catalog read projection and local durable state
```

Versioned curated/source files are acquisition authority; an explicit validated import creates one
digest-bound SQLite read projection. Runtime recommendation never mixes arbitrary file and database
versions.

Next.js is a future extraction only if measured interaction complexity, independent web delivery,
rendering, or caching requirements justify it. PostgreSQL is a future adapter only if measured
concurrency, multi-process writes, recovery, or volume exceed the SQLite contract. Neither is a
badge of enterprise quality; both must preserve the same contracts and acceptance cases.

## 4. Phased value roadmap

Work proceeds through five decision gates. A later phase may be designed early, but it cannot be
claimed complete before the preceding observable product evidence exists.

| Phase | Value delivered | Observable exit gate |
|---|---|---|
| **Phase 0 — Design** | A clean, dependency-ordered reconstruction specification that another capable team can execute after approval. | Seven root controls reconcile; imported data is inventoried rather than trusted; decisions/nonclaims and five critic dispositions are recorded; the owner approves or requests changes. No code, test, command, or runtime claim is made. |
| **Phase 1 — Local product** | A buyer can use the loopback web application to browse governed data, submit a meaningful brief, and receive exactly three reconstructible compatible systems or an honest typed non-completion. | One Docker image serves the actual browser journey and same-origin API on port 8000; focused, integration, accessibility, security, startup/shutdown, end-to-end, and initial value-case acceptance pass. |
| **Phase 2 — Learned and agentic product** | Offline learned ranking, uncertainty, explicit feedback architecture, bounded routing/critic behavior, and a fine-tuning path improve or abstain without weakening deterministic authority. | Every artifact is lineage-bound and reproducible; baseline comparisons, slice results, calibration/support, replay or shadow evidence, no-model fallback, and promotion-disabled controls pass. SFT, then DPO, then conditional RFT are evidence gates—not a predetermined deployment sequence. |
| **Phase 3 — Hardening** | The accepted local product becomes operable and governable for a controlled internal pilot. | Approved identity, tenant, consent, privacy, source-rights, SLO, incident, backup/recovery, threat, monitoring, kill-switch, and last-known-good rollback controls pass for an exact candidate. |
| **Phase 4 — Portability** | The same accepted product contracts and conformance suite can use provider-appropriate packaging on Azure, AWS, Google Cloud, Cloudflare, or Vercel without changing product authority. | Full-stack or edge-only scope is stated explicitly; provider-specific infrastructure, secrets, observability, scaling, recovery, cost, security, and browser acceptance pass for an exact revision; Release Authority approves. |

For Phase 4, all five named providers have a credible compute route, but none inherits acceptance
from the local image. Candidate mappings are [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview),
[AWS App Runner](https://docs.aws.amazon.com/apprunner/latest/dg/service-source-image.html),
[Google Cloud Run](https://docs.cloud.google.com/run/docs/container-contract),
[Cloudflare Containers](https://developers.cloudflare.com/containers/), and
[Vercel container-image Functions](https://vercel.com/kb/guide/docker). Cloudflare container disks
and Vercel container functions are ephemeral/stateless, so durable SQLite state must move behind a
provider-neutral managed persistence adapter. Each target must separately prove image architecture,
port binding, state, identity, networking, process lifecycle, observability, recovery, cost, and
residency contracts using current provider documentation and a deployed conformance suite.

The statistical and algorithmic depth belongs primarily to Phase 2. It includes an interpretable
pairwise learning-to-rank baseline before listwise/slate complexity; calibration, bootstrap and
sensitivity analysis; support and effective-sample-size diagnostics; off-policy evaluation and
missing-not-at-random analysis; shadow-only bandit and model/no-model routing; and closed-proposal
critics. Entropy is a coverage or exploration diagnostic, not a quality verdict. Detailed equations,
schemas, nonclaims, and promotion criteria belong in `Algorithm_Plan.md`, not this executive brief.

## 5. Executive controls and decision rights

Codex or another engineering contributor may inspect, implement, test, compare alternatives, and
prepare evidence. It cannot grant source rights, assert domain truth, accept risk, or approve release.
An absent decision keeps the affected capability disabled, fixture-only, or loopback-only.

| Decision | Accountable human role | Required evidence before approval |
|---|---|---|
| Target customer, journeys, value measure, funding | Sponsor / Product | Research hypothesis, measurable outcome, scope and cost envelope |
| Camera truth, compatibility, relevance, utility judgment | Camera SME | Exact-model sources, disagreement log, labeled cases, sensitivity analysis |
| Source use, lineage, freshness, quarantine | Data Steward, with Legal | Terms/license decision, acquisition record, field lineage, refresh and removal policy |
| Algorithm, uncertainty, model and promotion policy | Model Risk | Baseline comparison, leakage audit, slice/calibration/support evidence, failure analysis |
| Identity, tenant, roles, secrets and threat acceptance | Security | Threat model and automated positive/negative authorization evidence |
| Consent, purpose, retention, deletion and residency | Privacy / Legal | Approved data map, notices, subject controls and deletion proof |
| SLO, capacity, incident, backup and recovery | SRE / Operations | Load, failure, restore, monitoring, runbook and cost evidence |
| Pilot scope and residual risk | Release Authority | Exact revision/artifact evidence, approvals, rollback rehearsal and open-risk record |

Human review is a decision boundary, not a manual substitute for an automatable test. High-value
human contributions are product priorities, camera expertise, source rights, representative labels,
utility trade-offs, user research and visual judgment, privacy/security policy, operational promises,
and release risk acceptance.

## 6. Five-critic register

The critic roles are review lenses, not claims that named people or employers endorsed the work.
Each produces findings with severity, evidence, owner, disposition, and residual nonclaim. No vote
can waive a deterministic, security, privacy, data-rights, or release blocker.

| Critic lens | Primary challenge | Current disposition |
|---|---|---|
| Google senior-staff software/AI engineering | Boundaries, correctness, simplicity, performance, operability, and maintainability | **Working-tree review complete (2026-08-06):** no P0; terminal/fan-out/work-unit P1 findings applied. |
| OpenAI MTS agentic systems | Model/no-model routing, typed agent contracts, deterministic authority, evaluation, safety, and token-efficient composition | **Working-tree review complete (2026-08-06):** no P0; checkpoint rehydration and local-retention P1 findings applied. |
| Stanford-caliber ML/systems research | Statistical identification, leakage, uncertainty, OPE, missingness, reproducibility, and nonclaims | **Working-tree re-review passed (2026-08-06):** compiled-artifact parity, live-feedback sequencing, abstention-before-exploration, and deletion-closure findings applied. |
| Fresh-contributor and product-readability | Fast comprehension, setup clarity, accessible user journey, error recovery, and unnecessary complexity | **Working-tree review complete (2026-08-06):** no P0; route, feedback, cumulative-command, and terminology findings applied. |
| Deloitte partner client-delivery | Outcome clarity, decision rights, traceability, governance, commercial relevance, and executive usability | **Working-tree review complete (2026-08-06):** no P0; canonical phase names and proposed value gate applied. Owner acceptance and immutable checkpoint remain open. |

Required review points are the Phase 0 control baseline, Phase 1 local product, Phase 2 intelligence
candidate, Phase 3 pilot gate, and Phase 4 deployment candidate. Critic prose is advisory evidence;
only executable checks and accountable human decisions can close their respective gates.

These reviews are advisory working-tree evidence, not endorsements by the named institutions. Phase
0 remains **in review** until the owner accepts/amends the value gate and dossier, then authorizes one
immutable local commit. The seven documents are intentionally uncommitted for this review round; do
not present this draft as a shareable accepted checkpoint yet.

## 7. Command and URL truth

No repository-owned setup, test, preview, or validation command is available at this checkpoint.
There is no `Makefile`, application entrypoint, Dockerfile, or test suite. `Execution_Plan.md` is the
sole future command registry; each planned command becomes real only in the same change as its
implementation and permanent falsifying test. Phase 0 has no automated acceptance command.

After Phase 1 acceptance, the planned owner-facing application URL is
`http://127.0.0.1:8000/`. The planned operational probes are `/health` and `/ready`; versioned
catalog, status, and recommendation operations live under the exact `/api/v1/` contract in
`PLAN.md`.

They do not exist yet. Docker will publish the preview only to host loopback; no local URL implies HTTPS, public
deployment, authentication, production data, or release.

## 8. Exact reading and reconstruction order

Read and use the repository in this order:

1. **[`Top.md`](Top.md)** — understand value, current truth, settled decisions, phase gates, and decision rights.
2. **[`AGENTS.md`](AGENTS.md)** — adopt the permanent engineering, security, data, review, and Definition-of-Done controls before changing files.
3. **[`PLAN.md`](PLAN.md)** — inspect product scope, system contracts, risks, nonclaims, and human decision backlog.
4. **[`Algorithm_Plan.md`](Algorithm_Plan.md)** — inspect deterministic/learned recommendation mathematics, statistics, evidence, and research gates.
5. **[`Fine_Tuning_Plan.md`](Fine_Tuning_Plan.md)** — inspect semantic-model task selection, SFT/DPO/RFT gates, provider controls, and promotion policy.
6. **[`LANGGRAPH_DESIGN.md`](LANGGRAPH_DESIGN.md)** — inspect exact online/offline state, node ownership, transitions, persistence, deadlines, and terminal behavior.
7. **[`Execution_Plan.md`](Execution_Plan.md)** — execute the Phase 0–4 dependency order and introduce each planned command only with its owning implementation and permanent test.
8. **[`data/catalog-source-policy.json`](data/catalog-source-policy.json)** — inspect acquisition and authority policy before treating imported catalog material as usable.
9. **[`data/sources/`](data/sources/) then [`data/curated/`](data/curated/)** — audit source lineage before curated projections; never infer authority from filename or record count.
10. **Future ADRs, source code, schemas, migrations, locks, tests, runbooks, and evidence reports** — read the artifact that owns the boundary being changed once Phase 1 creates it.

For reconstruction, stop if these documents materially disagree on the initial architecture,
authority boundary, phase numbering, or claim status. Reconcile the owning document before writing
application code. `AGENTS.md` owns permanent engineering rules; `PLAN.md` owns product/system detail;
`Algorithm_Plan.md`, `Fine_Tuning_Plan.md`, and `LANGGRAPH_DESIGN.md` own their named specialist
contracts; `Execution_Plan.md` owns build order and acceptance commands; this file owns the executive
brief and current checkpoint.

Root prose is necessary but not sufficient to recreate or release the product. Exact behavior will
also depend on frozen locks, schemas, migrations, source manifests, code, tests, immutable artifacts,
and evidence reports created during the phases above.
