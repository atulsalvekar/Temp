# Camera Agent Advisor — Algorithm and Statistical Plan

## 1. Purpose and authority

This document owns the mathematical, statistical, data, evaluation, and promotion design for camera
preference learning. `PLAN.md` owns the product and system; `Fine_Tuning_Plan.md` owns semantic-model
fine-tuning; `AGENTS.md` owns permanent engineering controls.

The first learned vertical is deliberately small: offline contextual Bradley–Terry training learns
one global vector of base feature weights. Serving loads its immutable artifact and uses deterministic
request salience, fusion, scoring, and ranking. It does not call a model at request time.

A future `PreferenceModelAgent` is a different capability. It may propose bounded contextual
residuals only after Phase 2 has attributable evidence, uncertainty estimates, and an approved trust
region. The offline base-weight artifact and future online residual proposal must never share an
ambiguous interface or artifact type.

## 2. Invariants

1. Eligibility, availability, compatibility, package construction, price, and weight are hard
   deterministic gates upstream of learning.
2. Unknown required evidence excludes or routes the affected candidate to review; it is never zero.
3. Learned utility cannot restore an excluded package or modify a fact, component, or total.
4. Confidence and uncertainty never increase utility.
5. Training is offline. Serving neither fits nor promotes an artifact.
6. Every feature, coefficient, salience value, contribution, score, and rank is reconstructible.
7. Dataset rows remain grouped by persona, subject, or session through split, bootstrap, and
   uncertainty estimation.
8. Synthetic labels prove software behavior only; they do not establish camera expertise, user
   preference, causal uplift, calibration in a user population, or production readiness.

## 3. Typed algorithm boundary

### 3.1 Inputs

The feature projector consumes one `EligiblePackageSnapshot` and one confirmed preference profile:

```text
EligiblePackageSnapshot
  package_id: opaque stable ID
  body/component identities and roles
  exact current-new line items
  exact total USD price and ready-to-use weight
  typed authoritative facts with field-source bindings
  compatibility, readiness, offer, and catalog versions
  captured evaluation clock

ConfirmedPreferenceProfile
  primary and optional secondary journey
  total package budget
  photo/video emphasis
  portability/autofocus/low-light/stabilization priorities
  owned mount/system constraints
  upgrade horizon
  profile and policy versions
```

The projector rejects a mismatch between the package snapshot, catalog/offer versions, evaluation
clock, and policy. It never opens a repository or fetches facts.

### 3.2 Outputs

```text
FeatureVector
  package_id
  dimensions in canonical order
  normalized Decimal value for each dimension
  typed derivation and exact field-source IDs
  evidence confidence, separately reported
  feature-policy and authority digests

BaseWeightArtifact
  canonical dimension order and exact positive Decimal weights
  trainer, objective, optimizer, dataset, split, and policy lineage
  convergence and evaluation evidence
  bootstrap/sensitivity evidence and abstention thresholds
  immutable digest and fixture/production disposition

ScoredPackage
  base weight, request salience, effective weight, contribution by dimension
  total utility, sensitivity disposition, algorithm/artifact versions
```

## 4. Hard-gate dominance

For request `x` and catalog snapshot `C`, deterministic services construct eligible complete-package
set `E(x,C)`. A package enters only when all applicable checks pass:

- exact identity and admitted field-level provenance;
- active lifecycle and complete journey-critical fact families;
- current, new, in-stock, non-expired offer for every required line item;
- native or explicitly approved body/lens/accessory compatibility;
- complete body, lens, power, storage, and journey-required audio package;
- exact total within budget;
- required capability and primary/secondary journey rules;
- owned-mount/system rules; and
- current-new inventory policy.

Learning receives only `E(x,C)`. Its input type contains no excluded package and its output type has
no admission field. Tests must prove that an arbitrarily favorable feature vector cannot restore a
hard-invalid package.

## 5. Versioned feature projection

### 5.1 Normalization

`FeatureProjectionPolicy` owns canonical order, inputs and units, bounds, targets, ceilings,
categorical mappings, mix weights, required provenance, unknown behavior, and compatible schema/
catalog versions.

For a higher-is-better fact `v`:

```text
H(v; floor,target) = 100 * clip((v-floor)/(target-floor), 0, 1)
```

For a lower-is-better fact `v`:

```text
L(v; target,ceiling) = 100 * clip((ceiling-v)/(ceiling-target), 0, 1)
```

Authority arithmetic uses bounded Decimal values. A composite retains component values, mix
weights, field-source IDs, and policy version. A missing required component makes the feature
unknown; no mean, zero, or proxy default is inserted.

### 5.2 Initial feature vector

| Dimension | Typed inputs | Fixture derivation intent |
|---|---|---|
| Use-case fit | journey; lens roles; focal range; crop | primary journey dominates; secondary fit is bounded |
| Portability | complete-package weight; body dimensions | continuous lower-is-better transforms |
| Autofocus | qualified full-resolution continuous-AF burst; AF fact state | burst is an explicit proxy, not a lab benchmark |
| Low light | native ISO; lens maximum aperture | log ISO and lower-is-better aperture under fixed mix |
| Stabilization | body IBIS; lens optical stabilization | closed body+lens/body/lens/none mapping |
| Video | resolution; frame rate; crop; bit depth/codec; AF; audio | bounded components; missing qualifier fails closed |
| Value | exact package total; confirmed budget | budget headroom after eligibility already passed |
| Upgrade path | reviewed lens breadth; coverage; mount reuse | current catalog-relative breadth, not future speculation |

Thresholds and mix weights are data, not hidden constants. Validate variance and unique-value counts
by journey. A constant or clipped dimension is unidentifiable and cannot be claimed as learned.

## 6. Initial contextual Bradley–Terry vertical

### 6.1 Deterministic context salience

The artifact learns global base weights. A separate versioned deterministic policy changes their
salience from the structured request.

Let unconstrained learned parameters be `alpha`. Base weights are:

```text
b_d = exp(alpha_d) / sum_k exp(alpha_k)
```

Thus `b_d > 0` and `sum_d b_d = 1`. The initial salience policy is:

```text
s_use_case(x) = 1
s_priority(x) = 0.25 + 0.75 * (priority - 1) / 4
s_video(x)    = 0.25 + 0.75 * video_percent / 100
s_value(x)    = 1
s_upgrade(x)  = 0.25 + 0.75 * (horizon_years - 1) / 9
```

The priority mapping applies independently to portability, autofocus, low light, and stabilization.
These are fixture judgments and require review before production claims. Effective request weights:

```text
w_d(x,alpha) = b_d * s_d(x) / sum_k b_k * s_k(x)
```

Package utility for normalized feature `f_d(x,p)`:

```text
U(x,p;alpha) = sum_d w_d(x,alpha) * f_d(x,p)
```

Displayed contribution is exactly `w_d*f_d`; contributions must reconstruct the displayed total.

### 6.2 Pairwise probability and objective

For grouped context `x_g` and reviewed preference `p+` over `p-`:

```text
P(p+ > p- | x_g) = sigmoid((U(x_g,p+) - U(x_g,p-)) / temperature)
```

A complete ranking expands into all consistent pairs, but each group has equal objective weight:

```text
J(alpha) = (1/G) * sum_g [
  (1/|Pairs_g|) * sum_(p+,p-) softplus(
    -(U(x_g,p+) - U(x_g,p-)) / temperature
  )
] + (lambda/2) * ||alpha||^2
```

Center `alpha` after every update so `sum(alpha)=0`; this removes softmax shift
non-identifiability. `temperature`, regularization, and optimizer configuration are artifact-bound.

### 6.3 Deterministic optimizer

Use a pure-Python full-batch optimizer to keep the first vertical inspectable and serving free from
scientific dependencies:

1. initialize centered `alpha=0`;
2. evaluate stable softplus/sigmoid and the analytical gradient;
3. take a deterministic gradient step with finite Armijo backtracking;
4. recenter `alpha`;
5. require both gradient-norm and relative-loss convergence; and
6. publish no artifact on non-finite values, exhausted line search, or maximum iterations.

Point training has no random seed. Group bootstrap uses a recorded seed. At artifact compilation,
quantize once; the largest weight absorbs the final Decimal remainder so stored weights sum exactly
to `1.000000`.

### 6.4 Synthetic grouped persona fixture

The planned Phase 2 fixture will contain 18–24 independently identified persona groups balanced
across the three journeys. Each record binds:

- structured context;
- exact catalog, offer, feature-policy, and eligible-set digests;
- a complete permutation of eligible package identities;
- closed rationale codes tied to feature dimensions;
- group and partition identity;
- `source=reviewed_synthetic_fixture`;
- `camera_expert_approved=false`; and
- `production_evidence=false`.

Cover central/extreme priorities, photo/video emphasis, budgets, secondary journeys, upgrade
horizons, and owned/no-owned mount. The trainer must not generate labels from its own scoring rule.
Group duplicate and near-duplicate context/eligible-set/ranking digests before splitting. All rows
from one group remain in one split and one bootstrap cluster. Select configuration without test
labels.

## 7. Immutable artifact and deterministic serving

Training writes a draft artifact atomically with:

- schema, algorithm, trainer, optimizer, and code versions;
- dataset, split, catalog, offer, feature-policy, normalization, and source digests;
- request-salience-policy digest and exact numeric-kernel/Decimal/rounding version;
- centered coefficients and exact base weights in canonical order;
- temperature, regularization, tolerances, iterations, final loss, and gradient norm;
- global/per-journey group counts and evaluation metrics;
- feature variance, unique counts, and identifiability disposition;
- bootstrap unit, seed, replicate policy, accepted replicate weights, and thresholds;
- supported contexts/candidate domains;
- `activation=fixture_only`, `automatic_promotion=false`, `production_ready=false`; and
- a canonical digest excluding only the digest field.

Compilation creates the canonical serving weights first. Selection, sealed evaluation, every
bootstrap rerank/threshold disposition, and reported metric are then rerun against those exact
quantized weights through the serving numeric kernel and salience policy. The report includes
pre/post-compilation metric deltas and byte-identical scoring fixtures. Reject the artifact when
compilation changes a registered decision, rank, abstention, guardrail, or metric beyond its explicit
tolerance; full-precision trainer state is diagnostic lineage, never serving authority.

Training catalog and offer digests are immutable lineage: they always identify what produced the
artifact. Runtime compatibility is narrower and explicit. Serving requires matching artifact/schema
digest, algorithm, ordered feature schema, feature projection/normalization policy, request-salience
policy, supported journey/domain declaration, weight positivity, and exact sum. Each request
separately pins its current catalog snapshot and offer versions in recommendation authority. A
price-only refresh does not disable global feature weights merely because its offer digest differs;
a feature-contract, domain, or support mismatch does. An artifact may declare an exceptional exact-
catalog pin, in which case that equality is enforced and visible. Tests prove both price-refresh
compatibility and feature-policy-drift rejection. The serving image copies only an activated
prebuilt artifact and excludes trainer, fixture, and evaluation dependencies.

The deterministic serving sequence is projection → salience → effective weights → contributions →
utility → stable ranking. Utility descending and opaque package ID ascending are the only ordering
keys. Return exactly ranks 1–3 or a typed insufficiency/abstention; never a partial ranking.

## 8. Sensitivity, calibration, and abstention

### 8.1 Initial grouped bootstrap

Resample whole persona groups and refit 128–256 deterministic replicas. For the request’s eligible
pool, rerank with every accepted replica and compute:

- inclusion frequency for each point-model top-three package;
- exact top-three-set and rank-one stability;
- rank-three/rank-four margin quantiles when a fourth package exists;
- candidate-pool size and supported-context disposition; and
- replicate failure rate and reason.

Abstain on artifact/policy/version mismatch, unknown/out-of-domain feature, fewer than three eligible
packages, selected-package inclusion below threshold, nonpositive lower margin quantile, or
insufficient bootstrap support. Exactly three eligible candidates yield
`candidate_set_constrained`, not a claim of learned confidence. Never fall back silently to equal
weights.

Bootstrap values measure sensitivity to the fixture/training process, not user-population coverage.

### 8.2 Later calibration and conformal evidence

Only with independent calibration groups, compare temperature scaling and isotonic calibration.
Report Brier score, log loss, expected/max calibration error, and required slices. A grouped
split-conformal top-three membership set may be evaluated with explicit exchangeability assumptions,
nominal/empirical group coverage, set size, and conditional slice coverage. Under shift or poor
coverage, widen abstention or disable the learned path. Conformal evidence never overrides gates or
guarantees semantic correctness.

## 9. Future PreferenceModelAgent residual

This is a Phase 2 extension, not the initial Bradley–Terry implementation.

```text
PreferenceResidualProposal
  request/profile and authority digests
  exact artifact and candidate set
  one bounded residual per candidate or approved dimension
  uncertainty and supported-domain evidence
  immutable model decision lineage
```

A deterministic fusion service validates exact identity/order, finite values, supported domain,
trust region, uncertainty threshold, and baseline policy. One possible reviewed boundary is:

```text
U_fused(x,p) = U_base(x,p) + rho(x) * delta(x,p)
```

where deterministic `rho` is zero outside approved support and bounded by owner policy. Center or
otherwise identify residuals so a common offset cannot masquerade as preference. Recompute every
score and contribution from accepted evidence. Rejection falls back to the base artifact with a
reason code; it does not become an implicit model retry.

Prerequisites include real attributable preference data, group/temporal evaluation, uncertainty,
baseline improvement, slice safety, provider/local-model policy, and human approval. No residual may
change eligibility, components, facts, prices, compatibility, or security.

## 10. Feedback and offline adaptation

Phase 2 designs and tests this contract using synthetic, expert, or separately governed offline
evidence. Durable in-product feedback remains disabled until the applicable Phase 3 identity,
consent, purpose, retention, deletion, access, and tenant controls pass. Once enabled, each
observation binds opaque subject/session/request/exposure
IDs; exact context, eligible set, slate/order, artifacts and policies; exact target; event/outcome
times; opportunity and missingness; consent version; action probabilities; and a bounded explicit
signal. Missing feedback stays missing. A system rating is not copied to every phase.

Offline adaptation is:

```text
eligible consented evidence
  -> lineage/privacy/quality gates
  -> grouped temporal split
  -> train candidate
  -> baseline, slice, uncertainty, and falsification evaluation
  -> immutable draft artifact and report
  -> independent approval
  -> explicit activation or rejection
  -> monitored rollback capability
```

No request updates weights. Hard-invalid outcomes remain visible safety evidence. Neither training
success nor report prose activates an artifact.

## 11. Initial evaluation and falsification

### 11.1 Splits and baselines

Split by persona/user group, never expanded pair. Group near duplicates first. Later real evidence
also separates subjects and time. Use train for fitting, validation for configuration/thresholds,
and a sealed test once. Compare with uniform weights, explicit deterministic policy, journey-only
weights, and capability-off/no-artifact.

### 11.2 Metrics

Report globally and by journey/slice: pairwise log loss/accuracy, NDCG@3, rank-one and top-three
agreement, bootstrap sensitivity, abstention/selective risk, hard-gate violations (always zero),
feature identifiability, exact reconstruction/deterministic replay, artifact-load latency, and
request-scoring latency. Include group counts and sensitivity intervals. Synthetic results retain
their fixture label.

### 11.3 Required falsification tests

1. stable softplus/sigmoid at extreme margins;
2. analytical gradient matches finite differences;
3. a low-dimensional oracle recovers expected direction;
4. objective decreases and failed convergence writes no artifact;
5. weights are finite, positive, canonical, and sum exactly to one;
6. reversing decisive labels changes weights/order;
7. identical input/configuration yields a byte-identical artifact in fresh processes;
8. leakage, invalid permutations, unknown identities, and digest mutations fail closed;
9. each claimed dimension has comparison variance;
10. training and serving vectors/utilities match exactly;
11. public totals reconstruct from weights and components;
12. decisive fixtures pass sensitivity and contradictory groups abstain;
13. duplicated rows in one persona do not improve bootstrap stability;
14. a favorable hard-invalid package never reaches scoring; and
15. serving imports no trainer, fixture, scientific framework, or promotion implementation.

## 12. Advanced algorithm and statistical roadmap

The phases below are conditional research gates after the initial vertical. Each experiment registers
its directional hypothesis, eligible population, independent unit, exposure mechanism, outcome
horizon, required fields/sample/overlap, primary metric, guardrails, slices, uncertainty, minimum
useful effect, baseline/ablations, promotion owner, and rollback trigger before fitting.

### R0 — Identify preference and data limits

**Hypothesis.** Features explain useful reviewed within-context preferences.

**Data.** Grouped expert or consented-user rankings with exact context, eligible set, display order,
features, lineage, and subject/persona cluster.

**Metrics.** Pairwise loss/accuracy, NDCG@3, agreement, calibration, feature variation, group-bootstrap
stability, and journey deltas from deterministic baselines.

**Falsification.** Stop when coefficients reverse under plausible grouped resamples, useful
improvement is missed, a journey regresses, or dimensions are unidentifiable. Improve evidence
before complexity.

### R1 — Constrained listwise learning to rank

Compare Bradley–Terry with a group-normalized Plackett–Luce objective over complete rankings:

```text
L_list = -(1/G) * sum_g (1/(m_g-1)) * sum_(r=1)^(m_g-1) [
  U(x_g,p_r)/temperature
  - logsumexp_(j=r..m_g)(U(x_g,p_j)/temperature)
] + (lambda/2) * ||alpha||^2
```

Nonnegative normalized weights, justified monotonicity, hard gates, and deterministic tie-breaking
are constraints, not penalties.

**Hypothesis.** Full-order information improves held-out NDCG@3/top-three agreement while preserving
calibration and interpretation.

**Data.** Complete or explicitly censored rankings, positions, exact eligible sets, groups, and
sufficient journey coverage.

**Metrics.** Listwise likelihood, NDCG@3, agreement, calibration, abstention, stability, latency, and
delta from Bradley–Terry.

**Falsification.** Retain Bradley–Terry if useful improvement is absent, slices regress, constraints
or reconstruction fail, optimization is unstable, or bootstrap removes the advantage.

### R2 — Constrained slate objective

Introduce only for a reviewed whole-slate goal that point ranking cannot express:

```text
V(x,S) = sum_(r=1)^3 position_weight_r * U(x,p_r)
         + beta * reviewed_slate_feature(x,S)
```

The slate feature and `beta` are bounded, versioned, and approved. Exact or bounded search operates
only on eligible complete packages.

**Hypothesis.** Slate utility improves whole-result usefulness/coverage without dropping individual
relevance below a registered floor.

**Data.** Identifiable alternative-slate exposure, positions, exact propensity, item/slate outcomes,
and closed reasons.

**Metrics.** Slate choice/helpfulness, position selection, coverage, relevance floor, violations,
latency, and counterfactual value.

**Falsification.** Reject if gains depend on one category, reduce relevance, confound with position,
violate gates, or disappear under clustered uncertainty. Distinct IDs remain the default diversity.

### R3 — Normalized entropy and adaptive elicitation

For a calibrated/resampled distribution `q(a)` over feasible decision set `A`:

```text
H_norm(A) = -sum_a q(a) log q(a) / log(|A|)
IG(question|x) = H_norm(A|x)
                 - sum_response P(response|x) H_norm(A|x,response)
```

Set `H_norm=0` for at most one feasible action. Questions come from a closed schema; subtract
reviewed burden cost, cap count, and never ask an answered field. Raw utility normalization is not a
probability model.

**Hypothesis.** One or two adaptive questions reduce entropy/abstention more than a fixed form at no
greater burden.

**Data.** Consented sequences, opportunities, missingness, timing, abandonment, final decisions,
candidate changes, and question-policy propensity.

**Metrics.** Entropy/information gain, question count/time, completion, abandonment, abstention,
held-out regret, and slice parity.

**Falsification.** Use static questions when entropy is uncalibrated, gain fails to predict decision
change, burden grows, sensitive proxies emerge, or replay fails.

### R4 — Cluster uncertainty, calibration, conformal abstention

Refit the complete selection procedure under subject/persona-cluster bootstrap. Add calibration and
grouped split-conformal sets only with independent representative groups and explicit exchangeability.

**Hypothesis.** Calibrated/group-aware uncertainty detects unsupported decisions better than margins.

**Data.** Independent train/calibration/test groups, journey/slice support, distribution versions,
and shift diagnostics.

**Metrics.** Brier/log loss, expected/max calibration error, empirical versus nominal coverage, set
size, selective risk/coverage, abstention, and slice shortfalls.

**Falsification.** Publish no probability/coverage claim with small calibration data, implausible
exchangeability, conditional failure, or shift; widen abstention or disable learning.

### R5 — Causal exposure and off-policy evaluation

Log context, exact action/slate set, positions, chosen action, the behavior probability of every
eligible action, randomization unit, versions, outcome opportunity/horizon, consent, censoring,
missingness, and pre-action hard-gate disposition. A deterministic policy has no support for
unchosen actions; reconstructed propensities are invalid.

With candidate policy `pi`, behavior `mu`, and subject-grouped cross-fitting:

```text
w_i = pi(a_i|x_i) / mu(a_i|x_i)
V_IPS   = mean(w_i*y_i)
V_SNIPS = sum_i w_i*y_i / sum_i w_i
V_DR    = mean[m_hat(x_i,pi) + w_i*(y_i-m_hat(x_i,a_i))]
ESS     = (sum_i w_i)^2 / sum_i w_i^2
m_hat(x,pi) = sum_a pi(a|x)*m_hat(x,a)
```

Clip weights only in a preregistered sensitivity analysis.

**Hypothesis.** Candidate value exceeds baseline under multiple estimators with adequate overlap/
effective sample size.

**Data.** Genuine recorded probabilities, exposures, outcomes/opportunities, groups, and versions.

**Metrics.** IPS/SNIPS/DR and cluster intervals, overlap, weight tails, ESS globally/by journey,
nuisance error, estimator disagreement, and negative controls.

**Falsification.** Make no uplift claim with invalid propensity, inadequate overlap/ESS, estimator
disagreement, interval below useful effect, or failed negative controls.

### R6 — Missing-not-at-random sensitivity

Model response using pre-outcome observables, compare complete-case and inverse-response-weighted
results, and vary registered pattern-mixture/selection-model unobserved response odds or outcome
shifts. Report the promotion tipping point.

**Hypothesis.** The conclusion is stable under plausible nonresponse mechanisms and response slices.

**Data.** Every exposure/opportunity, response indicator/time, pre-outcome covariates, consent, and
subject clusters; feedback-only rows are insufficient.

**Metrics.** Response rate/predictors, weighted/unweighted effect, bounds, tipping parameter, slice
sensitivity, ESS, and worst-case harm.

**Falsification.** Withhold promotion if plausible MNAR reverses the decision, opportunity is
unlogged, weighting destroys ESS, or a low-response slice carries the gain.

### R7 — Contextual-bandit research with harm budgets

Start with replay/simulation, then shadow, then an approved randomized study. Phase 2 stops at
simulation and no-effect shadow; any user-facing randomization waits for the applicable Phase 3
identity, consent, privacy, incident, and harm-budget controls. Eligibility, readiness, and the
registered uncertainty/abstention policy settle before bandit selection. A low-support or review
case terminates outside the exploratory action distribution. This is the
**recommendation/slate policy** action space: an action is one deterministically valid ordered slate
drawn from the exact eligible package universe, and the baseline action is the current deterministic
slate. Hard-invalid packages/slates have zero eligibility. `no_model` is not a camera action; it
belongs only to the routing action space in R9. A conservative policy retains a minimum baseline-
slate probability and obeys per-slice harm and abstention budgets.

**Hypothesis.** Bounded exploration improves long-horizon utility without exceeding guardrails.

**Data.** Exact action distributions, delayed outcomes/censoring, subject/tenant groups, operational
and safety events, stable baseline, plus active identity/consent/privacy/incident controls.

**Metrics.** Off-policy value, simulated regret, realized outcome, worst-slice harm, budget use,
action entropy, baseline allocation, cost, latency, and sequential boundaries.

**Falsification.** Do not start without support and approved budgets; stop on abstention bypass,
guardrail, propensity,
drift, baseline-allocation, or sequential-harm breach.

### R8 — Critic ensembles

This is the **critic-proposal** action space, separate from camera slates and model routing. Use
independent closed-output critics only for demonstrably different failure classes: factual
support, package invariants, ranking reconstruction, policy/safety, and narrative entailment.
Deterministic aggregation routes any verified blocker to review; warnings use explicit calibrated
rules. Critics neither edit authority nor approve themselves.

**Hypothesis.** Diversity improves consequential-defect recall over the best critic plus deterministic
oracle at acceptable false-review cost.

**Data.** Independently adjudicated defects, benign controls, adversarial cases, exact critic lineage,
and failure classes; synthetic mutations are separate.

**Metrics.** Precision/recall/calibration by class, false-review rate, escaped severity, inter-critic
correlation, marginal contribution, latency, cost, and availability.

**Falsification.** Reject members with negligible marginal recall, correlated errors without new
coverage, or excess false review/cost. Consensus is not truth.

### R9 — Learned model/no-model routing utility

Routing selects a semantic implementation, never facts or rank:

```text
R(x,a) = E[quality|x,a]
         - lambda_cost*E[cost|x,a]
         - lambda_latency*E[latency|x,a]
         - lambda_risk*E[policy_risk|x,a]
```

Security, privacy, residency, availability, and schema support are feasibility gates. This is the
**semantic routing** action space: actions are `no_model` plus approved provider/model/prompt
implementations for one exact semantic Agent task. It cannot select packages or slate policies. Log
full action probabilities and provider/model/prompt/schema/tool lineage.

**Hypothesis.** Contextual routing preserves quality while lowering cost/latency or sends difficult
cases to a measurably better model.

**Data.** Overlap-capable route exposure, blinded attributable labels, opportunities, cost, complete
latency, failures/safety, and provider lineage.

**Metrics.** Quality, support/schema failure, abstention, cost per accepted result, latency,
availability, route distribution, oracle-in-hindsight regret, overlap, and ESS.

**Falsification.** Retain static routing with weak overlap/attribution, retry-adjusted savings loss,
policy failure, or slice regression.

## 13. Pessimistic promotion and rollback

Every ranking, slate, elicitation, critic, router, or residual artifact follows:

1. immutable draft with data/code/config/evaluation lineage;
2. hard-gate, privacy, security, numerical, slice, and reproducibility checks;
3. preregistered pessimistic lower-bound comparison with cost/harm guardrails;
4. rejection if the lower bound misses the minimum useful effect;
5. production-shaped shadow with no user effect;
6. approved bounded canary with sequential guardrails;
7. human-signed activation of one exact digest;
8. data, calibration, quality, cost, latency, and safety drift monitoring; and
9. automatic disable/rollback to a compatible known-good bundle.

Never serve mutable `latest`. Rollback restores compatible code, schema, policies, and artifact; a
weight-file rollback alone is unsafe after a feature-contract change.

## 14. Delivery phase placement

- **Phase 0 — Design:** typed feature/artifact contracts, hard-gate design, synthetic grouped-fixture
  specification, deterministic optimizer specification, baselines, falsification plan, and
  capability-off design; no fixture, trainer, artifact, or executable proof is claimed.
- **Phase 1 — Local product:** explicit versioned deterministic baseline weights served
  through deterministic salience, fusion, scoring, and ranking in the one-container
  FastAPI/SQLite product. No learned artifact or request-time preference model exists.
- **Phase 2 — Learned and agentic product:** first a synthetic fixture artifact proving trainer,
  evaluator, artifact, and serving plumbing with no quality claim; then qualified expert/consented
  preference evidence and a separately evaluated production-candidate base-weight artifact;
  attributable feedback design; the separately gated
  `PreferenceModelAgent` residual, R0–R9 experiments, evaluation, and controlled promotion.
- **Phase 3 — Hardening:** approved privacy/identity, production data governance, load/failure and
  monitoring evidence, shadow/canary guardrails, incident response, and compatible rollback drills.
- **Phase 4 — Portability:** reproduce artifact loading, numerical parity, data/migration behavior,
  monitoring, and rollback across approved Azure, AWS, Google Cloud, Cloudflare, and Vercel adapters
  without changing algorithm or authority contracts.

Cloud deployment does not advance an algorithm phase, supply missing evidence, or justify a weaker
abstention rule. Each claimed target must run the same sealed algorithm, reconstruction, and
hard-gate acceptance cases.

## 15. Nonclaims and human authority

This plan does not claim observational logs identify causal effects, conformal coverage survives
arbitrary shift, a synthetic bootstrap estimates population uncertainty, critic consensus establishes
truth, or exploration is approved. Advanced estimators do not replace representative data, camera
expertise, user research, privacy/legal approval, or release authority.

Humans own feature and salience policy, expert/preference labels, minimum useful effect, trust region,
abstention/harm budgets, data rights and consent, exploration, artifact promotion, residual risk, and
release. Engineering supplies reproducible alternatives and evidence; it does not approve itself.
