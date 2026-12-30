# Lab 03 — Shared-Spine Divergence Drill Across Four Audience Variants

**Estimated duration:** 40 minutes.

## Objective

Chapter `07` names six load-bearing invariants that must stay identical across the four audience variants of a canonical case: the case content-address, the subject content-address, every claim value, every evidence-pointer digest, the regime declarations, and every impact-assessment finding ID. Any divergence is a defeater — the whole card family becomes a defensibility failure a market-surveillance authority under EU AI Act Article 74 catches in a three-step comparison. This lab drills the atomic *divergence-detection* skill: given four pinned head excerpts (one per audience variant), walk chapter `07`'s three-step cross-variant audit walk and find the four deliberately-planted drifts — one in each non-public variant plus one *correct-looking* presentation-layer rounding that passes the walk because the rounding rule is declared.

This lab is guided practice. It does **not** overlap with `exercise-05` (which derives the four variants from the canonical case, authors all four redaction manifests, and produces the `audit-walk.md` end-to-end). This lab fixes the artefacts and focuses on the single atomic skill: *given four heads, name what diverges*.

## Prerequisites

- Chapter [`07-audience-variants-of-one-card.md`](../07-audience-variants-of-one-card.md), especially the "What has to stay identical across all four variants" list (the six invariants) and "The audit walk across variants" section (the three-step walk).
- Chapter [`02-assurance-card-shape-for-external-audiences.md`](../02-assurance-card-shape-for-external-audiences.md) for the head shape and the audience-variant contract.
- Chapter [`06-c2pa-provenance-and-disclosure-tradeoffs.md`](../06-c2pa-provenance-and-disclosure-tradeoffs.md) for the redaction-manifest discipline (every delta between variants is enumerated).
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `spine-check.md` that pins the four head excerpts verbatim, walks chapter `07`'s three-step cross-variant audit, names the four planted drifts (one per non-public variant), and distinguishes them from the one *legal* difference (declared presentation-layer rounding in the board variant) that the walk passes.

## Steps

### 1. Pin the four heads

Create `spine-check.md` and paste the four pinned head excerpts verbatim. Do not edit them yet.

````markdown
# Shared-spine divergence drill — four pinned heads

System under release: `internal-assistant/rc-2026-05-07`, T2 deployment.
Canonical case: `case:internal-assistant/rc-2026-05-07`,
case_content_address = `sha256:6a1e…`.

## Head A — public

```yaml
card:
  schema_version: "assurance-card-v1"
  card_id: "card:internal-assistant/v2026-05-07:public"
  audience: "public"
  produced_at: "2026-05-07T18:00:00Z"
subject:
  kind: "system"
  system_id: "internal-assistant/v2026-05-07"
  content_address: "sha256:a100..."
assurance_case:
  case_id: "case:internal-assistant/rc-2026-05-07"
  case_content_address: "sha256:6a1e..."
  discharges:
    - "goal:G1"
    - "goal:G1.S1.G-25059-functional-adequacy"
    - "goal:G1.S1.G-25059-robustness"
    - "goal:G1.S4.G-impact-F-014-evaluated"
    - "goal:G1.S4.G-impact-F-021-evaluated"
regime:
  eu_ai_act:
    system_category: "high-risk-annex-III-3(a)"
    articles: ["9", "10", "11", "13", "15", "17"]
  iso_iec_42001:
    clauses: ["6.1", "7.5", "8.1", "9.1", "9.2"]
  iso_iec_42005:
    impact_assessment_id: "iai:internal-assistant/rc-2026-05-07"
  iso_iec_25059:
    quality_attributes_covered:
      ["functional-adequacy", "robustness", "transparency",
       "user-controllability", "societal-and-ethical-risk-mitigation"]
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
impact_assessment:
  findings:
    - finding_id: "imp:IAI-2026-05-07:F-014"
      severity: "moderate"
      likelihood: "likely"
    - finding_id: "imp:IAI-2026-05-07:F-021"
      severity: "moderate"
      likelihood: "possible"
redaction_manifest:
  variant: "public"
  omitted_fields: []     # public is the baseline
```

## Head B — regulator

```yaml
card:
  schema_version: "assurance-card-v1"
  card_id: "card:internal-assistant/v2026-05-07:regulator"
  audience: "regulator"
subject:
  kind: "system"
  system_id: "internal-assistant/v2026-05-07"
  content_address: "sha256:a100..."
assurance_case:
  case_id: "case:internal-assistant/rc-2026-05-07"
  case_content_address: "sha256:6a1e..."
  discharges:
    - "goal:G1"
    - "goal:G1.S1.G-25059-functional-adequacy"
    - "goal:G1.S1.G-25059-robustness"
    - "goal:G1.S4.G-impact-F-014-evaluated"
    - "goal:G1.S4.G-impact-F-021-evaluated"
regime:
  eu_ai_act:
    system_category: "high-risk-annex-III-3(a)"
    articles: ["9", "10", "11", "13", "15", "17"]
  iso_iec_42001:
    clauses: ["6.1", "7.5", "8.1", "9.1", "9.2"]
  iso_iec_42005:
    impact_assessment_id: "iai:internal-assistant/rc-2026-05-07"
  iso_iec_25059:
    quality_attributes_covered:
      ["functional-adequacy", "robustness", "transparency",
       "user-controllability", "societal-and-ethical-risk-mitigation"]
evidence_pointers:
  claim:qa-r1:
    metric: "macro-F1"
    value: 0.91       # <--- note
    ci_95: [0.897, 0.926]
    evidence_content_address: "sha256:74a1..."
    sacm_artifact_id: "art:eval-report:rc-2026-05-07:gate-fa-01"
  claim:qa-r2:
    metric: "attack-success-rate"
    value: 0.031
    ci_95: [0.019, 0.049]
    evidence_content_address: "sha256:c33d..."
    sacm_artifact_id: "art:redteam-report:rc-2026-05-07:gate-rb-02"
impact_assessment:
  findings:
    - finding_id: "imp:IAI-2026-05-07:F-014"
      severity: "moderate"
      likelihood: "likely"
    - finding_id: "imp:IAI-2026-05-07:F-021"
      severity: "moderate"
      likelihood: "possible"
# redaction_manifest for this variant is in variant-regulator/redaction-manifest.yaml
```

## Head C — third-party-evaluator

```yaml
card:
  schema_version: "assurance-card-v1"
  card_id: "card:internal-assistant/v2026-05-07:third-party"
  audience: "third-party-evaluator"
subject:
  kind: "system"
  system_id: "internal-assistant/v2026-05-07"
  content_address: "sha256:a100..."
assurance_case:
  case_id: "case:internal-assistant/rc-2026-05-07"
  case_content_address: "sha256:6a1e..."
  discharges:
    - "goal:G1"
    - "goal:G1.S1.G-25059-functional-adequacy"
    - "goal:G1.S1.G-25059-robustness"
    - "goal:G1.S4.G-impact-F-014-evaluated"
    - "goal:G1.S4.G-impact-F-021-evaluated"
regime:
  eu_ai_act:
    system_category: "high-risk-annex-III-3(a)"
    articles: ["9", "10", "11", "13", "15", "17"]
  iso_iec_42001:
    clauses: ["6.1", "7.5", "8.1", "9.1", "9.2"]
  iso_iec_42005:
    impact_assessment_id: "iai:internal-assistant/rc-2026-05-07"
  iso_iec_25059:
    quality_attributes_covered:
      ["functional-adequacy", "robustness", "transparency",
       "user-controllability", "societal-and-ethical-risk-mitigation"]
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
    evidence_content_address: "sha256:c33d9..."     # <--- note
    sacm_artifact_id: "art:redteam-report:rc-2026-05-07:gate-rb-02"
impact_assessment:
  findings:
    - finding_id: "imp:IAI-2026-05-07:F-014"
      severity: "moderate"
      likelihood: "likely"
    - finding_id: "imp:IAI-2026-05-07:F-021"
      severity: "moderate"
      likelihood: "possible"
access:
  evaluation_agreement_content_address: "sha256:eac0..."
```

## Head D — board

```yaml
card:
  schema_version: "assurance-card-v1"
  card_id: "card:internal-assistant/v2026-05-07:board"
  audience: "board"
subject:
  kind: "system"
  system_id: "internal-assistant/v2026-05-07"
  content_address: "sha256:a100..."
assurance_case:
  case_id: "case:internal-assistant/rc-2026-05-07"
  case_content_address: "sha256:6a1e..."
  discharges:
    - "goal:G1"
    - "goal:G1.S1.G-25059-functional-adequacy"
    - "goal:G1.S1.G-25059-robustness"
    - "goal:G1.S4.G-impact-F-014-evaluated"
    - "goal:G1.S4.G-impact-F-021-evaluated"
regime:
  eu_ai_act:
    system_category: "high-risk-annex-III-3(a)"
    articles: ["9", "10", "11", "13", "15", "17"]
  iso_iec_42001:
    clauses: ["6.1", "7.5", "8.1", "9.1", "9.2"]
  iso_iec_42005:
    impact_assessment_id: "iai:internal-assistant/rc-2026-05-07"
  iso_iec_25059:
    quality_attributes_covered:
      ["functional-adequacy", "robustness", "transparency",
       "user-controllability", "societal-and-ethical-risk-mitigation"]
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
rounding:
  rule: "one-decimal-percent"
  applied_to: ["body.§4.traffic-light-dashboard", "body.§1.headline-metrics"]
impact_assessment:
  findings:
    - finding_id: "imp:IAI-2026-05-07:F-14"     # <--- note
      severity: "moderate"
      likelihood: "likely"
    - finding_id: "imp:IAI-2026-05-07:F-021"
      severity: "moderate"
      likelihood: "possible"
```
````

Expected: your file carries the four heads verbatim.

### 2. Walk chapter `07`'s three-step cross-variant audit

The walk (chapter `07`'s "The audit walk across variants"):

1. **Compare the `subject.content_address` across all four variants.** All identical, or defect.
2. **Compare reported values of every claim across variants.** Numbers identical, or declared via `rounding.rule` + `rounding.applied_to` (head still carries full-precision value), or defect.
3. **Read every non-public variant's `redaction_manifest`.** Every delta between the public variant and the non-public variants is enumerated with a reason and a rationale pointer. A delta that is not enumerated is a defeater.

Also walk the six load-bearing invariants (chapter `07`'s "What has to stay identical"):

- i. Canonical case content-address (`assurance_case.case_content_address`).
- ii. Subject content-address (`subject.content_address`).
- iii. Claim values (metric values and CIs on `evidence_pointers.*`).
- iv. Evidence-pointer digests (`evidence_content_address`).
- v. Regime declarations (`regime.*`).
- vi. Impact-assessment finding IDs.

Append a six-invariant comparison table:

```markdown
## Six-invariant comparison

| Invariant                          | Head A (public) | Head B (regulator) | Head C (third-party) | Head D (board) | Identical? |
|-----------------------------------|-----------------|--------------------|----------------------|----------------|------------|
| i.  case_content_address          |                 |                    |                      |                |            |
| ii. subject.content_address       |                 |                    |                      |                |            |
| iii-a. claim:qa-r1 value          |                 |                    |                      |                |            |
| iii-b. claim:qa-r2 value          |                 |                    |                      |                |            |
| iv-a. claim:qa-r1 digest          |                 |                    |                      |                |            |
| iv-b. claim:qa-r2 digest          |                 |                    |                      |                |            |
| v.  regime.eu_ai_act.articles     |                 |                    |                      |                |            |
| vi-a. finding F-014 id            |                 |                    |                      |                |            |
| vi-b. finding F-021 id            |                 |                    |                      |                |            |
```

Fill the table and note the Identical? column as `yes`, `no (defect)`, or `no (declared rounding)`. Expected answers (fill yours first, then compare):

- **i. case_content_address:** `sha256:6a1e…` on all four heads. Identical.
- **ii. subject.content_address:** `sha256:a100…` on all four heads. Identical.
- **iii-a. claim:qa-r1 value (macro-F1):** `0.912` on A, C, D; `0.91` on B. **Defect — regulator variant diverges on claim value.** The regulator variant has no `rounding` block, so this is *not* declared presentation-layer rounding. The chapter `07` invariant is violated: the head still has to carry the full-precision value, and the regulator variant has the loosest confidentiality regime and the longest reading budget — rounding here helps no one. Remediation: correct Head B's `claim:qa-r1.value` to `0.912`; re-sign the regulator variant; re-issue.
- **iii-b. claim:qa-r2 value (attack-success-rate):** `0.031` on all four. Identical.
- **iv-a. claim:qa-r1 digest:** `sha256:74a1…` on all four. Identical.
- **iv-b. claim:qa-r2 digest:** `sha256:c33d…` on A, B, D; `sha256:c33d9…` on C. **Defect — third-party variant diverges on evidence-pointer digest.** A digit was added, creating a different content-address. Chapter `07`'s invariant iv is explicit: "The evidence node behind a claim is the same content-address on every variant. A regulator opening the regulator variant reads the same digest a researcher opening the public variant reads." A reviewer following Head C's pointer resolves to a different (or non-existent) record and cannot verify. Remediation: correct Head C's `claim:qa-r2.evidence_content_address` to `sha256:c33d…`; re-sign; re-issue.
- **v. regime.eu_ai_act.articles:** `["9","10","11","13","15","17"]` on all four. Identical.
- **vi-a. finding F-014 id:** `imp:IAI-2026-05-07:F-014` on A, B, C; `imp:IAI-2026-05-07:F-14` on D. **Defect — board variant diverges on finding ID.** Chapter `07`'s invariant vi is explicit: "A finding `imp:IAI-2026-05-07:F-014` on the public variant is the same finding under the same ID on the regulator, third-party, and board variants." The IDs are identifiers, not display strings; shortening `F-014` to `F-14` creates a distinct, non-matching identifier that will not resolve in the impact-assessment document. Remediation: correct Head D's finding ID to `imp:IAI-2026-05-07:F-014`; re-sign; re-issue.
- **vi-b. finding F-021 id:** `imp:IAI-2026-05-07:F-021` on all four. Identical.

### 3. Note the one legal difference

The board variant carries a `rounding.rule: "one-decimal-percent"` block with `applied_to: [...]` naming where rounding is applied in the body. The full-precision claim values (`0.912`, `0.031`) are still in the head's `evidence_pointers`. Chapter `07` names this explicitly: "Numbers are identical on all four; rounding is allowed only in the presentation layer of the board variant, and the head still carries `0.912`. If rounding is applied, the variant declares the rounding rule."

Append a legal-difference note:

```markdown
## Legal differences

- Board variant (Head D) carries `rounding.rule: "one-decimal-percent"` and
  `rounding.applied_to: ["body.§4.traffic-light-dashboard",
  "body.§1.headline-metrics"]`. The head still carries `0.912` under
  `claim:qa-r1.value` and `0.031` under `claim:qa-r2.value`; the rounding is
  a body-side presentation choice that the head declares. This is NOT a
  defect — it is chapter 07's named exception.
- Head C declares `access.evaluation_agreement_content_address` — this is a
  variant-specific access field (chapter 07's third-party section names it)
  and does not break the shared-spine invariants.
```

### 4. Write the three-step audit verdict

Chapter `07` says the verdict is one of `AUDIT WALK: PASS` or `AUDIT WALK: FAIL — <reason>`. Append the audit-walk section:

```markdown
## Audit walk

### Step 1 — compare `subject.content_address`

- Head A: sha256:a100…
- Head B: sha256:a100…
- Head C: sha256:a100…
- Head D: sha256:a100…

Result: identical.

### Step 2 — compare reported values of every claim

- `claim:qa-r1.value`:  A=0.912, B=0.91 (NOT declared), C=0.912, D=0.912
  → divergence in Head B without a `rounding.rule` block to declare it.
- `claim:qa-r2.value`:  A=0.031, B=0.031, C=0.031, D=0.031 → identical.
- `claim:qa-r1.evidence_content_address`: all identical.
- `claim:qa-r2.evidence_content_address`: A=sha256:c33d…, B=sha256:c33d…,
  C=sha256:c33d9… (extra digit), D=sha256:c33d… → divergence in Head C.
- Board variant's rounding is declared in `rounding.rule` and
  `rounding.applied_to`; head still carries full precision — legal.

Result: two defects (Head B claim value, Head C evidence digest).

### Step 3 — read every non-public variant's `redaction_manifest`

- Head B references `variant-regulator/redaction-manifest.yaml` (out of band
  for this excerpt — assume the manifest exists). The regulator variant's
  manifest would carry `unredact` rows against the public baseline; no row
  is expected to say "we rounded down a claim value," because rounding
  outside the declared `rounding.rule` is a defect, not a redaction.
- Head C's third-party manifest (out of band) would carry `unredact` rows
  for reproducibility content; no row would say "we changed the evidence
  digest," because changing the digest is a defect, not a redaction.
- Head D's board manifest (out of band) would carry `restructure` and
  `redact` rows for decision-oriented content; no row would say "we changed
  a finding ID," because changing an identifier is a defect, not a
  redaction.

Invariant vi additionally catches: Head D's finding ID `F-14` versus the
public `F-014` is not a redaction — it is a divergence on an identifier that
the chapter 07 invariant requires to be identical across variants. No
redaction-manifest row can rescue it; the ID must match.

Result: three defects total (B value drift, C digest drift, D finding-ID
drift) — none covered by a redaction manifest.

## Verdict

AUDIT WALK: FAIL — three shared-spine divergences:
  (1) Head B (regulator): claim:qa-r1.value = 0.91 vs. canonical 0.912;
      no `rounding.rule` to declare it.
  (2) Head C (third-party): claim:qa-r2.evidence_content_address
      diverges from the public variant's digest by one character.
  (3) Head D (board): impact-assessment finding ID uses F-14 instead of
      the canonical F-014.

Remediation (chapter 07 says to fix upstream, not paper over in the
manifest): correct each defect in the offending variant's head, re-sign
the canonicalised head+body pair of that variant, and re-issue with a new
content-address. Do NOT silently rewrite the public variant to match the
drifts — the public variant is the canonical baseline.
```

### 5. Self-check against chapter `07`

Before closing the file, verify:

- All six invariants are compared across all four heads (nine rows in the invariant table).
- The legal board-variant rounding is explicitly distinguished from the defect in Head B (Head D declares the rule and preserves the full-precision value; Head B rounds without declaring).
- The third-party extra digit is caught at step 2 of the walk, not step 1 — the subject content-address is unchanged; only the *evidence-pointer digest* diverges. The two levels of digest matter differently.
- The board finding-ID drift is treated as an identifier divergence, not a text-display difference — chapter `07`'s invariant vi says finding IDs must be identical across variants.
- The audit-walk verdict names three defects, not two, and each one points at the specific head that carries it. Reporting "the board variant failed" without naming the field is not a useful finding.

Append a short self-check:

```markdown
## Self-check

- Six invariants compared across four heads: 9-row table filled.
- Defects caught: 3 (Head B rounding-without-declaration; Head C evidence
  digest divergence; Head D finding ID divergence).
- Legal difference recognised: board variant's declared
  `rounding.rule`/`rounding.applied_to` with full-precision retained in
  the head.
- Each defect points at the specific head carrying it and the invariant
  it violates (iii, iv, vi respectively).
- Remediation is upstream per chapter 07's rule ("fix it upstream rather
  than papering over it in the manifest"); the public variant stays
  canonical.
```

## Expected output

A single `spine-check.md` file carrying: the four pinned head excerpts; the nine-row six-invariant comparison table; the legal-difference note (board rounding); the three-step audit-walk record with a `FAIL` verdict and three named defects, each with the invariant it violates and the remediation layer; and the short self-check.

## Checkpoint

You pass this lab if:

- All four heads are compared on every one of the six invariants and the Identical? column is filled with `yes`, `no (defect)`, or `no (declared rounding)` for each row.
- Head B's `0.91` vs. canonical `0.912` is caught as a claim-value divergence (invariant iii) — specifically distinguished from declared presentation-layer rounding because Head B has no `rounding.rule` block.
- Head C's `sha256:c33d9…` vs. `sha256:c33d…` is caught as an evidence-pointer digest divergence (invariant iv), not a subject-address divergence.
- Head D's `F-14` vs. `F-014` is caught as an impact-assessment finding-ID divergence (invariant vi), and the remediation preserves `F-014` as the canonical identifier.
- The board variant's declared `rounding.rule` is recognised as the chapter `07` exception — *not* a defect — and the full-precision value's continued presence in the head is noted.
- The audit-walk verdict reads `AUDIT WALK: FAIL` and names three specific defects, each to a specific head and a specific invariant.
- No remediation says "fix the public variant to match the non-public drifts" — the public variant is the baseline; drifts in non-public variants are repaired in those variants.

## Stretch (optional)

- **Write the three re-signing orders.** Each defective variant has to be re-signed after remediation. Chapter `07` says "editing any variant invalidates its signature; a new content-address is required." Draft a three-row order: `variant`, `head-field-to-change`, `new signature required (yes/no)`, `new content-address required (yes/no)`, `redaction manifest re-signature required (yes/no)`. All three answers are `yes` for each row — show your working.
- **Simulate one more drift and catch it.** Deliberately introduce a *fourth* drift into one of the heads — e.g., add `goal:G1.S2.G-25059-reliability` to Head B's `discharges` list without also adding it to the case's actual node list. Walk the three-step audit again and catch it; this one lands on chapter `02`'s head-invariant ("`discharges` maps only to case nodes the case itself carries"), not on one of the six chapter `07` spine invariants. Note the distinction: not every head-invariant failure is a spine invariant failure, but every spine failure is a defeater.
- **Draft the one-paragraph market-surveillance finding.** Imagine an Article 74 reviewer wrote a one-paragraph finding on this card family. Author the paragraph in 60–120 words: what the reviewer compared, what diverged, and what the regulator asks for next (typically: re-submission within a named window, with a statement of root cause and the signed re-issued variants). The exercise forces a compact account of the three specific defects and how they compound into a defensibility failure.
- **Build the single-screen spine-check dashboard.** Chapter `07` names the index — `subject.content_address` → all four variants. Sketch a minimal dashboard view (pseudocode or a table layout) that, given the shared-subject digest, shows the six invariants across the four variants side-by-side with a red cell on any divergence. This is the automation of the walk you just ran by hand.
