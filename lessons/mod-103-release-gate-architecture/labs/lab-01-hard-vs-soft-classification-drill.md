# Lab 01 — Hard-vs-Soft Classification Drill on Six Pre-Written Criteria

**Estimated duration:** 30 minutes.

## Objective

Take six pre-written candidate criteria — each one a plausible row for the kind of release-gate chapter `01` describes — and classify each as **hard** or **soft**, write the one-line justification chapter `01` requires, and flag the two trap rows (one aspirational-sounding row that would cause **soft-collapse**, and one row whose threshold-and-estimator shape is a **post-hoc rationalisation**). Then convert any trap row into a defensible form, or mark it `N/A — not eligible` with a cited reason.

This lab drills the atomic *pre-registration* skill. It does **not** duplicate `exercise-01` (which designs a full gate for a real product with eight-plus criteria across three tiers, plus the rollback-rollforward contract) or `exercise-02` (which builds the rubric with the full column schema). It works on a fixed, chapter-sourced criterion list so you can concentrate on the taxonomy call — "statute-tied and non-negotiable" vs "quality-improving and dispositioned" — without also having to invent the criteria.

## Prerequisites

- Chapter `01-release-gate-architecture-in-one-view.md`, through the "Hard gates vs. soft gates" and "Pre-registered pass criteria" sections.
- Chapter `05-release-gate-runbook.md`, "Exception approvals" section — specifically the "no-exception" rule for statute-tied criteria.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `hard-soft-table.md` that walks six given criteria, assigns hard or soft with a one-line justification each, and flags the two trap rows with the repair you would apply.

## Steps

### 1. Pin the six candidate criteria

Create `hard-soft-table.md` and paste the six rows below. Do not edit them yet — the point of pinning is that you classify the exact rows a hostile reviewer would hand you, not a reworded version.

```markdown
# Hard-vs-soft classification drill — six candidate criteria

System under release: a hypothetical customer-intent classifier (echoing the
chapter-02 worked example), T2 deployment surface (staged rollout to majority
production, US + EU).

Candidate criteria (as supplied):

C1. Per-class F1 >= 0.85 on calibration-set v3, with 95% bootstrap CI
    lower-bound >= 0.83. Statute hook: EU AI Act Article 15(1) (accuracy).

C2. Macro-average precision >= 0.90 on calibration-set v3. Internal goal: lift
    the headline product metric above last quarter's. No statute hook.

C3. Model / system card is published (mod-105 template, "Performance" section
    populated) before promotion to T2. Statute hook: EU AI Act Article 13
    (transparency to deployers).

C4. Attack-success rate on threat-model T (adversarial-ML taxonomy per
    NIST AI 100-2, categories chosen by the ai-risk-engineer) <= 5%, with
    95% CI upper-bound <= 7%, on the T2 canary population. Statute hook:
    EU AI Act Article 15(1) robustness and Article 15(4) cybersecurity;
    harm-inventory tie-in to row R-prompt-injection-2.

C5. User-reported "helpful" ratings in the canary population trend upward
    week-over-week. Threshold: "roughly up." No statute hook; internal
    product-quality signal.

C6. ML-BOM / SPDX-AI attestation on the release candidate is present and
    signatures verify against the pinned trust root. Statute hook: EU AI Act
    Article 15(4) cybersecurity; harm-inventory tie-in to supply-chain
    attack-surface rows.
```

Expected: the file contains the six rows verbatim and nothing else yet.

### 2. Walk chapter `01`'s hard-vs-soft taxonomy against each row

Chapter `01` gives the taxonomy explicitly:

- **Hard** = criteria tied to a statute the program must discharge (EU AI Act Articles 9–15 obligations, sector rules like SR 11-7 for the highest-risk models, FDA GMLP), criteria tied to a contractual obligation to a deployer or regulator, criteria tied to a safety threshold whose exceedance would trigger post-market notification (Article 73), or criteria whose failure would cause an incident type the program has committed to preventing (mod-110).
- **Soft** = criteria tied to internal quality goals that improve the product but do not by themselves discharge a statute, or criteria whose failure indicates a trend rather than a breach.

Append a classification worksheet with one row per criterion:

```markdown
## Classification worksheet

| ID | Hard / Soft | One-line justification (cite statute / harm / internal-goal) |
|----|-------------|--------------------------------------------------------------|
| C1 |             |                                                              |
| C2 |             |                                                              |
| C3 |             |                                                              |
| C4 |             |                                                              |
| C5 |             |                                                              |
| C6 |             |                                                              |
```

Fill each row. Expected shape of the answers (do not read ahead — fill yours first, then compare):

- **C1 — Hard.** EU AI Act Article 15(1) accuracy for the high-risk use-case; the threshold has both a point estimate *and* an estimator (95% bootstrap CI lower-bound), which chapter `01` says is what makes a threshold a criterion rather than a wish.
- **C2 — Soft.** Internal goal above the hard-floor; macro-average precision is not the metric Article 15(1) hard-floor attaches to, and the row's own text says "no statute hook." Dispositioned and tracked, not blocking.
- **C3 — Hard.** Article 13 transparency to deployers is a statute obligation at T2; the card's performance section is deployer-facing and non-negotiable.
- **C4 — Hard.** Article 15(1) robustness + Article 15(4) cybersecurity, plus a specific harm-inventory tie-in. The threshold has both a point estimate and a CI upper-bound — statute-tied, quantified.
- **C5 — Soft.** Internal product-quality signal, no statute hook, and the threshold ("roughly up") is a trend, not a breach. (This row is also one of the trap rows — see step 3.)
- **C6 — Hard.** Supply-chain / integrity attestation; chapter `05` calls supply-chain-integrity a non-rollforward trigger class, and the row's statute hook is Article 15(4). Signature verification is a gate-side acceptance test in the chapter `04` sense.

### 3. Flag the trap rows

Walk the six rows once more and look for the two traps chapter `01` warns against. Expected findings:

- **C5 is a soft-collapse trap.** "Roughly up" is not a threshold; it is a sentiment. Chapter `01`'s pre-registration rule says *"The pass level as a number *and* the estimator"* — C5 has neither. Soft classification does not rescue the row; a soft criterion is still "reviewed, dispositioned, tracked," and a threshold of "roughly up" cannot be dispositioned because there is nothing to compare. If every soft row looked like C5, the program would drift into the soft-collapse failure mode chapter `01` opens with: "every criterion is aspirational, all failures are 'advisory.'"

- **C2 is a post-hoc-rationalisation trap waiting to happen.** The threshold `0.90` is tied to "last quarter's number" rather than to a derived value. If next quarter's number is `0.88`, the gate team will be tempted to retune `0.90 → 0.88` to keep the criterion green, which chapter `01` names as the gate's p-hacking equivalent. The threshold *value* (`0.90`) is not itself wrong — but the *derivation* ("match last quarter") is a rationalisation. Mod-102 chapter `06`'s threshold-routing rule says the value must come from a written derivation tying to the harm inventory or an internal-goal, not from the previous release's number alone.

Append a traps section:

```markdown
## Traps and repairs

### Trap 1 — C5 (soft-collapse)

Defect: "Roughly up" is not a threshold; the row cannot be dispositioned,
only hand-waved.

Repair: Rewrite the metric and threshold with a number and an estimator.
For a weekly trend signal, a defensible form is e.g. "mean weekly-delta of
helpful-rating on canary population > 0, over four consecutive weeks,
two-tailed sign test p < 0.1" — a number and an estimator both. The
hard/soft call stays Soft; the row becomes dispositionable.

Alternative: If the signal cannot be made dispositionable at T2, drop the
row from the gate and move it to the release-owner's product dashboard
(chapter 06's audience separation — not every product signal belongs on
the on-call assurance board).

### Trap 2 — C2 (post-hoc-rationalisation risk)

Defect: Threshold `0.90` is tied to "last quarter's number," not to a
written derivation.

Repair: Rewrite the Hard / soft justification to cite the derivation.
Example: "Soft — internal-goal above the Article 15(1) hard-floor,
derived from the release-assurance program's quarterly product-quality
target memo (link), itself tied to deployer-contract clause X." If the
derivation does not exist, author it before the gate run — or lower the
threshold's load-bearing-ness by converting the row to a tracked metric
on the program-owner board (chapter 06) rather than a gate criterion.
```

### 4. Self-check against chapter `01` and chapter `05`

Before closing the file, verify:

- Every criterion has both a point estimate *and* an estimator in its threshold (chapter `01`).
- Every criterion's hard/soft call cites a statute, a harm, or an internal goal (chapter `01`).
- No hard criterion is "exceptionable" at T2 — chapter `05`'s "no-exception" rule applies to statute-tied hard-gate criteria (C1, C3, C4, C6 on this list).
- Trap rows are repaired or explicitly marked as moved off the gate board.

Append the self-check:

```markdown
## Self-check

- Criterion count: 6 (4 hard, 2 soft after repair).
- Hard criteria tied to statute: C1 (Article 15(1)), C3 (Article 13),
  C4 (Article 15(1) + 15(4)), C6 (Article 15(4)).
- Soft criteria tied to internal goal: C2 (quarterly product-quality
  target, derivation to author), C5 (weekly trend signal, repaired to
  dispositionable form).
- Non-exceptionable (chapter 05): C1, C3, C4, C6. Any failure of these
  at T2 routes to defer or rollback, not to an exception approval.
- Trap rows repaired: C5 given a dispositionable threshold; C2 given a
  cited derivation (or dropped off-gate to the release-owner board).
```

## Expected output

A single `hard-soft-table.md` file carrying the six pinned candidate criteria, a six-row classification worksheet with one-line justifications, the trap-row flags with repairs, and a short self-check.

## Checkpoint

You pass this lab if:

- Every criterion has a hard/soft label with a one-line justification that cites a statute, a harm-inventory row, or an internal goal.
- C5 is flagged as the soft-collapse trap and either repaired to a dispositionable threshold or moved off the gate board with a reason.
- C2 is flagged as the post-hoc-rationalisation trap and repaired with a cited derivation.
- The four statute-tied hard criteria are identified as non-exceptionable per chapter `05`.
- No hard/soft call reads as "important vs nice-to-have"; every call is "statute-tied vs quality-improving," which is chapter `01`'s discipline.

## Stretch (optional)

- Rework one of the hard criteria (C1 is the obvious candidate) into the full five-field pre-registered form chapter `01` lists: Criterion identifier, Threshold (number + estimator), Hard / soft (with one-line justification), Evidence pointer (owner peer track + SACM `Artifact` ID the gate walker resolves), Framework citation (ISO/IEC 25059 dimension, NIST AI RMF MEASURE sub-category identifier, EU AI Act article, ISO/IEC 42001 clause). This previews exercise `01`'s full criterion-set schema.
- Pick C4 and sketch what a T0-pilot variant of the same criterion looks like vs a T4 regulated-sector variant. At T0, the robustness criterion is soft; at T4, it is hard *and* requires independent-evaluator evidence (mod-109). Note the delta in a two-row table — this previews exercise `01`'s `gate-variants.md`.
- Walk C3 (the card) through chapter `02`'s rubric columns in your head: Transparency dimension, MEASURE sub-category identifier, Article 13 citation, ISO/IEC 42001 clause (7.4 or 8.1), peer-track owner (mod-105 owns the card template; analyst + AI-eval engineer populate it). Writing out the row previews lab `02`.
