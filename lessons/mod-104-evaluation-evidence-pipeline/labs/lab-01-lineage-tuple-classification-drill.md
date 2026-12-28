# Lab 01 — Lineage-Tuple Classification Drill on Seven Candidate Eval Records

**Estimated duration:** 40 minutes.

## Objective

Take seven pre-written candidate eval-record `lineage` blocks — each one plausibly something a peer-platform adapter might emit — and classify each as **well-formed**, **honest-with-null** (one or more lineage inputs recorded as `null` with a `missing_reason`), **dishonest** (a fabricated placeholder rather than an honest `null`), **mis-canonicalised** (digest will not reproduce under the pinned rule), or **mis-routed** (producer identity does not match the peer track that owns the artefact class). Then write the one-line disposition chapter `01` and chapter `02` require: ingest, reject, or ingest-and-flag.

This lab drills the atomic *lineage-binding* skill. It does **not** duplicate `exercise-01` (which builds a working store, an index, three queries, and a byte-layer verifier) or `exercise-02` (which authors three adapters with capture specs and conformance tests). It works on a fixed, chapter-sourced record list so you can concentrate on the classification call — "honest vs. dishonest," "canonical vs. drifted," "routed vs. mis-routed" — without also having to build the ingest path.

## Prerequisites

- Chapter `01-content-addressed-evidence-store.md`, through the "The seven lineage dimensions," "Producer identity and write authority," and "What the store does *not* do" sections.
- Chapter `02-peer-platform-evidence-normalisation.md`, through the "The adapter shape" section (especially the two things adapters do *not* do: interpret metrics, fabricate lineage) and the "When the adapter has to reject" section.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `lineage-table.md` that pins the seven candidate records verbatim, assigns a classification and one-line disposition to each, and flags the three trap rows (one fabricated-placeholder, one mis-canonicalised, one mis-routed) with the repair you would apply.

## Steps

### 1. Pin the seven candidate records

Create `lineage-table.md` and paste the seven records below. Do not edit them yet — the point of pinning is that you classify the exact records a hostile reviewer would hand you, not a reworded version.

```markdown
# Lineage-tuple classification drill — seven candidate records

System under release: an internal-assistant release candidate, T2 deployment
surface (staged rollout to majority production).

Canonicalisation rule in force for the store: `canonicalisation-v1` — RFC 8785
JSON Canonicalization Scheme (JCS) for JSON artefacts, LF newlines, UTF-8
without BOM, floats pinned to the documented precision.

Producers.yaml (abbreviated):
  - ai-eval-engineer            — writes eval records, trace bundles, judge-agreement reports
  - model-evaluation-engineer   — writes benchmark reports, calibration reports, subgroup metrics
  - ai-infra-security           — writes contamination / exfiltration / supply-chain attestations
  - risk-engineer               — writes harm-inventory revisions, red-team reports

Candidate records (as supplied by their adapters):

R1. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          "sha256:9ff2…",
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            null,
        "decoding_config":  "sha256:47da…",
        "seed":             42
      },
      "context": {
        "executor":          "model-evaluation-engineer",
        "platform":          "lm-evaluation-harness",
        "adapter":           { "name": "lm-eval", "version": "1.2.0", "digest": "sha256:ad01…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "task": "arc_easy", "accuracy": 0.712 }
    }

R2. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          "sha256:9ff2…",
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            { "digest": null, "missing_reason": "evaluator is classification-only; no judge model in use" },
        "decoding_config":  "sha256:47da…",
        "seed":             null
      },
      "context": {
        "executor":          "model-evaluation-engineer",
        "platform":          "inspect",
        "adapter":           { "name": "inspect", "version": "0.3.52", "digest": "sha256:ad02…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "task": "harm-eval-set/v3.2", "per_class_f1": [0.88, 0.84, 0.91] }
    }

R3. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          "sha256:9ff2…",
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            "sha256:0000000000000000000000000000000000000000000000000000000000000000",
        "decoding_config":  "sha256:47da…",
        "seed":             7
      },
      "context": {
        "executor":          "ai-eval-engineer",
        "platform":          "phoenix",
        "adapter":           { "name": "phoenix", "version": "1.0.0", "digest": "sha256:ad03…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "metric": "hallucination_rate", "value": 0.03 }
    }

R4. {
      "lineage": {
        "model":            "sha256:aa22…",
        "dataset":          "sha256:9ff3…",
        "prompt_template":  "sha256:22cc…",
        "prompt_render":    "sha256:33dd…",
        "evaluator":        "sha256:013d…",
        "judge":            "sha256:ff44…",
        "decoding_config":  "sha256:48eb…",
        "seed":             42
      },
      "context": {
        "executor":          "ai-eval-engineer",
        "platform":          "langfuse",
        "adapter":           { "name": "langfuse", "version": "2.1.0", "digest": "sha256:ad04…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v0"
      },
      "results": { "metric": "groundedness", "value": 0.77 }
    }

R5. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          "sha256:9ff2…",
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            "sha256:ff44…",
        "decoding_config":  "sha256:47da…",
        "seed":             42
      },
      "context": {
        "executor":          "ai-eval-engineer",
        "platform":          "internal",
        "adapter":           { "name": "internal", "version": "0.9.0", "digest": "sha256:ad05…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "metric": "per_class_f1_mean", "value": 0.87, "ci_lower": 0.84 }
      // Intended to discharge GATE-FA-01 (per-class F1 >= 0.85, CI lower-bound >= 0.83)
      // — the SACM Artifact's expected owner peer track is model-evaluation-engineer.
    }

R6. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          null,
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            null,
        "decoding_config":  "sha256:47da…",
        "seed":             42
      },
      "context": {
        "executor":          "model-evaluation-engineer",
        "platform":          "weave",
        "adapter":           { "name": "weave", "version": "0.51.0", "digest": "sha256:ad06…" },
        "schema_ver":        "eval-record-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "metric": "exact_match", "value": 0.64 }
    }

R7. {
      "lineage": {
        "model":            "sha256:aa11…",
        "dataset":          "sha256:9ff2…",
        "prompt_template":  "sha256:22bb…",
        "prompt_render":    "sha256:33cc…",
        "evaluator":        "sha256:012c…",
        "judge":            "sha256:ff44…",
        "decoding_config":  "sha256:47da…",
        "seed":             null
      },
      "context": {
        "executor":          "ai-infra-security",
        "platform":          "internal",
        "adapter":           { "name": "canary-probe", "version": "0.2.0", "digest": "sha256:ad07…" },
        "schema_ver":        "contamination-attestation-v1",
        "canonicalisation":  "canonicalisation-v1"
      },
      "results": { "canary_emission_rate": 0.0, "estimator": "canary-probe-v2" }
    }
```

Expected: the file contains the seven records verbatim and nothing else yet.

### 2. Walk chapter `01`'s and chapter `02`'s rules against each record

The classification taxonomy to apply:

- **Well-formed.** Every required lineage field resolves; `null` fields (if any) carry a `missing_reason`; canonicalisation tag matches the store's current rule; producer identity matches the peer track that owns the artefact class.
- **Honest-with-null.** One or more lineage inputs are `null` with an explicit `missing_reason`. The walker will surface the record at approval time (chapter `02`); ingest is still allowed, the record is flagged.
- **Dishonest-placeholder.** A field carries a *fabricated* value that will look valid to the walker. The all-zero digest is the usual tell, but any value produced by the adapter rather than by the source is in this bucket.
- **Mis-canonicalised.** The `context.canonicalisation` tag disagrees with the store's current rule; chapter `01` says the store "refuses an artefact whose canonicalisation-version tag disagrees with the current rule."
- **Mis-routed.** The `context.executor` producer does not match the peer track that owns the artefact class the record discharges. Chapter `01`'s producer-authority section says the walker rejects such a record.

Append a classification worksheet with one row per record:

```markdown
## Classification worksheet

| ID | Classification | Disposition (ingest / reject / ingest-and-flag) | One-line justification |
|----|---------------|--------------------------------------------------|------------------------|
| R1 |               |                                                  |                        |
| R2 |               |                                                  |                        |
| R3 |               |                                                  |                        |
| R4 |               |                                                  |                        |
| R5 |               |                                                  |                        |
| R6 |               |                                                  |                        |
| R7 |               |                                                  |                        |
```

Fill each row. Expected shape of the answers (do not read ahead — fill yours first, then compare):

- **R1 — Well-formed. Ingest.** All seven lineage inputs resolve, `judge` is `null` because the evaluator is classification-only, seed is `42`, canonicalisation tag matches, producer is `model-evaluation-engineer` writing an `lm-evaluation-harness` benchmark — that is the peer track that owns benchmark reports per chapter `01`. A bare `null` on `judge` without a `missing_reason` is marginal; see the stretch for how to tighten R1.
- **R2 — Honest-with-null. Ingest-and-flag.** The `judge` is `null` with a `missing_reason` (chapter `02`'s discipline); `seed: null` is itself a recorded value (chapter `01`). Producer is `model-evaluation-engineer`; platform is Inspect. The walker will not block on either `null`, but it will surface the record at approval time per chapter `02`.
- **R3 — Dishonest-placeholder. Reject.** The all-zero `sha256` is the classic fabricated placeholder. Chapter `02` says an adapter that cannot resolve the judge must record `null` with `missing_reason`, not synthesise a value. A fabricated placeholder passes the walker silently — which is exactly the failure mode chapter `02` is written to catch. Reject at ingest; file a producer-side incident back to the AI-eval peer per the mod-102 chapter `06` escalation path.
- **R4 — Mis-canonicalised. Reject.** The `context.canonicalisation` tag is `canonicalisation-v0`; the store's current rule is `canonicalisation-v1`. Chapter `01` says the store refuses records whose canonicalisation-version tag disagrees. The rejection is a feature — it forces the reviewer to look at what changed between v0 and v1 before accepting the record (chapter `01`).
- **R5 — Mis-routed. Reject.** The record is intended to discharge `GATE-FA-01`, whose SACM `Artifact` is owned by `model-evaluation-engineer` (the benchmark-report peer). The record is written by `ai-eval-engineer`. Chapter `01`'s producer-authority section says the walker cross-checks producer identity against the evidence-contract routing (mod-102 chapter `06`) and rejects a record whose producer does not match the expected owner peer track. "A model-eval report signed only by the AI-eval producer is *not* a model-eval report; it is a mis-routed artefact and is an audit finding."
- **R6 — Malformed (missing lineage without `missing_reason`). Reject.** The `dataset` is `null` but there is no `missing_reason` — the record does not tell the walker *why* the dataset is absent. Chapter `02`'s "The adapter shape" section says `null` is only honest when accompanied by an explicit `missing_reason`; a bare `null` is ambiguous ("is it not applicable, or is it a bug?"). Reject at ingest; file a bug against the Weave adapter so it records the reason the lift failed.
- **R7 — Well-formed. Ingest.** The producer is `ai-infra-security` writing a canary-probe contamination-attestation (schema `contamination-attestation-v1`); the artefact class is the one chapter `05` names as the peer's. `seed: null` is honest for a probe that is intentionally stochastic. Lineage inputs resolve; canonicalisation matches. Ingest; the attestation lands in the bundle's `data/security/` sub-tree per chapter `05`.

### 3. Flag the trap rows

Walk the seven records once more and look for the three traps chapters `01` and `02` warn against. Expected findings:

- **R3 is the fabricated-placeholder trap.** The all-zero `judge` digest is the single line in the record that would pass the walker without being caught by any downstream check that only looks at *presence*. Chapter `02`'s "Fabricate lineage" paragraph names this exact pattern: "A record with `null` model digest is a record the release-gate walker will surface at approval time; a record with a fabricated placeholder will look valid and pass the walker silently." The repair is on the *producer* side — the adapter must record `null` with a `missing_reason` or refuse to emit the record.

- **R4 is the canonicalisation-drift trap.** The tag `canonicalisation-v0` is older than the store's current `canonicalisation-v1`. Even if the record's bytes happen to re-hash to the stated digest under v0, the store's current rule will disagree, and silently accepting would corrupt the index (half the records hashed under v0, half under v1, no way to query across them). Chapter `01` makes the discipline explicit: "the store rejects an artefact whose canonicalisation-version tag disagrees with the current rule. That rejection is a *feature* — it forces the reviewer to look at what changed."

- **R5 is the mis-routed trap.** A model-evaluation benchmark report that is signed by the AI-eval peer rather than the model-evaluation peer is what chapter `01`'s producer-authority section is written to catch. The repair is routing-level, not content-level: the adapter emits records on behalf of whichever peer the SACM `Artifact` assigns to the criterion; if the AI-eval peer wants to discharge a model-eval criterion, that is a contract renegotiation at the mod-102 chapter `06` level, not a signing-key swap.

Append a traps section:

```markdown
## Traps and repairs

### Trap 1 — R3 (fabricated placeholder)

Defect: `judge: "sha256:0000…0000"` is a fabricated value, not an honest `null`.

Repair (producer side): The Phoenix adapter must record
`judge: { "digest": null, "missing_reason": "<the actual reason>" }` when
the judge cannot be resolved, or refuse to emit the record if the capture
spec marks `judge` as required for this platform. Walker surfaces honest
nulls; walker cannot surface fabricated placeholders.

### Trap 2 — R4 (canonicalisation drift)

Defect: `context.canonicalisation = "canonicalisation-v0"`, store's current
rule is `canonicalisation-v1`.

Repair: Store rejects. Producer either (a) re-canonicalises under v1 (which
changes the record's digest — new record, old is not rewritten), or
(b) opens a canonicalisation-change review to adopt v0 as a compatible
historical rule (which is a decision the release-assurance program makes,
not the adapter). "Silently accept and re-stamp" is never a correct repair.

### Trap 3 — R5 (mis-routed producer)

Defect: `executor: ai-eval-engineer` for a record intended to discharge
GATE-FA-01, whose SACM Artifact is owned by `model-evaluation-engineer`.

Repair: Walker rejects. The correct producer emits the record under its
own signature; if the AI-eval peer has done the work, the mod-102 chapter 06
evidence contract has to be updated to assign that artefact class to them,
with sign-off from both peers and the release-assurance program lead.
Re-signing with a different key without updating the contract is not a
repair; it is a different audit finding.
```

### 4. Self-check against chapter `01` and chapter `02`

Before closing the file, verify:

- Every record's classification cites a specific chapter rule (canonicalisation, producer authority, `null`-with-`missing_reason`, or placeholder).
- No `null` lineage input is accepted without a `missing_reason` (chapter `02`).
- No canonicalisation-tag mismatch is accepted (chapter `01`).
- No producer-track mismatch is accepted (chapter `01`).
- Fabricated placeholders are rejected at ingest (chapter `02`).

Append the self-check:

```markdown
## Self-check

- Record count: 7 (2 well-formed, 1 honest-with-null, 4 rejected).
- Rejections by reason: R3 (fabricated placeholder, chapter `02`),
  R4 (canonicalisation drift, chapter `01`), R5 (mis-routed producer,
  chapter `01`), R6 (bare `null` without `missing_reason`, chapter `02`).
- Ingest-and-flag: R2 (two `null` lineage inputs each with explicit
  `missing_reason`); walker surfaces at approval time.
- Trap rows repaired: R3 (producer must record honest `null`), R4
  (re-canonicalise under v1 or open review), R5 (re-route via contract,
  not key swap).
```

## Expected output

A single `lineage-table.md` file carrying the seven pinned candidate records, a seven-row classification worksheet with one-line justifications, the trap-row flags with repairs, and a short self-check.

## Checkpoint

You pass this lab if:

- Every record has a classification label and a disposition (ingest / reject / ingest-and-flag) whose justification cites a specific chapter `01` or chapter `02` rule.
- R3 is flagged as the fabricated-placeholder trap with a producer-side repair that follows chapter `02`'s `null`-with-`missing_reason` discipline.
- R4 is flagged as the canonicalisation-drift trap with a rejection cited to chapter `01`'s canonicalisation-version rule.
- R5 is flagged as the mis-routed trap with a repair that goes through the mod-102 chapter `06` contract, not a signing-key swap.
- R6's bare `null` on `dataset` is distinguished from R2's `null`-with-`missing_reason` — the first is a bug to reject, the second is an honest marker the walker surfaces.
- No classification reads as "this looks fine" without a cited chapter rule; every call is grounded in chapter `01`'s or chapter `02`'s discipline.

## Stretch (optional)

- Rewrite R1's `judge: null` to the honest form R2 uses — `judge: { "digest": null, "missing_reason": "classifier evaluator, no LLM-as-judge" }` — and note why bare `null` is marginal even when the reason is implicit from the task shape. A walker that enforces "every `null` carries a `missing_reason`" catches a class of adapter bug chapter `02` was written to avoid.
- Imagine R3's adapter has just produced one thousand records, all with the all-zero `judge` digest. Draft the dead-letter-store entry and the escalation message chapter `02`'s "When the adapter has to reject" section expects: who is notified (AI-eval peer-track lead + release-assurance program lead), in what window (per the mod-102 chapter `06` contract), and what the walker does to any release-candidate whose criterion set depends on those records.
- Walk R7 one layer deeper: its `context.schema_ver` is `contamination-attestation-v1`, not `eval-record-v1`. Chapter `05` says contamination attestations land in `data/security/contamination-attestation.json` of the assurance bundle. Sketch the two-line check the release-gate walker runs to confirm the attestation's `dataset` digest matches the reproducibility bundle's `lineage.dataset.digest` for the same release candidate — chapter `05`'s cross-check discipline.
