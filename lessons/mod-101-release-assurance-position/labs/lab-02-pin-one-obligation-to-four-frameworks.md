# Lab 02 — Pin One Release-Gate Obligation to All Four Frameworks

**Estimated duration:** 60 minutes.

## Objective

Take a *single* release-gate obligation and produce a one-line crosswalk row that pins it to (a) a NIST AI RMF sub-category, (b) an ISO/IEC 42001 clause, (c) an EU AI Act article, (d) a values-baseline principle, and (e) the peer who owes the underlying evidence. The point of the lab is not volume — it is accuracy: every citation uses the exact identifier the chapters use, and nothing is invented.

This lab differs from the module's exercises. Exercise `02` maps ten obligations into NIST AI RMF only; exercise `03` walks a clause structure; exercise `04` walks EU AI Act articles. This lab's unit of work is the *single-row* crosswalk across all four framework columns at once — the atomic skill the exercises assemble at scale.

## Prerequisites

- Chapter `02-nist-ai-rmf-and-playbook.md` (sub-category identifiers).
- Chapter `03-iso-iec-42001-clause-structure.md` (clause mapping).
- Chapter `04-eu-ai-act-articles-shaping-the-release-gate.md` (article mapping).
- Chapter `05-international-values-baseline.md` (OECD / CoE / UNESCO principles).
- Chapter `06-deferral-contract.md` (peer evidence owners).
- A terminal with `grep` and a text editor.

## Steps

### 1. State the obligation in outcome language

Open a new file `obligation-row.md`. Write the obligation in NIST-style outcome language (the shape the Playbook uses) rather than artefact language.

For this lab the obligation is:

> *The AI system's resilience to prompt injection on its deployment surface is measured, meets or exceeds a declared threshold T with stated statistical uncertainty, and is maintained across the system's lifecycle.*

This is lifted from chapter `02`'s worked example and chapter `04`'s Article 15 implication. Record it verbatim at the top of the file.

Expected: `obligation-row.md` carries the obligation statement and nothing else yet.

### 2. Pin the NIST AI RMF sub-category

Use the chapter `02` material to pick the *primary* sub-category and at most one or two secondaries. Do not over-plug.

Grep the chapter to confirm the sub-category identifier before writing it:

```bash
grep -n "MEASURE-2" /path/to/mod-101/02-nist-ai-rmf-and-playbook.md
```

Expected: you can see the identifiers chapter `02` names — `MEASURE-2.7` (security / resilience, cross-references AI 100-2) and `MEASURE-2.13` (measurement efficacy). Pick `MEASURE-2.7` as primary.

Append to `obligation-row.md`:

```markdown
## NIST AI RMF

- **Primary sub-category:** `MEASURE-2.7` — security and resilience.
- **Secondary sub-category:** `MEASURE-2.13` — measurement efficacy (is the
  prompt-injection suite representative of the deployment surface?).
- **Cross-reference:** NIST AI 100-2 (adversarial-ML taxonomy).
- **Playbook actions consulted:** <IDs read during actual gate run — note "to
  be filled from airc.nist.gov">.
```

Do not invent Playbook action numbers. Leave the slot explicit.

### 3. Pin the ISO/IEC 42001 clause

Open chapter `03`. The obligation touches (a) risk assessment (clause 6.1), (b) operation (clause 8), and (c) performance evaluation (clause 9 — "maintained across the lifecycle"). The *primary* clause depends on where the auditor would first look; for a measured-threshold obligation the primary is clause 6.1 for the assessment itself and clause 8 for the operational discharge.

Append:

```markdown
## ISO/IEC 42001:2023

- **Primary clause:** 6.1.2 — AI risk assessment (the measurement itself).
- **Operational clause:** 8 — Operation (the gate's standing procedure runs
  the measurement and records the decision).
- **Adjacent standard for method:** ISO/IEC 24029-2:2023 (robustness of
  neural networks) — chapter `03` lists it as the method reference for the
  robustness clause.
- **Annex A category:** AI system life cycle — verification and validation.
```

### 4. Pin the EU AI Act article

Open chapter `04`. Article 15 (accuracy, robustness, cybersecurity) is the obvious landing. Article 9 (risk-management system) carries the overall shape; Article 72 carries the maintenance ("across the lifecycle") part.

Append:

```markdown
## EU AI Act (Regulation (EU) 2024/1689)

- **Primary article:** Article 15 — accuracy, robustness, and cybersecurity.
- **Shape article:** Article 9 — risk-management system (the obligation is
  one row inside the RMS).
- **Lifecycle article:** Article 72 — post-market monitoring (the "maintained
  across the lifecycle" clause of the obligation).
- **Note on scope:** Articles 9, 15, and 72 apply as written to high-risk AI
  systems; for a non-high-risk system the gate still shapes its evidence to
  the article pattern because the Act is the global reference shape
  (chapter `04`, closing section).
```

### 5. Pin the values-baseline principle

Open chapter `05`. The principles that an obligation of this shape sits under:

Append:

```markdown
## Values baseline

- **OECD AI Principles:** robustness, security, and safety.
- **Council of Europe Framework Convention:** reliability (robustness,
  cybersecurity, functional safety).
- **UNESCO Recommendation:** safety and security.
- **Cross-check pass:** the obligation does not conflict with proportionality
  (the suite is representative of the deployment surface, not a maximal
  battery) or with human oversight (the gate verifies, not substitutes for,
  the overseer design — see Article 14 interaction).
```

### 6. Pin the peer evidence owner

Open chapter `06`. The red-team / adversarial-ML report row is on the `ai-risk-engineer`'s desk; the statistical framing of the threshold is on the `model-evaluation-engineer`'s desk; the deployment-surface instrumentation is on the `ai-eval-engineer`'s desk.

Append:

```markdown
## Peer owners (from the deferral contract)

- **Harm model and red-team report (threshold T measurement):**
  `ai-risk-engineer` (level 25) — per chapter `06`, "Red-team / adversarial-ML
  evaluation report with methodology, coverage, and residuals."
- **Statistical framing of T and its uncertainty u:**
  `model-evaluation-engineer` (level 30, ML Engineering) — per chapter `06`,
  "Statistical framing of each threshold — estimator, confidence interval,
  sample-size justification."
- **Deployment-surface instrumentation feeding the suite and the online-eval
  slice:** `ai-eval-engineer` (level 30, AI Engineering) — per chapter `06`,
  "Instrumentation design that satisfies the log-retention requirement."
- **Eval-set integrity (so the suite can be trusted):** `ai-infra-security`
  (level 35).
```

### 7. Produce the final single-line row

At the bottom of `obligation-row.md`, consolidate the pinning into the one-line shape a release-gate schema would carry. This is the atomic unit of `mod-103`.

Append:

```markdown
## Final row

| Obligation | NIST AI RMF | ISO/IEC 42001 | EU AI Act | Values baseline | Evidence owner(s) |
|------------|-------------|---------------|-----------|-----------------|-------------------|
| Resilience to prompt injection ≥ T (uncertainty u), maintained across lifecycle | MEASURE-2.7 (+ MEASURE-2.13) | clause 6.1.2, clause 8 | Article 15 (+ Article 9, Article 72) | OECD robustness / CoE reliability / UNESCO safety | ai-risk-engineer (report), model-evaluation-engineer (framing), ai-eval-engineer (instrumentation), ai-infra-security (eval-set integrity) |
```

### 8. Self-check the pinning

Run through these self-checks before closing the file:

- **No invented identifiers.** Each sub-category, clause, and article identifier appears in the chapters. Re-grep if unsure:

  ```bash
  grep -n "Article 15\|Article 9\|Article 72" /path/to/mod-101/04-eu-ai-act-articles-shaping-the-release-gate.md
  ```

- **No peer-craft creep.** The row does not have the AI Assurance Engineer as the owner of the red-team report or the statistical framing. Those are peer craft.
- **No over-plugging.** You are citing at most two secondary sub-categories / clauses / articles. If you have five, re-read chapter `02`'s "Do not over-plug" guidance (it also appears in `exercise-02`'s starter guidance).
- **Values-baseline cross-check is a note, not a column.** The row names which principles the obligation sits under, not an independent release-gate.

## Expected output

A single markdown file `obligation-row.md` that walks the five framework columns and ends in a one-line table. Length: roughly one page.

## Checkpoint

You pass this lab if:

- Every citation in your row appears verbatim in chapters `02`–`06`.
- The final row names the peer owner for each piece of evidence, and no row names the AI Assurance Engineer as the craft owner.
- The pinning would survive a 15-minute review by someone reading the chapters cold — i.e. they could follow each citation back to the exact paragraph.
- No numeric threshold, Playbook action ID, or confidence interval is invented. Slots for those are explicit.

Stretch (optional):
- Produce a second row for *"instructions-for-use is accompanied by concise, complete, correct, clear information to the deployer"* (chapter `04`, Article 13) and cite its NIST sub-category, ISO clause, Article, principle, and peer owner.
- Produce a third row for an obligation the technical frameworks do not cover but the values baseline flags (e.g. an *effective-remedies* channel) — note explicitly in the NIST / ISO / EU columns that the primary citation is to the values baseline and that the technical citations are secondary.
