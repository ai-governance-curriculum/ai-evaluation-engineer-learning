# Quiz 01 — Cards for External Audiences: Model, System, and Dataset Cards for Regulators, Notified Bodies, Third-Party Evaluators, and the Board

**Scope:** chapters `01`–`07` of mod-105.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. "Our model card reports overall accuracy on the eval set"

A product team ships a model card that reports overall macro-F1 on the full eval set, notes the intended use cases, and names the acceptable-use policy by URL. A reviewer asks for disaggregated metrics along the protected-attribute and locale factors and for the out-of-scope-use list; the team says the card is "Mitchell-compliant" and reports what Mitchell et al. asked for. Per chapter `01`, what is the correct view?

- A. The team is right; Mitchell et al. only require overall metrics plus intended use. Disaggregation is best practice, not a Mitchell requirement.
- B. The team is wrong on both counts. Mitchell et al.'s disaggregation move requires per-factor and intersection-of-factors metrics, not just top-line; a card that reports only overall accuracy is *not* a Mitchell card. The out-of-scope-use list is a first-class section (§2), not a footnote — its absence is a defeater a regulator will bind against under EU AI Act Article 13 or equivalent.
- C. The team is right about overall metrics; wrong about out-of-scope-use. Disaggregation is optional; out-of-scope-use is required.
- D. The team is wrong, but only because the EU AI Act supersedes Mitchell et al. Without the Act's obligations, Mitchell-compliance would be top-line + intended use.

## 2. YAML frontmatter and the head/body separation

An intern asks why the Hugging Face model-card format splits a YAML `metadata` block at the top from a Markdown body below, and whether that split matters when they are drafting an assurance card for a notified-body submission. Per chapter `01`, what is the useful framing to give the intern?

- A. The split is a Hub rendering convenience — the YAML is for leaderboard widgets and the body is for prose. The assurance-card shape can collapse the two into one document once it leaves the Hub.
- B. The split foreshadows the assurance-card shape's *machine-readable head + human-readable body*: the YAML is what a downstream tool (release-gate walker, notified body's compliance-management platform, board dashboard) parses; the body is what a human reads. Pin a canonicalised head format once and version it; every assurance card the program ships will rest on that separation.
- C. The split only matters for cards hosted on the Hub. Off-Hub cards should follow Mitchell et al.'s prose-only shape to stay vendor-neutral.
- D. The split is a security feature — the YAML is signed, the body is not. Assurance cards should sign the head only.

## 3. The three-way binding

An auditor opens a system card, reads a claim in §4 (quality attributes) — "macro-F1 = 0.912, 95% CI [0.897, 0.926] on `harm-eval-set/v3.2`" — and wants to verify it is defensible. The card producer's cover letter says "the metric is reproducible; please take it on the brand's trust." Per chapter `02`, what is the auditor's correct walk, and what does the cover letter mean?

- A. The cover letter is sufficient; brand reputation is one form of evidence and the walker trusts named producers.
- B. The auditor should take the point estimate at face value, since the CI is inside the published threshold.
- C. The auditor walks the three-way binding: claim in the body ↔ `evidence_pointers` entry in the head ↔ digest in the store ↔ solution in the case. Every leg must resolve; the cover letter is irrelevant to defensibility. A card whose claim cannot be walked to a signed digest in the store and to a case node is not an assurance card — it is a claim about a system.
- D. The auditor should request the raw eval logs; the head's digest is a convenience, not evidence.

## 4. Six invariants of the head

A card producer builds a release-gate walker that ingests assurance-card heads. They are deciding which checks to enforce at ingest. Per chapter `02`, which of the following is the correct *minimum* set the walker has to enforce?

- A. `card_id` unique and `producer_signature` valid — everything else is downstream content review.
- B. `card_id` unique per (subject, audience, version); `subject.content_address` resolves in the store; every `evidence_pointers.*.evidence_content_address` resolves in the store and each is signed by a producer whose identity matches the evidence-contract routing; `assurance_case.discharges` maps only to case nodes the case itself carries; `redaction_manifest` is complete on non-public variants; the producer signature is over the canonicalised head+body pair.
- C. Only `subject.content_address` and `assurance_case.case_content_address` need to resolve — the walker trusts the producer on the rest.
- D. Schema-version check and a presence check on `evidence_pointers` — a non-empty map is enough.

## 5. "Our system card has better numbers than the underlying eval report"

A release manager asks the card author to "polish" §4 of a system card: round macro-F1 from 0.912 to 0.91, drop the lower bound of the 95% CI from the public summary, and promote a stronger subgroup metric from a different, earlier eval run that was not in scope for this release. Per chapter `03`, what is the correct response?

- A. Rounding is fine (presentation-layer); dropping the CI lower bound is fine (brevity); promoting a different eval run is fine as long as it is cited.
- B. The system card is a *view* over the evidence tree, not a re-authoring. The card paraphrases and cites; it cannot say something the underlying evidence does not say. A reader who follows the pointer and finds a different claim has discovered a broken card. Rounding, dropping CIs, and promoting an off-scope eval are all re-authoring, not projection.
- C. Rounding and dropping are fine; swapping in a different eval run is not — the pointer has to resolve to the number on the card.
- D. All three edits are fine as long as the `producer_signature` is rotated after them.

## 6. Merging §4 and §5 into one table

A card author, under space pressure, proposes to merge the §4 (quality attributes / ISO/IEC 25059 spine) and §5 (safety-evidence summary / residual risk) tables into one combined "performance and safety" table on the system card. Per chapter `03`, what breaks when the two sections merge?

- A. Nothing breaks — a single table is more readable for a non-technical reviewer, and the underlying digests are unchanged.
- B. Only the public variant breaks; the regulator variant should keep the two sections separate.
- C. The two sections read against different thresholds and with different disclosure discipline. §4's rows are threshold-anchored; §5's are residual-risk-anchored and are redacted differently (attack payloads omitted from public, available under regulator). A merged table conflates threshold-pass/fail with residual-risk narrative and makes the card's redaction discipline harder to walk. Chapter `03`'s anti-patterns list names this explicitly.
- D. The merge is fine if the author also merges the `evidence_pointers` entries under a single composite claim ID.

## 7. "We discussed this impact at the workshop, so it's a finding"

An ISO/IEC 42005 impact-assessment facilitator writes up a workshop output. One finding reads: "The assessment considered potential adverse representational effects on an under-represented language group and assigned severity 'moderate', likelihood 'possible'." No evidence pointer is cited; the facilitator argues that "the facilitator-led workshop is itself the evidence." Per chapter `04`, what is the correct view?

- A. Workshop discussion is evidence; cite the workshop minutes digest and the finding is complete.
- B. The finding is a *hypothesis*, not a finding. Chapter `04`'s findings-invariants require every finding to cite at least one evidence pointer (red-team result, subgroup metric, stakeholder-interview transcript, external report) that resolves in the store, and every severity/likelihood to cite a rubric row whose rubric-content-address itself carries that row. Upgrade by citing evidence or downgrade out of the section. "We discussed it" is not evidence.
- C. The finding is complete if the rubric row is cited, even without an evidence pointer.
- D. The finding is complete at low-impact tiers; evidence pointers are required only for 'major' or 'catastrophic' severity.

## 8. FRIA vs base impact assessment

A deployer operating a high-risk AI system in the EU proposes to consolidate its base ISO/IEC 42005 impact assessment and its Article 27 Fundamental Rights Impact Assessment into a single artefact — "fewer documents to maintain." Per chapter `04`, what is the risk, and what is the recommended shape?

- A. Consolidation is the recommended shape — the FRIA and the base impact assessment are duplicative. Merge and move on.
- B. The FRIA is a specialisation of the base ISO/IEC 42005 output — same structure, with additional Article 27-required fields (categories of natural persons likely to be affected, specific risks of harm, human-oversight measures, measures if the risk materialises, internal-governance and complaints arrangements). The card treats the FRIA as a specialisation with its own `fria_content_address`; merging silently makes the FRIA ambiguous (an Article 27 reviewer cannot tell which content discharges which Article 27 sub-paragraph). Keep them as two artefacts, the FRIA specialising the base.
- C. The FRIA replaces the base; once Article 27 applies, only the FRIA is maintained.
- D. The base impact assessment is optional once a FRIA exists.

## 9. "Our quality-attribute row shows macro-F1 = 0.912 — what else do we need?"

A card author produces a §4 row that reads: `attribute: functional-adequacy, metric: macro-F1, value: 0.912, eval_set: harm-eval-set`. The threshold, CI, threshold rationale, eval-set digest, and reproducibility-bundle digest are absent — "the eval report has all of that, just follow the digest." Per chapter `05`, which fields *on the row itself* are non-negotiable, and why?

- A. The value and the metric name are enough; the digest resolves the rest.
- B. The row must additionally carry: a confidence interval; a threshold; a threshold-rationale content-address; an eval-report content-address; a reproducibility-bundle content-address; the eval-set pinned by content-address; and a `sacm_artifact_id`. A point estimate without a CI cannot survive statistical scrutiny; a threshold without rationale invites threshold-of-convenience drift; "our eval set" without a digest is not walkable six months later; and without a reproducibility-bundle pointer a third-party evaluator cannot verify independently. Every row must also name a case node it discharges.
- C. Threshold is required; CI is optional at non-regulated deployments.
- D. Threshold rationale and CI are optional on the card so long as the eval report carries them.

## 10. "We list user controllability but we have no metric on it"

A system card lists five ISO/IEC 25059 quality attributes in §4: functional adequacy, robustness, user controllability, transparency, and societal-and-ethical-risk mitigation. Four have at least one metric row with threshold + CI + rationale + digest. *User controllability* is listed with a prose sentence ("the system supports override via a /stop command") and no metric. Per chapter `05`, what is the correct response?

- A. Leave it — a prose description is adequate for soft quality attributes.
- B. Replace the prose with a marketing bullet and move on.
- C. Either report a metric (steerability/instruction-following on override prompts, refusal/opt-out consistency, user-preferences-respected metrics; or kill-switch latency / HITL escalation-rate / override-correctness for intervenability) with threshold + CI + rationale + eval-report digest, *or* drop the attribute from the section. A card that *lists* an attribute without evaluating it is over-claiming — chapter `05`'s anti-pattern list names this directly.
- D. Add a placeholder `metric: coming-soon` with a `0` value and a threshold of `0` so the schema validates; fix later.

## 11. Publishing canaries, attack payloads, and the redaction manifest

A public assurance card is being prepared. The authoring team asks about four fields: (i) specific jailbreak payloads from a red-team engagement; (ii) PII examples from the eval set; (iii) decontamination canary tokens and the exact overlap-tolerance thresholds; (iv) the top three training-data supplier names. Per chapter `06`, which description of the public-variant handling is correct?

- A. All four should be published in the public variant for transparency; regulators get the same content, just with a cover letter.
- B. All four should be redacted silently; publishing any of them invites legal exposure.
- C. All four get category-level or statistical-aggregate disclosure in the public variant with *enumerated* redaction manifest rows; the raw payloads, PII, canaries, and specific suppliers are available under confidentiality to the regulator and under evaluation agreement to the third-party evaluator. The board variant takes the aggregate trend and escalation position. Decontamination canaries are specifically statistical-redacted (publish the aggregate, withhold the mechanism) because publication nullifies the detection scheme. Silent redaction is broken in every case — every redaction cites a rationale row.
- D. Payloads and PII: redact and publish nothing about them. Canaries: publish fully (research transparency). Suppliers: publish fully (Article 53 summary).

## 12. The three-step cross-variant audit walk

A market-surveillance authority under EU AI Act Article 74 holds all four variants of an assurance-card family side by side: public, regulator, third-party evaluator, and board. The board variant reports a traffic-light quality attribute as `91%` (rounded); the public variant and the regulator variant carry the value `0.912` with CI `[0.897, 0.926]`; the third-party evaluator variant carries the same value and a reproducibility-bundle pointer. Per chapter `07`, which description of the audit walk is correct?

- A. The authority compares the four variants' *subject identifiers* only. If the strings match, the walk passes; the numbers are the content-reviewer's concern.
- B. The walk is a three-step comparison: (1) `subject.content_address` identical across all four; (2) claim values identical across variants, with presentation-layer rounding declared in the head (the board variant must carry a `rounding.rule`/`rounding.applied_to` block, and the full-precision value is still in the head); (3) every delta between the public variant and each non-public variant appears in that variant's `redaction_manifest` with a `reason` and a `rationale_content_address`. A delta that is not enumerated is a defeater. The six load-bearing invariants (canonical case, subject content-address, claim values, evidence-pointer digests, regime declarations, impact-assessment finding IDs) must all be identical across variants.
- C. The board variant's presentation-layer rounding is itself a defeater: numbers must be identical in every variant, head and body.
- D. The walk passes as long as all four variants have valid signatures; variant drift is a content issue, not a signature issue.

---

## Answer key

1. **B.** Chapter `01`'s "disaggregation move" paragraph is explicit: "A card that reports overall accuracy but not per-subgroup accuracy is *not* a Mitchell card." The out-of-scope-use list is named a first-class field whose "absence is a defeater," and the chapter ties it to EU AI Act Article 13 ("a stricter, legally binding version of this same move").
2. **B.** Chapter `01`'s "YAML frontmatter as machine-readable head" paragraph names the split as the ancestor of the assurance-card's "machine-readable core / human-readable body" separation and tells the author to "pin it once and version it." The assurance-card chapter `02` shape then builds on exactly that separation for regulator, notified body, evaluator, and board readers.
3. **C.** Chapter `02`'s "Traceability to the assurance case and the evidence store" section names the three-way binding (`claim ↔ pointer ↔ digest ↔ case node`) as what makes the card defensible, and its "what the assurance card is *not*" section is explicit that the card is not the case and is not the release-gate decision. Brand assurances outside the binding are not evidence — chapter `02`'s "defensibility failure" paragraph is written against exactly that.
4. **B.** Chapter `02`'s "six invariants the head has to hold" list enumerates these six checks as what "the release-gate walker will check at ingest." Any smaller set leaves one of the three-way-binding legs unchecked.
5. **B.** Chapter `03`'s invariants are explicit: "The system card is a view over the evidence tree, not a re-authoring. … The card cannot say something the underlying evidence does not say; if the reviewer follows the pointer and finds a different claim, the card is broken." The anti-patterns list names "rewriting the eval report inside the card" and "losing the version pin" as specific defeaters.
6. **C.** Chapter `03`'s anti-patterns list names "Merging safety and capability into one table" directly: "The reader reads safety and capability against different thresholds and with different disclosure discipline. Keep the tables distinct; the head carries them under separate `evidence_pointers` entries." Chapter `06` adds the redaction-discipline reason (attack payloads live on §5, not §4).
7. **B.** Chapter `04`'s "three invariants over findings" paragraph is explicit: "Every finding's evidence pointers resolve in the store. A finding without evidence is a claim, not a finding." The anti-pattern "Findings without evidence" is named directly, with "we thought about it in a workshop" as the exact failure mode.
8. **B.** Chapter `04`'s "Interaction with EU AI Act Article 27 FRIA" section treats the FRIA as a *specialisation* of the ISO/IEC 42005 output "— same structure, additional fields the Article 27 text requires," and the anti-patterns list names "FRIA collapsed into the base impact assessment" specifically: "If the release is in scope for Article 27, the FRIA carries fields the base impact assessment does not require. Merging them silently means the FRIA becomes ambiguous."
9. **B.** Chapter `05`'s "six invariants over each row" paragraph requires every row to name: a case node; a threshold; a threshold rationale; a CI; the eval set by content-address; and the reproducibility bundle by content-address. The row shape block adds the `sacm_artifact_id`. The chapter's anti-patterns list names "point estimates without CIs" and "missing eval-set pin" as specific defeaters.
10. **C.** Chapter `05`'s anti-patterns list names "Quality attribute claimed but not evaluated" directly: "A card that lists *user controllability* as a quality attribute but reports no metric on it is over-claiming. Either report a metric or drop the attribute from the section." The chapter's mapping table gives candidate metric families (steerability, refusal/opt-out consistency, kill-switch latency, override-correctness).
11. **C.** Chapter `06`'s per-field decision-rule sections give each public-variant handling: attack payloads by rate + taxonomy + trend (category-level); PII by eval-set metadata + integrity attestation (raw set withheld); canaries by *statistical* redaction (aggregate rate published, mechanism withheld — because publication nullifies the scheme); supplier names at Article 53 summary level in public, specific names under confidentiality. The chapter's redaction-manifest invariants require every redaction to be enumerated with a cited rationale row — "silent redaction is broken."
12. **B.** Chapter `07`'s "The audit walk across variants" section names the three-step walk in exactly this order, and its "What has to stay identical across all four variants" list enumerates the six invariants. Presentation-layer rounding is explicitly allowed only when the head declares the rounding rule and the full-precision value is retained; a board variant that rounds silently is the specific defect chapter `07`'s anti-patterns list names ("Presentation-layer rounding is legal only if declared").
