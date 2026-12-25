# Quiz 01 — Release-Assurance Position on the Ladder

**Scope:** chapters `01`–`06` of mod-101.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. Peer confusion — the LLM-as-judge question

A customer-support RAG system fails its release-gate because the LLM-as-judge used in the product's eval harness is not correlated with human raters. Whose desk does re-engineering the judge scoring sit on?

- A. The AI Assurance Engineer (level 35) — it is an evaluation finding and evaluation is in the title.
- B. The `ai-eval-engineer` (level 30, AI Engineering family).
- C. The `model-evaluation-engineer` (level 30, ML Engineering family).
- D. The `senior-ai-governance-architect` (level 50).

## 2. Peer confusion — the bootstrap CI question

A release-gate threshold needs a defensible statistical framing: which estimator, what confidence interval, what sample size justifies the stated uncertainty. Whose evidence is that?

- A. The `ai-governance-analyst`.
- B. The `ai-risk-engineer`.
- C. The `model-evaluation-engineer`.
- D. The AI Assurance Engineer herself — she is deciding the gate, so she authors the method.

## 3. NIST AI RMF functions — where does the decision live?

An auditor asks "point me at the NIST AI RMF function under which your release-gate *decision* — accept, mitigate, delay, or refuse — is recorded." Which function is the right pointer?

- A. GOVERN.
- B. MAP.
- C. MEASURE.
- D. MANAGE.

## 4. The Playbook versus AI 100-1

What does the NIST AI RMF Playbook (hosted on `airc.nist.gov`) add on top of AI 100-1?

- A. Legal enforceability for the sub-categories against U.S. deployers.
- B. Per-sub-category suggested actions, transparency clauses, and cross-references to other frameworks (ISO/IEC 42001, EU AI Act, and more).
- C. The ISO/IEC 42001 Annex A control list in machine-readable form.
- D. A replacement crosswalk that supersedes the GenAI Profile (AI 600-1).

## 5. ISO/IEC 42001 clause placement — the evidence pipeline

Where in ISO/IEC 42001:2023 clauses 4–10 does the evidence pipeline (immutable logs, lineage, ML-BOM / SPDX AI, signed release-gate outputs) principally land for audit purposes?

- A. Clause 4 — Context of the organisation.
- B. Clause 7 — Support, specifically 7.5 documented information.
- C. Clause 8 — Operation.
- D. Clause 10 — Improvement.

## 6. Adjacent ISO standards — robustness

Which adjacent ISO/IEC standard supplies the robustness-of-neural-networks method that the release-gate can cite when it declares a robustness threshold under EU AI Act Article 15?

- A. ISO/IEC 23894:2023.
- B. ISO/IEC 42005:2025.
- C. ISO/IEC 24029-2:2023.
- D. ISO/IEC 42006.

## 7. EU AI Act — Article 11 versus Article 13

Which statement best distinguishes EU AI Act Article 11 technical documentation from Article 13 instructions for use?

- A. They are the same document under two names; Article 11 is the index and Article 13 is the body.
- B. Article 11 is the internal-facing statutory dossier (per Annex IV) demonstrating Chapter III, Section 2 compliance; Article 13 is the deployer-facing instructions for use.
- C. Article 11 applies to GPAI only; Article 13 applies to high-risk only.
- D. Article 11 is the EU declaration of conformity; Article 13 is the Article 49 registration record.

## 8. EU AI Act — Article 55 scope

Article 55 of the EU AI Act imposes which additional obligations, and on whom?

- A. All high-risk AI system providers under Annex III must perform standardised adversarial evaluation.
- B. Every GPAI provider, regardless of designation, must assess systemic risks at Union level.
- C. Providers of GPAI models with systemic risk must perform state-of-the-art model evaluation (including adversarial testing), assess and mitigate Union-level systemic risk, report serious incidents to the AI Office, and ensure cybersecurity of the model.
- D. Deployers of high-risk AI systems must register under Article 49 and keep logs for ten years.

## 9. EU AI Act — Article 12 and Article 72

Why does the release-assurance program require that Article 12 (record-keeping) is discharged *before* the release-gate can pass, rather than after ship?

- A. Because the EU database referred to in Article 71 pulls the logs directly at registration time.
- B. Because the logging design is what makes the Article 72 post-market monitoring the release-gate also owes actually possible; retrofitting logging after ship would break the monitoring plan.
- C. Because Article 12 is the prohibited-practices check from Article 5.
- D. Because Article 12 is the EU declaration of conformity and the gate cannot pass without it.

## 10. Values baseline — role in the release-gate

The release-assurance program has discharged every EU AI Act article in scope, every NIST AI RMF sub-category in scope, and every ISO/IEC 42001 clause 4–10. According to chapter `05`, what does the values baseline (OECD / CoE / UNESCO) add to this picture?

- A. Nothing — the technical frameworks fully subsume the values baseline.
- B. A separate statutory release-gate that must also pass independently.
- C. A cross-check against the assembled assurance case that catches obligations (effective remedies, sustainability, proportionality) the technical frameworks alone are likely to let through.
- D. A replacement crosswalk that supersedes the Playbook's transparency clauses.

## 11. Values baseline — the one binding instrument

Which of the three instruments is a *binding international treaty* for states that sign and ratify it?

- A. The OECD AI Principles.
- B. The Council of Europe Framework Convention on Artificial Intelligence and Human Rights, Democracy and the Rule of Law.
- C. The UNESCO Recommendation on the Ethics of Artificial Intelligence.
- D. None — all three are soft-law instruments.

## 12. Deferral contract — missing evidence

The release-gate is scheduled for Friday. The `ai-risk-engineer` has not delivered the signed red-team report their row of the deferral contract calls for. According to chapter `06`, what does the release-assurance program do?

- A. Backfill the red-team work itself so the gate stays on schedule.
- B. Pass the gate with a note that the evidence will arrive after ship.
- C. Delay the gate, file a nonconformity, and escalate to the peer who owes the evidence — or, if that peer is out of capacity, to the head of AI governance for reprioritisation.
- D. Re-write the deferral contract to remove the red-team row.

---

## Answer key

1. **B.** Chapter `01` places the application-layer eval engineering surface — including LLM-as-judge in product pipelines — on the `ai-eval-engineer`'s desk. This role consumes the judge scores into an assurance case; it does not re-engineer them.
2. **C.** Chapter `01` says the `model-evaluation-engineer` owns methodological depth: validity theory, bootstrap confidence intervals, benchmark construction, calibration. This role cites that methodology into the assurance case; it does not re-derive it.
3. **D.** Chapter `02` puts response strategies (accept / mitigate / transfer / avoid) under MANAGE — so the release-gate decision itself lives there. GOVERN authorises the program; MAP sets context; MEASURE is where evidence is produced.
4. **B.** Chapter `02` identifies the Playbook as the companion knowledge base that carries per sub-category suggested actions, transparency / documentation clauses, and cross-references to ISO/IEC 42001, EU AI Act, and others.
5. **B.** Chapter `03` says the evidence pipeline is the operationalisation of "documented information is available and suitable for use, adequately protected" — ISO/IEC 42001 clause 7.5. Operation (clause 8) is where the release-gate procedure runs; the pipeline supports it.
6. **C.** Chapter `03` lists ISO/IEC 24029-2:2023 as the adjacent standard for robustness of neural networks. 23894 is AI risk-management guidance, 42005 is impact assessment, 42006 is certifier accreditation.
7. **B.** Chapter `04` draws the line explicitly: Article 11's technical documentation is the internal-facing statutory dossier (per Annex IV); Article 13 is the deployer-facing instructions for use. The external system card in `mod-105` derives from both.
8. **C.** Chapter `04` describes Article 55 as the extra layer on *providers of GPAI models with systemic risk*: standardised model evaluation including adversarial testing, Union-level systemic-risk assessment and mitigation, serious-incident reporting to the AI Office, and cybersecurity of the model and its infrastructure.
9. **B.** Chapter `04` identifies Article 12 as the statutory backing for the evidence pipeline and makes it feed post-market monitoring under Article 72. The release-gate specifies what is logged, retention, and how logs connect to surveillance — a design decision that has to be made before ship, not after.
10. **C.** Chapter `05` is explicit that the values baseline is a cross-check against the assurance case, not a separate gate. It catches the obligations (effective remedies, sustainability, proportionality, awareness) the technical frameworks alone would let you miss.
11. **B.** Chapter `05` identifies the Council of Europe Framework Convention (opened for signature 2024-09-05) as the first *binding* international treaty on AI for states that ratify it. The OECD Recommendation and the UNESCO Recommendation are soft-law instruments.
12. **C.** Chapter `06`'s first failure mode — evidence missing but the deferral well-defined — prescribes: delay, file a nonconformity (ISO/IEC 42001 clause 10), and escalate to the party that owes it (or to the head of AI governance if that party is out of capacity). Backfilling peer craft is the loss-of-altitude failure the whole chapter warns against.
