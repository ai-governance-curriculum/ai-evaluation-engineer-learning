# Lab 01 — Translate a GSN Snippet into CAE Prose, Node-for-Node

**Estimated duration:** 45 minutes.

## Objective

Take the small GSN snippet from chapter `02`'s worked `Aurelia-v3.2` example — top-level goal `G1`, its context / assumption / justification nodes, the first-level strategy `S1`, and one developed leaf branch through `G3.1 → Sn1` — and render it as CAE prose with every argument labelled with an explicit CAE building block and every side-warrant attached at the node where it load-bears. Then run a two-direction fidelity check so that your CAE rendering and the source GSN carry the same underlying graph.

This lab is guided practice. It drills the *atomic* notation-translation skill. It does *not* overlap with `exercise-01` (full GSN case for a new release decision), `exercise-02` (full CAE recast of the exercise `01` case for two audiences plus a shape-choice rationale document), or any other exercise — those operate on a case you authored; this lab operates on the chapter's already-provided snippet so you can concentrate on the translation discipline itself.

## Prerequisites

- Chapter `02-gsn-for-ai-release-decisions.md` (the seven node types, the two link types, and the worked `Aurelia-v3.2` snippet).
- Chapter `03-cae-and-shape-choice.md` (three CAE primitives, five argument building blocks, three side-warrants).
- A terminal and a text editor. No tool-of-record required.

## Objective recap, in one line

Produce a single file `cae-rendering.md` whose contents are a node-for-node CAE render of the chapter-`02` snippet, with argument blocks labelled explicitly and a fidelity check table at the bottom.

## Steps

### 1. Pin the source snippet

Re-read the three code blocks under chapter `02`'s "A worked release-case in GSN" section — the top-level goal with its context / assumption / justification, the first-level strategy with its sub-goals, and the leaf discharge zooming into `G3-Art15`. Those three blocks are the input to this lab.

Create `cae-rendering.md` and paste a short header:

```markdown
# CAE rendering of the chapter-02 Aurelia-v3.2 GSN snippet

**Source:** mod-102 chapter 02, sections "Top-level goal and its context",
"First-level strategy and sub-goals", "Leaf discharge with a solution".

**Scope of this rendering:** G1 and its side-warrants; S1 and its five
sub-goals; the G3-Art15 / S2 / G3.1 branch through to solution Sn1.
```

Expected: the file exists, carries the header, and nothing else yet. You should not translate from memory — the source is the chapter.

### 2. Render the top-level goal and its side-warrants

The GSN node `G1` becomes CAE claim `C1`. The three `InContextOf` nodes — context `C1` (deployment tier), context `C2` (jurisdictions), assumption `A1` (pilot-traffic approximation), justification `J1` (why per-obligation+per-framework) — become CAE side-warrants attached to `C1`. Chapter `03` names these `Context`, `Assumption`, and `Warrant` under the claim.

Append:

```markdown
## C1

C1  The Aurelia-v3.2 T2 release discharges the applicable release-gate
    obligations, on the evidence available at time-of-decision (2026-07-10).

    Context: Deployment tier T2 (US + EU, all users). Product owner: X.
             Release RC: rc-2026-07.
    Context: Jurisdictions in scope: US (SR 11-7), EU (AI Act Annex III §5(b)).
    Assumption: The pilot traffic-mix is a fair approximation of T2 production
                traffic on the classes routed by the model.
    Warrant: Argument by per-obligation + per-framework discharge is chosen
             because both auditor audiences require it.
```

Note two translation discipline points before you move on:

- You rewrote **nothing** — the content strings of the GSN nodes are reused verbatim as the CAE side-warrant strings. If the claim text in GSN said "T2 release" the claim text in CAE must say "T2 release." Renaming at translation time is how two renderings drift out of sync (chapter `03`'s "what to avoid").
- You did **not** add an assumption or a context the GSN did not have. Translation is a rendering move, not an authoring move.

### 3. Render the first-level strategy as a CAE argument node

The GSN strategy `S1` becomes a CAE argument node. The reasoning move is decomposition — it splits the top claim into the per-obligation / per-framework sub-claims. Chapter `03` says every CAE argument must name its block explicitly.

Append:

```markdown
    Argument A1 (Decomposition):
    Decompose C1 into per-obligation sub-claims. Each sub-claim covers one
    in-scope obligation; the conjunction of the sub-claims implies C1.

        C1.2  EU AI Act Article 9 (risk-management system) is discharged.
        C1.3  EU AI Act Articles 10-15 (per-article) are discharged.
        C1.4  EU AI Act Article 26 is discharged.
        C1.5  EU AI Act Article 17 is discharged.
        C1.6  SR 11-7 model-risk-management expectations are discharged.
```

Translation discipline checks:

- The GSN sub-goals `G2` through `G6` map one-for-one to CAE sub-claims `C1.2` through `C1.6`. Do not merge or split them in translation.
- The argument block is **Decomposition**, named explicitly in the argument label. If you wrote `Argument A1` without the `(Decomposition)` tag, add it now — the discipline is the labelling.

### 4. Render the leaf branch through to the solution

Pick up the branch from `G3-Art15 → S2 → G3.1 → Sn1` in chapter `02`. Translate node-for-node, keeping the identifier structure the chapter used for the CAE recast where it matches (`C1.1.15.a`, in chapter `03`'s rendering of the same material). Attach assumption `A2` at the leaf where it load-bears, not at `C1`.

Append:

```markdown
## C1.3.15  (renders GSN G3-Art15)

C1.3.15  The release discharges Article 15 (accuracy, robustness,
         cybersecurity).

    Argument A1.3.15 (Decomposition, following Article 15(1)):
    Decompose Article 15 into its three properties.

        C1.3.15.a  Accuracy on in-scope classes meets the release-gate
                   threshold within a 95% CI.
        C1.3.15.b  Robustness posture is documented.
        C1.3.15.c  Cybersecurity posture is discharged per Article 15(4).

C1.3.15.a  (renders GSN G3.1)
C1.3.15.a  Per-class F1 >= 0.85 on the calibration set within a 95% bootstrap
           CI, on the classes routed by the model.

    Argument A1.3.15.a (Concretion + Evidence-incorporation):
    Concretise "accuracy on in-scope classes" as "per-class F1 threshold on
    the calibration set" via the definition in dataset-card-v2.1 §3, then
    discharge with the signed eval report.

    Assumption: The eval set is representative of T2 production traffic on
                in-scope classes; the representativeness statement lives in
                dataset-card-v2.1.

    Evidence E-eval-1 (renders GSN Sn1):
        eval-report-rc-2026-07-a3c1.pdf, signed by the model-evaluation-engineer
        lead, with bootstrap CI per MOD-EVAL evidence-contract v1.
```

Translation discipline checks:

- The leaf GSN assumption `A2` attached to `G3.1` renders as a CAE `Assumption:` side-warrant on `C1.3.15.a`, *not* on `C1.3.15` and *not* on `C1`. Chapter `02` is explicit that assumptions attach where they load-bear.
- The GSN solution `Sn1` renders as a CAE Evidence reference *inside* the argument `A1.3.15.a`, not as a separate top-level node. Chapter `03`'s "Evidence-incorporation" block is the block whose job is to land evidence on a leaf.
- The argument block on this leaf is a labelled **hybrid** — Concretion + Evidence-incorporation — because the argument first concretises the abstract accuracy claim into a measurable threshold and then incorporates the eval report. Chapter `03` says a hybrid is legitimate so long as it is named explicitly; do not hide it.

### 5. Run the fidelity check

At the bottom of `cae-rendering.md`, append a two-column table that walks every node in the source GSN snippet and names its CAE counterpart. This is the "no silent additions, no silent drops" check from chapter `03`.

```markdown
## Fidelity check: GSN source → CAE rendering

| GSN node  | GSN type       | CAE counterpart           | CAE role                 |
|-----------|----------------|---------------------------|--------------------------|
| G1        | Goal           | C1                        | Claim                    |
| C1 (tier) | Context        | C1 Context (tier)         | Side-warrant (Context)   |
| C2 (juri) | Context        | C1 Context (jurisdiction) | Side-warrant (Context)   |
| A1        | Assumption     | C1 Assumption             | Side-warrant (Assumption)|
| J1        | Justification  | C1 Warrant                | Side-warrant (Warrant)   |
| S1        | Strategy       | Argument A1 (Decomposition) | Argument                |
| G2        | Goal           | C1.2                      | Claim                    |
| G3        | Goal           | C1.3                      | Claim                    |
| G4        | Goal           | C1.4                      | Claim                    |
| G5        | Goal           | C1.5                      | Claim                    |
| G6        | Goal           | C1.6                      | Claim                    |
| G3-Art15  | Goal           | C1.3.15                   | Claim                    |
| S2        | Strategy       | Argument A1.3.15 (Decomposition) | Argument         |
| G3.1      | Goal           | C1.3.15.a                 | Claim                    |
| G3.2      | Goal           | C1.3.15.b                 | Claim                    |
| G3.3      | Goal           | C1.3.15.c                 | Claim                    |
| A2        | Assumption     | C1.3.15.a Assumption      | Side-warrant (Assumption)|
| Sn1       | Solution       | E-eval-1 under A1.3.15.a  | Evidence                 |
```

Then confirm:

- Every GSN node has exactly one CAE counterpart.
- Every CAE node has exactly one GSN source (no silent additions).
- Every assumption's attachment point in CAE matches its `InContextOf` target in GSN.
- The argument blocks used (Decomposition at `A1` and `A1.3.15`, Concretion + Evidence-incorporation at `A1.3.15.a`) are legitimate under chapter `03`'s five-block catalogue.

## Expected output

A single `cae-rendering.md` file, roughly one page, that walks top-down from `C1` to evidence `E-eval-1` via one developed branch, with every argument node labelled with its CAE block and every side-warrant attached at the node it load-bears, plus a fidelity-check table at the bottom.

## Checkpoint

You pass this lab if:

- Every GSN node in the source snippet has a one-to-one CAE counterpart in your rendering (checked via the fidelity table).
- Every CAE argument is labelled with one of the five blocks (Decomposition, Substitution, Concretion, Calculation, Evidence-incorporation) or a labelled hybrid, per chapter `03`.
- The leaf assumption (`A2` → `C1.3.15.a Assumption`) is attached at the leaf claim, not at the top.
- The content strings of claims and evidence match the GSN source verbatim — no rewording introduced at translation time.
- The fidelity table has no silent additions (a CAE node without a GSN source) and no silent drops (a GSN node without a CAE counterpart).

## Stretch (optional)

- Extend the rendering with the GSN away-goal case (chapter `02`'s `G3.3 → AG-SEC-1 → SEC-ARM-v2 §C-2.3`). The CAE counterpart is an *away-claim* incorporated inside an argument block (chapter `03`'s worked `C1.1.15.c`). Keep the identifier form consistent.
- Pick one of the five sub-claims (`C1.2` through `C1.6`) and sketch what its sub-argument block would be *if* you had to decompose it one level further. Name only the block; do not invent sub-claim content the chapter does not give you. The point is to practice recognising which block fits (per-article decomposition is still Decomposition; moving a framework-level claim like "SR 11-7 discharged" to a specific clause citation would be Substitution).
- Run the inverse translation: take your CAE rendering and sketch the GSN diagram it reconstitutes (ASCII or on paper). Confirm that no CAE node drops when re-rendered as GSN.
