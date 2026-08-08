# AGENTS.md — Camera Advisor Engineering Contract

## 1. Purpose

This repository builds an explainable camera-system advisor and demonstrates a production-shaped
method for AI-assisted software delivery. The product must help a user choose among complete camera
systems, not merely demonstrate agents, models, or infrastructure. Every component must therefore
have a direct product responsibility, a typed boundary, an observable failure mode, and executable
evidence.

This file is the durable implementation contract for human and AI contributors. Generated code has
no presumption of correctness. When a local `AGENTS.md` exists deeper in the tree, it may add stricter
rules for that subtree but may not weaken this contract.

## 2. Product outcome

Given a structured preference profile, optional bounded context, and an authoritative catalog, the
advisor returns exactly three eligible complete systems. Each result includes:

- camera body, compatible lens and required accessories;
- current-new line-item price, total price, and ready-to-use weight;
- deterministic score components, confidence, and policy version;
- strengths, limitations, tradeoffs, and upgrade path;
- fact-level provenance, observation time, freshness, and uncertainty;
- a clear account of any model assistance and any required review.

Initial journeys are travel/family, wildlife/sports, and hybrid/content creation. Hard constraints
such as budget, availability, compatibility, and source readiness are never traded against utility.

### 2.1 Delivery phases

- **Phase 0 — Design:** approve the reconstruction contract before application scaffolding.
- **Phase 1 — Local product:** deliver the deterministic FastAPI/static-web/SQLite/files application
  in one Docker container published only to host loopback. The process listens on container
  `0.0.0.0:8000`; Docker maps it to host `127.0.0.1:8000`.
- **Phase 2 — Learned and agentic product:** add evaluated offline learning, explicit feedback,
  bounded semantic Agents, and fine-tuning readiness without weakening deterministic authority.
- **Phase 3 — Hardening:** add the approved security, privacy, reliability, operability, and release
  controls for an exact candidate.
- **Phase 4 — Portability:** prove provider-specific deployment conformance on the selected Azure,
  AWS, Google Cloud, Cloudflare, and Vercel topologies without forking product semantics.

These names and numbers are canonical. A later-phase design may be prepared early, but it is not
accepted evidence for an earlier gate and cannot be reported as implemented before its tests exist.

## 3. Product-first authority model

Use an agent only when the phase requires model-driven interpretation or learned judgment. Use a
deterministic Tool or Service when code can own the rule. More agents do not make the product more
agentic; they make authority harder to understand.

Only these four production semantic component names may be Agents:

1. `IntakeInterpretationAgent`
2. `PreferenceModelAgent`
3. `TradeoffCriticAgent`
4. `ExplanationAgent`

Do not introduce `PlannerAgent`, `CatalogAgent`, `RecommendationAgent`, a generic `CriticAgent`, or
an agent that merely wraps a repository, formula, validator, formatter, or another agent. A local
deterministic implementation may satisfy an Agent contract for offline development, but evidence
must label it as a deterministic fixture rather than a model execution.

### 3.1 Agent responsibility

| Phase owner | Typed input | Typed output | Permitted effect on advice | Prohibited authority |
|---|---|---|---|---|
| `IntakeInterpretationAgent` | Structured form, bounded optional context, allowed fields, authority digest | Typed suggestions and conflicts with confidence/evidence | Suggest missing or ambiguous preferences for explicit user confirmation | Overwriting a user-owned form value, starting a workflow, persisting raw text |
| `PreferenceModelAgent` | Confirmed profile, authoritative candidate feature vectors, immutable activated model artifact, baseline-policy reference | Per-candidate bounded preference proposals, uncertainty, evidence | Reserved for a later evaluated semantic model path | Eligibility, compatibility, package contents, facts, direct score/rank mutation |
| `TradeoffCriticAgent` | Confirmed profile, ranked candidates, closed finding registry, candidate-scoped evidence index | Evidence-bound finding proposals | Add supported concerns or emphasis visible to the user | Suppressing deterministic findings, repairing authority, changing disposition directly |
| `ExplanationAgent` | Accepted candidates/findings, allowed claims/templates, authority digest | Grounded narrative plan or schema-bound prose proposal | Change explanation wording and emphasis | New facts, unsupported claims, package/score/rank changes |

All Agent outputs are immutable proposals. A deterministic validator must accept or reject each
proposal before it affects state. The validator, not the Agent, owns allowlists, bounds, authority
digests, exact target/support membership, and fallback or review disposition.

### 3.2 Deterministic owners

The following are isolated Tools or Services, never Agents:

- catalog acquisition, admission, readiness, lookup, and provenance;
- intake normalization and user-confirmed suggestion merge;
- eligibility and hard exclusions;
- compatibility and required-accessory resolution;
- complete-package construction and line-item totals;
- feature projection and evidence/confidence derivation;
- utility-policy validation and base-weight/request-salience fusion;
- scoring, tie-breaking, and ranking;
- deterministic invariant and claim validation;
- response formatting and transport validation;
- model-need and routing policy;
- checkpointing, audit, idempotency, and persistence;
- feedback attribution, dataset construction, training, evaluation, and artifact promotion controls.

Identical typed inputs, versions, policies, and clock snapshots must produce identical deterministic
outputs. No LLM call may occur inside a deterministic function.

## 4. Orchestration and isolation

The orchestrator alone owns phase order, state transitions, deadlines, cancellation, retry budgets,
repair budgets, checkpointing, audit events, review routing, and termination.

- Every phase has one versioned request type and one versioned result union.
- An Agent or Tool receives only the state projection needed for one call.
- An Agent or Tool never imports, instantiates, calls, retries, or mutates a peer.
- No phase receives the graph, a service locator, database session, checkpoint port, memory registry,
  provider SDK, or unrestricted repository.
- Dependencies are injected at a composition root. Runtime discovery and hidden globals are
  prohibited.
- A phase returns a proposed update; only the orchestrator validates and commits it.
- Every awaited boundary has an explicit total deadline and cancellation behavior.
- Retry only an idempotent operation with a versioned bounded policy. Ambiguous external effects
  fail closed or route to review.
- Loops, including explanation repair, are finite and tested. One rejected narrative may be repaired
  at most once for the entire request; product authority is never repaired by a model.
- Completion validates the full terminal state. A success label cannot replace missing evidence.

The target flow is:

```text
HTTP/CLI
  -> deterministic request validation
  -> optional IntakeInterpretationAgent
  -> explicit confirmation / deterministic intake merge
  -> catalog readiness + eligibility + compatibility + package services
  -> authoritative feature projection
  -> deterministic LearnedPreferencePolicyService (optional activated artifact)
  -> deterministic utility fusion + scoring + ranking
  -> deterministic invariant validation
  -> optional TradeoffCriticAgent
  -> deterministic critic-proposal validation
  -> optional ExplanationAgent
  -> deterministic claim validation
  -> deterministic formatter
  -> terminal result or bounded review/failure
```

## 5. Recommendation authority

Catalog truth, hard constraints, package composition, totals, and final rank are code-controlled.
Model assistance may influence them only through an explicitly allowed proposal boundary.

The initial learned camera policy is an offline-trained Bradley–Terry artifact loaded by the
deterministic `LearnedPreferencePolicyService`; it is not a per-candidate Agent call. A future
`PreferenceModelAgent` is reserved for a separately evaluated semantic model path and must use the
same proposal guard. Any learned preference proposal reaches camera order only through a
deterministic fusion service that must:

1. validate the exact artifact, feature order, input digest, candidate set, and baseline policy;
2. reject unknown, non-finite, unsupported, stale, or excessive adjustments;
3. enforce an owner-approved trust region and uncertainty threshold;
4. preserve all hard exclusions and recompute scores from evidence;
5. fall back to the baseline when any precondition fails; and
6. emit the baseline, any accepted future residual proposal, fused result, artifact version, and
   reason codes.

A learned artifact never edits catalog data, package contents, compatibility, or line-item prices.
Confidence is reported separately and never boosts utility. Tie-breaking is explicit and stable.

## 6. Data and provenance

The catalog is semantic product memory and the sole authority for product facts. Data must be useful
for deterministic search and comparison without AI.

- Prefer canonical numeric or Boolean fields with explicit units. Store width, height, and depth as
  separate numeric fields; distinguish waterproof capability from tested depth.
- Unknown is neither zero nor false. Preserve typed absence and its reason.
- Bind every admitted field to exact manufacturer/model identity, source, source class, retrieval
  time, unit, confidence, and review state.
- Separate stable specifications from volatile offers. Offers bind seller, condition, availability,
  currency, price, observation time, and expiry.
- Default recommendation authority is current-new inventory. Used inventory requires a separate
  approved source and policy.
- Search results and snippets are discovery aids, not authoritative evidence.
- Respect source terms, robots directives, licenses, rate limits, and access controls. Never bypass
  retailer protections or infer missing facts with a model.
- Quarantine ambiguous identity, conflicting values, stale required evidence, and unreviewed source
  rights. A large catalog is not a substitute for recommendation-ready records.
- Facts, deterministic derivations, expert judgments, learned estimates, and generated language
  remain separately labeled and versioned.

Acquisition is bounded and repeatable. Importers validate schema, ranges, units, duplicate identity,
field lineage, and source policy before one atomic transaction. Failed imports publish nothing.

## 7. Feedback and learning

Feedback exists to improve a named decision, not to manufacture a generic reward.

Supported explicit signals are:

- accept or reject an intake suggestion;
- select one recommended system or `none`;
- rate explanation helpfulness on a bounded scale; and
- choose closed reason codes.

Do not infer a missing rating. Do not treat request completion, clicks, dwell time, or sentiment as
user satisfaction. Sentiment inference is disabled by default; any future use requires separate
consent, uncertainty, bias evaluation, and a non-authoritative role.

Every feedback event binds the exact result digest and the exact phase decision it evaluates. A
request-level rating must not be copied to every Agent. Retain missingness, consent status, action
probabilities, model/no-model choice, immutable procedure versions, latency, cost, and hard-validity
outcomes.

Learning is offline by default:

1. join decision, outcome, and consented feedback through immutable identifiers;
2. remove privacy-ineligible rows while retaining count-only governance evidence;
3. split by user/session group and time before fitting;
4. train component outcomes rather than one opaque reward;
5. compare against the deterministic/no-model baseline on untouched evaluation data;
6. quantify support, uncertainty, missing feedback, slice results, and hard-invalid risk;
7. write an immutable draft artifact and evaluation report atomically; and
8. require a separate human-governed promotion step.

For camera preference learning, begin with an interpretable pairwise Bradley–Terry model that learns
one versioned global base-weight vector over the authoritative score dimensions. Deterministic code
then combines those base weights with the confirmed request's positive bounded salience factors,
renormalizes the result, and performs scoring/ranking. Use fixed seeds and versioned convergence
criteria. Report pairwise log loss, top-choice accuracy, ranking quality/regret, hard-constraint
violations, support, and clustered uncertainty. A context-specific residual or more complex learner
is a later hypothesis and must beat this baseline under the same split and proposal guard.

No request may update serving parameters. Online exploration, bandits, autonomous promotion, and
continual learning are prohibited until separately approved and evaluated.

## 8. Model routing and OpenAI boundary

The default application is local, deterministic, and no-model. Tests use deterministic fakes. A
model-enabled path is optional and must preserve the same phase contracts and fallback behavior.

- Agents call a project-owned provider-neutral gateway; they never instantiate an OpenAI or other
  provider SDK.
- A deterministic router selects from approved aliases or `no_model`. Agents cannot select their own
  model, provider, retry, or fallback.
- Provider input is minimal, bounded, allowlisted, and ephemeral. Persist canonical digests and
  lineage, never prompts, raw provider payloads, chain-of-thought, or credentials.
- Model evidence binds request, phase, decision, attempt, exact model/revision, prompt, input/output
  schemas, tool/safety/decoding policy, gateway version, input/output digests, latency, tokens, cost,
  and upstream authority.
- Server-side aliases hide provider names and credentials from the browser.
- Live calls require explicit provider, privacy/residency, budget, timeout, retention, and incident
  policy. Their absence keeps the capability off.

OpenAI fine-tuning, if selected later, is an offline provider adapter behind the same boundary. It is
appropriate only for validated structured intake extraction or grounded explanation-plan selection,
not for learning camera facts, compatibility, prices, or final rank. Before any job submission,
require an approved data-rights manifest, consent and deletion policy, train/validation/test
separation, redaction evidence, base-model snapshot, method/hyperparameters, budget, safety suite,
baseline comparison, and rollback plan. Supervised fine-tuning is the first candidate method;
preference optimization requires consented paired judgments. LoRA or a provider-managed job is an
implementation choice, not evidence of quality. Tests never require credentials or a paid call.

Fine-tuned models are immutable candidate artifacts. They cannot self-promote, change router policy,
or bypass the same schema, safety, groundedness, and evaluation gates as a base model.

## 9. Memory and persistence

Keep memory classes distinct:

- **Working:** immutable typed state for one orchestration run.
- **Episodic:** append-only, payload-free decision/outcome/audit evidence.
- **Semantic:** versioned catalog facts and provenance.
- **Procedural:** immutable algorithm, policy, prompt, schema, tool, and orchestration versions.

Runtime input and durable state are different schemas. Raw optional context, provider exchanges,
credentials, authorization headers, cookies, raw exceptions, and chain-of-thought are never durable
memory. A persisted-field addition requires an explicit retention and privacy decision.

Database writes are transactional. Idempotency keys bind one validated mutation request. Exact retry
returns the accepted result; conflicting reuse fails closed. Checkpoints bind state and all
procedural versions, and restore rejects mismatch or corruption. User-addressable resume remains
disabled until authenticated subject/tenant binding and retention/deletion policy exist.

## 10. Security, privacy, authentication, and authorization

Apply least privilege, fail-closed validation, bounded inputs, safe parsing, redacted errors,
dependency and secret scanning, SSRF/CORS controls, secure headers, timeouts, and resource limits.

- Never read, print, send, or commit credentials.
- Do not collect names, email, payment data, addresses, or precise location for the local MVP.
- Treat optional context, catalog source content, model output, and feedback as untrusted.
- The canonical MVP serves static HTML/JavaScript and API routes from one FastAPI origin. If a later
  deployment adds a proxy, it must use exact method/path/header allowlists and keep internal origins
  and secrets server-only.
- Reject unknown or malformed `Host` before routing, enforce exact approved `Origin` on mutation,
  prohibit credentialed wildcard CORS, require the declared JSON content type/body limit, and test
  that a foreign origin cannot mutate a loopback service. These controls prevent DNS rebinding and
  cross-site localhost attacks; loopback is not an authentication mechanism.
- Logs and metrics use low-cardinality enums and opaque identifiers. They exclude user/provider
  content.
- Dependency locks and container digests are authoritative. Production images contain serving
  dependencies only and run as a non-root user.

Authentication and multi-tenant authorization are unavailable until an owner approves identity
provider, principal and tenant model, roles, session/token lifecycle, recovery, audit access,
retention/deletion, residency, consent language, abuse controls, and incident response. Until then:

- publish local container ports to host loopback by default while binding the in-container HTTP
  process to `0.0.0.0` on its injected port;
- prohibit public release and durable user-specific feedback;
- expose no feedback, resume, review, promotion, or administration mutation in production
  composition; and
- keep any demonstration-only feedback store ephemeral, separately composed, visibly labeled, and
  impossible to enable through an unvalidated request/header/query flag.

When authorization is implemented, enforce it at transport and repository query boundaries. Test
anonymous, cross-tenant, wrong-role, stale-session, confused-deputy, replay, enumeration, deletion,
and exact retention-boundary cases. Possession of an opaque identifier is never authorization.

## 11. Repository shape and dependency direction

Organize the modular monolith by capability:

```text
src/camera_advisor/
  contracts/          # small versioned cross-context contract kernel
  catalog/            # facts, provenance, readiness, and inward-facing ports
  recommendation/     # deterministic recommendation domain and services
  agents/             # exactly four optional Agent implementations
  orchestration/      # LangGraph state, nodes, transitions, and checkpoint projection
  learning/           # offline training/evaluation and immutable artifact contracts
  platform/           # SQLite, files, provider, telemetry, and security adapters
  api/                # FastAPI routes, dependencies, and composition root
  web/                # static HTML, CSS, and JavaScript served by FastAPI
tests/
  unit/
  integration/
  acceptance/
data/
  curated/
  sources/
  fixtures/
  rejected/
artifacts/             # immutable local model/policy artifacts and manifests
docs/
  architecture/
  decisions/
  runbooks/
  reports/
```

Business contexts own ports; platform implements them; entrypoints wire implementations. Domain
code must not import FastAPI, SQLAlchemy, LangGraph, provider SDKs, or browser code. Model serving
must not import offline training or promotion implementations. Production code must not import test
support. Avoid generic top-level `utils`, `helpers`, `common`, `services`, or compatibility packages;
put behavior with its accountable capability.

Tests mirror production ownership. Generated files, caches, environments, build outputs, runtime
databases, and credentials are not tracked.

## 12. Testing and mocking standard

Every behavior change adds a permanent behavior test or materially strengthens an existing owner.
Prefer the smallest test that can falsify the claim.

### 12.1 Test layers

- **Contract tests:** strict parsing, extra-field rejection, version/digest binding, and forbidden
  authority.
- **Unit tests:** deterministic formulas, validators, state transitions, fallback, negative cases,
  and boundary conditions.
- **Agent tests:** distinct valid proposals cause distinct permitted outcomes; malicious proposals
  cannot change prohibited fields.
- **Integration tests:** real adapters at changed SQL, HTTP, gateway, proxy, checkpoint, and artifact
  boundaries.
- **Vertical tests:** browser or CLI traverses every boundary claimed by the deliverable. A browser
  test must not intercept the success response at the API or orchestration boundary.
- **Security tests:** authorization negatives, payload redaction, injection, unsafe origins,
  idempotency conflict, dependency/secret scans, and bounded failure.

Use fakes for project-owned ports and mocks only at genuine external boundaries. A fake must
implement the same contract, deadlines, errors, and call recording as the real adapter. Do not mock
the function under test, copy the production formula into the assertion, assert only that a mock was
called, or let a fixture precompute the authority the test claims to exercise.

Tests are deterministic: inject clocks, randomness, IDs, policies, artifacts, and network outcomes.
Use disposable databases and process-owned servers. Prohibit live provider and retailer calls in
the default suite. Mark intentionally live tests separately and require explicit authorization.

For each change run, in order:

1. the new or changed focused test;
2. affected unit and contract suites;
3. integration tests for every changed boundary;
4. type, lint, schema, dependency, and security checks; and
5. the complete local regression suite.

An applicable failed, skipped, unavailable, or omitted check means the work is incomplete. Slow
checks should be measured and assigned to the narrowest justified cadence, not deleted or hidden.

## 13. Reliability and observability

Every request reaches success, explicit review, or bounded failure. There are no infinite polls,
unbounded retries, orphaned processes, or permanent loading states.

- Define deadlines at request, phase, adapter, and response-body levels.
- Distinguish validation, dependency, timeout, cancellation, capacity, conflict, and internal errors.
- Return allowlisted public errors while preserving redacted internal reason codes.
- Emit payload-free phase counts, latency/cost distributions, fallback/review/repair rates, artifact
  age, and exact version drift.
- Bound metric names, labels, diagnostic events, and exporter queues.
- A health check proves only its named dependency. It is not recommendation acceptance.
- Startup and shutdown are automated and terminate the exact spawned process, including containers
  and browser servers.

Production SLOs, alerts, exporters, capacity, backup/recovery objectives, and on-call ownership
require explicit approval and tested evidence. Synthetic observability does not establish production
calibration or user benefit.

## 14. Token-efficient engineering

Architecture should minimize the context required for a correct change:

- Start from the product outcome and identify one owning context, one contract, and one acceptance
  test before reading implementation detail.
- Read the nearest architecture/decision owner and public contract before implementation; do not
  load unrelated reports or whole directories by default.
- Keep one public entrypoint per capability and small cohesive modules behind it.
- Prefer typed projections over passing whole state, repositories, or provider payloads.
- Preserve stable interfaces so one Agent, Tool, or adapter can be changed and tested without
  reading peers.
- Generate cross-language schemas and client types from one source; do not maintain duplicate wire
  contracts manually.
- Record a durable decision once in its owning document. Link to it rather than copying mutable
  status across files.
- Keep command output concise and targeted. Use focused tests while iterating, then one non-nested
  cumulative run.
- Split work along typed boundaries that can be reviewed and integrated independently. Parallel
  branches own different files or contracts and converge through an integration owner.
- Refactor oversized modules by responsibility, never by arbitrary line count.

Token reduction is not permission to skip source inspection, tests, provenance, or security. Measure
context and validation cost only after correctness boundaries are explicit.

## 15. Change lifecycle

For every substantial change:

1. Inspect repository state and the owning contracts; preserve unrelated user changes.
2. State the user-visible outcome, invariants, affected boundaries, and acceptance tests.
3. Make the smallest coherent change behind one typed interface.
4. Add the permanent test and, when practical, observe it fail for the missing behavior.
5. Implement with bounded failure, cancellation, redaction, and fallback.
6. Run focused, affected integration, static/security, then cumulative checks.
7. Review code and tests for tautology, hidden coupling, unsafe effects, missing negatives, data
   leakage, false claims, and unbounded work.
8. Update the owning architecture, decision, schema, runbook, or user documentation only when its
   durable contract changed.
9. Review the exact diff and repository status. Commit only the validated checkpoint. Push, deploy,
   promote, collect real feedback, or call a live provider only when explicitly authorized.

Do not delete or weaken a valid test to accommodate new behavior. Do not silently broaden scope,
source rights, data collection, external cost, public exposure, or release authority.

## 16. Definition of Done

A change is done only when all applicable statements are true:

- The user-visible outcome and nonclaims are explicit.
- Exactly one context owns the behavior and its versioned typed input/output contract.
- Agent/Tool classification follows this file; no peer call or hidden dependency was introduced.
- Deterministic and model authority remain separate and reconstructible.
- Data fields, provenance, clocks, units, and unknown values are validated.
- Focused, negative, failure, integration, and observable vertical tests pass as appropriate.
- Model/provider tests pass offline with fakes; live effects were neither required nor implied.
- Security, privacy, authentication, authorization, retention, and release state are accurately
  represented and fail closed where unapproved.
- Feedback is explicit, consent-bound, target-attributed, and absent rather than inferred when
  missing.
- Learned artifacts are reproducible, evaluated against baseline, immutable, non-self-promoting,
  and safely reversible.
- Errors, retries, loops, processes, and resource usage are bounded.
- Documentation and generated contracts match implementation without duplicated mutable truth.
- The exact diff contains no secrets, caches, unrelated rewrites, or unreviewed generated artifacts.
- All applicable local checks pass from a clean, reproducible environment.

Human approval remains required for source rights, camera-expert judgments, utility/trust-region
policy, feedback purpose and consent, identity/tenant design, privacy/retention/residency, provider
and cost policy, production SLOs, learned-artifact promotion, residual risk, and release. An AI
reviewer or critic can prepare evidence; it cannot grant those approvals.
