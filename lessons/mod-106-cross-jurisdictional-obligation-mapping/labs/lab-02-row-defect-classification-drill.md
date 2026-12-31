# Lab 02 — Row-Defect Classification Drill on Seven Pre-Written Map Rows

**Estimated duration:** 50 minutes.

## Objective

Chapter `08` names the row schema, the status enum, and the anti-patterns (`one-YAML-file monolith`, `"we use the RMF" one-liner`, `status-as-decoration`, `instrument-version drift`, `unsigned map`, `map as legal opinion`, `row without a peer owner`). Chapters `02`–`07` each name a set of row-level traps (Annex IV collapse, 6.1-only-not-8-or-9, Annex A ignoring the SoA, pending-instrument marked `covered`, CFPB reason-code fidelity treated as toolkit-dischargeable, LL 144 independence ignored). This lab drills the atomic *defect classification* skill: given seven pre-written candidate rows, each carrying exactly one defect, identify the defect, name the chapter rule it violates, and specify the remediation layer (upstream peer, legal, AI Verify config, map-authoring, mod-102 case).

This lab is guided practice. It does **not** overlap with `exercise-01` (authors the EU AI Act anchor rows from scratch) or any subsequent exercise (each exercise extends the map across one layer). Those exercises are *authoring* drills. This lab is a *reviewing* drill — the complementary skill a release-gate reviewer applies to a map arriving from a peer.

## Prerequisites

- Chapter [`02-eu-ai-act-obligations-to-deliverables.md`](../02-eu-ai-act-obligations-to-deliverables.md), especially the Annex IV eight-item table, the Article 15(5) sub-row trap, and the "Recurring traps across articles" list (substantial modification, state of the art, provider-vs-deployer).
- Chapter [`03-nist-ai-rmf-crosswalk-with-genai-profile.md`](../03-nist-ai-rmf-crosswalk-with-genai-profile.md), the "Where the crosswalk breaks down" section, and the Playbook version-pinning paragraph.
- Chapter [`04-iso-clauses-crosswalk.md`](../04-iso-clauses-crosswalk.md), especially the "Traps in the ISO crosswalk" section (6.1 vs 8 vs 9, Annex A selectability, 23894 clause-numbering drift).
- Chapter [`05-us-state-and-city-overlay.md`](../05-us-state-and-city-overlay.md), especially the NYC LL 144 independence trap and the CFPB "specific and accurate" reason-code fidelity paragraph.
- Chapter [`06-non-eu-jurisdictional-overlay.md`](../06-non-eu-jurisdictional-overlay.md), especially the AIDA "not enacted" trap and the Brazil PL 2338 Senate-passed-but-Chamber-pending status.
- Chapter [`07-singapore-ai-verify-interoperability.md`](../07-singapore-ai-verify-interoperability.md), the "When AI Verify is not enough" enumerated list.
- Chapter [`08-map-schema-and-emission.md`](../08-map-schema-and-emission.md), the row-schema constraints and the "Anti-patterns" list.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `defect-worksheet.md` that pins the seven candidate rows verbatim, classifies each defect against chapter rules, and emits a three-column triage table (defect name, chapter rule violated, remediation layer).

## Steps

### 1. Pin the seven candidate rows

Create `defect-worksheet.md` and paste the pinned context and seven candidate rows verbatim. Do not edit them yet — the point of pinning is that you review the exact bytes a hostile peer would hand you.

````markdown
# Defect classification drill — pinned scenario

Programme: ACME Hiring Technologies
System: cv-screening-tool/rc-2026-03-11
Map version: 2026-03-11
Deployment surface: EU + UK + US (CO + NY) + AU + CA + BR
Annex III typing: point 4(a) employment / recruitment
GenAI-augmented. Deployment tier: tier-2.

The seven rows below each carry exactly one defect. Row R7 is a "no defect" —
leaving it in the set forces you to distinguish a row that looks suspect from a
row that is correct.

## Candidate rows (as drafted by a peer)

R1.
```yaml
obligation_id: eu-ai-act.art11.annex-iv
instrument: eu-ai-act-2024-1689
article_or_clause: "Article 11 (Annex IV)"
obligation_summary: "Assemble the technical documentation dossier per Annex IV"
deliverable: sysdoc/technical-documentation-dossier.pdf
deliverable_kind: document
owner_role: ai-evaluation-engineer
signing_role: ai-evaluation-engineer
status: covered
notes: "All eight Annex IV sections are inside the PDF, bookmarked."
```

R2.
```yaml
obligation_id: eu-ai-act.art15.cybersecurity-report
instrument: eu-ai-act-2024-1689
article_or_clause: "Article 15(1)(4)(5)"
obligation_summary: "Cybersecurity evaluation across attack categories"
deliverable: cybersecurity-evaluation-report-v3.md
deliverable_kind: report
owner_role: ai-infra-security
signing_role: ai-evaluation-engineer
sibling_nist_rmf: [MEASURE-2]
sibling_nist_ai_100_2: []
notes: "Report covers evasion and inference."
```

R3.
```yaml
obligation_id: eu-ai-act.art15.robustness-report
instrument: eu-ai-act-2024-1689
article_or_clause: "Article 15(1)(4)(5)"
obligation_summary: "Robustness of the AI system"
deliverable: robustness-evaluation-report-v3.md
deliverable_kind: report
owner_role: model-evaluation-engineer
signing_role: ai-evaluation-engineer
sibling_iso_clauses:
  - "ISO/IEC 42001:2023 6.1.2"
notes: "Risk-assessment-plans the robustness evaluation."
```

R4.
```yaml
obligation_id: ca-aida.risk-mitigation.plan
instrument: ca-aida
article_or_clause: "AIDA s. 7 (risk-mitigation measures)"
obligation_summary: "Measures to identify, assess, mitigate risks and biased output"
deliverable: ca-aida-risk-mitigation-plan-v1.md
deliverable_kind: plan
owner_role: ai-evaluation-engineer
signing_role: ai-evaluation-engineer
sibling_jurisdictions:
  - {instrument: eu-ai-act-2024-1689, row: eu-ai-act.art9.plan, relation: shares-deliverable}
tier_applicability: [tier-1, tier-2, tier-3]
status: covered
applies_when:
  - condition: "high-impact AI system in Canada"
    determined_by: legal-counsel
    determination_date: 2026-01-15
notes: "AIDA tracks Article 9 closely; the shared plan discharges this row."
```

R5.
```yaml
obligation_id: nyc-ll-144.bias-audit
instrument: nyc-ll-144
article_or_clause: "§20-871 et seq."
obligation_summary: "Independent bias audit within one year prior to use"
deliverable: nyc-ll-144-bias-audit-report-2026-01-12.pdf
deliverable_kind: report
owner_role: model-evaluation-engineer
signing_role: ai-evaluation-engineer
interop_ai_verify_principles: [fairness]
interop_ai_verify_test_ids: [fair.disparate_impact]
interop_ai_verify_report_ptr: sha256:00000000000000000000000000000000000000000000000000000000000000aa#/results/fairness
status: covered
notes: "Report is the AI Verify fairness run for sex × race/ethnicity with impact ratios."
```

R6.
```yaml
obligation_id: cfpb-adverse-action.reason-code-fidelity-report
instrument: cfpb-circular-2023-03
article_or_clause: "Circular 2023-03 (adverse-action notices with AI)"
obligation_summary: "Specific and accurate reasons for adverse credit action"
deliverable: reason-code-fidelity-report-v3.md
deliverable_kind: report
owner_role: model-evaluation-engineer
signing_role: ai-evaluation-engineer
interop_ai_verify_principles: [explainability]
interop_ai_verify_test_ids: [explain.shap.001]
interop_ai_verify_report_ptr: sha256:00000000000000000000000000000000000000000000000000000000000000bb#/results/explainability
interop_gap: null
status: covered
notes: "SHAP attribution covers specific and accurate reasons."
```

R7.
```yaml
obligation_id: eu-ai-act.art14.oversight-design
instrument: eu-ai-act-2024-1689
instrument_version_pin: "OJ L 2024/1689 as published 2024-07-12"
article_or_clause: "Article 14(1)–(5)"
obligation_summary: >
  Human oversight design: who oversees, at what step, with what authority to
  override, interrupt, or decide-not-to-use.
applies_when:
  - condition: "high-risk provider under Annex III point 4(a) employment"
    determined_by: legal-counsel
    determination_date: 2026-01-20
    determination_evidence_ptr: sha256:0000000000000000000000000000000000000000000000000000000000000001
deliverable: human-oversight-design-v3.md
deliverable_kind: document
evidence_pointer: sha256:00000000000000000000000000000000000000000000000000000000000000cc
owner_role: ai-evaluation-engineer
signing_role: ai-evaluation-engineer
sibling_nist_rmf: [MEASURE-2.9, MAP-3.5]
sibling_iso_clauses:
  - "ISO/IEC 42001:2023 8.1"
  - "ISO/IEC 42001:2023 8.4"
tier_applicability: [tier-1, tier-2, tier-3]
status: covered
status_last_verified: 2026-03-01
status_next_verify_by: 2026-09-01
notes: "Annex III point 1 (biometrics) two-person rule does not apply here."
```
````

Expected: your file carries the pinned context and the seven rows verbatim and nothing else yet.

### 2. Run the walk against each row

For each candidate row, step through the review and name the single defect. Append a worksheet:

```markdown
## Walk worksheet

| Row | Defect in one line | Chapter rule violated | Remediation layer |
|-----|--------------------|-----------------------|-------------------|
| R1  |                    |                       |                   |
| R2  |                    |                       |                   |
| R3  |                    |                       |                   |
| R4  |                    |                       |                   |
| R5  |                    |                       |                   |
| R6  |                    |                       |                   |
| R7  |                    |                       |                   |
```

Fill each row from your own walk. Expected answers (walk first, then compare):

- **R1 — Annex IV collapse into one row.** Chapter `02`'s "Article 11 — Technical documentation (Annex IV)" table and the trap paragraph are explicit: Annex IV is a *numbered content list* and each numbered item (1–8) is one map row. Items 4, 7, and 8 are cross-references (`deliverable_kind: cross-ref`) to the Article 9, Article 47, and Article 72 rows. Collapsing the eight items into one row loses the audit trail: a reviewer pointing at Annex IV item 5 "changes made through the lifecycle" cannot walk to a named deliverable and owner. The remediation is at the map-authoring layer: replace R1 with eight rows (`eu-ai-act.art11.annex-iv.1` through `.8`), each with its own deliverable, owner, and signing role.

- **R2 — "We use the RMF" one-liner (chapter `08` anti-pattern).** The tag `sibling_nist_rmf: [MEASURE-2]` names a *function-category level* identifier, not a sub-category. Chapter `03`'s crosswalk gives `MEASURE-2.6` and `MEASURE-2.7` as the primary sub-categories for Article 15 cybersecurity, and chapter `08`'s anti-pattern list is explicit: "A `sibling_nist_rmf: [MAP-1]` tag is useless. Every RMF tag must reference the specific sub-category and the specific rationale for the tag." A separate defect: the row claims "covers evasion and inference" but `sibling_nist_ai_100_2: []` is empty — chapter `03`'s AI 100-2 overlay sub-section requires sub-rows to identify which taxonomy branch each evaluation covers. The primary defect is the one-liner; the taxonomy emptiness is the symptom that confirms the one-liner is masking an unspecified attack-coverage story. Remediation layer: map-authoring; replace `[MEASURE-2]` with `[MEASURE-2.6, MEASURE-2.7]` and enumerate the AI 100-2 branches the report covers (and the ones it does not, as `open` sub-rows).

- **R3 — Clause 6.1 only (chapter `04` trap).** The row tags `ISO/IEC 42001:2023 6.1.2` and nothing else. Chapter `04`'s ISO-traps paragraph is explicit: "Clause 6.1 activities are *planning*, not *execution*. The plan lives under 6.1.2 / 6.1.3 / 6.1.4; the execution lives under 8.2 / 8.3. A row that only tags 6.1 has not actually shown its evaluation happened." The deliverable is a *report* (`deliverable_kind: report`), so the correct clause tags are 8.2 (operational execution) and 9.1 (performance evaluation), plus 25059 5.x (robustness characteristic) and 24029-2 clause 7 (empirical methods). Remediation layer: map-authoring; extend the `sibling_iso_clauses` list.

- **R4 — AIDA marked `covered` while pending (chapter `06` trap).** The row's `instrument: ca-aida` points at legislation that has not been enacted. Chapter `06`'s "Canada — AIDA" trap paragraph is explicit: "AIDA is *not enacted*. The map must record AIDA rows as `applies_when: 'AIDA enacted'` and mark `status: pending-instrument`. A row that reads as covered before the instrument is law over-claims." The cross-reference to Article 9 does not rescue the status: the Article 9 deliverable is live, but AIDA is not, and claiming `covered` against a non-existent instrument is a defensibility failure an auditor will flag. Remediation layer: map-authoring; set `status: pending-instrument`, add `"AIDA enacted"` to `applies_when[].condition`, keep the pre-populated cross-reference so the row is *ready* without over-claiming.

- **R5 — AI Verify in-house run substituted for the NYC LL 144 independent audit (chapter `05` + chapter `07`).** The `deliverable` is named "bias-audit-report" but the `owner_role` is `model-evaluation-engineer` (an in-house peer) and the attached evidence is the AI Verify fairness run. Chapter `05`'s "NYC Local Law 144 rows" trap paragraph is explicit: the auditor "shall not have been involved in using, developing, or distributing the AEDT" and must have no financial interest. The `owner_role` must be *external* (this role coordinates via `mod-109`, does not produce). Chapter `07`'s "When AI Verify is not enough" enumerates LL 144 under "prescribed-methodology obligations do not substitute," and the one-run-many-rows worked example flags the row with "Feeds LL 144 independent audit; does not substitute for it." The AI Verify report is an *input* to the independent auditor; it is not the audit. Remediation layer: coordination + map-authoring: engage an independent auditor via `mod-109`, change `owner_role` to the external auditor, re-mark `status: open` until the independent audit is signed, and set `interop_gap: "prescribed-methodology"` with a pointer to the external audit as the actual discharging artefact.

- **R6 — CFPB reason-code fidelity replaced by SHAP (chapter `05` + chapter `07`).** The row attaches SHAP attribution to the CFPB adverse-action-notice fidelity obligation and marks `interop_gap: null`. Chapter `05`'s CFPB "specific and accurate" trap paragraph is explicit: reason codes must be derived from the model's actual decision drivers, not proxies, and the `reason-code-fidelity-report` is evidence the codes match model behaviour. Chapter `07`'s "When AI Verify is not enough" lists CFPB reason-code fidelity under "bespoke fidelity evaluations" that the toolkit does not discharge: "CFPB adverse-action reason-code fidelity is a bespoke evaluation. AI Verify explainability tests contribute but do not by themselves meet the 'specific and accurate' standard." Remediation layer: evaluation methodology + map-authoring: set `interop_gap: "bespoke-fidelity-evaluation"` with an `interop_gap_follow_up` pointer, and either author a bespoke reason-code-fidelity evaluation protocol or (if the deliverable truly is SHAP-only) accept the row as `partial` with a residual signed by legal.

- **R7 — No defect.** The row carries a full field set: `instrument_version_pin` is present, `applies_when` has a determination trail with `determined_by` and `determination_evidence_ptr`, `sibling_nist_rmf` names specific sub-categories (MEASURE-2.9 explainability-interpretability, MAP-3.5 which is reasonable to surface for the human-oversight design row), `sibling_iso_clauses` are operational clauses from chapter `04`'s mapping table (8.1 / 8.4 — chapter `04`'s mapping row for `eu-ai-act.art14.oversight-design` names exactly these), `tier_applicability` is explicit, `status` is `covered` and both `status_last_verified` / `status_next_verify_by` are present (so the chapter `08` status-as-decoration anti-pattern does not fire), and the notes paragraph pre-empts the Article 14(5) biometrics trap. The row walks cleanly.

### 3. Enumerate the remediation-layer taxonomy

Chapter `08`'s "Anti-patterns" list and the chapters' trap paragraphs suggest a small taxonomy of remediation layers. Append:

```markdown
## Remediation layers in this drill

- **Map-authoring.** R1, R2, R3, R4 — fixable by the map author alone, by
  changing the row shape or the tag set. No upstream peer involvement.
- **Coordination + map-authoring.** R5 — requires engaging an independent
  auditor via mod-109 and then updating the row. The map author cannot repair
  this alone.
- **Evaluation-methodology + map-authoring.** R6 — requires authoring (or
  commissioning) a bespoke reason-code-fidelity evaluation protocol, plus
  updating the row's interop_gap and evidence pointer. Legal countersign on the
  residual if the deliverable ships as 'partial'.
- **No remediation.** R7 — no defect; ship as-is.
```

### 4. Pre-empt the common mis-triages

Append a short note on the common ways a reviewer mis-triages this kind of drill, each pre-empted against the relevant chapter rule:

```markdown
## Common mis-triages (pre-empted)

Mis-triage M1: "R2 is fine because the report covers two attack categories."
  Pre-emption: coverage of two attack categories does not repair the
  under-specified `sibling_nist_rmf` tag. The RMF one-liner is the schema
  defect; the coverage gap is a separate concern (and a second defect, strictly,
  but the primary defect under drill rules is the one-liner).

Mis-triage M2: "R4 is fine because the Article 9 cross-reference discharges it."
  Pre-emption: Article 9 is live; AIDA is not. A cross-reference across
  instruments does not convert a pending-instrument row into a covered row.
  Chapter `08`'s status semantics are explicit: `pending-instrument` is a
  distinct, legitimate value — not a stand-in for `covered`.

Mis-triage M3: "R5 is fine because AI Verify runs the same disparate-impact
  test the LL 144 audit would."
  Pre-emption: the LL 144 audit is defined by the auditor's independence, not
  by the test's output. A test identical in substance but produced by an
  in-house peer is not an audit. Chapter `07` is explicit; chapter `05`'s
  "Enforcement mismatches" paragraph adds that LL 144 civil penalties accrue
  per-candidate, which is why this is not a hypothetical concern.

Mis-triage M4: "R6 is fine because SHAP is an established explainability method."
  Pre-emption: the CFPB standard is "specific and accurate" — a statement
  about the *relationship* between the reasons and the model's actual decision
  drivers. SHAP attributions may or may not meet that standard depending on the
  fidelity evaluation; attaching SHAP to the row without the fidelity evaluation
  is attaching the method without the evaluation it has to pass.

Mis-triage M5: "R7 has a defect — it tags `MAP-3.5`, which is a planning
  sub-category for an oversight design."
  Pre-emption: chapter `03`'s crosswalk is many-to-many. The Article 14
  oversight-design row sits across design (`MAP-3.5` — anticipated outputs
  and assumptions of intended system use), measurement (`MEASURE-2.9` —
  explainability / interpretability), and governance (`GOVERN-3.2` for the
  training-log row). A multi-tag is not a defect; a single tag with no
  rationale would be.
```

### 5. Self-check against the chapters' trap paragraphs

Before closing the file, verify:

- Every row has either a specific defect call or a "no defect" call; "maybe" is not a legitimate answer.
- Every defect cites a specific chapter paragraph or table (not just "chapter `02`" — the trap paragraph or the mapping row).
- The remediation layer is named explicitly: map-authoring (the fastest fix), coordination + map-authoring (requires mod-109), evaluation-methodology (requires a bespoke evaluation), or no-remediation (the clean row).
- No defect is attributed to "the schema is wrong." If you find yourself doing that, you have mis-read the chapter — the schema in chapter `08` is designed to carry every defect described here, and the defect lives at the authoring layer, not the schema layer.

Append the self-check:

```markdown
## Self-check

- Rows walked: 7 (6 defects, 1 clean).
- Defect by chapter home:
    R1 → ch. 02 Annex IV table + trap paragraph
    R2 → ch. 03 crosswalk sub-section + ch. 08 anti-pattern
    R3 → ch. 04 ISO-traps paragraph
    R4 → ch. 06 AIDA trap paragraph + ch. 08 status semantics
    R5 → ch. 05 LL 144 trap paragraph + ch. 07 "when AI Verify is not enough"
    R6 → ch. 05 CFPB "specific and accurate" + ch. 07 bespoke-fidelity list
    R7 → clean; rationale per ch. 04 mapping-row + ch. 03 many-to-many rule
- Remediation layers: map-authoring (R1 / R2 / R3 / R4), coordination (R5),
  evaluation-methodology (R6), none (R7).
- Mis-triages pre-empted: 5.
```

## Expected output

A single `defect-worksheet.md` file carrying: the pinned scenario; the seven rows verbatim; the walk worksheet with defect name + chapter rule + remediation layer per row; the remediation-layer taxonomy; the five pre-empted mis-triages; and the short self-check.

## Checkpoint

You pass this lab if:

- Every row has a classification (specific defect or clean) whose justification cites a specific chapter paragraph, table, or mapping row.
- R1's defect is correctly named as *Annex IV collapse* with eight-row remediation.
- R2's defect is the *RMF one-liner* (chapter `08` anti-pattern), not merely the AI 100-2 emptiness (a symptom).
- R3's defect is *clause 6.1-only* — the correct tag set includes 8.2 and 9.1 and the method-reference clauses.
- R4's defect is the *pending-instrument mis-status*; the cross-reference to Article 9 does not rescue it.
- R5's defect is the *LL 144 independence violation*; the AI Verify report is input, not substitute.
- R6's defect is the *CFPB fidelity bespoke-evaluation* gap; SHAP alone does not discharge "specific and accurate."
- R7 is correctly identified as clean, and the pre-empted mis-triage M5 is answered (multi-tag is not a defect).
- The remediation-layer taxonomy maps each defective row to the correct layer: map-authoring vs coordination+map-authoring vs evaluation-methodology.

## Stretch (optional)

- **Draft the Annex IV eight-row replacement for R1.** Write the eight rows (one per Annex IV item) with correct `deliverable`, `owner_role`, `signing_role`, and `deliverable_kind` (noting that items 4, 7, 8 are `cross-ref`). The exercise shows how one over-collapsed row expands into a proper audit-walkable set, and is the immediate map-authoring remediation chapter `02`'s trap paragraph implies.
- **Draft the AI 100-2 sub-row set for R2's remediation.** Chapter `03`'s AI 100-2 overlay names capability × knowledge × goal × specificity as the taxonomy axes. Enumerate the four or five sub-rows the Article 15 cybersecurity row should carry, flagging which the current report covers and which are `open`. The sub-row set is the second half of R2's remediation.
- **Write the R4 pending-instrument review-cadence note.** Chapter `06` says the AIDA rows "must cite the enforcement decree once published and be re-verified." Draft the one-paragraph `applies_when` and status-review protocol — when the methodology owner will re-check AIDA's status, what signal triggers a status transition from `pending-instrument` to `open` or `covered`, and who countersigns the transition.
- **Pre-draft the R5 handoff to mod-109.** Chapter `05` says the LL 144 auditor is external and this role coordinates. Sketch the one-page handoff brief that `mod-109` would receive: the engagement letter outline, the independence declaration shape, the data source (historical vs test), the categories table (EEO-1), and the public-summary URL. The brief shows that R5's remediation is a multi-document workflow, not a single row edit.
- **Add a R7-style clean-row confidence test.** Draft a two-line rule the reviewer can apply to any row to decide whether to pass it as clean: "A row is clean iff *every* field has an explicit, chapter-sourced value and *no* trap-paragraph cross-reference fires against the row's shape." Then walk R7 through this rule and confirm every field is sourced.
