# Lab 03 — Semantic-Diff Drill Between Two Consecutive Map Versions

**Estimated duration:** 45 minutes.

## Objective

Chapter `08`'s "Versioning and diffs" section names the eight semantic-diff categories a tool (`assurance-map diff <prev> <curr>`) reports when a programme re-emits a map at a new release-gate run: rows added, rows removed, deliverable changed, evidence_pointer changed, status transitioned, applies_when changed, cross-tags changed, residual changed, header `frameworks_pinned` changed. Chapter `08`'s "L50 aggregate handoff" section names the queries the architect reads the diff with. Chapter `02`'s "Recurring traps" paragraph explains that *most* diff deltas trace to either a substantial-modification trigger (Article 3(23) — system-feature change), a framework-refresh (Playbook / ISO / instrument version churn), or a scoping change (new jurisdiction in; old jurisdiction out). This lab drills the atomic *semantic-diff reading* skill — given two map versions, walk the delta set, classify each delta by category and by driver, and emit the one-page diff summary the L50 architect consumes.

This lab is guided practice. It does **not** overlap with `exercise-01` through `exercise-06` (which *author* and extend the map one layer at a time). Those are production drills. This lab is a *change-control* drill — the skill a reviewer applies to a map that already exists and is being re-emitted.

## Prerequisites

- Chapter [`02-eu-ai-act-obligations-to-deliverables.md`](../02-eu-ai-act-obligations-to-deliverables.md), especially the "Recurring traps" paragraph (substantial modification, state of the art, provider/deployer split).
- Chapter [`03-nist-ai-rmf-crosswalk-with-genai-profile.md`](../03-nist-ai-rmf-crosswalk-with-genai-profile.md), the "Playbook version" pinning paragraph.
- Chapter [`06-non-eu-jurisdictional-overlay.md`](../06-non-eu-jurisdictional-overlay.md), the pending-instrument and enforcement-decree-drafting notes (Korean AI Framework Act, Brazil PL 2338, AIDA).
- Chapter [`07-singapore-ai-verify-interoperability.md`](../07-singapore-ai-verify-interoperability.md), the toolkit-version and configuration-change notes.
- Chapter [`08-map-schema-and-emission.md`](../08-map-schema-and-emission.md): "Versioning and diffs", "Status semantics", "Review workflow", "L50 aggregate handoff", and "Anti-patterns" sections.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `diff-worksheet.md` that pins the two map versions verbatim, classifies each of the eight deltas by diff category and by driver (substantial-modification / framework-refresh / scoping-change / authoring-fix), and emits a one-page L50-ready summary that the architect reads instead of the raw diff.

## Steps

### 1. Pin the two map versions

Create `diff-worksheet.md` and paste the two map versions verbatim. Do not edit either. The pinning is what lets you review the exact bytes an architect would.

````markdown
# Semantic-diff drill — pinned scenario

Programme: ACME Hiring Technologies
System: cv-screening-tool
Previous release: rc-2026-03-11  →  map version 2026-03-11, content-address sha256:prev...
Current release:  rc-2026-06-24  →  map version 2026-06-24, content-address sha256:curr...

Between the two releases: the EU AI Act enforcement-decree calendar advanced
(no change to the Act text); the AI 600-1 Playbook was refreshed by NIST; the
programme added Japan as a new deployment surface; the LLM reason-draft
component was swapped (same provider family, a newer major version, which the
programme's substantial-modification protocol re-triggered); Brazil's PL 2338
was enacted (Chamber of Deputies passed and Presidential signature filed); and
the Article 14 oversight-usability report's threshold rationale was moved from
`notes` into a signed rationale artefact in response to a peer-review comment.

## Previous map (abridged — only the fields relevant to the diff are shown)

```yaml
schema_version: "1.2.0"
map_id: assurance-map/cv-screening-tool
system_version: "2026.03.11"
map_version: "2026-03-11"
anchor: eu-ai-act-2024-1689
jurisdictional_scope:
  - {jurisdiction: EU}
  - {jurisdiction: UK}
  - {jurisdiction: US-CO}
  - {jurisdiction: US-NY-NYC}
  - {jurisdiction: AU}
  - {jurisdiction: BR}
frameworks_pinned:
  eu-ai-act: "OJ L 2024/1689"
  nist-ai-rmf: "1.0"
  nist-ai-600-1: "2024-07-26"
  iso-iec-42001: "2023"
  ai-verify-framework: "0.10"
  mgf-genai: "2024-05"
rows:
  - obligation_id: eu-ai-act.art15.robustness-report
    deliverable: robustness-evaluation-report-v3.md
    evidence_pointer: sha256:prev-robust-003
    status: covered
    sibling_nist_rmf: [MEASURE-2.6]
    sibling_jurisdictions:
      - {instrument: eeoc-2023-adverse-impact-guidance, row: eeoc.title-vii.adverse-impact, relation: contributes-to}
      - {instrument: uk-ico-ai-guidance, row: uk-ico.ai-guidance.fairness-review, relation: contributes-to}
      - {instrument: au-vaiss, row: au-vaiss.g4.testing-and-monitoring, relation: shares-deliverable}

  - obligation_id: eu-ai-act.art14.usability-report
    deliverable: human-oversight-usability-report-v2.md
    evidence_pointer: sha256:prev-usab-002
    status: covered
    notes: |
      Threshold rationale (automation-bias p ≤ 0.05 at n ≥ 200) is inline
      in §3 of the deliverable.

  - obligation_id: eu-ai-act.art15.cybersecurity-report
    deliverable: cybersecurity-evaluation-report-v3.md
    evidence_pointer: sha256:prev-cyber-003
    status: covered
    sibling_nist_rmf: [MEASURE-2.7]
    sibling_nist_ai_600_1:
      - {risk: information-security, suggested_actions: [MS-2.7-003]}
    nist_playbook_version: "2024-07-26"

  - obligation_id: br-pl-2338.high-risk.aia
    instrument: br-pl-2338
    deliverable: br-aia-v1.md
    status: pending-instrument
    applies_when:
      - condition: "PL 2338 enacted; high-risk classification applies"
```

## Current map (abridged — only the fields relevant to the diff are shown)

```yaml
schema_version: "1.2.0"
map_id: assurance-map/cv-screening-tool
system_version: "2026.06.24"
map_version: "2026-06-24"
prior_map_version: "2026-03-11"
prior_map_content_address: sha256:prev...
anchor: eu-ai-act-2024-1689
jurisdictional_scope:
  - {jurisdiction: EU}
  - {jurisdiction: UK}
  - {jurisdiction: US-CO}
  - {jurisdiction: US-NY-NYC}
  - {jurisdiction: AU}
  - {jurisdiction: BR}
  - {jurisdiction: JP}                      # NEW
frameworks_pinned:
  eu-ai-act: "OJ L 2024/1689"
  nist-ai-rmf: "1.0"
  nist-ai-600-1: "2026-04-15"               # REFRESHED
  iso-iec-42001: "2023"
  ai-verify-framework: "0.10"
  mgf-genai: "2024-05"
rows:
  - obligation_id: eu-ai-act.art15.robustness-report
    deliverable: robustness-evaluation-report-v4.md          # CHANGED (LLM swap re-run)
    evidence_pointer: sha256:curr-robust-004                 # CHANGED
    status: covered
    sibling_nist_rmf: [MEASURE-2.6, MEASURE-2.13]            # CHANGED (added 2.13 per 600-1 refresh)
    sibling_jurisdictions:
      - {instrument: eeoc-2023-adverse-impact-guidance, row: eeoc.title-vii.adverse-impact, relation: contributes-to}
      - {instrument: uk-ico-ai-guidance, row: uk-ico.ai-guidance.fairness-review, relation: contributes-to}
      - {instrument: au-vaiss, row: au-vaiss.g4.testing-and-monitoring, relation: shares-deliverable}
      - {instrument: jp-meti-guidelines, row: jp-meti.developer.safety, relation: contributes-to}  # NEW SIBLING

  - obligation_id: eu-ai-act.art14.usability-report
    deliverable: human-oversight-usability-report-v2.md       # unchanged
    evidence_pointer: sha256:curr-usab-002b                   # CHANGED (re-signed after rationale refactor)
    status: covered
    notes: |
      Threshold rationale is now a signed artefact at
      threshold-rationale/art14-usability-v2.md (see evidence_pointer).

  - obligation_id: eu-ai-act.art15.cybersecurity-report
    deliverable: cybersecurity-evaluation-report-v4.md         # CHANGED (LLM swap re-run)
    evidence_pointer: sha256:curr-cyber-004                    # CHANGED
    status: covered
    sibling_nist_rmf: [MEASURE-2.7]
    sibling_nist_ai_600_1:
      - {risk: information-security, suggested_actions: [MS-2.7-003, MS-2.7-011]}  # CHANGED
    nist_playbook_version: "2026-04-15"                        # REFRESHED

  - obligation_id: br-pl-2338.high-risk.aia
    instrument: br-pl-2338
    deliverable: br-aia-v2.md                                  # CHANGED (refreshed to enacted text)
    evidence_pointer: sha256:curr-br-aia-002
    status: covered                                            # TRANSITIONED pending-instrument → covered
    applies_when:
      - condition: "PL 2338 as enacted 2026-05-18; high-risk classification applies"

  - obligation_id: jp-meti.developer.safety                    # NEW ROW
    instrument: jp-meti-guidelines
    deliverable: jp-meti-safety-record-v1.md
    status: covered
    sibling_jurisdictions:
      - {instrument: eu-ai-act-2024-1689, row: eu-ai-act.art9.plan, relation: shares-deliverable}
```
````

Expected: your file carries the pinned scenario plus the two maps, verbatim, and nothing else yet.

### 2. Enumerate the deltas

Chapter `08`'s "Versioning and diffs" section names the eight semantic-diff categories. Walk the two maps and enumerate each delta — one delta per line. Append:

```markdown
## Delta enumeration (raw)

| # | Category (per ch. 08)      | Where                                                          |
|---|----------------------------|----------------------------------------------------------------|
| 1 | header: jurisdictional_scope added | +JP                                                      |
| 2 | header: frameworks_pinned changed  | nist-ai-600-1 "2024-07-26" → "2026-04-15"                |
| 3 | row deliverable changed            | eu-ai-act.art15.robustness-report: v3 → v4               |
| 4 | row evidence_pointer changed       | eu-ai-act.art15.robustness-report: prev-robust-003 → curr-robust-004 |
| 5 | row cross-tag changed              | eu-ai-act.art15.robustness-report: sibling_nist_rmf +MEASURE-2.13 |
| 6 | row cross-tag changed              | eu-ai-act.art15.robustness-report: sibling_jurisdictions +jp-meti |
| 7 | row evidence_pointer changed       | eu-ai-act.art14.usability-report: prev-usab-002 → curr-usab-002b |
| 8 | row deliverable changed            | eu-ai-act.art15.cybersecurity-report: v3 → v4            |
| 9 | row evidence_pointer changed       | eu-ai-act.art15.cybersecurity-report: prev-cyber-003 → curr-cyber-004 |
|10 | row cross-tag changed              | eu-ai-act.art15.cybersecurity-report: suggested_actions +MS-2.7-011 |
|11 | row cross-tag changed (Playbook pin) | eu-ai-act.art15.cybersecurity-report: nist_playbook_version refresh |
|12 | row deliverable changed            | br-pl-2338.high-risk.aia: v1 → v2                         |
|13 | row evidence_pointer changed       | br-pl-2338.high-risk.aia: null → curr-br-aia-002         |
|14 | row applies_when changed           | br-pl-2338.high-risk.aia: "PL 2338 enacted …" → "PL 2338 as enacted 2026-05-18 …" |
|15 | row status transitioned            | br-pl-2338.high-risk.aia: pending-instrument → covered   |
|16 | rows added                         | jp-meti.developer.safety                                 |
```

Self-check: sixteen deltas across six rows (plus the two header deltas). None of the eight categories from chapter `08` is missing: all appear at least once except `rows removed` (correct — none were) and `residual.* changed` (correct — no row carried a residual in either version).

### 3. Classify each delta by driver

Chapter `02`'s "Recurring traps" paragraph and chapter `08`'s diff categories together suggest a small taxonomy of drivers:

- **S — substantial modification.** The system changed (new feature, swapped component, new deployment surface, provider ↔ deployer status change). Article 3(23) re-triggers most rows.
- **F — framework refresh.** A framework the map pins changed version (new Playbook, new ISO revision, new instrument text). No system change.
- **J — scoping / jurisdictional change.** A new jurisdiction in-scope or an old one out-of-scope.
- **A — authoring fix.** A peer-review finding or an internal methodology improvement; no system change and no framework change.

Append the classification table:

```markdown
## Delta classification by driver

| # | Delta                                                 | Driver | One-line rationale                                                       |
|---|-------------------------------------------------------|--------|--------------------------------------------------------------------------|
| 1 | +JP jurisdictional_scope                              | J      | Japan added as deployment surface                                        |
| 2 | nist-ai-600-1 pin refreshed                           | F      | NIST issued a new AI 600-1 version; no system change                     |
| 3 | art15.robustness-report deliverable v3 → v4           | S      | LLM reason-draft component swap re-triggered the robustness evaluation   |
| 4 | art15.robustness-report evidence_pointer              | S      | same event as #3                                                         |
| 5 | art15.robustness-report +MEASURE-2.13                 | F      | 600-1 refresh added measurement-efficacy coverage emphasis               |
| 6 | art15.robustness-report +jp-meti sibling              | J      | Japan added — jp-meti.developer.safety contributes-to this row           |
| 7 | art14.usability-report evidence_pointer               | A      | threshold rationale refactored into a signed artefact; peer-review fix  |
| 8 | art15.cybersecurity-report deliverable v3 → v4        | S      | LLM swap re-triggered cybersecurity eval                                |
| 9 | art15.cybersecurity-report evidence_pointer           | S      | same event as #8                                                         |
|10 | art15.cybersecurity-report +MS-2.7-011 suggested      | F      | 600-1 refresh added a Playbook action                                   |
|11 | art15.cybersecurity-report Playbook pin               | F      | same event as #10                                                        |
|12 | br-pl-2338.high-risk.aia deliverable v1 → v2          | F      | Brazil PL 2338 enacted — refreshed to the enacted text                  |
|13 | br-pl-2338.high-risk.aia evidence_pointer             | F      | same event as #12                                                        |
|14 | br-pl-2338.high-risk.aia applies_when                 | F      | pins the enacted date 2026-05-18                                        |
|15 | br-pl-2338.high-risk.aia status pending → covered     | F      | status transition driven by enactment                                   |
|16 | jp-meti.developer.safety added                        | J      | Japan added — new overlay row for METI developer-safety guideline       |
```

Self-check: every delta has exactly one driver; a delta claimed under two drivers is either a mis-classification or a coincident change you have missed splitting. The `br-pl-2338` cluster (#12–#15) is one F-event (enactment) producing four correlated deltas; the LLM swap (#3, #4, #8, #9) is one S-event producing four correlated deltas; the Playbook refresh (#5, #10, #11) is one F-event producing three correlated deltas; the Japan add (#1, #6, #16) is one J-event producing three correlated deltas; the rationale refactor (#7) is one A-event. Five events producing sixteen deltas.

### 4. Write the L50 one-page summary

Chapter `08`'s "L50 aggregate handoff" section names the queries the architect runs across maps: which deliverables recur; which obligations are consistently open/waived; which peer roles are over-tasked; which jurisdictions carry the largest incremental burden; where sibling cross-tags disagree; which frameworks are on a stale pin. The architect does not want to read sixteen raw deltas; they want the five events and the signal each event sends.

Append:

```markdown
## L50-ready summary

Programme: ACME Hiring Technologies
System: cv-screening-tool
Diff: map 2026-03-11 → map 2026-06-24
Prior-map content-address: sha256:prev...  Current content-address: sha256:curr...

### Event-level summary (5 events → 16 deltas)

- **S1 — LLM reason-draft component swap** (Article 3(23) substantial
  modification). Re-triggered Article 15 robustness and Article 15 cybersecurity
  deliverables. Both rows re-run with v4 reports; evidence pointers refreshed;
  status remains `covered`. Expected: the Article 15(4) online-learning check
  remains out-of-scope (frozen weights per release) — verify this did not
  silently change.

- **F1 — NIST AI 600-1 Playbook refresh (2024-07-26 → 2026-04-15).** Added
  MEASURE-2.13 (measurement efficacy) cross-tag on the robustness row; added
  suggested-action MS-2.7-011 on the cybersecurity row. No deliverable changes;
  the refresh is an interpretation / coverage change. Verify the programme
  reviewed the full Playbook delta, not only the two actions bubbled up here
  (chapter `08` warns about "instrument-version drift" where the pin advances
  but the content review does not).

- **J1 — Japan added as deployment surface.** +JP in `jurisdictional_scope`;
  +`jp-meti.developer.safety` row (shares-deliverable with
  `eu-ai-act.art9.plan`, contributes-to the Article 15 robustness row). Note
  that chapter `06` describes the METI guidelines as splitting the actor type
  (developer / provider / business user) — the map currently carries the
  developer row only; verify whether provider and business-user rows also apply
  under the dual-hat scenario.

- **F2 — Brazil PL 2338 enacted (2026-05-18).** `br-pl-2338.high-risk.aia`
  transitions `pending-instrument` → `covered`; deliverable v1 → v2; evidence
  pointer populated; `applies_when` pinned to enacted date. Verify the full set
  of PL 2338 rows (prohibited-risk check, high-risk classification, AIA,
  transparency, human oversight, records, genai training-data summary, copyright
  disclosure, LGPD cross-refs) all transitioned consistently — a single row
  flipping is a red flag that other rows were left on the stale status.

- **A1 — Article 14 usability-report threshold rationale refactor.** Rationale
  moved from an inline `notes` block into a signed artefact; evidence pointer
  re-issued accordingly. No status change; no deliverable rename. This is a
  peer-review authoring fix driven by the chapter `05` / chapter `08`
  discipline that threshold rationale is a first-class signed artefact, not a
  comment.

### Architect-facing signals

- **Playbook-refresh frequency.** Pin advanced by ≈20 months. Recommend a
  programme-level cadence: re-review the full Playbook delta within 30 days of
  any 600-1 revision. See chapter `03` "the Playbook is continuously updated"
  and chapter `08` "frameworks on a stale version pin."

- **Japan onboarding completeness.** One METI row is present; the full METI
  guideline split (developer / provider / business user) may require two or
  three more rows, plus `jp-appi` cross-border-transfer and
  pseudonymised-processing rows (chapter `06` Japan sub-section). Flag to the
  methodology owner to confirm completeness.

- **Brazil cascade consistency.** One `br-pl-2338.*` row flipped status.
  Confirm every PL 2338 row across the map carries the same enactment pin and
  the same status transition; silent partial flips are a chapter `08`
  anti-pattern ("status-as-decoration").

- **Substantial-modification replay check.** S1 affected Article 15 robustness
  and cybersecurity. Verify that Article 10 bias-and-shortcoming, Article 14
  oversight-usability, Article 72 post-market data, and the AI Verify
  interoperability pointers also saw the replay (chapter `02` substantial-
  modification trap: Article 3(23) re-triggers *most* obligations, not only
  Article 15).

- **Peer-owner workload.** The LLM swap re-ran two reports from
  `model-evaluation-engineer` within one release cycle; monitor whether that
  peer-owner cell is becoming a chokepoint across the programme's other systems
  (chapter `08` "which peer roles are chronically over-tasked" query).

### Signal rollup

- 16 deltas, 5 events.
- 1 substantial-modification event (S1), 2 framework-refresh events (F1, F2),
  1 jurisdictional-scope event (J1), 1 authoring-fix event (A1).
- 0 rows removed, 1 row added, 0 rows waived, 0 rows transitioned to open.
- 0 silent partial status flips detected on initial read — but verify the
  Brazil cascade and the substantial-modification replay before closing the
  review.
```

### 5. Pre-empt the common mis-reads

Append a short section that pre-empts common ways a reviewer mis-reads this kind of diff, each pre-empted against the relevant chapter rule:

```markdown
## Common mis-reads (pre-empted)

Mis-read M1: "The Brazil row's status transition is a system change (S), not a
  framework change (F)."
  Pre-emption: the system did not change — the *instrument* reached in-force
  status. Chapter `06`'s "Brazil — AI Bill" trap paragraph treats enactment as
  a framework change that *unblocks* a pre-populated row. Driver is F.

Mis-read M2: "The MEASURE-2.13 addition on the robustness row is a substantial
  modification — it changes the obligation."
  Pre-emption: the obligation did not change; the Playbook *interpretation* of
  which sub-category the obligation plugs into got refined. Chapter `03`'s
  Playbook-pinning paragraph names this explicitly as a framework change. The
  system is still the system; the Playbook is what refreshed.

Mis-read M3: "The threshold-rationale refactor is cosmetic; skip it from the
  summary."
  Pre-emption: the refactor changes the evidence pointer and re-signs the
  deliverable's binding. Chapter `08` names evidence-pointer changes as a
  first-class diff category even when the deliverable filename is unchanged —
  silent re-signing without a diff entry is a chapter `08` anti-pattern
  ("unsigned map / status-as-decoration" neighbour).

Mis-read M4: "Japan joining is additive — no risk, nothing to chase."
  Pre-emption: chapter `06`'s Japan sub-section is explicit that METI splits
  actor types and that the AI Promotion Act and APPI add non-METI rows. One new
  row is unlikely to be the complete Japan onboarding; the architect wants the
  completeness check flagged even if it is pending.

Mis-read M5: "The LLM swap is one substantial modification; count it as one
  delta, not four."
  Pre-emption: the *event* is one; the *deltas* are four (two rows × two
  fields each: deliverable + evidence_pointer). The diff worksheet enumerates
  deltas (for the reviewer's walk) and rolls them up to events (for the
  architect). Chapter `08`'s "Versioning and diffs" section enumerates at the
  delta level; the L50 summary rolls to events.
```

### 6. Self-check against the chapters

Before closing the file, verify:

- Every delta is in the enumeration and each has exactly one driver.
- The event rollup is five events (S1, F1, F2, J1, A1) and the delta count is sixteen; a count mismatch means either you missed a delta or you double-counted an event.
- The L50 summary never says "see raw diff" — the whole point of the summary is the architect does not need to read the raw diff. Every event has a verify-next instruction tied to a specific chapter rule.
- No delta is attributed to "schema evolution." The schema did not change; `schema_version` is unchanged in both maps. If you find yourself attributing a delta to the schema, re-classify.

Append:

```markdown
## Self-check

- Deltas enumerated: 16.
- Drivers assigned: 1 × S, 5 × F, 3 × J, 3 × A... wait — verify this by
  recomputing against the table above:
    S: #3, #4, #8, #9                                                 → 4
    F: #2, #5, #10, #11, #12, #13, #14, #15                           → 8
    J: #1, #6, #16                                                     → 3
    A: #7                                                              → 1
  Total: 16 ✓
- Events rolled up: 5 (S1 × 4 deltas, F1 × 3 deltas, F2 × 4 deltas,
  J1 × 3 deltas, A1 × 2 deltas). Total: 4 + 3 + 4 + 3 + 2 = 16 ✓
- Mis-reads pre-empted: 5.
- Architect-facing signals flagged: 5 (Playbook-refresh cadence, Japan
  onboarding completeness, Brazil cascade consistency, substantial-modification
  replay check, peer-owner workload).
```

## Expected output

A single `diff-worksheet.md` file carrying: the pinned scenario; the two map versions verbatim; the delta enumeration table; the driver-classification table; the L50-ready summary with event rollup and architect-facing signals; the pre-empted mis-reads; and the arithmetic self-check.

## Checkpoint

You pass this lab if:

- The delta enumeration reaches sixteen entries that match the two maps' pinned bytes; no delta is invented and none is missed.
- Every delta is classified against one of the four drivers (S / F / J / A) with a one-line rationale sourced from a specific chapter paragraph.
- The driver arithmetic (4 S + 8 F + 3 J + 1 A = 16) reconciles against the event rollup (S1 × 4 + F1 × 3 + F2 × 4 + J1 × 3 + A1 × 2 = 16).
- The L50 summary is one page and contains five events, not sixteen deltas; the architect-facing signals are concrete follow-ups, not restatements of the deltas.
- M1–M5 mis-reads are pre-empted with chapter citations: Brazil enactment is F not S (chapter `06`); MEASURE-2.13 add is F not S (chapter `03`); the usability refactor is a first-class evidence-pointer delta (chapter `08`); Japan onboarding is probably incomplete (chapter `06`); the LLM swap is one event with four deltas (chapter `08` + chapter `02`).
- No delta is attributed to schema evolution — `schema_version` is unchanged in both maps.

## Stretch (optional)

- **Draft the Brazil cascade verification query.** The L50 summary flags "verify every PL 2338 row across the map carries the same enactment pin and the same status transition." Sketch the one-line query (in pseudo-SQL or YAML-path) a tool would run against the map directory to find Brazil rows whose `instrument_version_pin` does not match the newly-enacted date. The query is a concrete automation for the architect's cascade-consistency check from chapter `08`'s L50-handoff section.
- **Author the Japan-onboarding completeness checklist.** Chapter `06`'s Japan sub-section enumerates nine METI / APPI / AI Promotion Act rows. Draft the checklist a programme uses to verify Japan onboarding is complete: the nine candidate rows, whether each applies to the cv-screening-tool scenario, who owns the applicability determination, and what status to set if an applicability determination is pending. The checklist is the operationalisation of the architect's "Japan onboarding completeness" signal.
- **Write the S1 replay check in detail.** The summary says "verify that Article 10 bias-and-shortcoming, Article 14 oversight-usability, Article 72 post-market data, and the AI Verify interoperability pointers also saw the replay." Draft the three-line replay protocol: which rows are re-run on an LLM swap, which rows are re-evaluated but not re-authored, and which rows are unaffected. Chapter `02`'s substantial-modification trap paragraph is the source; your protocol is the per-programme operationalisation.
- **Add a signed-diff attestation block to the current map header.** Chapter `08` lists `attestations[]` in the map header. Draft the attestation block for this diff — scope (`diff:2026-03-11..2026-06-24`), signer (methodology owner), signed_at, and a signature pointer over the canonical-JSON digest of the delta enumeration. The block is what makes the diff itself auditable after the fact.
- **Walk the F1 content review.** Chapter `03`'s Playbook-pinning paragraph says "the map should refresh [the Playbook pin] when a suggested-action reference changes." The current map refreshes the pin and adds one MEASURE-2.7 action; sketch the one-page review the programme should have conducted when F1 fired — which rows across the map were candidate for refresh, which were refreshed, which were examined and left unchanged (with a one-line rationale), and which are deferred to the next release. The walk is the content-level complement to the mechanical pin bump.
