# Lab 03 — Defeater Brainstorm and Residual-as-Assumption at a Single Leaf

**Estimated duration:** 40 minutes.

## Objective

Take the single leaf `C1.1.15.a` from chapters `03` and `04` (per-class F1 ≥ 0.85 on the calibration set with a 95% bootstrap CI) and run the CAE Blocks + Defeaters pattern against its argument, producing:

1. At least four defeaters (a mix of rebutting and undercutting) that a hostile-but-competent reviewer would raise.
2. A written mitigation for each, tied to an artefact or process that actually exists in the chapter material.
3. Every un-mitigated residual converted into an explicitly declared assumption node that attaches at the leaf claim, following chapter `03`'s "the residual is the honest move" guidance.

This lab drills the atomic *defeater-and-mitigation* skill. It is **not** `exercise-04`: that exercise runs all five audit passes end-to-end against a whole submitted case and produces a nine-column audit ledger plus a top-findings memo for the owner. This lab works a single leaf at a single argument node so you can concentrate on the discipline of surfacing defeaters by *category* (chapter `05`'s seven recurring defeater flavours) and classifying them by *flavour* (rebutting vs undercutting, per chapter `03`).

## Prerequisites

- Chapter `03-cae-and-shape-choice.md` through the CAE Blocks + Defeaters pattern section.
- Chapter `05-auditing-an-assurance-case.md` through pass 3 (defeaters and mitigations). Skim passes 2 and 5 before starting — pass 2 is where unstated assumptions live, and this lab's residuals are going to become pass-2 artefacts.
- No tooling required. A text editor is enough.

## Objective recap, in one line

Produce a single `defeater-table.md` carrying the argument's defeater / mitigation / residual treatment plus one or more declared-assumption blocks ready to drop into the source CAE (chapter `03`) or GSN (chapter `02`) rendering.

## Steps

### 1. Pin the target argument

Create `defeater-table.md` and paste the argument you are reviewing verbatim from chapter `03` — this is the input. Do not paraphrase. The point of pinning the source is so a reviewer can tell your defeaters are raised against the actual argument node, not a reworded version of it.

```markdown
# Defeater table for argument A1.1.15.a

**Target claim (verbatim from chapter 03):**
C1.1.15.a  Per-class F1 >= 0.85 on the calibration set within a 95%
           bootstrap CI, on the classes routed by the model.

**Target argument (verbatim from chapter 03):**
Argument A1.1.15.a (Concretion + Evidence-incorporation):
  Concretise "accuracy on in-scope classes" as "per-class F1 threshold on
  the calibration set" via the definition in dataset-card-v2.1 §3, and
  discharge with the eval report.

**Evidence currently attached:**
E-eval-1: eval-report-rc-2026-07-a3c1.pdf, signed by the
  model-evaluation-engineer lead, with bootstrap CI per MOD-EVAL
  evidence-contract v1.
```

Expected: the file has a target section matching the chapter-`03` material verbatim.

### 2. Walk chapter `05`'s seven recurring defeater categories against this leaf

Chapter `05`'s pass 3 names seven categories of defeater that recur in AI-release cases: evaluation-set contamination, judge failure, distribution shift between eval and production, threshold gaming, confounded metrics, evaluator conflict of interest, and evidence age. Walk each one against this leaf and ask: "would a hostile-but-competent reviewer raise this here?"

Open a worksheet section:

```markdown
## Category walk (chapter 05 pass 3 prompts)

- Evaluation-set contamination:  <does this apply here? why / why not?>
- Judge failure:                  <does this apply here? why / why not?>
- Distribution shift eval→prod:   <does this apply here? why / why not?>
- Threshold gaming:               <does this apply here? why / why not?>
- Confounded metrics:             <does this apply here? why / why not?>
- Evaluator conflict of interest: <does this apply here? why / why not?>
- Evidence age:                   <does this apply here? why / why not?>
```

Fill it in. Expected shape of the answers:

- Evaluation-set contamination applies — the eval report rests on a calibration set whose disjointness from the training corpus is the chapter-`03` mitigation `M1`.
- Judge failure does **not** apply directly — this leaf is an F1 against ground-truth labels on a calibration set, not an LLM-as-judge score. (Note: it would apply to a *neighbouring* leaf about trajectory correctness or RAG groundedness.)
- Distribution shift eval→prod applies — chapter `03`'s `M2` and residual `A2'` both live here.
- Threshold gaming applies — the `0.85` value derivation needs to come from the risk-engineer's harm inventory and the release-assurance program's own written derivation (chapter `06`'s "threshold" disambiguation rule).
- Confounded metrics does not obviously apply — per-class F1 is already decomposed to class level, and the three-property Article 15 decomposition is one level up.
- Evaluator conflict of interest applies at some deployment tiers — the eval report is produced by the deployer's own model-eval lead; this is not a problem at T2 by the chapter-`06` routing, but it *is* a problem at higher tiers where an independent evaluator is required.
- Evidence age applies — chapter `06`'s evidence-contract row names a `≤ 14 days from release-decision date` freshness; the eval report's date relative to the release-decision date is a defeater if that window is exceeded.

Record these for every row even when the answer is "does not apply" — the record is what tells a later reviewer you considered the category rather than missed it.

### 3. Draft four defeaters as full table rows

From the category walk, pick at least four categories that *do* apply and draft one defeater per category. Each row must:

- Classify the defeater as **rebutting** (contradicts the claim directly) or **undercutting** (breaks the argument without contradicting the claim) per chapter `03`'s definitions.
- Point at the exact argument node, not at the case in general.
- Name the mitigation currently in place. If the mitigation lives in chapter `03`'s worked example, cite that; if it does not exist and you are proposing one, say so explicitly.
- Name the residual — the defeater's remaining weight that the mitigation does not fully absorb.

Append:

```markdown
## Defeater / mitigation / residual table

| ID | Flavour     | Defeater                                                                                                    | Mitigation                                                                                                   | Residual                                                                                                                   |
|----|-------------|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| D1 | Rebutting   | The eval set overlaps the training corpus, so the reported F1 is inflated.                                   | M1: training-corpus / eval-set disjointness verified under MOD-EVAL evidence-contract v1 §4 and confirmed in eval-report §Appendix B. | None documented at this leaf; residual is "disjointness check methodology has not itself been reviewed since v1 of the contract." |
| D2 | Undercutting| Bootstrap CI is computed under an IID assumption; production traffic is non-IID across US-vs-EU.             | M2: per-region CIs additionally computed in eval-report §5.2; both intervals lie above threshold.             | A joint US+EU CI is not computed; declared as assumption (see §4 below).                                                    |
| D3 | Undercutting| The threshold value 0.85 was chosen to match the previous release's threshold rather than from a harm model. | M3: proposed — threshold derivation memo authored by the release-assurance program citing risk-engineer harm-inventory row R-triage-3 and model-eval MOD-EVAL contract v1 §4. | Memo does not yet exist; if not authored by release decision, defeater is un-mitigated.                                     |
| D4 | Undercutting| The eval report's `lastVerifiedAt` is older than the MOD-EVAL evidence-contract freshness policy (≤ 14 days from decision date). | M4: freshness enforced at release-gate per chapter-06 contract; stale evidence triggers regeneration against current rc-hash within 5 business days or defer release. | If the regeneration window cannot be met, residual is release deferral; see escalation row of the evidence contract.         |
```

Classification discipline, from chapter `03`:

- `D1` directly says the reported F1 is wrong (inflated), which is the claim itself — rebutting.
- `D2`, `D3`, `D4` each break the *argument* linking evidence to claim: a bad CI methodology, a gamed threshold, or stale evidence do not themselves say F1 is below `0.85`; they say "the inference from this evidence to this claim does not hold" — undercutting.

### 4. Convert unmitigated residuals into declared-assumption nodes

Chapter `03`'s "Residual" move: when a defeater cannot be mitigated in this release cycle, the honest thing is to declare it as an assumption node attached at the argument or claim where it load-bears. That is the pass-2 artefact chapter `05` is going to look for.

For every residual in your table, either:

- Confirm the residual is fully absorbed by the mitigation and write "no residual remaining" — or —
- Write out the residual as an explicit assumption-node block that could be dropped into the GSN diagram (new `A`-node) or the CAE prose (new `Assumption:` side-warrant) at `C1.1.15.a`.

Append:

```markdown
## Residuals declared as assumption nodes

A2'  US and EU per-region CIs are jointly sufficient given the mapping in
     dataset-card-v2.1 §3. (Residual of D2.)
     Attach: InContextOf C1.1.15.a (GSN) / Assumption: side-warrant under
     C1.1.15.a (CAE).

A3'  The threshold value 0.85 is derived from harm-inventory row R-triage-3
     and MOD-EVAL contract v1 §4 per a release-assurance threshold-derivation
     memo to be filed before release. (Residual of D3.)
     Attach: InContextOf C1.1.15.a (GSN) / Assumption: side-warrant under
     C1.1.15.a (CAE).
     Load-bearing-ness: this assumption is blocking at T2 — if the memo is
     not filed by the decision date, the defeater is un-mitigated and the
     disposition shifts to Blocking.
```

Note two discipline points before you finish:

- **Attach where it load-bears.** Chapter `02` is explicit: load-bearing assumptions attach at the specific node they load-bear on, not at the top claim. `A2'` and `A3'` both load-bear on `C1.1.15.a`, not on `C1`.
- **An assumption is a *premise*, not a *promise*.** `A3'`'s language reads "the threshold is derived from…" — a declared premise. It should not read "we will derive the threshold." A promise belongs in an audit-ledger disposition (chapter `05`), not in an assumption node (chapter `03`).

### 5. Self-check against chapter `05` pass 3 criteria

Before closing the file, verify:

- At least four defeaters are named across at least three of chapter `05`'s seven categories.
- At least one defeater is rebutting and at least one is undercutting (chapter `03`'s two flavours are both represented).
- Every defeater names a mitigation currently in place or declares no mitigation exists yet (nothing is hand-waved).
- Every un-mitigated residual is either declared as an explicit assumption node (with its attachment point named) or marked as blocking.
- No defeater is "the case is weak" — each one points at this specific argument node.

Append the self-check as a short closing section:

```markdown
## Self-check

- Defeater count: 4 (categories: contamination, distribution shift, threshold
  gaming, evidence age).
- Flavour mix: 1 rebutting (D1), 3 undercutting (D2, D3, D4).
- Mitigations: 2 in-place (M1, M2 from chapter 03 worked example), 1 proposed
  (M3, memo to be filed), 1 process-only (M4, enforced at release-gate).
- Residuals converted to declared-assumption nodes: A2', A3'.
- All defeaters target A1.1.15.a specifically.
```

## Expected output

A single `defeater-table.md` file, roughly one page, that walks chapter `05`'s seven defeater categories against the `C1.1.15.a` leaf, produces four full defeater rows with flavour / mitigation / residual columns, and converts every un-mitigated residual into an explicitly attached assumption node ready for the source GSN or CAE case.

## Checkpoint

You pass this lab if:

- The category walk covers all seven chapter-`05` pass-3 categories, each marked applies / does-not-apply with a one-line reason.
- At least four defeaters are listed with flavour (rebutting or undercutting) classified per chapter `03`'s definitions.
- Every defeater names a mitigation in-place or explicitly declares none exists.
- Every un-mitigated residual is either declared as an attached assumption node (with the attachment point named) or marked as blocking.
- No defeater is generic ("the case is weak") — every defeater targets `C1.1.15.a` specifically.
- No assumption reads as a promise of future work; each is a premise the case rests on.

## Stretch (optional)

- Run the same walk against a *different* leaf — for example `C1.1.15.b` (robustness) or `C1.1.15.c` (cybersecurity, which routes to an away-claim). Note which of the seven categories become relevant that were not relevant at the F1 leaf (judge failure is more relevant at a judge-dependent leaf; evaluator conflict of interest is more relevant at the away-claim leaf because its routing to a third-party is chapter-`06`'s fallback).
- Take one of your residuals and draft the *audit-ledger row* chapter `05` names (Finding ID, Pass, Target, Statement, Severity, Disposition, Owner, Deadline, Confidence delta). This is a preview of the schema `exercise-04` uses at scale.
- For `D3` (threshold gaming), sketch the threshold-derivation memo at paragraph level — one paragraph tying `0.85` to the risk-engineer's harm inventory, one paragraph tying it to the model-eval estimator's statistical warrant, one paragraph recording the release-assurance program's own derivation per chapter `06`'s disambiguation rule. The memo is not required for the lab; sketching it makes concrete what mitigation `M3` has to produce.
