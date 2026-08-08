# Camera Agent Advisor — Semantic Model Fine-Tuning Plan

## 1. Purpose and scope

This document owns the optional progression from evaluated prompt baselines through supervised,
preference, and reinforcement fine-tuning for semantic Agents. `PLAN.md` owns product/system delivery;
`Algorithm_Plan.md` owns camera preference learning and statistical evaluation; `AGENTS.md` owns
permanent authority, security, and testing controls.

Fine-tuning is a Phase 2 capability, after the Phase 1 local product and deterministic/no-model
baselines work. It may improve only:

- `IntakeInterpretationAgent`: schema-bound suggestions for ambiguous optional context;
- `TradeoffCriticAgent`: closed finding-code and exact evidence-target proposals; and
- `ExplanationAgent`: allowed template/support selection or bounded grounded prose.

It does not train catalog facts, admission, compatibility, packages, prices, feature projection,
base camera weights, preference residual fusion, scores, ranks, authorization, promotion, or release.
The future `PreferenceModelAgent` and its camera-order residual are governed by
`Algorithm_Plan.md`, not by this fine-tuning progression.

## 2. Non-negotiable boundary

Each semantic Agent consumes one versioned typed projection and returns an immutable proposal. A
deterministic validator owns schema, bounds, authority digest, target/support membership, fallback,
and review disposition. A tuned model cannot call another Agent, choose a provider, retry itself,
write memory, or repair product authority.

The deterministic/no-model implementation remains a first-class action and fallback. Fine-tuning is
justified by evaluated task improvement, not by access to a training API.

## 3. Prerequisites and data governance

No provider job may be submitted until all of these are approved and versioned:

- exact task and allowed/prohibited outputs;
- data-rights manifest, consent purpose, retention/deletion, residency, and provider-retention policy;
- redaction and prohibited-field evidence;
- subject/task/template grouping and train/validation/sealed-test separation;
- authoritative input/output schemas, closed registries, and exact support bindings;
- base-model snapshot, provider method, hyperparameters, budget, timeout, and incident policy;
- deterministic/no-model and prompt baselines;
- safety, adversarial, slice, latency, and cost evaluation;
- immutable candidate-artifact schema, promotion owner, and rollback plan.

Training data excludes credentials, secrets, authorization material, chain-of-thought, raw provider
payloads, unapproved free text, and camera claims absent from authoritative inputs. Generated examples
are labeled and cannot validate themselves. Hold out users, task families, and templates by group;
later temporal evidence also holds out time.

## 4. Stage F0 — Evaluated prompt and no-model baselines

Freeze a task- and group-stratified evaluation suite before fine-tuning. Compare:

1. deterministic no-model behavior;
2. a minimal versioned prompt against an approved base model; and
3. the strongest approved prompted model with the same typed inputs and validator.

Required evaluation includes schema validity, exact authority/evidence binding, unsupported-claim
rate, closed-label precision/recall, task completion, abstention/review behavior, adversarial
resistance, complete latency, token/cost use, and per-slice results. Human judgments use an explicit
rubric, blinded presentation where possible, independent adjudication, and agreement reporting.

**Hypothesis.** A prompted semantic model improves the named bounded task over no-model behavior
without weakening a hard guardrail.

**Falsification gate.** Do not tune if the residual error is fixed by a clearer schema, closed
registry, deterministic rule, retrieval, or prompt; if evaluation lacks group isolation; or if the
prompted model does not beat no-model by the registered useful effect. F0 remains the rollback
baseline throughout all later stages.

## 5. Stage F1 — Supervised fine-tuning

Train only on independently reviewed, schema-bound input/output examples. Examples preserve exact
authority digests and allowed evidence targets and include positive, negative, ambiguity, refusal,
timeout/fallback, and malicious-input cases. Do not train on model-written explanations as truth
without independent review.

Candidate tasks:

- propose an allowed intake field/value and conflict reason without overwriting user input;
- select closed tradeoff finding/evidence identifiers without changing disposition; and
- select allowed explanation templates/supports that deterministic code can render and validate.

**Hypothesis.** SFT improves schema-valid task completion and closed-label accuracy over F0 without
worsening evidence fidelity, safety, latency, cost, or a required slice.

**Metrics.** F0 metrics plus exact match by field/finding/template, unsupported target rate, refusal
precision/recall, calibration where meaningful, and delta by task and slice.

**Falsification gate.** Reject when improvement disappears on sealed grouped evaluation, follows
template leakage, adds unsupported claims, degrades a guardrail/slice, or fails reproducibility and
artifact binding. Correct data rather than amplifying weak labels.

## 6. Stage F2 — Direct preference optimization

DPO is conditional on qualified paired judgments for semantic presentation—not camera package
preference. Each pair must:

- bind the same task, facts, authority digest, allowed claims, and support set;
- differ only in the semantic behavior the study intends to improve;
- record consent, annotator/adjudication provenance, rubric, and disagreement;
- exclude ties, ambiguous judgments, policy-invalid outputs, and leaked evaluation templates;
- exclude pairs generated by the evaluated policy unless independently reviewed; and
- remain grouped by subject and task family across splits.

Permitted examples include two equally grounded explanation plans with a reviewed clarity preference
or two valid critic proposals with a reviewed relevance preference. A pair never compares, adds,
removes, or reorders camera packages.

**Hypothesis.** DPO improves blinded qualified-pair win rate over the accepted F0/F1 baseline while
preserving factual/support binding and all safety/slice floors.

**Metrics.** Blinded preference win/tie/loss, inter-annotator agreement, support and claim fidelity,
verbosity/style controls, task completion, safety, latency, cost, and slice deltas.

**Falsification gate.** Reject when gains are explained by length, tone, annotator identity, template
leakage, or factual/support regression. More pairs do not repair poor qualification or low agreement.

## 7. Stage F3 — Conditional reinforcement fine-tuning

RFT is last, optional, and prohibited until the chosen provider/model supports it and a validated,
non-gameable grader predicts independent human/task quality. Candidate rewards may assess strict
schema validity, exact support membership, closed finding correctness, groundedness, and bounded
narrative qualities. Hard-invalid output has zero eligibility rather than a tradeable soft penalty.

No reward may favor changing product facts, compatibility, line items, price, feature values,
packages, scores, rank, access control, artifact activation, or release state.

### 7.1 Grader qualification

Validate graders on an independently adjudicated adversarial set containing:

- fluent unsupported assertions and citation laundering;
- authority-digest, candidate, price, score, and rank mutations;
- schema edge cases and valid-but-empty responses;
- verbosity, keyword, formatting, and style shortcuts;
- copied/repeated templates and grader-targeted prompt injection;
- disagreement, ambiguity, and required-review cases; and
- every required user/risk slice.

Report precision, recall, calibration, subgroup behavior, inter-grader dependence, false acceptance
severity, known blind spots, and performance under deliberate reward hacking. Evaluation graders and
cases remain outside the reward/training loop. A model grader cannot certify itself.

### 7.2 RFT acceptance

**Hypothesis.** RFT improves the named semantic task beyond F0–F2 on independent human and
deterministic evaluation without increased grader disagreement, unsupported claims, safety failure,
cost, latency, or slice harm.

**Metrics.** External task quality, human preference under the fixed rubric, deterministic validity,
grader/reviewer disagreement, reward-versus-quality correlation, adversarial escape rate, safety,
cost, latency, and slice results.

**Falsification gate.** RFT cannot start when the grader mainly measures format, is gameable, cannot
detect authority mutation, lacks held-out confirmation, or does not generalize across slices. Stop
when reward rises without external quality or any guardrail crosses its boundary.

## 8. Provider-neutral gateway and OpenAI adapter

Agents depend on a project-owned `SemanticModelGateway`, never a provider SDK:

```text
SemanticModelRequest
  decision/attempt ID
  phase and approved model alias
  prompt/input/output-schema versions
  bounded typed payload and upstream authority digest
  deadline, decoding, safety, and retention policy IDs

SemanticModelResult
  validated proposal or typed provider failure
  provider/model/revision and gateway version
  input/output digests, latency, tokens, cost, and policy evidence
```

The deterministic router selects an approved server-side alias or `no_model`. Agents cannot name a
provider, choose retry/fallback, or see credentials. The dated reference implementation is the
OpenAI managed fine-tuning API behind an OpenAI `SemanticModelGateway` adapter. As reviewed on
2026-08-06, OpenAI documents [SFT and DPO for the GPT-4.1 family and RFT for eligible reasoning
models](https://developers.openai.com/api/docs/guides/model-optimization#fine-tuning-methods), and
recommends [SFT before DPO when combining the methods](https://developers.openai.com/api/docs/guides/direct-preference-optimization#use-sft-and-dpo-together).
The planning reference snapshots are `gpt-4.1-mini-2025-04-14` for SFT/DPO and
`o4-mini-2025-04-16` only for a grader-qualified RFT experiment. They are not permanent aliases or
approved jobs: availability, eligibility, terms, retention, residency, price, and a replacement
snapshot must be reverified in official documentation and recorded immediately before submission.

Contract tests use a deterministic fake and verify that OpenAI-specific response shapes, aliases,
retry semantics, and secrets do not enter domain code. A provider-neutral boundary is retained so
another approved managed or self-hosted service can replace OpenAI without changing Agent contracts.

OpenAI support and model/method availability are time-sensitive and must be checked against current
official documentation before implementation. Provider-managed jobs and local/adapter-managed
methods use the same project evidence and promotion contract. Tests require no paid call or secret.

### 8.1 Deletion and retirement

Every training example carries an opaque subject/provenance reference in a private governance
manifest, never in model input. The manifest closes over every uploaded train/validation file,
provider result/evaluation file, job, checkpoint model, final fine-tuned model, deployment/alias, and
access grant. A valid deletion or retirement immediately revokes routing/permissions, removes
eligible local rows and derived datasets, records non-content tombstone evidence, requests deletion
of every provider-supported resource in that closure, and records each provider confirmation or a
named unresolved obligation. OpenAI's current controls document both
[endpoint retention/storage behavior](https://developers.openai.com/api/docs/guides/your-data#storage-requirements-and-retention-controls-per-endpoint)
and a [fine-tuned-model deletion endpoint](https://developers.openai.com/api/reference/resources/models/methods/delete);
their exact behavior must be reverified for the submitted job.

Every artifact whose training closure included the subject becomes `withdrawal_affected`: it cannot
newly promote, and an active artifact is disabled to the no-model baseline unless the approved
privacy policy explicitly establishes a different lawful disposition. Reactivation requires
retraining from a compliant dataset, full reevaluation, a new digest, and new human promotion. If
provider deletion/retention guarantees cannot meet the approved policy, do not submit the data.
Never claim that deleting a local row removed influence from existing weights.

## 9. Immutable fine-tuned artifact

Each prompt, SFT, DPO, or RFT candidate binds:

- artifact schema and exact digest;
- supported Agent, task, and input/output schema versions;
- provider, base model/revision, method, job/evidence identifier, and training configuration;
- dataset, rights, redaction, grouping, split, code, and grader digests;
- prompt, tools, closed registries, safety, decoding, and gateway versions;
- global/task/slice evaluation with baselines and nonclaims;
- supported domain, cost/latency envelope, expiry/review time, and rollback artifact; and
- `automatic_promotion=false` with draft/fixture/approved disposition.

Provider-hosted weights do not weaken local lineage. Serving references one exact artifact; mutable
`latest` aliases are prohibited. An artifact mismatch, expiry, unsupported task, unavailable policy,
or validator failure selects the no-model/baseline path or bounded review.

## 10. Promotion, shadow, canary, and rollback

Fine-tuned artifacts follow the same control plane as recommendation artifacts:

1. immutable draft and atomic evaluation report;
2. reproducibility, data-rights, privacy, security, task, slice, and adversarial gates;
3. pessimistic comparison with the active F0/F1/F2 baseline using a registered useful-effect floor;
4. rejection if the lower confidence/sensitivity bound misses the floor;
5. production-shaped shadow with no effect on users;
6. approved bounded canary with sequential quality/safety/cost/latency guardrails;
7. human-signed activation of the exact artifact and router-policy digests;
8. drift and guardrail monitoring; and
9. automatic disable plus compatible rollback to prompt/no-model behavior.

A tuned model cannot self-promote, update router weights, create training examples from live traffic,
or relax its validator. Rollback restores compatible schemas, prompt/tool policy, router rule, and
model artifact together.

## 11. Phase placement and portability

- **Phase 0 — Design:** contracts, baselines, rights/privacy decision templates, evaluation suites,
  fake gateway, and capability-off behavior.
- **Phase 1 — Local product:** deterministic/no-model Agents only; no provider dependency.
- **Phase 2 — Learned and agentic product:** F0 then qualified F1/F2/F3, offline evaluation,
  immutable artifacts, and feedback/attribution contract evidence from synthetic, expert, or
  separately governed offline data. Durable live collection waits for applicable Phase 3 controls;
  activation remains separately governed.
- **Phase 3 — Hardening:** approved identity/privacy, abuse controls, failure/load/security evidence,
  monitoring, shadow/canary, incident response, and rollback drills.
- **Phase 4 — Portability:** prove the same gateway, artifact, policy, and secret boundaries on
  Azure, AWS, Google Cloud, Cloudflare, and Vercel adapters where their runtime constraints permit;
  deployment availability is not fine-tuning quality.

Cloud support never makes provider calls mandatory. Each deployment retains `no_model`, uses
server-side secrets/aliases, and declares residency, egress, retention, cost, timeout, and capability
differences explicitly.

## 12. Nonclaims and human authority

Fine-tuning does not establish factual truth, camera recommendation quality, causal product benefit,
privacy compliance, fair performance, or production safety. SFT can memorize errors, DPO can amplify
annotator/style bias, and RFT can exploit a grader. A provider’s successful job status is not
acceptance evidence.

Humans own data rights/consent, rubrics and adjudication, acceptable task/slice quality, provider and
cost policy, grader acceptance, promotion, residual risk, and release. Engineering owns reproducible
datasets, adapters, tests, evaluations, artifacts, and rollback evidence; it cannot grant approval.
