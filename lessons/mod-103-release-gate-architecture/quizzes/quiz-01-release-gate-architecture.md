# Quiz 01 — Release-Gate Architecture for AI Products and Platforms

**Scope:** chapters `01`–`06` of mod-103.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. What is (and is not) a release-gate

A team describes its release-gate as follows: a versioned criterion set, an evidence bundle pinned by digest, and a signed decision record. There is no documented rollback procedure, no post-market handoff, and no written scope block that names the deployment surface or tier. Per chapter `01`, what is this?

- A. A release-gate — the three documented artefacts are the load-bearing part, and the rest can be derived on demand.
- B. A release-gate minus some non-essential hooks — still acceptable at low tiers.
- C. Not a release-gate. The six components are a single tuple, and this one is missing scope, rollback / rollforward, and the post-market handoff; it is a report plus a checklist, not a gate.
- D. Not a release-gate in the EU AI Act sense, but acceptable under NIST AI RMF, which only requires the criterion set and the decision record.

## 2. The release-gate equivalent of p-hacking

At the release-gate meeting, the release-owner proposes raising the `GATE-FA-01` pass threshold from `0.85` to `0.83` because the release candidate's measured value is `0.84` — "the threshold was aspirational anyway." Per chapter `01`, what should the on-call assurance engineer treat this as?

- A. A legitimate tuning of the threshold based on new information; record the change and proceed.
- B. A rollforward-eligible criterion change; the release can proceed with a patch note.
- C. An audit finding. Thresholds and hard/soft labels are pre-registered *before* the run; retro-tuning to make a candidate pass is the gate's version of p-hacking.
- D. A soft-gate disposition; log the criterion as `soft-fail` and continue.

## 3. T2 vs T4 gate variants

A model that passes a T2 gate (staged majority-production rollout) is proposed for deployment at T4 (regulated-sector, on-prem at a deployer under SR 11-7 and DORA). Per chapter `01`, which of the following is true about the relationship between the two gate variants?

- A. A T2 pass implies a T4 pass; the same criterion set applies with no changes.
- B. T4 adds criteria tied to sector rules, independent-evaluator evidence, and a deployer-notification contract (Article 26); skipping the T4 variant without a signed exception is not allowed.
- C. T4 is strictly looser than T2 because the deployer owns most of the operational risk; the gate can skip T2-level robustness criteria.
- D. T4 and T2 are mutually exclusive — a T4 deployment forks a separate assurance program and does not inherit T2 artefacts.

## 4. "MEASURE — accuracy" is not a citation

A rubric row cites `NIST AI RMF MEASURE — accuracy` in the MEASURE column. Per chapter `02`, what is wrong with this citation and what is the correct form?

- A. Nothing is wrong; topical cross-maps are the MEASURE function's intended level of specificity.
- B. The citation uses the wrong function; accuracy lives under the MAP function.
- C. Topical shorthands rot; the row must cite a specific sub-category identifier (for example `MEASURE-2.5`), because sub-category IDs are stable while topics are not.
- D. The citation needs an EU AI Act article appended; MEASURE identifiers alone are not auditable.

## 5. Where N/A belongs in the rubric

An internal-only T0 pilot has no user-facing output, so the rubric team wants to leave the Controllability dimension blank. Per chapter `02`'s balance rule, what is the right move?

- A. Leave the row blank; empty cells are self-explanatory at T0.
- B. Fill the row with `N/A — scope excluded`, cited to the deployment-surface scope decision; a documented `N/A` is a tracked choice, an omitted row is not.
- C. Delete the Controllability dimension from the rubric entirely for T0; add it back at T1.
- D. Carry a Controllability criterion anyway, with a trivial threshold, so the rubric balance check passes at audit.

## 6. 25059 vs 25010 citation hygiene

A rubric row wants to cite a sub-characteristic for "reliability under load" on a batch inference system. Per chapter `02`, what is the right discipline?

- A. Cite 25059's AI-specific reliability sub-characteristic; 25010 is superseded.
- B. Cite the 25010 reliability characteristic that 25059 inherits verbatim; use a 25059 citation only when the sub-characteristic is an AI-specific addition (for example robustness-under-distribution-shift, controllability's human-oversight, adaptability's online-change-governance).
- C. Cite both 25059 and 25010 in every row; the double-citation is auditor-expected.
- D. Cite 25010 only; 25059 is not yet in force.

## 7. Clause-8 vs clause-9 streaming

The internal-audit team asks the assurance owner to point at the single ISO/IEC 42001 clause under which the per-release decision record is filed, and the single clause into which the rubric's monitored-characteristic rows stream for post-market. Per chapter `03`, what is the correct pairing?

- A. Decision record → clause 6.1; monitored characteristics → clause 10.1.
- B. Decision record → clause 8.1 (operational control, with contributions to 9.1, 9.2, 9.3, 10.1); monitored characteristics → clause 9.1 (monitoring, measurement, analysis, evaluation).
- C. Decision record → clause 4; monitored characteristics → Annex A.
- D. Both land solely under clause 7.5; clause 8 and clause 9 only apply to GPAI deployments.

## 8. Why 8.2 and 8.4 bite on retrain

A fine-tune of the production model is proposed. The change-control SOP flags the retrain as gate-triggering. Per chapter `03`, which pair of 42001 sub-clauses does the delta artefact set for this retrain feed, beyond the clause-8.1 decision record?

- A. 7.4 (communication) and 7.5 (documented information).
- B. 8.2 (AI risk assessment during operation — delta risk-assessment record tied to the harm inventory) and 8.4 (AI system impact assessment during operation — impact-assessment refresh, 42005-shaped).
- C. 9.2 (internal audit) and 9.3 (management review).
- D. 10.1 (improvement) only; retrains do not trigger risk-assessment work during operation.

## 9. The consumer-side addition to the contract row

Chapter `04` extends mod-102 chapter `06`'s ten-field producer-side evidence-contract row with four additional consumer-side fields. Which choice best characterises the four additions?

- A. Delivery wall-clock, penalty clause, priority tier, and payment schedule.
- B. The criteria the artefact discharges, the gate-side acceptance test, the gate-side consumption commitment (including what the gate does *not* do with the artefact), and renegotiation triggers.
- C. A copy of the peer's methodology, a redundant freshness policy, a second signer, and a mirror of the decision-record template.
- D. The EU AI Act article, the ISO/IEC 42001 clause, the NIST AI RMF sub-category, and the 25059 dimension — the four framework columns.

## 10. Rollforward disqualifiers

A rollback trigger fires on a release because the ML-BOM digest check against the pinned trust root failed post-promotion. The release-owner proposes a rollforward patch to swap in a signed-again BOM. Per chapter `05`, what is the correct disposition?

- A. Rollforward is appropriate — the component is small and well-isolated.
- B. Rollforward is appropriate but requires an exception approval first.
- C. Rollforward is not available. Supply-chain-integrity, cybersecurity, and serious-incident triggers always roll back; rollforward is reserved for narrow prompt / config / guardrail-config / judge-prompt regressions.
- D. The decision is the release-owner's; both options are on the table.

## 11. Second-line effective challenge, in one trait

An internal-audit review of twelve decision records finds that eleven were signed by the assurance function with no entries in the challenge log. Per chapter `05`, what is the finding?

- A. Normal — the challenge log is a stretch convention, not a required artefact.
- B. The assurance function is rubber-stamping; the SR 11-7-shaped "effective challenge" convention requires every challenge and its disposition to be documented in the decision record's challenge log, and un-documented sign-offs are a governance defect internal audit is expected to catch.
- C. The challenge log should be moved to the release-owner's side so the assurance function can concentrate on signing.
- D. The challenge log is only required at T3 and above; T1 / T2 releases are exempt.

## 12. Silent-green and the dashboard as a control

A dashboard tile for a peer-track artefact's freshness defaults to green when the peer-track data source is unreachable, on the logic that "no news is good news." Per chapter `06`, what is this and how is it fixed?

- A. Acceptable behaviour; defaulted-green reduces noise for on-calls.
- B. A silent-failure defect ("rot-in-place"); every observer must emit a heartbeat, and a missing heartbeat must render the field `stale` (yellow) or `no-signal` (red), never green. A defaulted-green field is a program defect.
- C. Acceptable at T0 and T1, defect at T2 and above.
- D. A release-owner-board concern, not an on-call-board concern; the on-call board is intentionally optimistic.

---

## Answer key

1. **C.** Chapter `01` states the six components (scope, pre-registered criterion set, evidence bundle, decision record, rollback/rollforward contract, post-market handoff) are a single tuple and that none of the six is optional: "A 'release-gate' missing any one of them is either a checklist (missing 2 or 5), a report (missing 4), or a ceremony (missing all six)." Three components alone do not constitute a gate.
2. **C.** Chapter `01`'s pre-registration section is explicit: "Choosing the threshold after the run to make the candidate pass is the release-gate equivalent of p-hacking, and is an audit finding." The criterion, threshold, and hard/soft label are written down before the release candidate is exercised.
3. **B.** Chapter `01`'s deployment-surface section says T4 adds criteria tied to sector rules (SR 11-7 independent validation, FDA GMLP, DORA), notified-body relationships (mod-109), and a deployer-notification contract (Article 26). The chapter also says "a candidate cannot skip a tier without a signed exception." Mod-102 chapter `05`'s monotonicity rule — a pass at a lower tier does not imply a pass at a higher tier — is reinforced here.
4. **C.** Chapter `02`'s "Common failure modes" names this exact anti-pattern: "Cross-mapping to a topic instead of a sub-category identifier. Writing 'MEASURE — accuracy' is not a citation. Sub-category IDs (`MEASURE-2.5`) are stable; topics rot."
5. **B.** Chapter `02`'s balance section states `N/A` is a *documented* choice: "Where a program cannot furnish a criterion in a dimension … the rubric row is filled with `N/A — scope excluded`, cited to the deployment-surface scope decision. `N/A` is a *documented* choice, not an omitted row." Deleting the dimension or carrying a trivial criterion to pass the balance check are both audit findings.
6. **B.** Chapter `02` makes the distinction explicit: 25059 "inherits" 25010's characteristics and "adds" AI-specific ones. The chapter's failure-modes section calls out "confusing 25010 characteristics with 25059 additions" — cite the standard the sub-characteristic actually lives in.
7. **B.** Chapter `03` says the decision record is a clause-8.1 output that "feeds 9.1, 9.2, 9.3, 10.1," and that the rubric's monitored-characteristic rows (what / why / how) are the clause-9.1 monitoring, measurement, analysis, evaluation loop.
8. **B.** Chapter `03`'s 8.2 hook names the delta risk-assessment record tied to the harm-inventory version; its 8.4 hook names the impact-assessment refresh keyed on retrain / judge change / surface expansion / jurisdiction addition, using the ISO/IEC 42005 method. These are the two sub-clauses that bite beyond 8.1 on a retrain.
9. **B.** Chapter `04`'s consumer-side row adds four fields: "Gate criterion IDs it discharges," "Gate-side acceptance test," "Gate-side consumption commitment," and "Renegotiation triggers." The producer-side ten fields come from mod-102 chapter `06`.
10. **C.** Chapter `05` is explicit: "Rollforward is *never* available for supply-chain-integrity, cybersecurity, or serious-incident triggers. Those roll back." Rollforward is reserved for narrow prompt / config / guardrail-config / judge-prompt regressions, each with a bounded wall-clock and a rollforward test-set.
11. **B.** Chapter `05`'s second-line effective-challenge section names documentation as one of the four properties of effective challenge (independence, competence, authority, documentation). The "Anti-patterns" subsection calls out rubber-stamp signing specifically: "Assurance signs without documented challenge. This is a governance defect; internal audit catches it by sampling decision records and looking for the challenge log."
12. **B.** Chapter `06`'s silent-failure-protection section is explicit: "Every observer emits a heartbeat. If the observer has not reported within its own cadence, the field shows `stale` (yellow) or `no-signal` (red), not `green`. A defaulted-green field is a program defect." The dashboard is a control, not a display, and silent-green is what turns it back into a display.
