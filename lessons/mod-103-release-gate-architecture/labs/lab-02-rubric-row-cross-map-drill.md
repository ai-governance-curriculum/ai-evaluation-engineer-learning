# Lab 02 — Cross-Map a Second Rubric Row Through Six Frameworks

**Estimated duration:** 45 minutes.

## Objective

Chapter `02` provides one fully worked rubric row — `GATE-FA-01`, the customer-intent classifier's per-class F1 criterion at T2. This lab drills the atomic *cross-mapping* skill by (a) reproducing that row verbatim as the pinned source, and (b) authoring **one new row in a different ISO/IEC 25059 dimension** against the same system, with the same column schema, and the same discipline on sub-characteristic citation, MEASURE sub-category identifier, EU AI Act article, ISO/IEC 42001 clause, and owner peer track. Then run a two-direction audit: every column resolves to the standard it cites, and every citation is a stable identifier rather than a topic.

This lab is guided practice. It does **not** overlap with `exercise-02` (which produces the full rubric for the system designed in exercise `01` across all six dimensions, plus the coverage-balance audit and a dimension-balance defence memo). It operates on a single new row so you can concentrate on the *atomic* column-filling discipline — specifically the two chapter `02` failure modes it most directly drills: "cross-mapping to a topic instead of a sub-category identifier" and "confusing 25010 characteristics with 25059 additions."

## Prerequisites

- Chapter `02-iso-25059-quality-rubric.md`, with particular attention to:
  - "What ISO/IEC 25059 actually adds" (the six AI-adapted dimensions).
  - "Building the rubric — column headers" (the thirteen-column schema).
  - "Cross-mapping — a worked row" (the `GATE-FA-01` example).
  - "Common failure modes" (the four patterns the audit catches).
- Chapter `03-mapping-into-iso-42001-clauses-8-and-9.md`, through "Clause 8 — Operation" and "Clause 9 — Performance evaluation" — enough to pick the correct clause for the row you author.
- The NIST AI RMF Playbook's MEASURE section index (accessible via mod-101 chapter `02`'s resource list) — the Playbook is the source of truth for sub-category identifiers. If you have no connectivity, chapter `02`'s "What NIST AI RMF MEASURE actually asks for" section names enough identifiers to complete the lab (`MEASURE-2.5`, `MEASURE-2.6`, `MEASURE-2.7`, `MEASURE-2.8`, `MEASURE-2.9`, `MEASURE-2.10`, `MEASURE-2.11`, `MEASURE-2.12`, `MEASURE-3.1`, `MEASURE-3.2`, `MEASURE-3.3`, `MEASURE-4.1`, `MEASURE-4.2`).
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `rubric-rows.md` that pins chapter `02`'s worked `GATE-FA-01` row verbatim, adds one new row — `GATE-ROB-01` — in a different 25059 dimension (**Robustness**) against the same customer-intent classifier at T2, and closes with a per-column self-audit.

## Steps

### 1. Pin the chapter `02` worked row

Create `rubric-rows.md` and reproduce the worked row from chapter `02`'s "Cross-mapping — a worked row" section verbatim. Do not paraphrase — the purpose of the pinned source is that a reviewer can compare your new row's shape against the canonical one.

```markdown
# Rubric rows — chapter 02 worked example + one new row

System under release: customer-intent classifier (chapter 02 worked example).
Deployment surface: T2 (staged rollout to majority production).

## Pinned source — GATE-FA-01 (verbatim from chapter 02)

| Column                   | Content                                                                                                          |
|--------------------------|------------------------------------------------------------------------------------------------------------------|
| Criterion ID             | GATE-FA-01                                                                                                       |
| 25059 dimension          | Functional adequacy                                                                                              |
| 25059 sub-characteristic | Functional correctness (per 25010) and appropriateness recognisability (25059 extension where relevant)          |
| NIST AI RMF MEASURE      | MEASURE-2.5 (evaluation involving external sources / representative-of-intended-use)                             |
| EU AI Act article        | Article 15(1) accuracy                                                                                           |
| ISO 42001 clause         | 8.1 (operational control), 9.1 (monitoring, measurement, analysis, evaluation)                                   |
| Sector rule              | N/A (customer-service classifier, not regulated sector)                                                          |
| Metric                   | Per-class F1 with 95% bootstrap CI, n=10_000 resamples, per MOD-EVAL evidence-contract v1 §4                     |
| Threshold                | Point-estimate >= 0.85 *and* CI lower-bound >= 0.83, on calibration-set v3                                       |
| Hard / soft              | Hard — Article 15(1) accuracy is a statute obligation for high-risk systems                                      |
| Owner peer track         | model-evaluation-engineer (L30)                                                                                  |
| Evidence pointer         | Artifact:eval-report-rc-<hash>.json, SACM C1.1.15.a                                                              |
```

Expected: the file carries the header, the system-under-release block, and the pinned row.

### 2. Pick a new dimension and draft the row's skeleton

The six 25059 dimensions chapter `02` emphasises are: **Functional adequacy** (already pinned), **Robustness**, **Transparency**, **Controllability**, **Adaptability**, and **Appropriate use of data**. For this lab you will author a **Robustness** row — the dimension chapter `02` says is where 25059 bites deepest, because "a system can be highly accurate on a benchmark and fragile under any drift."

Draft the skeleton with the thirteen columns from chapter `02`'s column-header table, and nothing else yet:

```markdown
## New row — GATE-ROB-01

| Column                   | Content                                           |
|--------------------------|---------------------------------------------------|
| Criterion ID             | GATE-ROB-01                                       |
| 25059 dimension          |                                                   |
| 25059 sub-characteristic |                                                   |
| NIST AI RMF MEASURE      |                                                   |
| EU AI Act article        |                                                   |
| ISO 42001 clause         |                                                   |
| Sector rule              |                                                   |
| Metric                   |                                                   |
| Threshold                |                                                   |
| Hard / soft              |                                                   |
| Owner peer track         |                                                   |
| Evidence pointer         |                                                   |
```

### 3. Fill the row, one column at a time, with the chapter-`02` discipline

Fill each column. The guidance below is paraphrased from chapter `02`'s "Populating the rubric — the six dimensions, worked / Robustness" subsection and the worked-row discipline notes; do not look at step 4 (the filled example) until you have your own attempt written.

Column-by-column prompts:

- **25059 dimension.** `Robustness`. Chapter `02` says this is explicitly *not* a subset of accuracy.
- **25059 sub-characteristic.** Pick the specific sub-characteristic. For a customer-intent classifier at T2, robustness-under-distribution-shift (an AI-specific 25059 addition) is the typical pick. If your row targets adversarial robustness specifically, note that; chapter `02` says ISO/IEC 24029-2 provides the deeper methodology behind neural-network robustness measurement.
- **NIST AI RMF MEASURE.** Chapter `02` names the specific sub-categories that cover robustness: `MEASURE-2.6` (safety), `MEASURE-2.7` (security and resilience — cites AI 100-2), `MEASURE-2.10` (privacy — where the robustness slice touches it), `MEASURE-2.11` (environmental). Pick *one* and cite its identifier, not its topic.
- **EU AI Act article.** Chapter `02` says Article 15(1) robustness is the primary statute hook; Article 15(4) cybersecurity attaches when the robustness slice is adversarial. Cite the sub-paragraph, not just "Article 15."
- **ISO 42001 clause.** Chapter `02` says robustness rows typically land on clause 8.1 (operational control) and clause 8.3 (impact assessment during operation). Chapter `03`'s 8.3 hook confirms: "treatment-effectiveness measurement at each gate" for risk mitigations is the direct hook.
- **Sector rule.** For a customer-intent classifier not in a regulated sector, this is `N/A`. If you re-target this row to a sector-regulated deployment (SR 11-7 for a banking classifier, FDA GMLP for a medical-device classifier), populate the column with the specific clause.
- **Metric.** A statistical quantity *and* its estimator. Example shapes: accuracy delta under a stress-set, adversarial-attack-success rate on threat-model T with a CI, stability under input perturbation per 24029-2. The metric must be named by the model-eval or risk-engineer peer's contract clause.
- **Threshold.** A pass level — point estimate and (where applicable) a CI bound. Chapter `01` says a threshold without an estimator is a wish, not a criterion.
- **Hard / soft.** With a one-line justification citing the statute / harm / internal-goal. At T2, Article 15(1) robustness is a statute hook — Hard is the default.
- **Owner peer track.** Chapter `02`'s robustness subsection says: "The risk engineer owns the adversarial and harm-driven slice; the model-eval engineer owns the statistical warrant on the robustness metric; the MLSec peer owns the security / supply-chain slice." Pick one owner; if the row is contested (e.g., the threat-model definition sits with risk and the statistical warrant sits with model-eval), *split the row into two* per chapter `02`'s "handing the same row to two peer tracks" failure mode. For this lab, author one single-owner row; the split-row case is a stretch.
- **Evidence pointer.** The SACM `Artifact` ID and the peer's evidence-contract clause the row resolves to.

### 4. Reference-filled row (compare against your attempt)

Only once you have your own row written, compare against this reference. Differences are not failures per se — the test is whether every column in your row cites a stable identifier at the right altitude.

```markdown
## New row — GATE-ROB-01 (reference-filled)

| Column                   | Content                                                                                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Criterion ID             | GATE-ROB-01                                                                                                                                                                   |
| 25059 dimension          | Robustness                                                                                                                                                                    |
| 25059 sub-characteristic | Robustness under distribution shift (25059 AI-specific addition), with a secondary citation to 24029-2 for the neural-network robustness methodology                          |
| NIST AI RMF MEASURE      | MEASURE-2.7 (security and resilience — cites NIST AI 100-2's adversarial-ML taxonomy)                                                                                         |
| EU AI Act article        | Article 15(1) robustness; secondary citation Article 15(4) cybersecurity                                                                                                      |
| ISO 42001 clause         | 8.1 (operational control), 8.3 (impact assessment during operation — treatment-effectiveness measurement)                                                                     |
| Sector rule              | N/A (customer-service classifier, not regulated sector)                                                                                                                       |
| Metric                   | Attack-success rate on threat-model T (AI 100-2 category subset per risk-engineer contract v1 §3) with 95% bootstrap CI, n=10_000 resamples, per MOD-EVAL contract v1 §5       |
| Threshold                | Point-estimate attack-success-rate <= 5% *and* CI upper-bound <= 7%, on threat-model T canary slice                                                                           |
| Hard / soft              | Hard — Article 15(1) robustness is a statute obligation for high-risk systems at T2; harm-inventory row R-prompt-injection-2 ties the threshold to a committed-prevention case |
| Owner peer track         | ai-risk-engineer (L25) — threat-model definition; row paired with a model-evaluation-engineer (L30) row for the statistical warrant (see split-row note below)                 |
| Evidence pointer         | Artifact:redteam-report-rc-<hash>.json, SACM C1.1.15.b; paired statistical-warrant Artifact:robustness-eval-rc-<hash>.json                                                     |
```

Split-row note: chapter `02` says "Handing the same row to two peer tracks" is a failure mode; contested rows split into two. The robustness row above *is* contested (the threat-model definition is risk's, the statistical warrant on the attack-success-rate CI is model-eval's). The reference row records this as "row paired with a model-evaluation-engineer row for the statistical warrant"; the paired row is a stretch (step 6).

### 5. Self-audit — the chapter `02` failure modes

Chapter `02`'s "Common failure modes" lists four patterns. Walk them against your row and record the result:

```markdown
## Self-audit against chapter 02's failure modes

| # | Failure mode                                                                | Pass / fail on your GATE-ROB-01 row | Notes                                                                                                                              |
|---|-----------------------------------------------------------------------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Cross-mapping to a topic instead of a sub-category identifier               |                                     | Did you write `MEASURE-2.7` or "MEASURE — security"?                                                                              |
| 2 | Choosing one 25059 characteristic and pretending it's the rubric            |                                     | This is a rubric-level failure; not applicable to a single-row audit, but note which other dimensions a full rubric would add.    |
| 3 | Confusing 25010 characteristics with 25059 additions                        |                                     | Is "robustness under distribution shift" a 25059 addition or a 25010 inheritance? Chapter `02`: 25059 adds this one explicitly.    |
| 4 | Missing the sector rule column                                              |                                     | `N/A` is a documented answer; is yours cited?                                                                                     |
| 5 | Handing the same row to two peer tracks                                     |                                     | If contested, is the row split or paired with a note that it is?                                                                  |
```

Fill each `Pass / fail` cell. Expected: all five pass if the row is authored to the chapter `02` discipline. If any fails, revise the row — do not just note the failure.

### 6. Cross-check against chapter `03`'s clause mapping

The ISO 42001 clause column in a rubric row is what chapter `03`'s audit walk reads. Confirm:

- Your row's clause citation (`8.1` and typically `8.3` or `9.1` for robustness) is a clause chapter `03` says robustness rows feed. Chapter `03`'s "Clause 8 — Operation / 8.3 hooks" names "treatment-effectiveness measurement at each gate" as the direct hook for guardrail-eval, red-team retest, and the risk-engineer L25 evidence contract — which is exactly what this row discharges.
- Your row's monitored-characteristic (metric + threshold) feeds chapter `03`'s clause-9.1 loop, i.e. the "rubric rows tagged `continuous` (drift, calibration, guardrail-effectiveness) point at mod-110 dashboards." Note whether your `GATE-ROB-01` row is per-release-candidate or continuous.

Record the cross-check in a two-line summary:

```markdown
## Chapter 03 cross-check

- 8.3 hook: the row's attack-success-rate metric is a treatment-effectiveness
  measurement on threat-model T; chapter 03 names this directly as 8.3 input.
- 9.1 hook: the row is continuous (adversarial-attack-success rate is also a
  post-market signal mod-110 watches); mark the row `continuous` so it streams
  into the mod-110 dashboards.
```

## Expected output

A single `rubric-rows.md` file, roughly one page, that:

- Pins chapter `02`'s `GATE-FA-01` row verbatim.
- Adds a `GATE-ROB-01` row in the Robustness dimension against the same system, authored to the thirteen-column schema.
- Contains the five-row self-audit against chapter `02`'s failure modes, all passing.
- Contains the two-line chapter `03` cross-check tying the row to clause 8.3 and clause 9.1.

## Checkpoint

You pass this lab if:

- Every column in your `GATE-ROB-01` row is populated with a stable identifier (sub-category ID, Article sub-paragraph, clause number), not a topic.
- The 25059 sub-characteristic cites a 25059 addition where appropriate (not a 25010 inheritance under a 25059 label).
- The metric column names both the metric *and* its estimator (chapter `01`'s threshold-is-wish rule applied).
- The hard/soft call cites a statute, a harm-inventory row, or an internal-goal — not "important" or "nice-to-have."
- The owner-peer column is a single peer track, with a note if the row is contested and would need to be split.
- The self-audit shows pass on all five failure-mode checks.

## Stretch (optional)

- **Split the contested row.** Author the paired model-evaluation-engineer row (`GATE-ROB-01b`?) that discharges the statistical warrant on the attack-success-rate CI. The two rows share the Criterion ID stem and the 25059 dimension but differ on Owner peer track, Metric (threat-model definition vs. statistical estimator), and Evidence pointer. This previews chapter `04`'s cross-peer consistency section.
- **Add a Transparency row** for the same system — the model / system / dataset card coverage criterion from chapter `02`'s Transparency subsection. Target MEASURE-2.8 (explainability/interpretability) or MEASURE-4.2 (documentation and communication); cite EU AI Act Article 13 and ISO/IEC 42001 clause 7.4 or 8.1. The owner-peer column should point at mod-105 for the template and the analyst (or AI-eval engineer) for the "Performance" section.
- **Walk the sector overlay.** Suppose the same classifier is retargeted to a banking use-case under SR 11-7 (model-risk management). Which rubric rows gain a sector-rule column? Which rows gain an independent-validation obligation (chapter `01`'s T4 shape)? Note the deltas in one short paragraph.
- **Retirement column.** Add a column for how the row's evidence contract is retired when the system leaves the release-assurance program's scope. This is exercise `02`'s stretch goal and previews mod-112.
