# LangGraph Design — Camera Advisor

## 1. Decision and scope

The canonical MVP is a local modular monolith:

- one FastAPI process serves static HTML/CSS/JavaScript and same-origin JSON APIs;
- one LangGraph recommendation graph owns request execution;
- SQLite stores checkpoints, audit receipts, and local application state;
- reviewed catalog authority and immutable learned artifacts are local versioned files; an explicit
  importer materializes one digest-bound SQLite runtime catalog projection;
- Uvicorn listens on `0.0.0.0:8000` inside one Docker container while Docker publishes only host
  `127.0.0.1:8000`; and
- the default runtime is deterministic and makes no model or network call.

Next.js, PostgreSQL, Redis, a vector database, a message broker, microservices, and cloud services are
not MVP dependencies. The ports defined here permit later replacement without changing product
contracts.

This document specifies the online graph, the separate offline learning/evaluation graph, their
authority boundaries, and the evidence required before either can be called complete.

### 1.1 Why LangGraph, and where not to use it

The online recommendation has conditional clarification, bounded review suspension, deterministic
fan-out/join, one repair edge, cancellation, and durable transition recovery. LangGraph is selected
to make those edges inspectable and testable while retaining project-owned state and persistence
contracts. It is not authority and may not dictate domain schemas or storage.

The initial offline trainer is a deterministic CLI pipeline; the “offline graph” in this document is
its dependency DAG, not a requirement to import LangGraph. Adopt LangGraph there only if measured
restartable fan-out or resumable human approval needs justify it under the same artifact contract.
If the online implementation cannot preserve the single `RunStorePort` transaction or adds hidden
framework state, replace it with a smaller explicit state machine without changing public contracts.

## 2. Product and graph invariants

The online graph returns exactly three complete, eligible camera systems or a typed non-success
outcome. It never returns a partial ranking as success.

1. Catalog facts, eligibility, compatibility, package contents, prices, scoring, and final rank are
   deterministic authority.
2. Only `IntakeInterpretationAgent`, `PreferenceModelAgent`, `TradeoffCriticAgent`, and
   `ExplanationAgent` are valid optional Agent names.
3. The initial learned camera policy is not a `PreferenceModelAgent` call. It is an immutable
   offline-trained Bradley–Terry artifact loaded by deterministic
   `LearnedPreferencePolicyService`.
4. Every Agent returns a bounded proposal. A deterministic Service validates it before state commit.
5. The orchestrator alone sequences, retries, checkpoints, interrupts, resumes, and terminates.
6. No Agent, Tool, or Service calls a peer or receives graph, persistence, or provider objects.
7. Raw optional context and provider payloads are ephemeral and excluded from checkpoints.
8. Every loop, retry, fan-out, wait, and repair is bounded.
9. Missing policy, artifact, model, or optional Agent means deterministic fallback, not startup
   failure.
10. Public-release, durable user feedback, and public review/resume remain disabled until
    authentication, tenancy, privacy, and retention policy are approved and implemented.

## 3. Delivery phases

| Phase | Outcome | Explicit non-goals |
|---|---|---|
| Phase 0 — Design | Typed contracts, graph topology, repository boundaries, catalog schema, acceptance fixtures, and decisions are reviewable before implementation | No framework scaffolding presented as product progress |
| Phase 1 — Local product | One container serves a usable deterministic questionnaire, catalog, and three-system recommendation on loopback with SQLite/files and browser acceptance | No live models, durable feedback, learned ranking, auth, or cloud |
| Phase 2 — Learned and agentic product | Offline Bradley–Terry training/evaluation, deterministic learned-policy loading, optional semantic Agents behind fakes/gateway ports, explicit feedback fixtures, and fine-tuning readiness | No online learning, autonomous promotion, or causal claims from synthetic data |
| Phase 3 — Hardening | Approved auth/privacy controls, durable feedback lifecycle, provider-effect journaling, security testing, observability, recovery, load evidence, and release gates | No architecture rewrite merely to appear distributed |
| Phase 4 — Portability | Replace local adapters behind existing ports, package deployment profiles, and prove equivalent contracts on each selected Azure, AWS, Google Cloud, Cloudflare, or Vercel target | No platform chosen without workload fit, cost, privacy, operations, portability, and exit criteria |

Each phase must leave the preceding phase runnable. Optional capabilities fail closed and do not
prevent the deterministic local product from starting.

## 4. Canonical repository shape

```text
src/camera_advisor/
  contracts/          # identifiers, versions, clocks, result unions
  catalog/            # product facts, provenance, readiness, repositories
  recommendation/     # deterministic product rules, tools, and services
  agents/             # only the four optional semantic Agent implementations
  orchestration/      # state, projections, nodes, graph, checkpoint boundary
  learning/           # offline datasets, Bradley–Terry training, evaluation, artifacts
  platform/           # SQLite, files, HTTP/provider, telemetry adapters
  api/                # FastAPI routes, dependency wiring, composition root
  web/                # static HTML, CSS, JavaScript, icons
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

Production dependencies point inward. `catalog`, `recommendation`, `agents`, `orchestration`, and
`learning` do not import FastAPI, SQLite implementations, Docker, or provider SDKs. `platform`
implements inward-facing ports. `api` is the only online composition root.

## 5. Deployment topology

```mermaid
flowchart LR
    B[Browser on localhost:8000] -->|same origin| F[FastAPI]
    F -->|/, /assets/*| W[Static HTML/CSS/JS]
    F -->|/api/v1/*| A[API handlers]
    A --> G[Online LangGraph]
    G --> C[Catalog and recommendation services]
    G --> Q[(SQLite)]
    C --> D[(Reviewed local data files)]
    C --> R[(Immutable artifact files)]
    G -. optional, disabled by default .-> M[Provider-neutral model gateway]
```

Phase 1 will run one Uvicorn worker. SQLite will use explicit transactions, foreign keys, WAL mode,
and a bounded busy timeout. Multi-worker or multi-container serving requires a later persistence
decision; it is not enabled by pointing two processes at the same local file.

Planned Phase 1 interface (currently unavailable):

```bash
docker build -t camera-advisor:local .
docker run --rm -p 127.0.0.1:8000:8000 camera-advisor:local
```

The image will contain the application, static site, reviewed catalog snapshot, and no learned
artifact in Phase 1; a Phase 2 serving image may add one approved fixture/candidate
artifact. Writable database/checkpoint paths are explicit and may be mounted to a bounded local
directory. The process runs as a non-root user and handles `SIGTERM` gracefully.

## 6. Typed online state

Use a strict, versioned model as the graph state contract. A `TypedDict` may adapt it to LangGraph,
but validation occurs on entry to and exit from every node.

```python
class RunStatus(StrEnum):
    RECEIVED = "received"
    AWAITING_CONFIRMATION = "awaiting_confirmation"
    BUILDING_CANDIDATES = "building_candidates"
    RANKING = "ranking"
    CRITIQUING = "critiquing"
    EXPLAINING = "explaining"
    AWAITING_REVIEW = "awaiting_review"
    COMPLETED = "completed"
    FAILED = "failed"


class OnlineStage(StrEnum):
    VALIDATE_REQUEST = "validate_request"
    INTERPRET_CONTEXT = "interpret_context"
    VALIDATE_INTAKE_PROPOSAL = "validate_intake_proposal"
    CONFIRM_INTAKE = "confirm_intake"
    LOAD_CATALOG = "load_catalog"
    EVALUATE_READINESS = "evaluate_readiness"
    APPLY_ELIGIBILITY = "apply_eligibility"
    BUILD_CANDIDATE = "build_candidate"
    JOIN_CANDIDATES = "join_candidates"
    PROJECT_FEATURES = "project_features"
    LOAD_LEARNED_POLICY = "load_learned_policy"
    SCORE_AND_RANK = "score_and_rank"
    VALIDATE_INVARIANTS = "validate_invariants"
    PROPOSE_TRADEOFFS = "propose_tradeoffs"
    VALIDATE_TRADEOFFS = "validate_tradeoffs"
    PROPOSE_EXPLANATION = "propose_explanation"
    DETERMINISTIC_EXPLANATION = "deterministic_explanation"
    VALIDATE_EXPLANATION = "validate_explanation"
    FORMAT_RESPONSE = "format_response"
    HUMAN_REVIEW = "human_review"
    TERMINATE = "terminate"


class RecommendationState(BaseModel):
    schema_version: Literal["schema.recommendation-state@1.0.0"]
    run_id: RunId
    request_id: RequestId
    correlation_id: CorrelationId
    status: RunStatus
    stage: OnlineStage  # exact internal node cursor; Phase alone is intentionally coarse
    received_at: UtcTimestamp
    deadline: UtcTimestamp

    # Ephemeral inbound envelope. It is required only at VALIDATE_REQUEST and is then cleared.
    # `additional_context` and the raw request are excluded by the checkpoint projector.
    request: RecommendationRequest | None = Field(default=None, exclude=True)
    validated_structured_form: StructuredPreferenceForm | None = None
    confirmed_profile: PreferenceProfile | None = None
    intake_proposal: IntakeProposal | None = None

    catalog_snapshot: CatalogSnapshotRef | None = None
    eligible_bodies: tuple[BodyRef, ...] = ()
    candidate_work: tuple[CandidateWorkResult, ...] = ()
    candidate_features: tuple[CandidateFeatureVector, ...] = ()
    preference_policy: PreferencePolicyReceipt | None = None
    ranked_candidates: tuple[RankedCandidate, ...] = ()
    deterministic_findings: tuple[Finding, ...] = ()
    critic_proposal: TradeoffCritiqueProposal | None = None
    accepted_findings: tuple[Finding, ...] = ()
    explanation_plan: ExplanationPlan | None = None
    recommendations: tuple[RankedRecommendation, ...] = ()

    authority: AuthorityDigests
    procedure_versions: ProcedureVersions
    agent_decisions: tuple[AgentDecisionReceipt, ...] = ()
    tool_receipts: tuple[ToolReceipt, ...] = ()
    explanation_repairs: Literal[0, 1] = 0
    review: ReviewRequest | None = None
    error: RedactedFailure | None = None
    terminal: TerminalResult | None = None
```

Collections are immutable tuples. Fan-out reducers accept keyed values, reject duplicate keys, and
sort by opaque candidate ID before hashing or committing. Nodes never mutate a state object in
place; they return one typed proposed update.

### 6.1 Terminal union

```python
TerminalResult = Annotated[
    CompletedResult
    | NeedsInformationResult
    | NeedsConfirmationResult
    | UnsupportedResult
    | InsufficientCandidatesResult
    | LowSupportAbstentionResult
    | ReviewRequiredResult
    | FailedResult,
    Field(discriminator="status"),
]
```

- `CompletedResult` contains exactly three fully explained systems and authority evidence.
- `NeedsInformationResult` contains only allowlisted missing structured fields.
- `NeedsConfirmationResult` contains bounded typed suggestions and an exact proposal digest.
- `UnsupportedResult` names a closed unsupported capability and supported alternatives.
- `InsufficientCandidatesResult` exposes an allowlisted reason without returning partial rank.
- `LowSupportAbstentionResult` binds the support evidence and safe next action.
- `ReviewRequiredResult` contains an opaque review ID and allowlisted reason codes, never internal
  data or an unauthenticated public resume capability.
- `FailedResult` contains a stable public code, correlation ID, and retryability.

`AWAITING_REVIEW` may be persisted as a bounded local checkpoint. `NeedsConfirmation` ends the
current run: the browser applies the user's explicit choices to a new complete structured request
and starts a new run. Phase 1 exposes no resume mutation based on possession of a run identifier.

## 7. Phase contracts and node classification

One node invokes one owner through one typed request/result contract. A node adapter may validate,
invoke, and propose a state update; it may not add business logic.

| Node | Owner kind | Request → result | State authority produced |
|---|---|---|---|
| `validate_request` | deterministic Service | `RawRecommendationRequest → ValidatedRequest | NeedsInformation | Failure` | Request digest and bounded profile fields |
| `interpret_context` | optional `IntakeInterpretationAgent` | `IntakeInterpretationRequest → IntakeProposal | AgentFailure` | Proposal only; no confirmed preference |
| `validate_intake_proposal` | deterministic Service | `ValidatedRequest + IntakeProposal → NeedsConfirmation | NoSuggestions | Review` | Validated bounded suggestions or a terminal confirmation result |
| `confirm_intake` | deterministic Service | `ValidatedRequest → ConfirmedProfile | Failure` | Profile digest from already explicit structured fields |
| `load_catalog` | deterministic Service | `CatalogSnapshotRequest → CatalogSnapshotRef | Failure` | Exact catalog/schema/source-manifest digest |
| `evaluate_readiness` | deterministic Service | `CatalogSnapshotRef + ReadinessPolicy → ReadinessProjection` | Recommendation-admitted product IDs |
| `apply_eligibility` | deterministic Tool | `ConfirmedProfile + ReadinessProjection → EligibleBodies | Review` | Hard-exclusion evidence |
| `build_candidate` | deterministic `CandidateAssemblyService` fan-out | `CandidateWorkRequest → CandidateWorkResult | Rejection` | Finite policy-owned lens/accessory enumeration, compatibility findings, package and line-item authority |
| `join_candidates` | deterministic Service | keyed candidate results → ordered candidates or review | Candidate-set digest |
| `project_features` | deterministic Tool fan-out | `FeatureProjectionRequest → CandidateFeatureVector | Rejection` | Eight-dimensional evidence-bound feature vectors |
| `load_learned_policy` | deterministic `LearnedPreferencePolicyService` | `PolicyLoadRequest → PreferencePolicyReceipt` | Baseline or validated Bradley–Terry artifact coefficients |
| `score_and_rank` | deterministic Service | profile, packages, features, policy → `RankingResult | Review` | Scores, rank 1–3, tie-break evidence |
| `validate_invariants` | deterministic Service | `RankingResult → DeterministicCriticResult` | Blocking/warning findings; cannot repair |
| `propose_tradeoffs` | optional `TradeoffCriticAgent` | `TradeoffCritiqueRequest → TradeoffCritiqueProposal | AgentFailure` | Additional proposal only |
| `validate_tradeoffs` | deterministic Service | deterministic findings + proposal + authority index → accepted findings/review | Closed evidence-bound finding union |
| `propose_explanation` | optional `ExplanationAgent` | `ExplanationRequest → ExplanationPlan | AgentFailure` | Narrative proposal only |
| `deterministic_explanation` | deterministic Service | accepted candidates/findings/templates → `ExplanationPlan` | Closed fallback plan with no new facts |
| `validate_explanation` | deterministic Tool | plan + claims + evidence index → accepted claims/reject | Claim authority and repair/review decision |
| `format_response` | deterministic Service | exact accepted state → `CompletedResult | Failure` | Public response digest |
| `human_review` | human interrupt | `ReviewRequest → interrupt` | No product mutation; future authenticated decision only |
| `terminate` | orchestrator | terminal state → terminal state | Completion validation only |

`PreferenceModelAgent` is a reserved Phase 2 extension point, disabled in the initial learned path.
If evaluated later, it must return a proposal compatible with the same deterministic preference
guard. It never replaces `LearnedPreferencePolicyService`, scoring, or ranking authority.

### 7.1 Essential Agent contracts

```python
class IntakeInterpretationRequest(BaseModel):
    schema_version: Literal["schema.intake-interpretation@1.0.0"]
    structured_form: StructuredPreferenceForm
    additional_context: BoundedUntrustedText
    suggestible_fields: tuple[PreferenceField, ...]
    authority_digest: Sha256Digest


class IntakeProposal(BaseModel):
    authority_digest: Sha256Digest
    suggestions: tuple[TypedPreferenceSuggestion, ...]
    conflicts: tuple[PreferenceConflict, ...]


class TradeoffCritiqueRequest(BaseModel):
    schema_version: Literal["schema.tradeoff-critique@1.0.0"]
    profile: PreferenceProfile
    ranked_candidates: tuple[RankedCandidate, RankedCandidate, RankedCandidate]
    allowed_targets: tuple[FindingTarget, ...]
    candidate_evidence: tuple[CandidateEvidenceIndex, ...]
    authority_digest: Sha256Digest


class TradeoffCritiqueProposal(BaseModel):
    authority_digest: Sha256Digest
    findings: tuple[FindingProposal, ...]


class ExplanationRequest(BaseModel):
    schema_version: Literal["schema.explanation-plan@1.0.0"]
    candidates: tuple[RankedCandidate, RankedCandidate, RankedCandidate]
    accepted_findings: tuple[Finding, ...]
    allowed_templates: tuple[TemplateDescriptor, ...]
    evidence_index: tuple[CandidateEvidenceIndex, ...]
    authority_digest: Sha256Digest
    attempt: Literal[0, 1]


class ExplanationPlan(BaseModel):
    authority_digest: Sha256Digest
    selections: tuple[NarrativeSelection, ...]
```

Agent schemas contain no free-form fact fields. Provider-native payloads are parsed at the gateway
boundary and never enter graph state.

## 8. Authority and digest chain

Canonical digests use UTF-8 JSON with sorted object keys, compact separators, explicit UTC strings,
and canonical decimal strings. Binary floating-point values are prohibited in product authority.
Each digest includes its schema and policy versions.

```text
request_authority
  = H(validated structured request, request schema)

profile_authority
  = H(request_authority, confirmed fields, intake policy)

catalog_authority
  = H(catalog version, source manifest, readiness policy, evaluation clock)

candidate_authority
  = H(profile_authority, catalog_authority, eligibility, compatibility,
      packages, line items, offers, feature evidence)

preference_policy_authority
  = H(baseline policy, optional artifact manifest and coefficients)

ranking_authority
  = H(candidate_authority, preference_policy_authority, scoring algorithm,
      scores, explicit tie breakers, ranks)

critique_authority
  = H(ranking_authority, deterministic findings, accepted model findings)

explanation_authority
  = H(critique_authority, narrative plan, claim bindings, claim-validator version)

response_authority
  = H(explanation_authority, transport schema, formatted response)
```

An Agent result is usable only when its request, phase, attempt, input schema, output schema,
procedure versions, and authority digest match the pending graph state. Reuse across requests,
candidates, attempts, catalog versions, or artifacts fails closed.

The response includes public policy/catalog/algorithm versions and evidence references, not internal
checkpoint IDs, provider payloads, or secret-bearing configuration.

## 9. Learned preference policy

Phase 1 always uses the explicit deterministic baseline derived from confirmed user priorities.
Phase 2 may load a reviewed local artifact.

The first algorithm is a regularized contextual Bradley–Terry pairwise preference model that learns
one global base-weight vector. For confirmed context `c`, chosen package `i`, rejected package `j`,
and unconstrained learned parameters `alpha`:

```text
b = softmax(alpha)
s_d(c) = deterministic positive bounded request salience
w_d(c, alpha) = b_d * s_d(c) / sum_k(b_k * s_k(c))
U(c, i; alpha) = sum_d(w_d(c, alpha) * f_d(c, i))
P(i > j | c) = sigmoid((U(c, i; alpha) - U(c, j; alpha)) / temperature)
```

Training minimizes group-normalized pairwise negative log likelihood plus versioned L2
regularization using the same salience and feature functions used by serving. At serving time,
deterministic code performs the displayed fusion and utility calculation above.

The artifact does not learn a per-request or per-candidate residual in the first implementation.
Feature order, transformations, salience policy, seed, iterations, tolerance, split, training code,
regularization, and baseline are versioned. A later residual model is a separate evaluated
hypothesis behind the `PreferenceModelAgent` proposal guard.

`LearnedPreferencePolicyService` is deterministic. It:

1. loads only a configured immutable artifact path;
2. validates manifest, digest, schema, feature order, context support, expiry, activation state, and
   baseline compatibility;
3. returns either validated coefficients or an explicit baseline fallback receipt; and
4. performs no training, provider call, repository lookup, or state mutation.

The scorer computes final utility from validated coefficients and authoritative features. The
artifact cannot change eligibility, packages, facts, compatibility, price, or feature values.
Missing, draft, corrupt, stale, unsupported, or uncertain artifacts fall back to baseline.

## 10. Online graph topology

```mermaid
flowchart TD
    S([START]) --> V[validate_request]
    V -->|invalid| F[typed failure / needs information]
    V -->|context + interpreter enabled| I[IntakeInterpretationAgent]
    V -->|no interpretation| CM[confirm/merge structured intake]
    I --> IV[validate intake proposal]
    IV -->|suggestions| HC[NeedsConfirmation terminal]
    IV -->|none or fallback| CM
    CM --> LC[load catalog]
    LC --> RD[evaluate readiness]
    RD --> EL[apply eligibility]
    EL -->|no viable bodies| HR{{human review interrupt}}
    EL --> BF{{parallel build_candidate}}
    BF --> JC[join candidates]
    JC -->|insufficient| HR
    JC --> PF{{parallel project_features}}
    PF --> LP[LearnedPreferencePolicyService]
    LP --> SR[score and rank]
    SR --> DI[deterministic invariant validation]
    DI -->|blocker| HR
    DI -->|critic enabled| TC[TradeoffCriticAgent]
    DI -->|no critic| VT[validate tradeoffs]
    TC --> VT
    VT -->|review| HR
    VT -->|explanation enabled| EX[ExplanationAgent]
    VT -->|no model| DE[deterministic explanation plan]
    EX --> CV[claim validation]
    DE --> CV
    CV -->|valid| FR[format response]
    CV -->|invalid model plan and repair=0| EX
    CV -->|invalid deterministic plan or after repair| HR
    FR --> T([TERMINAL])
    HC --> T
    HR --> T
    F --> T
```

### 10.1 Conditional edges

| Source | Condition | Destination |
|---|---|---|
| `validate_request` | strict invalid or missing required fields | typed failure / needs information |
| `validate_request` | bounded context present and interpreter enabled | `interpret_context` |
| `validate_request` | otherwise | `confirm_intake` with original structured form |
| intake validator | accepted suggestions exist | `NeedsConfirmation`; a new confirmed request starts a new run |
| intake validator | no suggestions, Agent unavailable, or safe fallback | `confirm_intake` |
| eligibility/join/ranking/invariant/tradeoff validator | named hard blocker | review interrupt |
| deterministic invariant validator | optional critic route approved | `propose_tradeoffs` |
| tradeoff validator | optional explanation route approved | `propose_explanation` |
| tradeoff validator | no model or provider unavailable | deterministic explanation planner |
| claim validator | rejected model narrative and repair count is zero | one explanation repair |
| claim validator | rejected deterministic plan, second model rejection, or authority mismatch | review interrupt |
| formatter | complete validated terminal union | terminate |

Model routing is a deterministic policy decision. A model-disabled or unavailable route uses its
named deterministic fallback; a malformed authority-bearing proposal routes to review when fallback
would conceal a safety issue.

## 11. Parallel fan-out and deterministic joins

Parallelism is an optimization, never a source of authority.

1. After eligibility, `build_candidate` fans out by body with a configured maximum concurrency.
   Each branch receives one immutable `CandidateWorkRequest`; `CandidateAssemblyService`
   deterministically enumerates that body's bounded role combinations and returns one keyed result
   containing an ordered package tuple or typed rejection.
2. Feature projection may fan out over accepted packages. Each branch derives exactly eight
   evidence-bound dimensions.
3. File/source acquisition belongs to a separate offline ingestion command and never fans out from
   a user request.
4. Initial critic and explanation calls cover all three candidates in one request to preserve
   comparative coherence and one global repair budget. Per-candidate model fan-out is a future
   evaluated optimization, not the default.

Use LangGraph `Send` or an equivalent project wrapper only with a bounded input tuple. A reducer:

- rejects duplicate or unknown candidate IDs;
- accepts no partial branch mutation;
- orders results by candidate ID before digesting;
- records every rejection reason; and
- applies one join deadline to the entire fan-out, cancelling unfinished tasks on expiry.

Fan-out width is a configuration policy with a tested minimum and maximum. It is not supplied by a
request or model.

`PLAN.md` owns the initial `policy.package@1.0.0` roles, deterministic offer selection, enumeration,
and `policy.runtime-limits@1.0.0` envelope. `CandidateAssemblyService` owns those private pure rules and
returns one candidate-work result per body. It never calls another graph node. If bodies,
role-compatible components, package seeds, or joined results exceed a bound, the graph returns
`ReviewRequired(reason=capacity_exceeded)` with no partial ranking; it never silently truncates a
pre-score universe. Fan-out concurrency limits scheduling only and cannot alter membership or order.

## 12. Checkpoints, interrupts, and persistence

The project owns an explicit persisted projection. Do not serialize `RecommendationState` wholesale.

```python
class PersistedRecommendationState(BaseModel):
    schema_version: Literal["schema.persisted-state@1.0.0"]
    run_id: RunId
    request_id: RequestId
    correlation_id: CorrelationId
    received_at: UtcTimestamp
    deadline: UtcTimestamp
    status: RunStatus
    stage: OnlineStage
    validated_structured_form: StructuredPreferenceForm | None
    confirmed_profile: PreferenceProfile | None
    intake_proposal: IntakeProposal | None
    catalog_snapshot: CatalogSnapshotRef | None
    eligible_bodies: tuple[BodyRef, ...]
    candidate_work: tuple[CandidateWorkResult, ...]
    candidate_features: tuple[CandidateFeatureVector, ...]
    preference_policy: PreferencePolicyReceipt | None
    ranked_candidates: tuple[RankedCandidate, ...]
    deterministic_findings: tuple[Finding, ...]
    critic_proposal: TradeoffCritiqueProposal | None
    accepted_findings: tuple[Finding, ...]
    explanation_plan: ExplanationPlan | None
    recommendations: tuple[RankedRecommendation, ...]
    authority: AuthorityDigests
    procedure_versions: ProcedureVersions
    decision_receipts: tuple[RedactedDecisionReceipt, ...]
    repair_count: Literal[0, 1]
    pending_interrupt: ReviewInterrupt | None
    review: ReviewRequest | None
    redacted_error: RedactedFailure | None
    terminal: TerminalResult | None
```

The projection structurally excludes raw `additional_context`, raw request bodies, provider input or
output, prompts, credentials, cookies, authorization headers, chain-of-thought, unrestricted source
content, and raw exceptions. Adding a persisted field requires a retention and privacy decision plus
projection/restore tests.

SQLite stores:

- one current checkpoint plus append-only checkpoint history per run;
- payload-free phase decision/result receipts;
- idempotency-key to validated-request-digest binding; and
- interrupt metadata and expiry.

State update, audit receipt, and checkpoint version commit in one transaction. After
`validate_request`, the saver clears `request`; the checkpointable fields above are sufficient for
every later `OnlineStage`. Restore receives an internal opaque run ID, loads the checkpoint, creates
`RecommendationState(request=None, ...)`, validates that the saved stage does not require raw input,
and compares every current procedure/catalog/schema/artifact expectation supplied by composition.
Checkpoint contents cannot authorize their own versions. There is no Phase 1 public restore route.

The orchestration context owns one port for that transaction:

```python
class RunStorePort(Protocol):
    async def load_latest(self, run_id: RunId) -> PersistedRecommendationState | NotFound: ...

    async def commit_transition(
        self,
        *,
        run_id: RunId,
        expected_version: CheckpointVersion,
        state: PersistedRecommendationState,
        receipt: RedactedDecisionReceipt,
        idempotency: IdempotencyBinding,
    ) -> CommittedTransition: ...

    async def purge_expired(self, now: UtcTimestamp) -> PurgeCounts: ...
    async def delete_run(self, run_id: RunId) -> DeletionReceipt: ...
```

The operation uses compare-and-swap checkpoint versioning plus unique idempotency/request-digest
constraints. Its SQLite adapter is also the LangGraph saver. Phase 4 managed stores must pass this
same concurrency, atomicity, crash, and conflict contract.

### 12.1 Local retention and deletion

`policy.local-retention@1.0.0` is an explicit Phase 1 policy for a mounted SQLite database:

- nonterminal internal crash-recovery checkpoints expire after one hour;
- terminal state and idempotency/result bindings expire after 24 hours;
- review checkpoints expire after one hour because no Phase 1 review-resume route exists;
- payload-free audit receipts, including linkable opaque identifiers, expire after 30 days; and
- checkpoint history retains at most 64 versions within the applicable TTL.

Expiry is based on an injected UTC clock, enforced at startup and by one bounded hourly task, and
deletes state/history/idempotency in one transaction without touching catalog authority. A local
operator CLI may call `delete_run` to remove a run and its idempotency/result closure immediately;
it leaves only a count-only deletion receipt until the audit TTL. The UI discloses the local
retention policy. Boundary tests cover one instant before/at/after every TTL, terminal purge,
idempotency expiry, mounted/unmounted databases, repeated deletion, process restart, and absence of
raw context/provider content in deleted or retained rows. Phase 3 replaces this fixture policy only
through an approved privacy/identity design.

### 12.2 Confirmation boundary

Phase 1 does not resume a run after an intake proposal. It returns `NeedsConfirmation` with bounded
suggestions, conflicts, and a proposal digest. The browser lets the user explicitly edit or accept
values and submits a new complete structured request under a new run and idempotency key. The old
run cannot be resumed or mutated. This keeps raw context out of durable state and avoids treating
possession of an opaque run ID as authorization. A future authenticated resume workflow is a
separate Phase 3 design with subject/tenant binding, expiry, retention, and negative tests.

### 12.3 Review interrupt

Review is fail-closed. The MVP returns `ReviewRequiredResult` and preserves a bounded checkpoint, but
exposes no public review-decision endpoint. A future operator or user resume requires authenticated
authorization, role policy, audit access, expiry, and negative cross-tenant tests.

## 13. Retry, repair, and deadline policy

The orchestrator computes one monotonic absolute request deadline. A node receives the lesser of its
configured budget and remaining request time.

| Operation | Attempts | Policy |
|---|---:|---|
| Pure deterministic Service/Tool | 1 | A defect or validation failure is not retried |
| SQLite transaction busy before commit | 2 maximum | One bounded backoff; conflicting idempotency never retries |
| Local file read | 1 | Missing/corrupt catalog or artifact returns typed failure/fallback |
| Model router | 1 | Router policy is deterministic; failure selects no-model/review |
| Provider gateway | 1 primary + at most 1 approved fallback | Only when total budget remains; ambiguous effects require verified idempotency or review |
| Explanation narrative repair | 1 repair for the entire request | Same authority/input digests; repair changes narrative only |
| Human confirmation | no resume in Phase 1 | Return `NeedsConfirmation`; an explicit new request restarts the graph |
| Human review | no automatic retry | Requires future authorized decision |

Suggested Phase 1 local budgets are configuration defaults, not production SLOs: 10 seconds for the
whole HTTP exchange, 500 milliseconds for SQLite/file boundaries, and 2 seconds per optional Agent.
Tests inject shorter clocks. Browser timeout covers connection, body read, JSON decode, schema
validation, and settled UI state.

Cancellation propagates from HTTP disconnect/deadline through LangGraph to fan-out tasks and
provider ports. Startup and shutdown terminate the exact server process; no background task may keep
the container alive.

## 14. Composition

State contains data, never dependencies. The FastAPI composition root constructs one immutable
dependency bundle and passes specific ports to node factories.

```python
@dataclass(frozen=True)
class OnlineDependencies:
    request_validator: RequestValidationService
    intake_agent: IntakeInterpretationPort | None
    intake_validator: IntakeProposalValidator
    intake_merger: ConfirmedIntakeService
    catalog: CatalogSnapshotPort
    readiness: CatalogReadinessService
    eligibility: EligibilityTool
    candidate_assembler: CandidateAssemblyService
    feature_projector: FeatureProjectionTool
    learned_policy: LearnedPreferencePolicyService
    scorer_ranker: ScoringRankingService
    invariant_validator: InvariantValidationService
    critic_agent: TradeoffCriticPort | None
    critic_validator: TradeoffProposalValidator
    explanation_agent: ExplanationPort | None
    deterministic_explainer: DeterministicExplanationPlanner
    claim_validator: ClaimValidationTool
    formatter: ResponseFormatter
    run_store: RunStorePort
    clock: Clock
    limits: RuntimeLimits


def build_online_graph(deps: OnlineDependencies) -> CompiledStateGraph:
    graph = StateGraph(RecommendationState)
    graph.add_node("validate_request", node(deps.request_validator))
    graph.add_node("interpret_context", agent_node(deps.intake_agent, deps.limits))
    graph.add_node("confirm_intake", confirmation_node(deps.intake_merger))
    # Add each remaining owner once; conditional edges follow section 10.1.
    return graph.compile(checkpointer=ProjectSqliteSaver(deps.run_store))
```

`node(...)` performs exactly four actions: validate its projection, invoke one port, validate the
result union, and return one proposed update plus a payload-free receipt. The project-owned
`ProjectSqliteSaver` is the sole durable-write owner. For each accepted transition it validates the
exact `OnlineStage` edge, coarse run status, authority continuity, persistence projection, and
terminal completeness, then writes the checkpoint and matching audit receipt in one SQLite
transaction. Nodes, API handlers, and a second checkpointer never write either record.

No node reads environment variables. Configuration is parsed once at startup, rejects unknown or
unsafe values, and is injected. A missing optional Agent or artifact composes the no-model/baseline
implementation explicitly.

## 15. Executable graph pseudocode

```python
async def run_recommendation(command: Start) -> TerminalResult:
    initial = initialize_new_run(command)
    config = graph_config(thread_id=initial.run_id)
    try:
        async with total_deadline(initial.deadline):
            async for committed in online_graph.astream(
                initial,
                config=config,
                stream_mode="values",
            ):
                state = RecommendationState.model_validate(committed)
                # The graph's declared edges use state.stage, not the coarse state.status.
                if state.terminal is not None:
                    return validate_terminal(state)
    except TotalDeadlineExceeded:
        return await persist_typed_timeout_once(initial.run_id, config)
    except asyncio.CancelledError:
        await cancel_inflight_and_record_once(initial.run_id, config)
        raise
    return await persist_unreachable_graph_failure_once(initial.run_id, config)
```

`ProjectSqliteSaver` is invoked by the compiled graph for accepted transitions; the functions above
do not create a second checkpoint path. The pseudocode is the executable semantic contract against
which graph tests are written.

## 16. Separate offline training and evaluation graph

The offline graph is a CLI/background workflow. It does not import FastAPI handlers, execute inside
a recommendation request, or mutate serving configuration.

```mermaid
flowchart TD
    O([START]) --> LS[load declared event/fixture sources]
    LS --> VR[validate rights, consent, retention, schemas]
    VR --> JA[join exact decision/outcome/feedback attribution]
    JA --> DD[deduplicate and freeze group-temporal split]
    DD --> BT[train Bradley-Terry candidate]
    BT --> EV[evaluate candidate vs baseline]
    EV -->|insufficient / regression / unsafe| RE[write rejection evidence only]
    EV -->|passes fixture thresholds| CA[compile immutable draft artifact]
    CA --> AS[atomic artifact + report store]
    AS --> P([END: draft, never promoted])
    DD -. optional fine-tuning dataset branch .-> FT[validate SFT readiness manifest]
    FT --> FM[write dataset manifest only]
```

### 16.1 Offline state

```python
class OfflineLearningState(BaseModel):
    schema_version: Literal["schema.offline-learning-state@1.0.0"]
    run_id: OfflineRunId
    source_manifest: SourceManifest
    joined_example_refs: tuple[ExampleRef, ...] = ()
    rejected_counts: GovernanceCounts
    split_manifest: SplitManifest | None = None
    baseline_artifact: BaselinePolicyRef
    candidate: BradleyTerryCandidate | None = None
    evaluation: PreferenceEvaluationReport | None = None
    draft_artifact: PreferenceArtifactManifest | None = None
    disposition: Literal["running", "rejected", "draft_written", "failed"]
```

Raw user text is not a training feature. Feedback is explicit and target-attributed. Missing feedback
remains missing. Privacy-ineligible rows are excluded and counted. Hard-invalid outcomes remain in a
separate safety evaluation rather than contributing positive utility.

The split is frozen before fitting, grouped by approved user/session proxy, and temporally ordered.
Validation selects hyperparameters and thresholds. Test labels are sealed until final evaluation.
The report compares baseline and candidate using pairwise log loss, top-choice accuracy, NDCG@3 or
ranking regret, hard-invalid rate, slice support, and cluster-bootstrap intervals.

The graph writes at most one immutable `draft` artifact plus one evaluation report in an atomic
directory rename. It cannot write the active-artifact pointer. Promotion is a separate human-owned
control action with exact artifact/evidence digests and rollback.

### 16.2 Fine-tuning boundary

Phase 2 may prepare a provider-neutral supervised fine-tuning manifest for validated intake JSON or
grounded explanation-plan selection. It may not fine-tune camera facts, compatibility, prices, or
rank. Submission to OpenAI or another provider is a separate optional adapter requiring approved
data rights, redaction, consent/deletion, base-model snapshot, cost, residency, safety suite, and
rollback policy.

Default tests stop at the manifest. A real job never runs in the online graph or default suite. A
fine-tuned model remains a draft model artifact until it beats the base/no-model path on untouched
evaluation and receives explicit promotion.

## 17. Node-by-node test contract

| Node | Required unit/contract proof | Required negative/failure proof |
|---|---|---|
| `validate_request` | Strict valid request yields canonical digest | Extra fields, unsafe text, lossy money, missing required values fail |
| `interpret_context` | Two valid fixture proposals create two distinct suggestions | Existing form overwrite, unknown field/value, wrong digest, raw-text persistence rejected |
| `validate_intake_proposal` | Bounded suggestions yield exact `NeedsConfirmation` | Overwrite, unknown field/value, support mismatch, or wrong digest fails closed |
| `confirm_intake` | Explicit structured fields normalize to one profile digest | Missing/contradictory fields, unsafe context dependency, or silent overwrite fails closed |
| `load_catalog` | Exact file/version/manifest loads | Missing, changed, malformed, or path-escape input fails |
| `evaluate_readiness` | Reviewed records enter correct journey projection | Unknown/stale/incomplete/source-unapproved facts are quarantined |
| `apply_eligibility` | Budget/availability/condition exclusions match oracle | No hard exclusion can be offset by later utility |
| `build_candidate` | Compatible body/lens/accessories produce reconstructible totals | Incompatible, expired, unavailable, used, or missing line-item evidence rejects candidate |
| `join_candidates` | Parallel completion order yields byte-identical ordered digest | Duplicate, unknown, partial, timed-out branch cannot commit |
| `project_features` | All eight dimensions bind derivation/evidence/confidence | Unknown, non-finite, missing dimension, or wrong candidate digest rejects |
| `load_learned_policy` | Valid fixture artifact returns exact coefficients | Draft/corrupt/stale/unsupported/out-of-trust artifact falls back to baseline |
| `score_and_rank` | Known fixture reconstructs contributions and ranks 1–3 | Fewer than three, invalid weights, duplicate packages, implicit tie-break fail |
| `validate_invariants` | Independent oracle accepts valid authority | Mutated price/package/score/rank/evidence creates blocker, never repair |
| `propose_tradeoffs` | Valid proposal adds a visible supported concern | Unknown code/target/support, suppression, fact patch, wrong digest rejected |
| `validate_tradeoffs` | Deterministic and accepted findings union stably | Agent failure cannot erase deterministic findings or authority |
| `propose_explanation` | Distinct valid plans yield distinct allowed prose | Free fact, unsupported claim, unknown template/support, wrong authority rejected |
| `deterministic_explanation` | Closed templates render from exact accepted evidence | Missing template/evidence or renderer defect routes to typed failure/review, never model repair |
| `validate_explanation` | Renderer and independent oracle agree exactly | First model-plan rejection repairs once; deterministic-plan rejection or second model rejection routes review; facts/ranks unchanged |
| `format_response` | Exact terminal result has three systems and public evidence | Partial state, hidden sort/round/repair, internal identifiers, unsafe error fail |
| `human_review` | Blocker produces one bounded interrupt/checkpoint | No public resume, repeated auto-retry, or data disclosure |
| `terminate` | Every terminal union validates and process returns | Nonterminal success and unreachable phase fail |

## 18. Graph, persistence, and acceptance tests

Beyond node tests, require:

- topology tests proving every node is reachable only through declared conditions and all cycles are
  the single bounded explanation repair;
- static dependency tests proving no peer Agent/Tool call and exactly four allowed Agent names;
- state-projection tests proving forbidden ephemeral fields cannot serialize recursively;
- SQLite transaction, idempotency, concurrent conflict, checkpoint corruption, and internal
  crash-recovery tests; no Phase 1 user confirmation-resume route exists;
- cancellation tests during SQLite, fan-out, optional Agent, and response-body processing;
- a no-model graph test proving zero gateway calls and baseline policy evidence;
- an Agent fixture graph test proving proposals change only allowlisted user-visible fields;
- an artifact test proving one known learned-policy fixture changes rank while packages, prices,
  eligibility, features, and tie-break rules remain unchanged;
- an offline reproducibility test proving identical source/split/policy/code/seed produce identical
  artifact and report digests in two fresh processes;
- a negative offline test proving failure writes no partial artifact and cannot change the active
  artifact reference;
- a real browser acceptance journey through static FastAPI assets, same-origin API, LangGraph,
  SQLite checkpointing, deterministic recommendation, and result rendering without intercepting the
  success response; and
- a Docker acceptance test proving loopback binding, health, visible catalog/recommendation, graceful
  shutdown, and no orphaned process.

Mocks stop at true external boundaries. Project ports use contract-complete fakes. Tests inject
clock, IDs, policies, artifact paths, provider outcomes, and concurrency order.

## 19. API and web behavior

The initial surface is intentionally small:

| Method/path | Purpose |
|---|---|
| `GET /` | Static advisor application |
| `GET /assets/{approved_path}` | Fingerprinted static assets from an exact allowlist/root |
| `GET /health` | Process liveness only |
| `GET /ready` | Required SQLite/catalog/baseline-policy readiness; optional Agent/artifact state is reported but absent capability does not fail readiness unless configured as required |
| `GET /api/v1/catalog/cameras` | Bounded public catalog search/filter/sort projection |
| `GET /api/v1/catalog/cameras/{id}` | Evidence-rich public camera detail |
| `GET /api/v1/recommender/status` | Policy/artifact lineage and capability availability |
| `POST /api/v1/recommendations` | Start a recommendation and return a terminal union |

`PLAN.md` owns this route registry; this table is its orchestration projection and must match it
exactly. There is no catch-all proxy, confirmation/resume mutation, public checkpoint read, review
mutation, feedback mutation, model admin,
artifact promotion, or training route. Static JavaScript validates transport structure and
display-critical semantics before rendering. Every loading state has a complete-exchange deadline
and explicit recovery UI.

The result view identifies baseline versus learned fixture policy, any optional Agent assistance,
catalog/artifact versions, score components, tradeoffs, confidence, and provenance. It never implies
that fixture policies or synthetic evaluation are production-approved.

## 20. Completion criteria

The design is implemented only when:

- the code tree and dependency rules match section 4;
- the one-process FastAPI/SQLite/files container is reproducible and usable on loopback port 8000;
- every node has one strict typed request/result and one owner classification;
- no peer call, hidden service locator, or dependency-bearing state exists;
- state and checkpoint projections reject prohibited data;
- authority digests reconstruct through response formatting;
- fan-out order cannot change results and all work is bounded;
- `NeedsConfirmation` terminates for an explicit new request, while review/internal crash recovery
  follows its distinct fail-closed security rules;
- the deterministic no-model baseline works without optional artifacts or provider credentials;
- the Bradley–Terry artifact is trained only offline and loaded only through the deterministic
  service with baseline fallback;
- optional Agent paths modify only their declared proposal fields and preserve deterministic
  authority;
- the single repair, retry, timeout, cancellation, failure, and termination contracts pass;
- node, graph, SQLite, offline, browser, and Docker tests pass; and
- reports distinguish local fixture evidence from production approval, causal benefit, public
  security, and release readiness.

Azure, AWS, Google Cloud, Cloudflare, and Vercel portability is achieved by replacing `platform`
adapters and deployment packaging behind these contracts, not by changing the graph's product
semantics. A target is supported only after the same API, graph, authority, persistence, security,
browser, and rollback contract passes there; listing a provider is not portability evidence.
