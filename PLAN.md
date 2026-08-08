# Camera Agent Advisor — Product and System Plan

## 1. Executive intent

Camera Agent Advisor is an explainable local web product for choosing a complete camera system. A
user supplies a structured shooting brief; the advisor returns exactly three eligible body, lens,
and required-accessory packages with current-new price, ready-to-use weight, reconstructible scoring,
material tradeoffs, upgrade considerations, provenance, freshness, and uncertainty.

The first release prioritizes a useful product over infrastructure breadth. It runs as one FastAPI
process that serves static HTML/CSS/JavaScript and same-origin JSON APIs, stores catalog and audit
state in SQLite and versioned local files, and ships as one Docker container bound to
host `127.0.0.1:8000` while Uvicorn listens on container `0.0.0.0:8000`. Next.js, PostgreSQL, a
distributed service topology, and a live model provider are not baseline dependencies.

The product develops in five explicit phases:

0. design the contracts, evidence, acceptance, and failure model;
1. ship the deterministic, runnable local product;
2. add evaluated learned and Agent capabilities, feedback, and optional fine-tuning;
3. harden approved behavior for production;
4. prove portable deployment adapters for Azure, AWS, Google Cloud, Cloudflare, and Vercel.

## 2. Document authority and decision ownership

The small root dossier has distinct owners:

| Document | Owns |
|---|---|
| `Top.md` | executive brief, current checkpoint, decision rights, and reconstruction navigator |
| `AGENTS.md` | permanent engineering, authority, security, testing, and change controls |
| `PLAN.md` | product outcome, system shape, contracts, sequence, and acceptance |
| `Execution_Plan.md` | dependency-ordered work packages, gates, commands, and evidence outputs |
| `Algorithm_Plan.md` | recommendation mathematics, data, uncertainty, evaluation, research phases, and artifact promotion |
| `Fine_Tuning_Plan.md` | semantic-model baseline, SFT/DPO/RFT, graders, gateway, and tuned-artifact controls |
| `LANGGRAPH_DESIGN.md` | typed online/offline orchestration, state, transitions, persistence, and failure semantics |

Do not copy mutable algorithm detail into this file. Product changes update this plan; mathematical
or evidence changes update `Algorithm_Plan.md`; semantic-provider training changes update
`Fine_Tuning_Plan.md`. Source, schemas, migrations, locks, tests, curated data, and immutable
artifacts remain the executable specification.

Humans own user and business outcomes, catalog source rights, camera-expert judgments, utility and
trust-region policy, feedback purpose/consent, identity and tenancy, privacy/retention/residency,
provider/cost policy, SLOs, artifact promotion, residual risk, and release. Engineering prepares
alternatives and executable evidence; a critic or AI cannot grant an approval.

### 2.1 Shared glossary

| Term | Exact meaning in this repository |
|---|---|
| Agent | Optional semantic model boundary that returns an untrusted typed proposal; never product authority |
| Tool | Pure deterministic computation with no I/O and no peer calls |
| Service | Deterministic use-case owner coordinating only its own injected ports and private pure rules |
| Port | Project-owned technology-neutral interface required by a domain/use case |
| Adapter | Technology/provider-specific implementation of one port |
| Proposal | Immutable suggested change that has no effect until a deterministic validator accepts it |
| Artifact | Immutable digest-bound learned/prompt/model package plus lineage and evaluation |
| Fixture | Synthetic or curated test input proving mechanics, never representative product evidence |
| Hard gate | Boolean eligibility/readiness/compatibility rule that utility cannot offset |
| Deterministic authority | Reconstructible code-owned fact, calculation, ordering, validation, or terminal decision |
| Authority digest | Canonical hash binding the exact upstream facts, policy, and result used by a decision |
| Critic | Deterministic invariant validator or, when named `TradeoffCriticAgent`, an optional proposal source; neither can repair authority |
| Salience | Positive deterministic request-specific multiplier applied to a global base weight |
| Residual | Later bounded model proposal added only through a versioned trust-region validator |
| Trust region | Owner-approved numerical bound limiting how far a learned proposal may move an accepted baseline |
| Abstention | Typed refusal to rank when support, evidence, stability, or policy is insufficient |
| Shadow | Candidate execution recorded for comparison but unable to affect a user response |
| Canary | Human-approved limited activation with automatic guardrails and rollback |
| NDCG | Normalized discounted cumulative gain, a position-sensitive ranking metric |
| IPS / SNIPS / DR | Inverse-propensity, self-normalized IPS, and doubly robust off-policy estimators |
| ESS | Effective sample size after propensity weighting |
| MNAR | Missing-not-at-random outcome/feedback mechanism requiring sensitivity analysis |

### 2.2 Version and digest grammar

All versioned design/runtime identifiers use `<namespace>@<MAJOR>.<MINOR>.<PATCH>`; immutable
instances append `+<12 lowercase hex digest characters>`. Examples are
`schema.recommendation-request@1.0.0`, `policy.package@1.0.0`, and
`artifact.preference@1.0.0+4f92a71c8b03`. Major changes are breaking; minor changes are backward-
compatible additions; patches cannot change accepted behavior. Catalog/offer observation time is a
separate UTC field, not embedded as an alternate version grammar. Artifacts and authority receipts
bind exact full versions and digests; migrations declare supported source/target versions and fail
closed outside that set.

Canonical digests use UTF-8 after Unicode NFC normalization, JSON objects with lexicographically
sorted keys, schema-declared array order, no insignificant whitespace, lowercase `true/false/null`,
UTC timestamps at microsecond precision ending in `Z`, and fixed-decimal strings with no exponent,
leading plus, negative zero, or insignificant trailing zeros beyond the schema scale. Sets are
sorted by their schema-declared opaque key before serialization. Binary floats are prohibited from
authority input.

## 3. Users, journeys, and product decisions

### 3.1 Primary user

The initial user wants a serious interchangeable-lens system but does not want to reconcile camera
specifications, current offers, mount compatibility, required accessories, and total package cost
manually. The experience serves informed beginners through advanced enthusiasts without pretending
that one ranking is universal.

### 3.2 Supported journeys

| Journey | Decision | Material complete-system characteristics |
|---|---|---|
| Travel and family | A carryable, versatile system for people, trips, and everyday use | system weight, useful focal coverage, low-light capability, stabilization, price |
| Wildlife and sports | A responsive system with sufficient reach and tracking evidence | focal reach, qualified burst/AF evidence, stabilization, weight, price |
| Hybrid content creation | A balanced stills/video system with usable audio and growth path | video modes/crop/bit depth, audio, AF, stabilization, lens utility, price |

A secondary journey can constrain readiness and add bounded emphasis. It cannot silently replace the
primary journey.

### 3.3 Structured questionnaire

The user confirms:

- primary and optional secondary journey;
- complete-package budget in USD;
- photo/video emphasis;
- experience level;
- portability, autofocus, low-light, and stabilization priorities from 1–5;
- existing camera system and owned mount, if any;
- whether used equipment is desired;
- upgrade horizon; and
- optional bounded context.

Only fields with an explicit gate, feature, presentation, or proposal contract influence behavior.
Optional context is untrusted and non-retained. Experience may change presentation but not rank until
reviewed handling-complexity facts and labels exist. A used-equipment request returns a typed
unsupported/review outcome until an approved used-inventory source and policy exist.

### 3.4 Completed advice

Every completed response contains exactly three distinct eligible packages in authoritative order.
For each package the UI shows:

- exact body, compatible lens or lenses, and required accessories;
- current-new line items, total USD price, and ready-to-use weight;
- all score dimensions, effective weights, contributions, total, and policy/artifact versions;
- evidence confidence separately from learned sensitivity;
- strengths, limitations, tradeoffs, and upgrade path;
- field- and claim-level provenance, observation times, and freshness warnings; and
- whether a deterministic implementation or model-assisted Agent contributed.

Non-completed terminal outcomes are explicit: more information required, unsupported request,
insufficient eligible packages, low-support abstention, policy review, dependency unavailable,
deadline exceeded, conflict, or bounded internal failure. Partial rankings and silently repaired
authority are prohibited.

### 3.5 Proposed Phase 1 value case

Product is accountable for accepting or amending this gate before Phase 0 closes; Camera SME owns
viability judgments, Design/Research runs the study, and Engineering supplies the exact build,
telemetry, and evidence packet. Compare at least 12 preregistered briefs (four per journey) and eight
target-user sessions against a timed manual workflow using the same source pack.

| KPI | Minimum Phase 1 threshold | Method |
|---|---:|---|
| Mechanical feasibility | 100% | automated budget, availability, compatibility, package, arithmetic, and provenance oracle |
| Shortlist viability | at least 80% of briefs contain two or more SME-judged viable systems | blinded rubric; disagreement and adjudication reported |
| Time to confident evidence-backed shortlist | at least 50% below manual median and no more than 15 minutes | same brief/source pack; timer ends at recorded shortlist confidence decision |
| Comprehension and usefulness | at least 80% identify the leading option's material limitation/evidence and rate decision-helpfulness at least 4/5 | task question plus bounded post-task rating |

Record exclusions, failures, incomplete tasks, raw denominators, and qualitative objections. Eight
participants are directional discovery only; the gate cannot support population, causal, fairness,
or production-readiness claims. Failure changes product scope/design before learning or hardening;
it is not repaired by adding an Agent.

## 4. Scope and nonclaims

### 4.1 Phase 1 scope

- one loopback-only FastAPI application and one Docker container;
- static accessible HTML/CSS/JavaScript served by FastAPI;
- same-origin typed API with no browser-visible internal origin;
- SQLite for catalog/read-model, idempotency, and bounded audit evidence;
- versioned local JSON/CSV source, policy, fixture, and artifact files;
- broad honest catalog browsing plus a smaller recommendation-ready projection;
- new, in-stock USD offers and three initial journeys;
- deterministic package construction, scoring, ranking, claims, and formatting;
- an explicit versioned deterministic baseline utility policy; and
- deterministic local implementations of the intake, tradeoff, and explanation contracts;
  `PreferenceModelAgent` remains an absent Phase 2 extension.

### 4.2 Explicit nonclaims

Phase 1 does not claim camera-expert endorsement, representative user preference, causal uplift,
population calibration, fairness, complete market coverage, used-market readiness, live-user
learning, production authentication, multi-tenancy, public exposure, production SLOs, or cloud
portability. Any Phase 2 synthetic labels and bootstrap demonstrate learning-pipeline behavior only.

No model is assumed to know product facts, compatibility, price, score, rank, user intent, or legal
source rights. A large browse catalog is not evidence that its records are recommendation-ready.

## 5. Canonical Phase 1 architecture

### 5.1 Runtime

```text
Browser at http://127.0.0.1:8000
  -> FastAPI static asset route
  -> same-origin /api/v1/* route
  -> strict transport validation and idempotency
  -> code-controlled recommendation workflow
       -> deterministic intake normalization
       -> optional local IntakeInterpretationAgent proposal + confirmation
       -> catalog readiness, eligibility, compatibility, package construction
       -> authoritative feature projection
       -> explicit baseline policy + deterministic salience/fusion/scoring/ranking
       -> deterministic invariant validation
       -> optional local TradeoffCriticAgent proposal + validation
       -> optional local ExplanationAgent plan + claim validation
       -> deterministic response formatting
  -> SQLite transaction for bounded state/audit evidence
```

One application process owns startup and graceful shutdown. The browser calls only the documented
same origin. There is no reverse proxy, frontend build server, task broker, external database, or
provider SDK in the canonical MVP.

### 5.2 Component map

```text
src/camera_advisor/
  contracts/       # public and cross-context typed schemas
  catalog/         # facts, provenance, admission, search, readiness, ports
  recommendation/  # deterministic gates, packages, features, fusion, scoring, claims
  agents/          # exactly four Agent contracts and local/provider adapters
  orchestration/   # state projection, order, deadlines, retry/repair, commit, termination
  learning/        # offline datasets, training, evaluation, immutable artifacts
  platform/        # SQLite, files, clocks, HTTP/provider/telemetry adapters
  api/             # FastAPI composition root and exact routes
  web/             # static HTML, CSS, JavaScript, generated client schemas
tests/
  unit/
  integration/
  acceptance/
data/
  curated/
  sources/
  fixtures/
  rejected/
artifacts/
docs/
  architecture/
  decisions/
  runbooks/
  reports/
```

Business contexts own ports; `platform` implements them; `api` wires them. Domain modules do not
import FastAPI, SQLite drivers, provider SDKs, or browser code. Serving does not import trainer or
promotion implementations. Static assets are source files, not a second application framework.

### 5.3 Isolation and flow authority

The orchestrator alone owns phase order, state projection, total/phase deadlines, cancellation,
retry and repair budgets, checkpoint/audit, review routing, and terminal validation. A phase receives
only its typed projection, returns an immutable proposal, and never calls a peer. All dependencies
are explicit at the composition root.

The only production Agent names are:

1. `IntakeInterpretationAgent` — suggests bounded interpretation for user confirmation;
2. `PreferenceModelAgent` — future Phase 2 bounded residual proposal;
3. `TradeoffCriticAgent` — proposes evidence-bound closed concerns; and
4. `ExplanationAgent` — proposes a grounded narrative plan or bounded prose.

Repositories, gates, compatibility, package builders, feature projection, fusion, scoring, ranking,
validators, formatters, routing, persistence, feedback, training, and promotion are Tools or Services.
An Agent output affects state only after deterministic validation.

## 6. Canonical contracts and examples

Contracts are strict, versioned, reject extra fields, and use fixed-decimal strings for money and
scores at JSON boundaries. Unknown values use typed absence/reason, never overloaded zero/false.

### 6.1 Request example

```json
{
  "schema_version": "schema.recommendation-request@1.0.0",
  "primary_journey": "travel_family",
  "secondary_journey": "hybrid_content",
  "budget": {"currency": "USD", "amount": "2500.00"},
  "photo_percent": 70,
  "experience": "enthusiast",
  "priorities": {
    "portability": 5,
    "autofocus": 3,
    "low_light": 4,
    "stabilization": 4
  },
  "owned_mount": null,
  "used_equipment": false,
  "upgrade_horizon_years": 5,
  "additional_context": null
}
```

Transport adds a bounded opaque correlation ID and requires an idempotency key for mutation. They
carry no embedded identity but can become linkable operational data, so retention/access controls
apply; possession never grants authorization.

### 6.2 Catalog contracts

```text
FactValue<T>
  value: T or typed absence
  unit and canonical field name
  exact product identity
  source ID/class/locator and retrieval time
  confidence and review state

Offer
  product/seller IDs, condition, availability
  currency and exact price
  observed_at, expires_at, source binding, offer version

RecommendationReadyProduct
  exact identity and lifecycle
  required fact families and field evidence
  mount/component compatibility keys
  active eligible offer references
  catalog/readiness/schema versions
```

Stable facts and volatile offers version independently. Browser search uses a broader projection;
recommendation services accept only readiness-qualified records.

### 6.3 Complete-package contract

```text
PackageSnapshot
  opaque package ID
  body/lens/accessory line items with roles
  exact price and weight per line
  exact totals and captured clock
  compatibility findings and required-accessory evidence
  catalog, offer, package-policy, and authority digests
```

A pure package builder accepts typed product/offer snapshots. It does not query storage and does not
trust an aggregate total supplied by a caller.

#### Versioned package and capacity policy

`policy.package@1.0.0` is an explicit Phase 1 fixture policy pending Camera SME approval. Every
package contains exactly one body, at least one compatible journey lens, one recording medium that
supports the selected mode, and every adapter/power/charging accessory that the exact body/lens kit
requires but does not include. A single lens may satisfy multiple declared roles without being
double-counted. The initial journey roles are:

| Journey | Minimum lens/system role used by the fixture policy |
|---|---|
| Travel/family | a general-purpose lens spanning at least 35–70 mm full-frame-equivalent |
| Wildlife/sports | a telephoto role reaching at least 300 mm full-frame-equivalent plus qualified continuous-AF/burst evidence |
| Hybrid/content | a standard/wide role reaching 35 mm-equivalent or wider plus qualified requested video/audio/storage evidence |

The policy enumerates role assignments in canonical product-ID order, resolves mount/adapter and
required-accessory rules, then chooses for each line the lowest eligible approved `new`, `in_stock`,
non-expired USD offer. Offer ties break by newest observation time, then opaque offer ID. Package IDs
hash the ordered line items, selected offer versions, and package-policy version. No pre-score price,
brand, or heuristic pruning is allowed.

`policy.runtime-limits@1.0.0` initially caps request JSON at 32 KiB, optional context at 1,000 Unicode scalar
values, catalog pages at 100 rows, one catalog query at 12 allowlisted filter terms and three sort
keys, recommendation-ready bodies at 128, compatible components per
role at 64, enumerated package seeds at 4,096, and package/feature fan-out concurrency at 8. It also
caps a checkpoint at 2 MiB with 64 retained versions, provider request/response payloads at 32 KiB,
and one learned artifact at 16 MiB. These are reviewable starting values, not SLOs. Exceeding a
collection/work bound returns `ReviewRequired(reason=capacity_exceeded)` with no partial candidates;
oversized HTTP input returns a redacted 413. Never silently truncate a set that could change the
best three.

### 6.4 Response-field example (not a terminal payload)

```json
{
  "authority": {
    "catalog_version": "catalog.camera@2.0.0+4f92a71c8b03",
    "offer_version": "catalog.offer@1.0.0+6b837acf2d14",
    "feature_policy": "policy.feature@1.0.0",
    "utility_policy": "policy.utility@1.0.0",
    "artifact": null,
    "algorithm": "algorithm.deterministic-baseline@1.0.0"
  },
  "recommendation_fragment": {
      "rank": 1,
      "package_id": "pkg_opaque_01",
      "line_items": [
        {"role": "body", "product_id": "camera_001", "price_usd": "1399.00"},
        {"role": "primary_lens", "product_id": "lens_014", "price_usd": "699.00"},
        {"role": "storage", "product_id": "media_003", "price_usd": "49.00"}
      ],
      "total_price_usd": "2147.00",
      "total_weight_g": 1240,
      "utility": "78.421000",
      "confidence": {"evidence": "reviewed", "sensitivity": "not_evaluated"},
      "strengths": ["portable_complete_system"],
      "limitations": ["limited_telephoto_reach"],
      "claim_ids": ["claim_001", "claim_002"]
  }
}
```

This fragment explains field shape only. A real `Completed` payload must contain ranks 1, 2, and 3
with unique package IDs and fully populated line items, score components, evidence, claims,
tradeoffs, and freshness; section 6.6 states the three-result completeness example.

### 6.5 Terminal result union

```text
RecommendationResult =
  Completed(exactly three complete systems)
  | NeedsInformation(allowlisted missing structured fields)
  | NeedsConfirmation(suggestions/conflicts)
  | Unsupported(reason and supported alternatives)
  | InsufficientCandidates(internal reason; allowlisted public reason)
  | LowSupportAbstention(evidence and next action)
  | ReviewRequired(closed reason; no partial authority)
  | Failed(public category; retryable flag; redacted evidence)
```

The public JSON discriminator is exactly `status`, with values `completed`, `needs_information`,
`needs_confirmation`, `unsupported`, `insufficient_candidates`, `low_support_abstention`,
`review_required`, or `failed`. Internal class names are the corresponding PascalCase value plus
`Result` (for example, `NeedsConfirmationResult`); API and browser schemas are generated from this
owner rather than restating the union.

Every path settles browser state and persists only its approved bounded projection.

### 6.6 Worked authority examples

These examples are synthetic design evidence, not current catalog output.

**Hard-gate dominance.** Package `pkg_A` has provisional utility `0.920000` but costs `$2,620.00`
against a `$2,500.00` hard budget, so it is excluded before ranking. Eligible `pkg_B` with utility
`0.757500` may rank; no weight, model, critic, or explanation can restore `pkg_A`.

**Score reconstruction.** For dimensions in canonical order `(use, portability, autofocus,
low_light, stabilization, video, value, upgrade)`, effective weights
`(0.20, 0.15, 0.15, 0.10, 0.10, 0.10, 0.15, 0.05)` and normalized features
`(0.90, 0.80, 0.70, 0.60, 0.80, 0.70, 0.75, 0.60)` produce contributions
`(0.1800, 0.1200, 0.1050, 0.0600, 0.0800, 0.0700, 0.1125, 0.0300)`. Their exact sum is
`0.757500`, displayed as `75.750000`; confidence is not added to it.

**Three-result completeness shape.** A completed synthetic fixture contains all detail fields from
section 6.4 for each row, not merely these summary columns:

| Rank | Package | Ordered line roles | Exact total | Utility |
|---:|---|---|---:|---:|
| 1 | `pkg_opaque_01` | body, primary_lens, storage | `$2,147.00` | `75.750000` |
| 2 | `pkg_opaque_02` | body, primary_lens, required_adapter, storage | `$2,312.00` | `73.125000` |
| 3 | `pkg_opaque_03` | body, primary_lens, storage | `$2,425.00` | `70.875000` |

The Phase 1 acceptance fixture must serialize all three unique rows with reconstructible line-item
price/weight, eight contributions, claims, freshness, and evidence; the summary above is not a
substitute for that future executable fixture.

**Agent proposal guard.** An intake proposal with the current authority digest, suggestible field
`stabilization_priority`, allowed value `5`, and evidence ID `user_text_01` is accepted only as a
suggestion and returns `NeedsConfirmation`. A proposal targeting `budget`, inventing a product fact,
or carrying a stale digest is rejected; the existing form and recommendation authority are
unchanged.

**Field lineage.** `camera_001.body_weight_g=658` traces to exact product identity `camera_001`,
field-evidence record `evidence_017`, source-manifest entry `source_004`, reviewed source class,
retrieval time, unit `g`, and catalog-snapshot digest. The feature projector cites
`evidence_017`; the portability contribution cites the feature receipt; the explanation claim cites
both. ID membership without the exact field/value binding is insufficient.

**Non-success transport.** A capacity breach returns no candidates:

```json
{
  "schema_version": "schema.recommendation-response@1.0.0",
  "status": "review_required",
  "correlation_id": "rec_7Wm2K9Qp",
  "reason": "capacity_exceeded",
  "retryable": false,
  "recommendations": []
}
```

## 7. Recommendation and learned authority

Deterministic services own catalog readiness, hard exclusion, compatibility, package content, total
price/weight, feature projection, baseline-policy validation, score reconstruction, tie-breaking,
rank, invariant checks, and public claim validation.

Phase 1 uses an explicit versioned deterministic baseline policy. Phase 2 may activate an offline
Bradley–Terry artifact containing global base weights; at request time deterministic code applies
confirmed-profile salience, fuses weights, computes contributions/scores, and ranks. No Agent or
provider is invoked for that learned-policy path. Exact equations, optimizer, synthetic grouped
data, artifact schema, sensitivity, abstention, evaluation, and advanced R0–R9 roadmap live only in
[`Algorithm_Plan.md`](Algorithm_Plan.md).

The Phase 2 `PreferenceModelAgent` is separate. It may propose a bounded, uncertainty-bearing
residual over the already authoritative candidate features only after real attributable evidence,
an approved trust region, and baseline/slice evaluation exist. Deterministic fusion accepts or
rejects it and falls back to the base policy. Do not relabel the Phase 2 base-weight artifact as an Agent
execution or let a residual edit packages, facts, prices, gates, or rank directly.

## 8. Data, provenance, and local persistence

SQLite is the Phase 1 transactional adapter and runtime catalog read projection. Versioned
curated/source/fixture/rejected files are the reviewable acquisition authority; immutable learned
artifacts are files under `artifacts/`. An explicit importer validates one exact source/curated
manifest and atomically materializes its digest-bound SQLite projection. Runtime recommendation
reads that projection, never an ad hoc mixture of files and rows. Migrations and imports are ordered,
repeatable, and tested against a fresh and an upgraded disposable database.

Canonical fields are numeric or Boolean when possible and carry explicit units. Width, height, and
depth are separate numeric fields. Waterproof capability and tested depth are separate. Unknown is
typed absence. Every admitted material field binds exact identity, source, source class, retrieval
time, confidence, and review state.

Acquisition validates source policy, rights/license decision, identity, schema, unit/range, duplicates,
field lineage, and offer clocks before one atomic publication. Search snippets are discovery only.
Respect terms, robots policy, rate limits, and access controls; never bypass retailer protections or
invent missing data.

SQLite access crosses catalog-, audit-, and idempotency-owned ports. Domain code receives snapshots,
not sessions. Concurrent retries for one idempotency key publish one result; reuse with different
validated input fails closed. Runtime state and durable state have separate allowlisted schemas.
The Phase 1 local retention policy is explicit in `LANGGRAPH_DESIGN.md`: one-hour nonterminal/review
recovery, 24-hour terminal/idempotency state, 30-day payload-free audit receipts, bounded history,
startup/hourly purge, and local operator deletion. These are fixture decisions disclosed to the
user, not a production privacy approval.

## 9. Feedback, memory, and adaptation

Phase 1 collects no durable user-specific feedback. The UI may explain future feedback but cannot
enable it through a request flag. Optional demonstration data is synthetic, ephemeral, and visibly
labeled.

Phase 2 designs and proves feedback/attribution with synthetic, expert, or separately governed
offline evidence. Durable in-product collection begins only after the applicable Phase 3 identity,
consent, purpose, retention/deletion, access, and tenant controls pass. The designed explicit signals
are acceptance/rejection of an intake suggestion, selection of one package or `none`, bounded
explanation helpfulness, and closed reason codes. Do not infer satisfaction from absence, clicks,
dwell, completion, or sentiment.

Each event binds one exact exposure and target decision, action probabilities, result/artifact/
procedure digests, opportunity/missingness, latency/cost, consent, and hard-validity outcome. Offline
adaptation, grouped/temporal evaluation, uncertainty, immutable draft, and human promotion follow
[`Algorithm_Plan.md`](Algorithm_Plan.md). Semantic fine-tuning follows
[`Fine_Tuning_Plan.md`](Fine_Tuning_Plan.md).

Memory remains separated:

- **working:** immutable typed state for one workflow;
- **episodic:** append-only, payload-free decision/outcome/audit evidence;
- **semantic:** versioned catalog facts and provenance; and
- **procedural:** immutable schema, policy, algorithm, artifact, prompt, tool, and orchestration versions.

Raw optional context, provider exchange, credentials, cookies, authorization headers, exceptions, and
chain-of-thought are never durable memory.

## 10. API and web experience

### 10.1 Same-origin API

- `GET /health` — bounded process liveness only;
- `GET /ready` — required SQLite/catalog/baseline-policy compatibility; optional Agent/artifact
  absence is reported as disabled/degraded and does not fail readiness unless configuration marks
  that exact capability required;
- `GET /api/v1/catalog/cameras` — typed filter/sort/pagination over the browse projection;
- `GET /api/v1/catalog/cameras/{id}` — evidence-rich product detail;
- `GET /api/v1/recommender/status` — policy/artifact lineage, fixture/non-production status, and
  capability availability;
- `POST /api/v1/recommendations` — one strict request to one terminal result;
- `GET /` — static application shell from the same process;
- `GET /assets/{approved_path}` — fingerprinted static assets under one exact allowlisted root.

No catch-all forwarding exists. The browser never receives an internal origin, credential, database
path, or provider alias. Mutation has bounded body, idempotency, total deadline, and exact response
schema.

### 10.2 Browser journey

1. Explain data scope, local/non-production status, and what a complete system means.
2. Let the user search/filter the catalog and inspect provenance-rich detail.
3. Collect the structured questionnaire with inline deterministic validation.
4. Show any interpretation suggestion for explicit confirmation; never overwrite input.
5. Settle loading within a bounded deadline.
6. Display exactly three complete systems or one specific non-completed state.
7. Support keyboard navigation, visible focus, semantic headings/tables, reduced motion, responsive
   layout, and readable evidence/tradeoff disclosure.
8. Show the active algorithm/artifact and Agent/model involvement without exposing internals.

### 10.3 Observable Phase 1 acceptance

Automated acceptance through the actual application proves:

- catalog search/detail contains populated typed facts and provenance;
- one completed request per supported journey;
- a priority change affects a relevant deterministic salience/result;
- budget and mount hard gates remove an otherwise favorable package;
- insufficient and low-support cases settle cleanly;
- the same case has identical package IDs, totals, contributions, order, and versions through domain,
  API, and browser;
- no browser request leaves `127.0.0.1:8000`;
- duplicate/conflicting idempotency behavior;
- actual keyboard journey and accessibility checks for materially distinct states; and
- Docker starts ready, serves the journey, shuts down the exact process, and leaves no orphan.

Browser tests must not intercept the success response at API, orchestration, recommendation, or
SQLite boundaries.

## 11. Security, privacy, and operational boundary

Phase 1 is loopback-only and not publicly releasable. Apply strict inputs, bounded collections/text,
safe parsing, redacted errors, least privilege, exact static/API routes, secure headers, SSRF/CORS
controls, timeouts, resource limits, secret/dependency scanning, locked dependencies, a read-only
non-root container filesystem where practicable, and no committed credentials.

The local server accepts only the configured `127.0.0.1:8000` and `localhost:8000` Host values and
same-origin `http` origins, rejects foreign/malformed Host before routing to prevent DNS rebinding,
emits no credentialed wildcard CORS, and requires exact `application/json` plus the 32 KiB body bound
for mutations. Automated negatives prove a foreign site cannot mutate localhost state. Deployment
replaces this allowlist through validated configuration; it never disables Host/Origin checks.

Do not collect names, email, addresses, payment data, or precise location. Logs use opaque IDs and
low-cardinality enums and exclude user/provider content. The production-shaped container includes
serving dependencies only.

Authentication and tenant authorization wait for approved provider, principal/tenant/role model,
session/token lifecycle, recovery, consent, audit access, retention/deletion, residency, abuse
control, and incident response. Until then, prohibit public bind, durable personal feedback, resume,
review, promotion, and administration mutations.

## 12. Reliability, testing, and delivery evidence

Every request terminates as success, review, or bounded failure. Define total, phase, adapter, and
response-body deadlines; finite idempotent retries; one narrative repair maximum; cancellation; and
exact process shutdown. Distinguish validation, dependency, timeout, cancellation, conflict,
capacity, review, and internal failures.

Tests mirror ownership:

- unit tests for pure gates, package arithmetic, projection, fusion, scoring, validation, state, and
  numerical boundaries;
- contract tests for schemas, versions/digests, extra fields, prohibited Agent authority, and Agent
  proposal validation;
- integration tests with real disposable SQLite, files, HTTP app, artifact loader, and fake gateway;
- acceptance tests through CLI/API/browser without success interception; and
- security tests for unsafe input/origin, redaction, secrets, dependency issues, idempotency conflict,
  and later authorization negatives.

Use fakes at project-owned ports and mocks only at genuine external boundaries. Inject clocks, IDs,
randomness, policy, artifacts, and network outcomes. Default tests make no retailer or paid provider
call. A change runs focused, affected unit/contract, boundary integration, static/security, then one
non-nested cumulative suite. Slow checks receive a measured cadence rather than deletion.

## 13. Delivery phases and acceptance gates

### Phase 0 — Design

Deliver:

- product journeys, terminal outcomes, source/readiness policy, and human decision register;
- schema and contract designs for request, fact, offer, product, package, Agent proposal, artifact,
  terminal result, and persistence;
- component ports, dependency rules, threat model, deadlines, validation strategy, and persistence
  projection;
- imported-data inventory, source-policy review plan, migration strategy, and explicit nonclaims;
- repository, test, command, container, and evidence designs without implying they exist; and
- the FastAPI + static web + SQLite + local-files container/runtime decision.

Exit when the seven root documents reconcile, every high-risk decision has an owner/disposition,
the five critic lenses are recorded, imported data is explicitly unaccepted, and the owner approves
or requests changes. Phase 0 creates no application, tests, command, or runtime acceptance claim.

### Phase 1 — Local product

Deliver:

- curated browse and recommendation-ready catalog with exact provenance/current offers;
- catalog explorer/detail and accessible questionnaire;
- deterministic eligibility, compatibility, package, feature, score, rank, claims, and formatter;
- explicit deterministic baseline policy served through deterministic salience/fusion;
- deterministic local implementations of intake, tradeoff critic, and explanation contracts;
- SQLite migrations, idempotency/audit, CLI/API/browser parity;
- one serving-only Docker image and concise start/stop/runbook; and
- full local acceptance for three journeys and negative/failure paths.

Exit only when a fresh checkout builds, starts on `http://127.0.0.1:8000`, serves observable complete
advice, passes cumulative local checks, terminates cleanly, and states its fixture/non-production
limits. This is the MVP.

### Phase 2 — Learned and agentic product

Deliver in evidence order:

- expert or consented grouped preference data and a production-candidate base-weight artifact;
- uncertainty/calibration, abstention, baseline/slice evaluation, and immutable promotion workflow;
- attributable feedback schema and approved offline adaptation;
- optional `PreferenceModelAgent` residual with deterministic trust-region fusion;
- optional live `IntakeInterpretationAgent`, `TradeoffCriticAgent`, and `ExplanationAgent` behind a
  provider-neutral gateway and deterministic router;
- evaluated model/no-model and prompt baselines;
- qualified SFT, then DPO, and only conditionally grader-qualified RFT; and
- advanced listwise/slate/elicitation/causal/bandit/critic/router research only after each prior gate.

Algorithm sequence and falsification are canonical in
[`Algorithm_Plan.md`](Algorithm_Plan.md); fine-tuning sequence is canonical in
[`Fine_Tuning_Plan.md`](Fine_Tuning_Plan.md). Exit is per capability: no capability is enabled merely
because another Phase 2 experiment passed.

Phase 2 permits offline governed evidence, simulation, and no-effect local/shadow execution only.
Durable in-product feedback, user-facing randomized slate/route exposure, or canary traffic begins
no earlier than Phase 3 and only after its identity, consent, privacy, incident, and harm controls
pass. A local owner testing a fixed candidate is not evidence authorizing live experimentation.

### Phase 3 — Hardening

Deliver only after explicit owner decisions:

- authentication, subject/tenant/role authorization, consent, privacy lifecycle, and abuse controls;
- production source rights and camera-SME policy approval;
- SLOs, capacity/load evidence, bounded telemetry/export, alerting, incident response, backup/
  recovery, and rollback drills;
- hardened container, image/dependency scanning, secret management, network policy, and audit access;
- shadow/canary promotion with sequential guardrails and automatic known-good rollback; and
- release packet with residual risk and human authorization.

Exit requires tested positive/negative authorization, privacy deletion/retention boundaries,
failure/load/security evidence, restoration proof, and human release approval. Local mechanical
acceptance alone is not production acceptance.

### Phase 4 — Portability

Preserve domain/contracts and introduce platform/entrypoint adapters rather than forks. Each target
must declare how it supplies container or compatible runtime, persistent SQLite replacement or
bounded volume, immutable artifacts, secrets, identity, ingress/TLS, logs/metrics, backups, residency,
egress, cost controls, and rollback.

- **Azure:** validate Azure Container Apps or approved container runtime plus managed identity and
  approved durable storage/database adapter.
- **AWS:** validate App Runner/ECS or approved container runtime plus IAM and approved durable
  storage/database adapter.
- **Google Cloud:** validate Cloud Run or approved container runtime plus service identity and
  approved durable storage/database adapter.
- **Cloudflare:** evaluate the current Worker-fronted Containers runtime or an edge/web entrypoint;
  replace ephemeral local disk with managed persistence and prove image architecture, routing,
  placement, deadline, lifecycle, and recovery conformance.
- **Vercel:** evaluate the current Python/FastAPI Function or OCI container-image Function; replace
  stateless local storage and prove port, function-limit, scale-to-zero, shutdown, networking,
  routing, and recovery conformance.

Exit requires the same contract, security, migration, failure, acceptance, and rollback suites for
each claimed target. A provider logo or successful deploy is not portability evidence. No target may
make a provider model mandatory or weaken `no_model` behavior.

## 14. Major risks, decisions, and mitigations

| Risk or unresolved decision | Default disposition | Evidence needed to change it |
|---|---|---|
| Sparse recommendation-ready catalog | fail affected candidates closed; keep browse separate | exact facts/offers/compatibility with rights and review |
| Synthetic preferences | visible fixture-only artifact; no production claim | grouped expert/consented evidence and sealed baseline evaluation |
| Learned rank instability | grouped sensitivity and typed abstention | registered support/calibration thresholds and slice evidence |
| Optional context ambiguity | ignore for rank; local suggestion requires confirmation | reviewed schema/labels and validated Agent proposal |
| Used market | unsupported/review | approved sources, volatility, condition, and offer policy |
| Durable feedback | disabled | identity, consent, purpose, retention/deletion, attribution |
| Live providers/fine-tuning | disabled | privacy/residency/cost/incident policy and qualified evaluation |
| Public release | prohibited | Phase 3 security, operations, risk acceptance, release approval |
| Cloud claims | none in MVP | Phase 4 target-specific parity evidence |

## 15. Definition of product completion

The Phase 1 local product is complete only when a fresh checkout can:

1. build one documented Docker image with locked serving dependencies;
2. initialize/migrate a disposable SQLite database and validate curated files/artifacts;
3. start Uvicorn on container `0.0.0.0:8000`, publish only host `127.0.0.1:8000`, and report bounded readiness;
4. search and inspect a populated evidence-rich catalog in the browser;
5. complete all three journeys with exactly three eligible, reconstructible systems;
6. reproduce package IDs, line items, totals, scores, order, versions, and terminal disposition
   across domain, API, and browser;
7. prove hard exclusions, strict contracts, idempotency, timeouts, abstention, and redaction;
8. run accessibility, security, integration, and non-intercepted vertical acceptance;
9. shut down the exact process/container without orphan or partial publication; and
10. state unresolved product, evidence, statistical, security, and release limits truthfully.

Phase 2, 3, and 4 completion is additive and separately approved. A later capability cannot rewrite
the evidence or nonclaims of an earlier phase.
