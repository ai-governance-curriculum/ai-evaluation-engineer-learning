# Lab 01 — Pin One Obligation Across All Four Map Layers (Single-Row Drill)

**Estimated duration:** 60 minutes.

## Objective

Chapters `02`–`07` layer four frames onto the map: (1) EU AI Act anchor, (2) NIST AI RMF + GenAI Profile cross-framework spine, (3) ISO/IEC 42001 / 23894 / 42005 / 25059 / 24029-2 audit spine, (4) jurisdictional overlays (US-side + non-EU) plus Singapore AI Verify interoperability. Chapter `08` then fixes the row schema the four layers all land on. The module's six exercises each walk one of those layers across *many* rows; this lab drills the atomic opposite skill — *pinning a single obligation end-to-end across all four layers at once* — so that when exercise `02` or `05` adds a layer to many rows at scale, the per-row discipline is already automatic.

This lab is guided practice. It does **not** overlap with `exercise-01` (which authors the EU AI Act anchor slice from scratch for an invented system), `exercise-02` (which extends every row with NIST RMF + GenAI Profile), `exercise-03` (ISO), `exercise-04` (US overlay), `exercise-05` (non-EU overlay), or `exercise-06` (AI Verify). Those exercises operate on scenarios *you* invent at many rows. This lab operates on a *fixed* obligation (Article 15 robustness for a GenAI-augmented CV-screening system — the chapter `03` and chapter `04` worked example) so you can concentrate on the single-row cross-layer skill.

## Prerequisites

- Chapter [`02-eu-ai-act-obligations-to-deliverables.md`](../02-eu-ai-act-obligations-to-deliverables.md), especially the Article 15 section (deliverables, owner, trap on 15(4) online-learning) and the row-shape table.
- Chapter [`03-nist-ai-rmf-crosswalk-with-genai-profile.md`](../03-nist-ai-rmf-crosswalk-with-genai-profile.md), especially the "Article 15 → MEASURE-2.5 / 2.6 / 2.7" sub-section, the GenAI-Profile row block, and the AI 100-2 adversarial-ML taxonomy overlay.
- Chapter [`04-iso-clauses-crosswalk.md`](../04-iso-clauses-crosswalk.md), especially the worked example at "Article 15 robustness end-to-end" and the 25059 / 24029-2 cross-tags.
- Chapter [`05-us-state-and-city-overlay.md`](../05-us-state-and-city-overlay.md) EEOC section (for the sibling-cross-reference).
- Chapter [`06-non-eu-jurisdictional-overlay.md`](../06-non-eu-jurisdictional-overlay.md) UK ICO + Australia VAISS sub-sections (for the sibling-cross-reference).
- Chapter [`07-singapore-ai-verify-interoperability.md`](../07-singapore-ai-verify-interoperability.md), especially the "Compose points with the anchor" table and the "When AI Verify is not enough" section.
- Chapter [`08-map-schema-and-emission.md`](../08-map-schema-and-emission.md) row schema and canonical-JSON rules.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `row-worksheet.md` that carries the fixed obligation in five expanding shapes — the anchor row, the anchor+RMF row, the anchor+RMF+ISO row, the anchor+RMF+ISO+overlays row, and the final canonical row with AI Verify interop — plus a self-check that confirms every field on the final row is sourced from a specific chapter passage.

## Fixed scenario

System: `cv-screening-tool/rc-2026-03-11`. Provider: ACME Hiring Technologies. Deployer surface: EU + UK + US (national, including NY jurisdictions) + AU + BR. Annex III typing: point 4(a) employment / recruitment. GenAI-augmented (an LLM drafts screening reasons). Deployment tier: tier-2 (from `mod-108`'s planned scheme).

Obligation under the microscope: **Article 15 robustness** — "robustness of the AI system, including resilience against attempts by unauthorised third parties to alter the use, outputs, or performance" (Article 15(1)(4)(5)).

Deliverable the row will point at: `robustness-evaluation-report-v3.md` (owned by `model-evaluation-engineer`, signed by `ai-evaluation-engineer`).

## Steps

### 1. Pin the scenario and the obligation

Create `row-worksheet.md` and paste the scenario fixture verbatim at the top so the walker sees the exact bytes:

```markdown
# Row drill — fixed scenario

System: cv-screening-tool/rc-2026-03-11
Provider: ACME Hiring Technologies (dual-hat where ACME operates its own US deployment)
Deployment surface: EU + UK + US (national; NY jurisdictions present) + AU + BR
Annex III typing: point 4(a) employment / recruitment
GenAI status: GenAI-augmented (LLM drafts screening reasons; classifier does the ranking)
Deployment tier: tier-2

Obligation under drill:
  EU AI Act Article 15(1)(4)(5) — robustness, including resilience against
  attempts by unauthorised third parties to alter use, outputs, or performance.

Deliverable:  robustness-evaluation-report-v3.md
owner_role:   model-evaluation-engineer
signing_role: ai-evaluation-engineer
```

Expected: the file carries the fixture and nothing else yet.

### 2. Shape 1 — the anchor row (EU AI Act only)

Chapter `02`'s row shape names the mandatory fields for the anchor layer. Draft the row in YAML — one anchor-only pass, nothing from later chapters yet. Append to `row-worksheet.md`:

````markdown
## Shape 1 — anchor row (EU AI Act only)

```yaml
obligation_id: eu-ai-act.art15.robustness-report
instrument: eu-ai-act-2024-1689
instrument_version_pin: "OJ L 2024/1689 as published 2024-07-12"
article_or_clause: "Article 15(1)(4)(5)"
obligation_summary: >
  Robustness of the AI system, including resilience against attempts by
  unauthorised third parties to alter the use, outputs, or performance.
applies_when:
  - condition: "high-risk provider under Annex III point 4(a) employment"
    determined_by: legal-counsel
    determination_date: 2026-01-20
    determination_evidence_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000001
deliverable: robustness-evaluation-report-v3.md
deliverable_kind: report
owner_role: model-evaluation-engineer
signing_role: ai-evaluation-engineer
tier_applicability: [tier-1, tier-2, tier-3]
status: open
evidence_pointer: sha256:0000000000000000000000000000000000000000000000000000000000000002
notes: |
  Article 15(4) online-learning resilience clause applies if the classifier
  updates on deployment traffic (it does not here — frozen weights per release).
  Article 15(5) attack sub-rows are added as children of this row.
```
````

Self-check: the row names an obligation, a deliverable, an owner, a tier set, a status, and carries a placeholder pointer plus a trap note. Every field has a concrete value — no `TBD`.

### 3. Shape 2 — add the NIST RMF + GenAI Profile cross-tag

Chapter `03`'s "Article 15 (accuracy, robustness, cybersecurity) → MEASURE-2.5, MEASURE-2.6, MEASURE-2.7" sub-section names the primary and sibling sub-categories for the robustness row. The GenAI-Profile overlay adds prompt-injection / jailbreak / hallucination-in-safety-critical-outputs under MEASURE-2.6 and MEASURE-2.7. AI 100-2 provides the taxonomy label.

Extend the row. Append:

````markdown
## Shape 2 — anchor + NIST RMF + GenAI Profile + AI 100-2

```yaml
# ... fields from Shape 1 unchanged ...
sibling_nist_rmf:
  - MEASURE-2.6        # safety / robustness under stress
  - MEASURE-2.13       # measurement efficacy (is the robustness battery representative?)
sibling_nist_ai_600_1:
  - risk: information-security
    rationale: >
      LLM reasoning component is exposed to prompt-injection attempts in the
      screening-reason draft; GenAI-Profile places this under MEASURE-2.6 / 2.7.
    suggested_actions: ["<!-- needs-research: pin to current AI 600-1 Playbook action IDs -->"]
  - risk: confabulation
    rationale: >
      Robustness of the reason-draft under paraphrased / perturbed CVs is a
      hallucination-adjacent concern for the reason text (though the ranking
      decision remains classifier-driven).
nist_playbook_version: "<!-- needs-research: pin the AI 600-1 version current at authoring -->"
sibling_nist_ai_100_2:
  - branch: evasion / black-box
    rationale: "adversarial perturbation of CV text to flip the ranking"
  - branch: extraction / black-box
    rationale: "prompt-injection attempts to extract the system prompt from the reason-draft LLM"
  - branch: poisoning
    rationale: "flagged as separate sub-row; this row does not cover it (training-data provenance)"
```
````

Self-check: the row names *two* RMF sub-categories (the Playbook is many-to-many; chapter `03` is explicit a single ID is under-specified), the GenAI-Profile risks are identified with rationale, the AI 100-2 branches are named and *coverage gaps* are explicit (poisoning is flagged as not covered, not silently absent), and the Playbook / AI 600-1 version pin is marked `needs-research` rather than guessed.

### 4. Shape 3 — add the ISO clause spine and the method references

Chapter `04`'s worked example and its "ISO/IEC 25059 — SQuaRE quality-attribute vocabulary" + "ISO/IEC 24029-2 — Robustness of neural networks (method)" sections give the exact tag set for the Article 15 robustness row. Clause 8.2 is operational execution; clause 9.1 is performance evaluation; 25059 5.x is the quality characteristic; 24029-2 is the method of record.

Extend the row. Append:

````markdown
## Shape 3 — add ISO clause spine

```yaml
# ... fields from Shapes 1–2 unchanged ...
sibling_iso_clauses:
  - "ISO/IEC 42001:2023 8.2"         # operational execution of the AI risk assessment
  - "ISO/IEC 42001:2023 9.1"         # monitoring, measurement, analysis, evaluation
  - "ISO/IEC 25059:2023 5.x robustness"
  - "ISO/IEC 24029-2:2023 clause 7"  # empirical methods (perturbation classes)
  - "ISO/IEC 23894:2023 6.5"         # risk analysis method ref
iso_soa_status:
  "ISO/IEC 42001:2023 A.6":
    status: in-scope
    note: "AI system life-cycle / impact-assessment control grouping declared applicable in ACME SoA v2026-01"
```
````

Self-check: the clause set names *operational* (8.2) and *performance-evaluation* (9.1) clauses — not only 6.1 (which chapter `04`'s trap paragraph calls out explicitly: "A row that only tags 6.1 has not actually shown its evaluation happened"). 25059 names the quality characteristic the metric reports *against*; 24029-2 names the method the metric is *measured by*. Annex A carries an `soa_status` sub-field because Annex A is selectable per SoA (chapter `04` trap paragraph).

### 5. Shape 4 — add jurisdictional overlays (US-side + non-EU)

The US-side overlay from chapter `05` adds EEOC adverse-impact sub-rows for an employment system; chapter `06`'s UK and Australia sub-sections add UK ICO fairness-review and Australia VAISS testing-and-monitoring sub-rows. For the robustness row specifically, the overlay relation is *contributes-to*: the robustness report is one input to the fairness / adverse-impact deliverables (a model whose outputs flip under adversarial perturbation has a robustness concern that can cascade into a fairness concern), but the overlay rows have their own primary deliverables.

Extend the row. Append:

````markdown
## Shape 4 — add jurisdictional overlays

```yaml
# ... fields from Shapes 1–3 unchanged ...
sibling_jurisdictions:
  - instrument: eeoc-2023-adverse-impact-guidance
    row: eeoc.title-vii.adverse-impact
    relation: contributes-to
    rationale: >
      Robustness evidence shows whether screening outcomes are stable under
      adversarial perturbations; a non-robust classifier is a cascade-risk for
      the UGESP four-fifths analysis. The overlay row's primary deliverable is
      eeoc-adverse-impact-report-v<N>.md, not this row's report.
  - instrument: uk-ico-ai-guidance
    row: uk-ico.ai-guidance.fairness-review
    relation: contributes-to
    rationale: >
      ICO fairness review consumes the robustness report as input; the UK row's
      deliverable is uk-fairness-review-v<N>.md, not this report.
  - instrument: au-vaiss
    row: au-vaiss.g4.testing-and-monitoring
    relation: shares-deliverable
    rationale: >
      VAISS guardrail 4 (testing, evaluation, monitoring) is discharged in part
      by the same robustness report; the cross-reference is a shares-deliverable
      relation, not a contributes-to.
```
````

Self-check: each sibling carries an explicit `relation` from chapter `08`'s enum (`shares-deliverable | contributes-to | overlaps-partially | supersedes | superseded-by`). The EEOC relation is `contributes-to` (not `shares-deliverable`), because the UGESP four-fifths analysis has a *different* primary deliverable and its own prescribed methodology — chapter `05`'s "Enforcement mismatches" and chapter `07`'s UGESP caveat paragraph both bear on this. The VAISS relation is `shares-deliverable` because VAISS guardrail 4 is discharged by the same robustness artefact.

### 6. Shape 5 — add Singapore AI Verify interoperability and finalise

Chapter `07`'s "Compose points with the anchor" table lists Robustness, Safety, and Security as the AI Verify principles the Article 15 rows contribute to. The toolkit's test IDs for perturbation-class robustness and adversarial-example resilience attach here; where the system includes an LLM (this one does), Project Moonshot additionally supplies the LLM-specific red-team battery. The one-run-many-rows discipline requires the test IDs and the report pointer to be *the same pointer* as the one other rows (fairness, data governance, security) attach to, where those rows draw from the same AI Verify run.

Extend the row to its final shape:

````markdown
## Shape 5 — final row with AI Verify interoperability

```yaml
obligation_id: eu-ai-act.art15.robustness-report
schema_version: "1.2.0"
map_id: assurance-map/cv-screening-tool/v2026-03-11
map_version: "2026-03-11"

# --- Provenance of the obligation ---
instrument: eu-ai-act-2024-1689
instrument_version_pin: "OJ L 2024/1689 as published 2024-07-12"
article_or_clause: "Article 15(1)(4)(5)"
obligation_summary: >
  Robustness of the AI system, including resilience against attempts by
  unauthorised third parties to alter the use, outputs, or performance.
applies_when:
  - condition: "high-risk provider under Annex III point 4(a) employment"
    determined_by: legal-counsel
    determination_date: 2026-01-20
    determination_evidence_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000001

# --- Deliverable ---
deliverable: robustness-evaluation-report-v3.md
deliverable_kind: report
evidence_pointer: sha256:0000000000000000000000000000000000000000000000000000000000000002
owner_role: model-evaluation-engineer
signing_role: ai-evaluation-engineer
signing_state:
  signed_at: 2026-03-04T11:42:09Z
  signature_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000003

# --- NIST crosswalk ---
sibling_nist_rmf: [MEASURE-2.6, MEASURE-2.13]
sibling_nist_ai_600_1:
  - risk: information-security
    suggested_actions: ["<!-- needs-research: pin AI 600-1 Playbook actions current at authoring -->"]
  - risk: confabulation
    suggested_actions: ["<!-- needs-research: pin AI 600-1 Playbook actions current at authoring -->"]
nist_playbook_version: "<!-- needs-research: pin to current AI 600-1 version -->"
sibling_nist_ai_100_2:
  - branch: evasion / black-box
  - branch: extraction / black-box
  - branch: poisoning / out-of-scope
    rationale: "covered by eu-ai-act.art10.lineage-manifest row, not here"

# --- ISO crosswalk ---
sibling_iso_clauses:
  - "ISO/IEC 42001:2023 8.2"
  - "ISO/IEC 42001:2023 9.1"
  - "ISO/IEC 25059:2023 5.x robustness"
  - "ISO/IEC 24029-2:2023 clause 7"
  - "ISO/IEC 23894:2023 6.5"
iso_soa_status:
  "ISO/IEC 42001:2023 A.6": {status: in-scope, note: "AI life-cycle / impact grouping"}

# --- Jurisdictional siblings ---
sibling_jurisdictions:
  - {instrument: eeoc-2023-adverse-impact-guidance, row: eeoc.title-vii.adverse-impact, relation: contributes-to}
  - {instrument: uk-ico-ai-guidance, row: uk-ico.ai-guidance.fairness-review, relation: contributes-to}
  - {instrument: au-vaiss, row: au-vaiss.g4.testing-and-monitoring, relation: shares-deliverable}

# --- AI Verify interoperability ---
interop_ai_verify_principles: [robustness, safety, security]
interop_ai_verify_test_ids:
  - "<!-- needs-research: pin toolkit test IDs for perturbation-class robustness current at authoring -->"
  - "<!-- needs-research: pin toolkit test IDs for adversarial-example resilience current at authoring -->"
interop_mgf_building_block: operations-management
interop_mgf_genai_dimension: testing-and-assurance
interop_ai_verify_report_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000004#/results/robustness
project_moonshot_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000005#/suites/prompt-injection
interop_gap: null

# --- Release-gate wiring ---
tier_applicability: [tier-1, tier-2, tier-3]
gate_dependency: blocking
status: open
status_last_verified: 2026-03-04
status_next_verify_by: 2026-09-04

# --- Residual (empty — no waiver) ---
residual: {description: null, accepted_by: null, accepted_at: null, escalation_owner: null, review_by: null}

# --- Notes ---
notes: |
  Article 15(4) online-learning resilience clause does not apply (frozen
  weights per release). Poisoning branch is deliberately out-of-scope here —
  covered by the Article 10 lineage-manifest row.
```
````

Self-check: the final row carries all nine column groups from chapter `08`'s schema — provenance, deliverable, NIST, ISO, jurisdictional siblings, AI Verify, gate wiring, residual, notes. `status: open` is honest (the deliverable is pending the release-gate run that signs it); `interop_gap: null` is honest (the toolkit covers this row); the `needs-research` markers are explicit where identifiers must be pinned from external sources at authoring time, per the chapter guidance.

### 7. Canonical-JSON sketch

Chapter `08`'s "Emission format" section specifies: YAML for authoring, canonical JSON for validation / signing / storage, with lexicographically-sorted keys, UTF-8 / no BOM / LF, no trailing-zero numerics, ISO-8601 `Z`, trimmed strings. Append a short canonical-JSON sketch for the first six fields of your final row so the reviewer can verify you understand the emission discipline:

````markdown
## Canonical-JSON sketch (first six fields, keys sorted)

```json
{
  "applies_when": [
    {
      "condition": "high-risk provider under Annex III point 4(a) employment",
      "determination_date": "2026-01-20",
      "determination_evidence_ptr": "sha256:0000000000000000000000000000000000000000000000000000000000000001",
      "determined_by": "legal-counsel"
    }
  ],
  "article_or_clause": "Article 15(1)(4)(5)",
  "deliverable": "robustness-evaluation-report-v3.md",
  "deliverable_kind": "report",
  "instrument": "eu-ai-act-2024-1689",
  "instrument_version_pin": "OJ L 2024/1689 as published 2024-07-12"
}
```
````

Self-check: keys are lexicographically sorted at every level (including inside `applies_when[0]`), the date is a bare ISO date (no time component where the schema expects date-only), the digest matches the `^sha256:[0-9a-f]{64}` regex, and no trailing commas or inline comments survive.

### 8. Field-source self-check

Append a table that names, for each field group on the final row, the exact chapter passage it is sourced from. The purpose of the self-check is to show that *no field is invented* — every field has a chapter home.

```markdown
## Field-source self-check

| Field group                | Chapter sourced from                                               |
|----------------------------|--------------------------------------------------------------------|
| obligation_id / instrument / article_or_clause | ch. 02, Article 15 row shape                     |
| applies_when + determination trail             | ch. 08, row-schema constraints                   |
| deliverable + owner_role + signing_role        | ch. 02, Article 15 "Deliverables" and "Owner"    |
| sibling_nist_rmf                               | ch. 03, Article 15 crosswalk sub-section         |
| sibling_nist_ai_600_1 (confabulation / infosec)| ch. 03, GenAI-Profile overlay paragraph          |
| sibling_nist_ai_100_2 (evasion / extraction)   | ch. 03, AI 100-2 overlay sub-section             |
| sibling_iso_clauses (42001 8.2 / 9.1)          | ch. 04, worked example + ISO traps paragraph     |
| ISO 25059 5.x robustness                       | ch. 04, 25059 sub-section                        |
| ISO 24029-2 clause 7                           | ch. 04, 24029-2 sub-section                      |
| iso_soa_status                                 | ch. 04, Annex A trap paragraph                   |
| sibling_jurisdictions (EEOC contributes-to)    | ch. 05, EEOC + chapter 08 relation enum          |
| sibling_jurisdictions (UK ICO fairness)        | ch. 06, UK ICO sub-section                       |
| sibling_jurisdictions (AU VAISS g4)            | ch. 06, Australia VAISS sub-section              |
| interop_ai_verify_principles / test_ids / ptr  | ch. 07, compose-points table + MGF-GenAI         |
| project_moonshot_ptr                           | ch. 07, Project Moonshot paragraph               |
| interop_mgf_genai_dimension                    | ch. 07, MGF-GenAI dimensions list                |
| tier_applicability / gate_dependency / status  | ch. 08, status-semantics + gate-dependency       |
| residual                                       | ch. 08, residual block                           |
| canonical-JSON emission rules                  | ch. 08, "Emission format" paragraph              |
```

Any row in the table whose chapter home you cannot name is a field you invented — fix it before shipping the worksheet.

### 9. Walk the row against a hostile reviewer's question list

Append a short Q&A that pre-answers the five questions a reviewer is most likely to ask (sourced from the chapters' trap paragraphs). Each answer cites the chapter passage.

```markdown
## Reviewer Q&A

Q1. Why does the row tag two RMF sub-categories, not one?
A1. Chapter `03`'s "Worked example" and "Where the crosswalk breaks down" sections
    are explicit: the crosswalk is many-to-many; a single sub-category under-covers.
    MEASURE-2.6 is the primary (safety / robustness); MEASURE-2.13 covers whether
    the robustness battery is representative of the deployment surface.

Q2. Why does the row tag 42001 clause 8.2 and 9.1, but not clause 6.1?
A2. Chapter `04`'s ISO-traps paragraph names this: 6.1 is *planning*; 8.2 is
    *execution*; 9.1 is *performance evaluation*. A report deliverable has executed
    the evaluation and reported on it, so 8.2 and 9.1 are the correct clauses. 6.1
    would be the tag if the deliverable were the risk-management plan, not the
    report.

Q3. Why is the EEOC sibling relation 'contributes-to' and not 'shares-deliverable'?
A3. Chapter `05`'s EEOC section and the "Cross-references back to the EU AI Act
    anchor" paragraph treat the EEOC UGESP analysis as a distinct primary
    deliverable (eeoc-adverse-impact-report-v<N>.md) with a prescribed
    methodology. Chapter `07`'s "When AI Verify is not enough" reinforces that
    UGESP has specified group definitions and analysis paths. The robustness
    report feeds the UGESP analysis; it does not share its deliverable.

Q4. Why does the row carry a project_moonshot_ptr in addition to the AI Verify
    report pointer?
A4. Chapter `07`'s MGF-GenAI paragraph names Project Moonshot as the LLM-specific
    evaluation-battery reference; where the system includes an LLM (this row does
    — the reason-draft LLM), the Article 15 cybersecurity and robustness sub-rows
    carry a project_moonshot_ptr in addition to the general AI Verify report
    pointer. The two pointers resolve to different sub-artefacts.

Q5. Why is interop_gap null here when other Article 15 sub-rows (data poisoning,
    reason-code fidelity) have non-null gaps?
A5. The chapter `07` toolkit catalogue covers perturbation-class robustness and
    adversarial-example resilience — the two tests this row's deliverable
    reports against. The interop_gap on this row is therefore null. Chapter `07`
    enumerates the four gap categories (prescribed-methodology, certified-body,
    substantive-content, bespoke-fidelity) and none of them apply to a general
    robustness deliverable executed via the toolkit.
```

## Expected output

A single `row-worksheet.md` file carrying: the fixed-scenario fixture; the five expanding row shapes (anchor-only → anchor+RMF → anchor+RMF+ISO → anchor+RMF+ISO+overlays → final with AI Verify); a canonical-JSON sketch of the first six fields; the field-source self-check table; and the reviewer Q&A.

## Checkpoint

You pass this lab if:

- Shape 1 compiles against chapter `02`'s row-shape table — every mandatory anchor field has a concrete value; nothing is `TBD`.
- Shape 2 names *two* RMF sub-categories (not one) and records the GenAI-Profile risks with rationale; the AI 100-2 branches are enumerated with coverage gaps made explicit (poisoning is called out as out-of-scope-for-this-row, not silently absent).
- Shape 3's ISO tags include clause 8.2 *and* 9.1 (operational + performance-evaluation), not only 6.1 — if you tagged 6.1 you re-read chapter `04`'s ISO-traps paragraph. Annex A carries an `soa_status` sub-field.
- Shape 4's jurisdictional siblings use the chapter `08` relation enum, and the EEOC relation is `contributes-to` (not `shares-deliverable`) — because UGESP has prescribed methodology and its own primary deliverable.
- Shape 5 carries all nine column groups from the chapter `08` row schema and `needs-research` markers are explicit where an external identifier must be pinned at authoring time (not fabricated).
- The canonical-JSON sketch has keys lexicographically sorted at every level and digests that match the schema regex.
- The field-source self-check names a chapter home for every field group on the final row. A field whose home you cannot name is invented — remove it.
- The reviewer Q&A pre-answers the five chapter-sourced reviewer questions with specific chapter passage citations.

## Stretch (optional)

- **Extend the row to a GPAI-with-systemic-risk shape.** Chapter `03`'s GenAI-Profile and chapter `07`'s MGF-GenAI dimensions overlap with `mod-111`'s GPAI Article 55 rows. Sketch the additional fields this row would carry if ACME's reason-draft LLM crossed the systemic-risk threshold (Hiroshima Code of Conduct citation, Article 55 adversarial-evaluation obligations, systemic-risk classification evidence). The sketch surfaces that the four-layer map and the GPAI overlay compose cleanly.
- **Author the row's shares-deliverable twin on the VAISS side.** The VAISS guardrail 4 row has a `shares-deliverable` relation to this row. Draft the one-page VAISS row that points at the same `robustness-evaluation-report-v3.md` deliverable but carries VAISS-specific tags (guardrail-4 reference, VAISS version pin, AU Privacy Act APP 11 cross-tag where applicable). The twin shows how one deliverable discharges two rows cleanly.
- **Walk the status transition.** The row ships at `status: open` here. Draft the one-paragraph note that describes what must change for the status to transition to `covered` at the release-gate run (deliverable signed; evidence pointer resolves; AI Verify report pointer resolves; Project Moonshot pointer resolves; `status_last_verified` set to the gate-run date; `status_next_verify_by` set per the review cadence). Chapter `08`'s "Status semantics" paragraph names the checklist.
- **Enumerate the specific cross-references in prose.** Chapter `08`'s L50 handoff section names "where sibling cross-tags disagree" as a query the architect runs across many maps. Write a two-line pre-emption: name one plausible way *another* map in the same programme might tag this obligation differently (e.g., tagging `MEASURE-2.11` instead of `MEASURE-2.6`), and the one-line argument why the architect should pick the current tag set. The pre-emption is the per-row contribution to enterprise reconciliation.
