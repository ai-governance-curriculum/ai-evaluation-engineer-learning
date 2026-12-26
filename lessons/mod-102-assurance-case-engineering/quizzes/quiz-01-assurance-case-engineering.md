# Quiz 01 — Assurance-Case Engineering for AI Evaluation Evidence

**Scope:** chapters `01`–`06` of mod-102.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. Report, checklist, or case?

A release-gate package consists of a slide deck summarising the model's eval numbers, a compliance checklist with each Article ticked green, and a two-page narrative explaining why the system is safe. A regulator asks the assurance engineer whether this is an *assurance case*. What is the best answer?

- A. Yes — the three documents together discharge the top-level claim with evidence.
- B. No — a case is a reasoned, evidence-supported, adversarially-reviewable graph of typed nodes; a deck, a checklist, and a narrative are a report, a checklist, and a story respectively, not a case.
- C. Yes, but only if the slide deck is signed by the accountable executive.
- D. No — the package is missing the EU declaration of conformity, which is the top-level node in any assurance case.

## 2. GSN link semantics

In a GSN diagram, which link type attaches a Context, Assumption, or Justification node to a Goal or Strategy, and which link type attaches a Strategy to its child Goals?

- A. `SupportedBy` attaches Context / Assumption / Justification; `InContextOf` attaches Strategy to child Goals.
- B. Both attachments use `SupportedBy`; `InContextOf` is deprecated in GSN v3.
- C. `InContextOf` attaches Context / Assumption / Justification; `SupportedBy` attaches Strategy to child Goals.
- D. Context nodes attach with a dashed `SupportedBy`; Assumption and Justification nodes attach with `InContextOf`; Strategy-to-Goal uses `SupportedBy`.

## 3. Away-goals and peer craft

The release-case for `Aurelia-v3.2` needs to discharge the cybersecurity-posture leaf. The cybersecurity posture is owned by a separate `ai-infra-security` team that maintains its own assurance case. What is the right GSN construct to use at that leaf, and why?

- A. A Solution node citing the `ai-infra-security` team's Slack channel — Slack is the authoritative source for the team's output.
- B. A Goal node restating the cybersecurity obligation, with the discharge left to a text annotation.
- C. An Away-goal node pointing to the specific module and version of the `ai-infra-security` case — this cites the peer case by identifier without re-arguing peer craft in the release-case.
- D. An Assumption node asserting the cybersecurity posture holds — the release-case rests on the assumption and does not need to walk the peer case.

## 4. The move from "the model is accurate" to "per-class F1 ≥ 0.85"

In a CAE case, an argument replaces the abstract claim *"the model is accurate on the in-scope classes"* with the concrete claim *"the model achieves per-class F1 ≥ 0.85 on the calibration set with a 95% bootstrap CI."* Which CAE building block names this reasoning move?

- A. Decomposition.
- B. Substitution.
- C. Concretion (also called *definition*).
- D. Calculation.

## 5. Rebutting vs undercutting defeaters

Two defeaters are raised against a leaf claim that *"accuracy on in-scope classes is above threshold."* Defeater α says *"the eval set overlaps the training corpus, so the reported accuracy is inflated."* Defeater β says *"the bootstrap CI is computed under an IID assumption that production traffic violates."* Which classification is correct?

- A. α is rebutting; β is undercutting.
- B. α is undercutting; β is rebutting.
- C. Both are rebutting — they both attack the evidence.
- D. Both are undercutting — neither directly contradicts the claim's truth.

## 6. Choosing a notation for the audience

The release-assurance program has to deliver the same case to (i) an EU notified body that reads structured prose inside a technical documentation package and (ii) an internal release-gate meeting where the engineering leads walk the case top-down on a whiteboard. Chapter `03`'s guidance supports which approach?

- A. Author one case in GSN and a separate case in CAE, kept manually in sync by the assurance engineer.
- B. Author one case in whichever notation the assurance engineer prefers and send the same artefact to both audiences.
- C. Persist one source of truth (SACM) and render it as CAE prose for the notified body and as GSN for the whiteboard review; renderings stay in sync because they derive from the same persisted model.
- D. Author the case in SACM XMI and send the raw XMI to both audiences, since SACM subsumes GSN and CAE.

## 7. Which SACM package holds the eval report's content digest?

An `eval-report-rc-2026-07-a3c1.pdf` with a `sha256:c3a9e5...` digest is cited as a leaf's evidence in a persisted SACM instance. Which SACM 2.2 package holds the digest and the storage reference?

- A. `SACM::Argumentation` (the Argumentation Metamodel).
- B. `SACM::Terminology`.
- C. `SACM::Base` only — digests are part of the foundational identifier scheme.
- D. `SACM::Artifact` — the digest lives on the `ArtifactAsset` under an `Artifact` inside an `ArtifactPackage`.

## 8. What breaks a release-cycle diff

Chapter `04` identifies one authoring discipline as the condition for a well-diff-able assurance case. Which of the following is it?

- A. Every claim must carry the same version number as the `ArgumentPackage` it lives in.
- B. Every load-bearing statement lives in exactly one node — duplicating the same threshold across three claims makes the diff lie.
- C. Every `Artifact` must be re-signed at every release-gate decision, even if its content is unchanged.
- D. The SACM instance must be stored as XMI; JSON serialisation breaks the diff.

## 9. The five audit passes

An audit has produced three findings: one notes a leaf discharged by an evidence node with no identifier, one notes an undeclared representativeness premise, and one notes that the LLM-as-judge was produced by the same team that trained the model. Which audit passes do these findings belong to, respectively?

- A. Structural well-formedness; unstated assumptions; defeaters and mitigations.
- B. Unstated assumptions; defeaters and mitigations; diversity of evidence.
- C. Structural well-formedness; defeaters and mitigations; residual-risk / confidence-in-argument.
- D. Diversity of evidence; unstated assumptions; structural well-formedness.

## 10. The monotonicity assumption

A draft release-case argues that *"the system passed at deployment tier T1 (internal pilot), so it also passes at deployment tier T2 (production, US+EU)."* What does chapter `05` say about this move?

- A. It is a legitimate substitution argument and only needs its block to be named explicitly.
- B. It is a monotonicity assumption, which is almost always *wrong* and must be flagged — a T1 pass does not imply a T2 pass.
- C. It is a representativeness assumption and can be repaired by adding a Context node naming the pilot traffic window.
- D. It is a calculation step whose derivation needs to be shown in an explicit reasoning node.

## 11. Threshold routing when it's contested

An assurance-case leaf reads *"per-class F1 ≥ 0.85 on the calibration set."* The release-assurance engineer, the risk-engineer lead, and the model-evaluation-engineer lead disagree over who owns the *value* `0.85`. Per chapter `06`, who owns the threshold's value and against what?

- A. The model-evaluation-engineer owns both the value and its statistical warrant.
- B. The risk-engineer owns the value since it is tied to a harm model; no other role contributes.
- C. The release-assurance program owns the threshold *value* with a written derivation; the risk-engineer contributes the harm-inventory tie-in; the model-evaluation-engineer contributes the estimator; the derivation must be traceable to both.
- D. The threshold is owned jointly by all three with no primary; whichever role signs the eval report first gets the final say.

## 12. Freshness failure at release-gate

At release-gate time, an evidence-contract row has a `≤ 14 days` freshness policy and the referenced eval report is 42 days old. What does chapter `06` prescribe?

- A. The release-decision-maker is notified first; the peer track is told after the decision has been recorded.
- B. The release-assurance engineer regenerates the evidence herself to meet the deadline.
- C. The release-gate rejects the case on freshness; the first-order escalation goes to the peer track's lead with a deadline (regenerate against current rc-hash or defer release); only if the peer cannot close does the escalation land on the release-decision-maker with a documented residual.
- D. The contract's freshness policy is amended on the spot to `≤ 45 days` so the gate can pass.

---

## Answer key

1. **B.** Chapter `01` makes the distinction explicit: a case is a *typed graph* of goals/claims, strategies/arguments, evidence/solutions, context, assumptions, and justifications that a reviewer can walk and disagree with. A report describes; a checklist enumerates; a story is linear editorial prose. None of the three is a case.
2. **C.** Chapter `02` defines the two link types: `SupportedBy` (solid arrow, inferential, Goal→Strategy→Goal→Solution and Goal→Away-goal), and `InContextOf` (open arrow, contextual, used to attach Context, Assumption, or Justification to a Goal or Strategy).
3. **C.** Chapter `02`'s away-goal pattern is exactly for peer craft owned by another module: the release-case cites the `ai-infra-security` module by *identifier and version*, and the peer owns the discharge. Chapter `01` and chapter `06` call this "not backfilling peer craft."
4. **C.** Chapter `03` names the five CAE argument building blocks and uses this exact example for concretion (also called *definition*): replace an abstract claim with a concrete, measurable one.
5. **A.** Chapter `03` defines rebutting defeaters as those that directly contradict the claim ("eval set overlaps training corpus → accuracy inflated" contradicts "model is accurate") and undercutting defeaters as those that break the *argument* without contradicting the claim (an IID-violating bootstrap CI undercuts the inference from CI to fitness).
6. **C.** Chapter `03`'s "what to avoid" section explicitly warns against two separately-authored notations drifting out of sync. The recommended workflow (from chapter `04`) is one SACM-persisted source of truth rendered per audience. Answer A reproduces the exact anti-pattern.
7. **D.** Chapter `04` places `ArtifactAsset` (with its version, storage reference, and digest) inside the `Artifact` package (`SACM::Artifact`). The argument side (claims, reasoning) lives in `SACM::Argumentation`; terminology lives in `SACM::Terminology`.
8. **B.** Chapter `04`'s diff section states the pattern to internalise: a well-diff-able case is one where every load-bearing statement lives in exactly one node — duplicates make the diff lie and prevent attributing a change to a single root cause.
9. **A.** Chapter `05` orders the passes: (1) structural well-formedness (a leaf with no identifier is a structural failure); (2) unstated assumptions (representativeness is one of chapter `05`'s five flavours); (3) defeaters and mitigations (evaluator conflict of interest is one of the recurring defeater categories).
10. **B.** Chapter `05` lists monotonicity assumptions among the five common unstated-assumption flavours and calls it out specifically: "a pass at a lower deployment tier implies a pass at a higher tier — this one is almost always *wrong* and must be flagged."
11. **C.** Chapter `06`'s "threshold derivation" disambiguation rule: the release-assurance program owns the value with a written derivation; the risk-engineer contributes the harm-inventory tie-in; the model-evaluation-engineer contributes the estimator. If the derivation is not traceable, the residual-risk pass (chapter `05`) surfaces it as an unstated assumption.
12. **C.** Chapter `06`'s escalation matrix says the first-order escalation for missing / stale / warrant-failing evidence goes to the peer track's lead with a deadline; only if that lead cannot close does the second-order escalation reach the release-decision-maker with a documented residual. Amending the freshness policy at the gate and self-regenerating the evidence (reach-down) are both explicitly ruled out by chapter `06` and mod-101's deferral contract.
