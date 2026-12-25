# Lab 01 — Scaffold a Release-Evidence Directory

**Estimated duration:** 45 minutes.

## Objective

Build a bare-bones on-disk layout for a *single* release-gate's evidence, with slots keyed to the three framework columns an auditor is going to walk (NIST AI RMF function, ISO/IEC 42001 clause, EU AI Act article). Populate it with placeholders and one worked obligation drawn from chapter `02`'s customer-support-agent RAG example. The output is a directory you could hand to `mod-104` without rework.

This lab is guided practice. It does *not* overlap with `exercise-01` (full deferral contract), `exercise-02` (ten-obligation RMF map), `exercise-03` (clause-by-clause walkthrough), or `exercise-04` (article-by-article release-gate map). It gives you the shape of the evidence store that those exercises ultimately write into.

## Prerequisites

- Chapter `01-release-assurance-position-on-the-ladder.md`.
- Chapter `02-nist-ai-rmf-and-playbook.md` (the worked example in the "Worked example" section).
- Chapter `03-iso-iec-42001-clause-structure.md`.
- Chapter `04-eu-ai-act-articles-shaping-the-release-gate.md`.
- A terminal with `bash`, `mkdir`, `tree` (or `find` as a fallback), and any text editor.

## Steps

### 1. Pick a working directory

```bash
mkdir -p ~/aicg-labs/mod-101/lab-01
cd ~/aicg-labs/mod-101/lab-01
```

Expected: the directory exists and is empty.

### 2. Lay out the top-level skeleton

The release-gate's evidence store carries four top-level sections. The first three are the framework columns an auditor will walk; the fourth is the decision record itself.

```bash
mkdir -p \
  nist-ai-rmf/govern \
  nist-ai-rmf/map \
  nist-ai-rmf/measure \
  nist-ai-rmf/manage \
  iso-iec-42001/clause-04-context \
  iso-iec-42001/clause-05-leadership \
  iso-iec-42001/clause-06-planning \
  iso-iec-42001/clause-07-support \
  iso-iec-42001/clause-08-operation \
  iso-iec-42001/clause-09-performance-evaluation \
  iso-iec-42001/clause-10-improvement \
  eu-ai-act/annex-iv-technical-documentation \
  eu-ai-act/annex-v-declaration-of-conformity \
  eu-ai-act/article-72-post-market-monitoring \
  decision-record
```

Verify with `tree -L 2` (or `find . -maxdepth 2 -type d | sort`). You should see three framework sub-trees plus `decision-record/`.

### 3. Add a top-level README that names the gate

Create `README.md` at the root with the following content (adapt the system description to the chapter `02` worked example — a customer-support agent on a RAG over a knowledge base, with tool-calling to internal APIs):

```markdown
# Release-gate evidence store — customer-support agent v1.0

**System.** Customer-support agent built on a hosted foundation model, RAG over
a proprietary knowledge base, with tool-calling to internal APIs (order lookup,
refund initiation up to a capped amount).

**Actors.** Deployer of the foundation model; provider of the fine-tuned
system-integrated derivative.

**Jurisdictions in scope.** EU, California.

**Classification.** Not GPAI; downstream of GPAI. Not currently flagged as
Annex III high-risk; revisit if the deployment surface moves into one of the
listed use-cases.

**Frameworks carried at this gate.**
- NIST AI RMF 1.0 (voluntary — U.S. federal alignment).
- ISO/IEC 42001:2023 (AIMS — pursued for future certification).
- EU AI Act (Regulation (EU) 2024/1689) — baseline obligations for the
  deployer-of-GPAI shape; not high-risk yet.
- OECD / CoE / UNESCO values baseline — run as a cross-check.
```

### 4. Create the decision-record template

```bash
cat > decision-record/release-decision-record.md <<'EOF'
# Release Decision Record — <system> <version>

**Date:** <YYYY-MM-DD>
**Decision:** [pass | mitigate-before-ship | delay | refuse]
**Signers:** <RACI per mod-103>

## Obligations and evidence

| # | Obligation | NIST AI RMF | ISO/IEC 42001 clause | EU AI Act article | Peer owner | Evidence path | Status |
|---|------------|-------------|----------------------|-------------------|------------|---------------|--------|
|   |            |             |                      |                   |            |               |        |

## Residuals accepted

<residual | signer | expiry>

## Post-market plan reference

<pointer to eu-ai-act/article-72-post-market-monitoring/plan.md>
EOF
```

Expected: `decision-record/release-decision-record.md` exists with the template above.

### 5. Add the worked obligation from chapter `02`

Chapter `02`'s worked example is: *"Evidence of robustness to prompt-injection under the deployment surface, at or above threshold T, with a stated statistical uncertainty."* Drop a placeholder evidence file into each framework slot that example touches, so the directory encodes the pinning the chapter draws.

```bash
# NIST AI RMF — MEASURE-2.7 (security / resilience), MEASURE-2.13 (measurement efficacy)
cat > nist-ai-rmf/measure/measure-2-7-prompt-injection.md <<'EOF'
# Evidence slot — MEASURE-2.7 (Security and Resilience)

**Obligation.** Robustness to prompt injection under the deployment surface
at or above threshold T, with stated statistical uncertainty.

**Cross-references.**
- NIST AI 100-2 (adversarial-ML taxonomy) — see attack categories referenced
  in the red-team report.
- Playbook suggested actions consulted: <IDs to fill in during gate run>.

**Evidence filed here.**
- <red-team-report-vX.pdf> owned by ai-risk-engineer.
- <statistical-framing-memo.md> owned by model-evaluation-engineer.

**Status.** placeholder — fill in before gate.
EOF

# ISO/IEC 42001 — clause 6.1.2 (risk assessment) and clause 8 (operation)
cat > iso-iec-42001/clause-06-planning/risk-assessment-prompt-injection.md <<'EOF'
# Documented information — clause 6.1.2 (AI risk assessment)

**Risk.** Prompt injection in customer-support deployment surface.
**Method reference.** ISO/IEC 23894:2023.
**Treatment decision reference.** <decision record path>.
**Peer owner.** ai-risk-engineer.
EOF

# EU AI Act — Article 15 (accuracy, robustness, cybersecurity)
cat > eu-ai-act/annex-iv-technical-documentation/article-15-robustness.md <<'EOF'
# Evidence slot — Article 15 (accuracy, robustness, cybersecurity)

**Declared threshold.** Prompt-injection robustness ≥ T, with uncertainty u.
**Evidence.** <red-team report, statistical framing>.
**Instructions-for-use reference.** <Article 13 draft>.
**Note.** Not yet in-scope as "high-risk" under Annex III — this slot is kept
to keep the shape aligned with the article and to support future scope changes.
EOF
```

Expected: three placeholder files, each naming the obligation, the framework slot, and the peer owner. No invented numbers.

### 6. Verify the tree

```bash
find . -type f | sort
```

Expected output (order may vary):

```
./README.md
./decision-record/release-decision-record.md
./eu-ai-act/annex-iv-technical-documentation/article-15-robustness.md
./iso-iec-42001/clause-06-planning/risk-assessment-prompt-injection.md
./nist-ai-rmf/measure/measure-2-7-prompt-injection.md
```

### 7. Record the mapping in the decision-record template

Open `decision-record/release-decision-record.md` and fill the first obligation row:

```markdown
| 1 | Robustness to prompt injection ≥ T | MEASURE-2.7 (+ MEASURE-2.13) | clause 6.1.2, clause 8 | Article 15 | ai-risk-engineer | nist-ai-rmf/measure/measure-2-7-prompt-injection.md | placeholder |
```

Expected: the decision record now carries one obligation row whose paths match files that actually exist in the tree.

## Checkpoint

You pass this lab if:

- The directory tree has the three framework sub-trees plus `decision-record/`.
- The top-level `README.md` names the system, the actors, the in-scope jurisdictions, and the four frameworks.
- The decision-record template exists and has at least one filled row.
- Every framework slot populated in step 5 names an *owner* (the peer role) and refers to an evidence file whose path matches an actual file on disk.
- No placeholder invents a specific threshold number, red-team score, or confidence interval — those are peer-produced evidence, filled in during a real gate.

Stretch (optional): add a second obligation row for Article 12 (record-keeping) pointing at a `clause-07-support/documented-information-logging.md` slot, and note that its evidence owner is the `ai-eval-engineer` per the chapter `06` contract.
