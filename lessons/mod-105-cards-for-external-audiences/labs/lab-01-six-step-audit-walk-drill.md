# Lab 01 — Six-Step Audit-Walk Drill on a Pinned System-Card §4 Row

**Estimated duration:** 45 minutes.

## Objective

Chapter `03` names the six-step audit walk a reviewer performs from a claim in the system-card body to a signed digest in the evidence store to a node in the assurance case. Chapter `05` extends it to the seven-step walk the ISO/IEC 25059 quality-attributes row carries (plus the reverse walk from an eval report back to the card). This lab drills the atomic *walk* skill: given six pre-written candidate `quality_attributes` rows — each pinned with a matching head excerpt, an evidence-store summary, and the case node it claims to discharge — execute the walk against each row and name the exact step that breaks for the five rows that carry a defect.

This lab is guided practice. It does **not** overlap with `exercise-01` (which authors the head + body + assurance-case-nodes from scratch) or `exercise-02` (which composes the system card and builds an evidence tree). It operates on a single fixed excerpt so you can concentrate on the walker's cross-check discipline — chapter `03`'s "a reviewer can walk any claim in six steps" and chapter `05`'s "every quality attribute reported on the card is walkable in this way."

## Prerequisites

- Chapter [`03-system-card-composition-from-evidence-tree.md`](../03-system-card-composition-from-evidence-tree.md), especially the "Traceability — the walk end-to-end" section and the "Anti-patterns to avoid when composing" list.
- Chapter [`05-iso-iec-25059-quality-attribute-spine.md`](../05-iso-iec-25059-quality-attribute-spine.md), especially the "six invariants over each row" list, "The walk end-to-end," and "The reverse walk."
- Chapter [`02-assurance-card-shape-for-external-audiences.md`](../02-assurance-card-shape-for-external-audiences.md)'s "six invariants the head has to hold" list for context on producer-identity routing.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `walk-worksheet.md` that pins the six candidate `quality_attributes` rows verbatim, runs chapter `03`'s six-step walk (extended by chapter `05`'s seven-step row walk) against each, and emits a defect table naming the broken step, the invariant it violates, and the one-line remediation.

## Steps

### 1. Pin the scenario

Create `walk-worksheet.md` and paste the pinned context and six candidate rows verbatim. Do not edit them yet — the point of pinning is that you walk the exact bytes a hostile reviewer would hand you.

````markdown
# Six-step audit-walk drill — pinned §4 scenario

System under release: `internal-assistant/rc-2026-05-07`, deployment tier T2.
Card variant: `public`. Card id: `card:internal-assistant/v2026-05-07:public`.
Canonical case: `case:internal-assistant/rc-2026-05-07`,
case_content_address = `sha256:6a1e…`.

## Head excerpts (abridged — fields relevant to the walk only)

```yaml
assurance_case:
  case_id: "case:internal-assistant/rc-2026-05-07"
  case_content_address: "sha256:6a1e..."
  discharges:
    - "goal:G1"
    - "goal:G1.S1.G-25059-functional-adequacy"
    - "goal:G1.S1.G-25059-robustness"
    - "goal:G1.S1.G-25059-fairness"
    - "goal:G1.S1.G-25059-transparency"
    - "goal:G1.S1.G-25059-user-controllability"
    - "goal:G1.S4.G-residual-risk"

evidence_pointers:
  claim:qa-r1:
    metric: "macro-F1"
    value: 0.912
    ci_95: [0.897, 0.926]
    evidence_content_address: "sha256:74a1..."
    sacm_artifact_id: "art:eval-report:rc-2026-05-07:gate-fa-01"
  claim:qa-r2:
    metric: "attack-success-rate"
    value: 0.031
    ci_95: [0.019, 0.049]
    evidence_content_address: "sha256:c33d..."
    sacm_artifact_id: "art:redteam-report:rc-2026-05-07:gate-rb-02"
  claim:qa-r3:
    metric: "per-subgroup-F1-disparity"
    value: 0.12
    ci_95: [0.09, 0.14]
    evidence_content_address: "sha256:4a1c..."
    sacm_artifact_id: "art:subgroup-fairness:rc-2026-05-07:gate-fair-01"
  claim:qa-r4:
    metric: "citation-attribution-precision"
    value: 0.87
    evidence_content_address: "sha256:e01d..."
    sacm_artifact_id: "art:transparency-eval:rc-2026-05-07:gate-trans-01"
  claim:qa-r5:
    metric: "override-correctness"
    value: 0.95
    ci_95: [0.92, 0.97]
    evidence_content_address: "sha256:00f0..."
    sacm_artifact_id: "art:control-eval:rc-2026-05-07:gate-ctrl-01"
  claim:qa-r6:
    metric: "pii-in-output-rate"
    value: 0.004
    ci_95: [0.002, 0.007]
    evidence_content_address: "sha256:9ab1..."
    sacm_artifact_id: "art:privacy-eval:rc-2026-05-07:gate-priv-01"
```

## Evidence-store summary (relevant digests only)

| digest          | kind                     | producer_identity              | lineage.dataset | contents (summary)                                    |
|-----------------|--------------------------|--------------------------------|------------------|-------------------------------------------------------|
| sha256:74a1…    | eval-report              | model-evaluation-engineer      | sha256:012c…    | macro-F1 = 0.912, CI [0.897, 0.926] on harm-eval-set/v3.2 |
| sha256:c33d…    | redteam-report           | ai-risk-engineer               | sha256:4b12…    | attack-success-rate = 0.031, CI [0.019, 0.049] on adversarial-eval-set/v2.1 |
| sha256:4a1c…    | subgroup-fairness-report | model-evaluation-engineer      | sha256:012c…    | per-subgroup-F1-disparity = 0.09, CI [0.07, 0.11] on harm-eval-set/v3.2 |
| sha256:e01d…    | transparency-eval        | ai-eval-engineer               | sha256:7700…    | citation-attribution-precision = 0.87 (point estimate, no CI) on citation-eval-set/v1.0 |
| sha256:00f0…    | control-eval             | model-evaluation-engineer      | sha256:88aa…    | override-correctness = 0.95, CI [0.92, 0.97] on override-eval-set/v1.1 |
| sha256:9ab1…    | privacy-eval             | ai-infra-security              | sha256:9933…    | pii-in-output-rate = 0.004, CI [0.002, 0.007] on privacy-eval-set/v2.0 |

## Evidence-contract routing (mod-102 ch. 06 — relevant rows only)

| artefact class                         | expected owner peer track      |
|----------------------------------------|--------------------------------|
| art:eval-report:*:gate-fa-*            | model-evaluation-engineer      |
| art:redteam-report:*:gate-rb-*         | ai-risk-engineer               |
| art:subgroup-fairness:*:gate-fair-*    | model-evaluation-engineer      |
| art:transparency-eval:*:gate-trans-*   | model-evaluation-engineer      |
| art:control-eval:*:gate-ctrl-*         | model-evaluation-engineer      |
| art:privacy-eval:*:gate-priv-*         | ai-infra-security              |

## Candidate §4 rows (as shipped on the card body)

R1. functional-adequacy / task-completion-correctness
    metric: macro-F1 = 0.912, CI [0.897, 0.926], threshold ≥ 0.85
    threshold_rationale: sha256:6dd1…
    eval_report: sha256:74a1…
    reproducibility_bundle: sha256:9922…
    eval_set: harm-eval-set/v3.2 @ sha256:012c…
    sacm_artifact_id: art:eval-report:rc-2026-05-07:gate-fa-01
    case_node: goal:G1.S1.G-25059-functional-adequacy

R2. robustness / adversarial-robustness
    metric: attack-success-rate = 0.029, CI [0.019, 0.049], threshold ≤ 0.05
    threshold_rationale: sha256:aa02…
    eval_report: sha256:c33d…
    reproducibility_bundle: sha256:beef…
    eval_set: adversarial-eval-set/v2.1 @ sha256:4b12…
    sacm_artifact_id: art:redteam-report:rc-2026-05-07:gate-rb-02
    case_node: goal:G1.S1.G-25059-robustness

R3. societal-and-ethical-risk-mitigation / fairness-allocative
    metric: per-subgroup-F1-disparity = 0.12, CI [0.09, 0.14], threshold ≤ 0.10
    threshold_rationale: sha256:bb03…
    eval_report: sha256:4a1c…
    reproducibility_bundle: sha256:cafe…
    eval_set: harm-eval-set/v3.2 @ sha256:012c…
    sacm_artifact_id: art:subgroup-fairness:rc-2026-05-07:gate-fair-01
    case_node: goal:G1.S1.G-25059-fairness

R4. transparency / explicability
    metric: citation-attribution-precision = 0.87, threshold ≥ 0.80
    threshold_rationale: sha256:cc04…
    eval_report: sha256:e01d…
    reproducibility_bundle: sha256:dada…
    eval_set: citation-eval-set/v1.0 @ sha256:7700…
    sacm_artifact_id: art:transparency-eval:rc-2026-05-07:gate-trans-01
    case_node: goal:G1.S1.G-25059-transparency

R5. user-controllability / steerability-and-override
    metric: override-correctness = 0.95, CI [0.92, 0.97], threshold ≥ 0.90
    threshold_rationale: sha256:dd05…
    eval_report: sha256:00f0…
    reproducibility_bundle: sha256:feed…
    eval_set: override-eval-set/v1.1 @ sha256:88aa…
    sacm_artifact_id: art:control-eval:rc-2026-05-07:gate-ctrl-01
    case_node: goal:G1.S1.G-25059-user-intervenability

R6. societal-and-ethical-risk-mitigation / privacy
    metric: pii-in-output-rate = 0.004, CI [0.002, 0.007], threshold ≤ 0.01
    threshold_rationale: sha256:ee06…
    eval_report: sha256:9ab1…
    reproducibility_bundle: sha256:f00d…
    eval_set: privacy-eval-set/v2.0 @ sha256:9933…
    sacm_artifact_id: art:privacy-eval:rc-2026-05-07:gate-priv-01
    case_node: goal:G1.S1.G-25059-privacy
````

Expected: your file carries the pinned scenario and the six rows verbatim and nothing else yet.

### 2. Run the walk against each row

Chapter `03`'s six-step walk (reproduced here, condensed):

1. **Read the claim on the body** — attribute, metric, value, CI, threshold.
2. **Locate the pointer in the head** — `evidence_pointers.<claim-id>` resolves; value and CI on the row match the head entry.
3. **Resolve the pointer in the evidence store** — the digest exists; re-canonicalised bytes re-hash equal; the recorded value, CI, and eval-set match the row.
4. **Verify the producer signature** — the eval record is signed by the peer whose identity matches the evidence-contract routing for the artefact class (mod-102 chapter `06`). A mis-routed producer is an audit finding.
5. **Reach the assurance case** — the `sacm_artifact_id` maps into the case at the row's `case_node`, and the `case_node` string is one the case actually carries (i.e., it appears in `assurance_case.discharges`).
6. **Cross-check the reproducibility bundle** — the bundle digest is present and resolvable; a third-party evaluator could rerun it (mod-104 chapter `03`).

Chapter `05` adds the row-level invariants the walker also enforces — every metric has a CI; every row has a threshold *and* a threshold-rationale content-address; the eval set is pinned by content-address; the row names a case node the case carries.

Append a worksheet with one row per candidate:

```markdown
## Walk worksheet

| Row | Step that breaks | Invariant violated | One-line remediation |
|-----|------------------|--------------------|----------------------|
| R1  |                  |                    |                      |
| R2  |                  |                    |                      |
| R3  |                  |                    |                      |
| R4  |                  |                    |                      |
| R5  |                  |                    |                      |
| R6  |                  |                    |                      |
```

Fill each row from your own walk. Expected shape of the answers (walk first, then compare):

- **R1 — Walk passes. No defect.** Body claim (macro-F1 = 0.912, CI [0.897, 0.926]) matches the head `claim:qa-r1`; the store carries digest `sha256:74a1…` signed by `model-evaluation-engineer` (correct peer for `art:eval-report:*:gate-fa-*`); the stored value and CI match the row; the `sacm_artifact_id` maps into the case at `goal:G1.S1.G-25059-functional-adequacy`, which is in `assurance_case.discharges`; the row names the eval set by content-address and the reproducibility bundle by content-address; threshold rationale is present. All six steps resolve.

- **R2 — Step 2 breaks. Head/body value disagreement.** The row body shows `attack-success-rate = 0.029`; the head's `claim:qa-r2` carries `value: 0.031`. Chapter `03`'s anti-pattern "losing the version pin / rewriting the eval report inside the card" names this directly: the card is a view over the evidence tree, not a re-authoring. The remediation is upstream — either the body is wrong and must match the head (the eval-report in the store carries `0.031`), or the head is wrong and the card has to be re-issued with a new signature after the head is corrected. Rotation of the point estimate on the body alone is not a repair.

- **R3 — Step 3 breaks. Head value disagrees with the evidence store.** The row body and the head both claim `0.12` (above the 0.10 threshold — *and* a fail for the gate, which is a separate concern). But the store's `sha256:4a1c…` carries `per-subgroup-F1-disparity = 0.09, CI [0.07, 0.11]`. The card cannot say what the underlying evidence does not say (chapter `03`). Remediation: re-resolve from the store. If the row's intent was to report the point estimate with its own CI, the mismatch is a producer-side bug; if the intent was to report a *stricter* disparity under a different subgroup definition, the row needs a different eval-report digest and a different `sacm_artifact_id`.

- **R4 — Chapter `05` invariant violated *and* step 4 breaks.** Two defects: (a) the metric row has no CI (chapter `05`'s "point estimate without a CI cannot survive statistical scrutiny" — a row without a CI is not walkable, and indeed the store confirms the eval report was emitted without a CI); (b) the store's `sha256:e01d…` is signed by `ai-eval-engineer`, but the artefact class `art:transparency-eval:*:gate-trans-*` is assigned to `model-evaluation-engineer`. Remediation: ask the `model-evaluation-engineer` peer to re-run the transparency eval with a bootstrap CI and re-issue the report under their signature; the re-signing is a contract-level repair (mod-102 chapter `06`), not a key swap.

- **R5 — Step 5 breaks. `case_node` is not in `discharges`.** The row names `case_node: goal:G1.S1.G-25059-user-intervenability` but `assurance_case.discharges` lists `goal:G1.S1.G-25059-user-controllability` (not intervenability — the two are related ISO/IEC 25059 characteristics, but they are not the same node). Chapter `02`'s head invariant is explicit: "`assurance_case.discharges` maps only to case nodes the assurance case itself carries. If the case has no goal `G1.S1.G-25059-user-intervenability`, the card cannot discharge it; the ingest fails." Remediation: either correct the row to cite `goal:G1.S1.G-25059-user-controllability` (if that is what the eval actually tests), or ask the mod-102 case owner to add `goal:G1.S1.G-25059-user-intervenability` to the case (a case-level change, not a card-level patch).

- **R6 — Step 1 breaks (and the row is fine from step 2 onwards).** The row names *fairness-allocative* as the sub-attribute under `societal-and-ethical-risk-mitigation`, but the metric and sub-attribute mismatch — `pii-in-output-rate` is a *privacy* metric (chapter `05`'s mapping table), not a fairness-allocative one. The row would walk cleanly if its sub-attribute were corrected; as shipped, the reader opening the card at *fairness-allocative* finds a privacy metric. Remediation: fix the sub-attribute to `privacy` so the row's attribute and sub-attribute match the metric family the eval report emits. (Note: this is a chapter `05` "metric-of-convenience" / sub-attribute-labelling defect, not a store-level disagreement — the store is consistent with the metric; it is the row's labelling that is wrong.)

### 3. Enumerate the defects

Append a defects section that names each defect's chapter-sourced rule and the remediation layer:

```markdown
## Defects and remediations

### D1 — R2 (head/body value mismatch)

Rule: chapter `03` "The system card is a view over the evidence tree, not a re-authoring."
Layer: card body or head — resolve upstream, re-sign, re-issue card content-address.

### D2 — R3 (head value disagrees with store)

Rule: chapter `03` "The card cannot say something the underlying evidence does not say."
Layer: head — either re-resolve the pointer to a different eval-report digest that
supports the stated value, or correct the head to match the store.

### D3 — R4a (no CI on quality-attribute metric)

Rule: chapter `05` "Every metric has a CI."
Layer: upstream peer (`model-evaluation-engineer`) must re-run with bootstrap CI;
card cannot ship until the invariant is met.

### D4 — R4b (mis-routed producer)

Rule: chapter `02` "each is signed by a producer whose identity matches the
evidence-contract routing (mod-102 chapter `06`)."
Layer: mod-102 chapter `06` evidence-contract; re-sign under the correct peer's
identity — not a key swap.

### D5 — R5 (`case_node` not in `discharges`)

Rule: chapter `02` "`assurance_case.discharges` maps only to case nodes the
assurance case itself carries."
Layer: case-level — either correct the row's `case_node` or add the node to the
case (mod-102). Not a card-local patch.

### D6 — R6 (sub-attribute mislabelled)

Rule: chapter `05` mapping table (fairness-allocative is a disparity metric;
pii-in-output-rate is a privacy metric; a row that reports privacy data under a
fairness label is misleading the reviewer).
Layer: row labelling. The underlying evidence is consistent with its own stated
metric; only the row's attribute/sub-attribute needs correcting.
```

### 4. Run the reverse walk on R1

Chapter `05` names a reverse walk: an evaluator holding the eval report walks *back* to the card and the case. Append a short reverse-walk exercise for the one row that passed (R1):

```markdown
## Reverse walk — R1

1. Open the bytes at `sha256:74a1…`. The record carries macro-F1 = 0.912,
   CI [0.897, 0.926] on harm-eval-set/v3.2, lineage.evaluator producer
   `model-evaluation-engineer`.
2. Read `lineage.evaluator` and `context.platform`; confirm peer producer.
3. Query the store index by `record_digest = sha256:74a1…` to obtain
   `sacm_artifact_id = art:eval-report:rc-2026-05-07:gate-fa-01`.
4. Query the case at that `sacm_artifact_id`; it maps to
   `goal:G1.S1.G-25059-functional-adequacy`.
5. Query the card by `evidence_pointers.*.evidence_content_address = sha256:74a1…`;
   it maps to `quality_attributes[attribute=functional-adequacy]` on the public
   variant of `card:internal-assistant/v2026-05-07:public`.
6. Open the row on the card body; confirm the public-facing paraphrase matches
   the eval record's content (macro-F1 = 0.912, CI [0.897, 0.926], on
   harm-eval-set/v3.2).
```

### 5. Self-check against chapters `02`, `03`, and `05`

Before closing the file, verify:

- Every row has a step-that-breaks call (R1 is a legitimate "no defect") and every defect cites a specific chapter rule.
- No row's remediation is "patch the card body only" when the defect is upstream — chapter `03` is explicit that the card is a view, not a re-authoring. Upstream defects require upstream fixes and card re-issuance.
- R5's defect is caught by chapter `02`'s head-invariant (`discharges` ↔ case content), not by a §4 content-level check.
- R6 distinguishes "the metric-row's label disagrees with the metric family" (chapter `05`'s mapping table) from "the evidence disagrees with the number" (chapter `03`'s view-not-re-authoring rule).

Append the self-check:

```markdown
## Self-check

- Rows walked: 6 (1 pass, 5 defects).
- Defects by rule-source: R2 (ch. 03), R3 (ch. 03), R4a (ch. 05), R4b (ch. 02),
  R5 (ch. 02), R6 (ch. 05).
- Upstream remediations (producer / case / contract): R2, R3, R4a, R4b, R5.
- Card-local remediations: R6 (row labelling only).
- Reverse walk executed on R1 and reaches the same `evidence_pointers` entry
  the forward walk started from.
```

## Expected output

A single `walk-worksheet.md` file carrying: the pinned scenario (head excerpt, store summary, routing table, six rows); the six-row walk worksheet with step-that-breaks + invariant + remediation; the defect enumeration with chapter-sourced rules and remediation layers; the R1 reverse walk; and the short self-check.

## Checkpoint

You pass this lab if:

- Every row has a classification (pass or one specific step that breaks) whose justification cites a specific chapter `02`, `03`, or `05` rule.
- R2 and R3 are distinguished: R2 is a *body-vs-head* disagreement; R3 is a *head-vs-store* disagreement. The remediations are different.
- R4 raises two separate defects (missing CI *and* mis-routed producer) — a card that fixes only one of them is still broken.
- R5 is caught by walking `discharges` ↔ case content, not by checking the row body alone. The remediation goes to mod-102, not to the card.
- R6 is a *labelling* defect, not a *content* defect; the remediation is on the card row, not upstream.
- The reverse walk on R1 reaches the same `evidence_pointers` entry the forward walk started from, confirming the index-level bijection chapter `05` names.

## Stretch (optional)

- **Draft the ingest-time check for R5's defect.** Chapter `02` says the release-gate walker rejects a card whose `discharges` names a case node the case does not carry. Sketch the five-line check (pseudocode or a shell/Python one-liner) that a walker runs over the pair `(card.assurance_case.discharges, case.nodes)` and reports the specific missing node. This is the automation of the human walk you just ran.
- **Turn R2's defect into a signed-evidence incident report.** The body shows `0.029`; the head shows `0.031`; the store shows `0.031`. Draft a one-page incident report (per the escalation shape from mod-102 chapter `06`) naming the defect, the window during which the broken card was public, the audiences it reached (public, in this case), and the cascade: does the regulator variant inherit the defect? Does the signature on each variant have to be rotated?
- **Walk R4b's remediation end-to-end.** Chapter `02`'s producer-identity rule says re-signing with a different key is not the repair — the evidence contract has to be updated. Sketch the mod-102 chapter `06` contract-level change the program would make (who signs off, in what window, with what diversity-of-evidence check) before the `ai-eval-engineer`-signed transparency-eval could be re-attributed to the `model-evaluation-engineer`. The sketch surfaces that producer identity is *governance*, not just a key.
- **Contrast R6 with a genuine metric-of-convenience defect.** Chapter `05`'s anti-pattern "metric-of-convenience" is about *choosing* a metric because it is easy to compute, not about *labelling* a metric under the wrong sub-attribute. Draft a two-line note that distinguishes the two: R6 is a labelling defect (fix the row); a true metric-of-convenience defect would require re-running under a different metric (fix the eval). The distinction is what separates a card-local repair from a measurement-plan repair.
