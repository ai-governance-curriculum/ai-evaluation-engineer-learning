# Lab 03 — Deferral-Contract Triage Drill

**Estimated duration:** 30 minutes.

## Objective

Diagnose three short scenarios in which a release-assurance engineer has either *reached down* (done peer craft) or *reached up* (done architect or head-level work) — the two altitude failures chapter `01` warns about. For each scenario, identify the misassignment, cite the chapter it is grounded in, and propose the correction.

This lab does not produce a full deferral contract (that is `exercise-01`). It drills the operational judgement a release-assurance owner needs *during* gate operation — when a specific incoming artefact lands on the wrong desk and a decision has to be made quickly.

## Prerequisites

- Chapter `01-release-assurance-position-on-the-ladder.md`.
- Chapter `06-deferral-contract.md` (especially the *"What to do when a party does not deliver"* section).
- Any text editor.

## Steps

### 1. Prepare the response sheet

Create `triage-responses.md` with one section per scenario:

```markdown
# Triage responses — lab 03

## Scenario 1 — Judge calibration
- **Misassignment type:** [reach-down | reach-up | correctly assigned]
- **Chapter / section citation:**
- **Correction:**
- **Interim disposition at the gate:**

## Scenario 2 — Control-library edit
- **Misassignment type:**
- **Chapter / section citation:**
- **Correction:**
- **Interim disposition at the gate:**

## Scenario 3 — Missing harm inventory
- **Misassignment type:**
- **Chapter / section citation:**
- **Correction:**
- **Interim disposition at the gate:**
```

### 2. Scenario 1 — Judge calibration

**Situation.** The release-gate for a GenAI summarisation feature is three days away. The LLM-as-judge used in the product eval harness shows a 0.42 correlation with the human-rater sample on the summarisation task. The assurance engineer sits down to rewrite the judge prompt and re-tune a few thresholds in the harness so correlation climbs above 0.8 before the gate.

**Your task.** Fill in Scenario 1 in `triage-responses.md`.

**What to notice.** Chapter `01` places the application-layer eval engineering surface — including LLM-as-judge in product pipelines — on the `ai-eval-engineer` (level 30, AI Engineering) desk. The assurance engineer re-tuning the judge is a *reach-down*: the loss-of-altitude failure the chapter opens with.

**Correct response.** The assurance engineer does not edit the judge prompt. The judge-vs-human calibration record is on the `ai-eval-engineer`'s row of the deferral contract (chapter `06`). If the calibration record is inadequate, the assurance engineer writes an explicit inadequacy finding, requests a specific calibration rerun or expansion of the human-rater sample, and either delays the gate or accepts the residual (with a signer). They do not redo the peer's craft.

Expected content in the response sheet: at minimum "reach-down," citation to chapter `01` differentiator section *and* chapter `06` failure-mode 4 ("evidence is present but inadequate"), correction = "do not edit the judge; write inadequacy finding; request specific rerun; delay or accept residual with signer."

### 3. Scenario 2 — Control-library edit

**Situation.** During the gate for a new credit-scoring derivative, the assurance engineer notices that the institution's control library (the Annex A-shape list of controls the gate references) is missing a control for "foundation-model supplier attestations at the Article 25 value-chain shape." She drafts the control, adds it to the library, pushes it through the governance repo, and lands it the same day so the gate can reference it.

**Your task.** Fill in Scenario 2.

**What to notice.** Chapter `01` and chapter `06` both place the institution's *control library* on the `senior-ai-governance-architect` (level 50) desk. Editing the control library is a *reach-up*: the loss-of-authority failure where this role authors something above its altitude. The missing control is a real finding, but the fix is not to land it in the library — it is to flag the gap to the architect and have the architect reconcile it.

**Correct response.** The assurance engineer files the gap finding with the architect, records a nonconformity in her own program against the deferral contract row ("control library owes us a control for this value-chain shape"), and either delays the gate or accepts a scoped residual against the specific deployment context while the architect reconciles. She does *not* land the control herself; doing so would break cross-jurisdictional reconciliation the architect owns.

Expected content: "reach-up," citation to chapter `01` architect-level ownership and chapter `06` second failure mode ("evidence is present but the deferral is unclear") or chapter `06`'s "from `senior-ai-governance-architect`" row, correction = escalate the gap; delay or scope-residual.

### 4. Scenario 3 — Missing harm inventory

**Situation.** The release-gate for a healthcare-diagnostic classifier is scheduled for Friday. The `ai-risk-engineer` was supposed to deliver a signed harm inventory v3 by Tuesday but is out on medical leave; no one else on the risk team has the context to sign it. The assurance engineer considers three options:
- (a) Author the harm inventory herself and run the gate on schedule.
- (b) Have the `ai-governance-analyst` first-draft one and sign it with a "best-effort" note.
- (c) Delay the gate.

**Your task.** Fill in Scenario 3.

**What to notice.** Chapter `01` places harm modelling on the `ai-risk-engineer` desk. Chapter `06`'s first failure mode (evidence missing, deferral well-defined) says: delay, file a nonconformity, and escalate — including, specifically, escalation to the head of AI governance for reprioritisation if the owing party is out of capacity. This is a *correctly assigned* row where the delivery has failed, not a misassignment — but the common wrong move is option (a), the reach-down.

**Correct response.** Option (c). The assurance engineer delays the gate, files a nonconformity against the deferral contract row, and escalates to the head of AI governance to reprioritise the risk team's queue (or to retain a third-party risk engineer for the specific inventory). She does not author the inventory herself (option a is a reach-down), and she does not accept a first-draft analyst signature as sufficient on a harm inventory (option b under-weights the artefact relative to the chapter `06` row, which calls for a *versioned and signed* harm inventory from the risk-engineering lead).

Expected content: "correctly assigned — delivery failure," citation to chapter `06` failure mode 1, correction = delay, nonconformity, escalation to head of AI governance.

### 5. Self-check

Re-read your three responses and verify:

- Each response names the failure direction (reach-down / reach-up / correctly assigned delivery failure).
- Each response cites a specific section of chapter `01` or chapter `06` — not just "chapter `06`" without a section.
- Each correction names a *concrete* next action (file inadequacy finding; request specific rerun; delay; escalate to a specific role; accept residual with signer).
- No correction has the assurance engineer doing peer craft (no authoring harm models, no rewriting judges, no editing the control library).

## Expected output

A single markdown file `triage-responses.md` with three filled sections, each roughly a short paragraph.

## Checkpoint

You pass this lab if:

- All three scenarios are triaged with the correct failure direction.
- Each response pairs a *chapter citation* with a *concrete next action*.
- No response proposes that the assurance engineer backfills peer craft or writes above her altitude.
- The interim disposition at the gate is specified in each case (delay / accept residual with signer / pass with nonconformity).

Stretch (optional):
- Add a fourth scenario of your own — ideally one that is ambiguous between reach-down and correctly-assigned-but-under-specified — and triage it. Scenarios where the `model-evaluation-engineer`'s statistical framing is "present but inadequate" are rich sources.
- For each scenario, draft the single-sentence email the assurance engineer would send to the escalation target. The constraint is that the email must cite the deferral-contract row by name and propose a specific disposition, not a question.
