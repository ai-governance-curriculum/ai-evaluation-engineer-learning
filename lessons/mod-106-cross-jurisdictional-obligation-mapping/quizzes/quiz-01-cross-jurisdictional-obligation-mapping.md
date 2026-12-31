# Quiz 01 — Cross-Jurisdictional Evaluation-Obligation Mapping: Anchor, Crosswalks, Overlays, Interoperability, and Emission

**Scope:** chapters `01`–`08` of mod-106.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. "We'll just ship one release-gate per instrument"

A programme ships an AI hiring product to EU employers under the EU AI Act, to NYC employers under Local Law 144, and to UK employers under ICO AI guidance. An engineering lead proposes maintaining a separate release-gate — with its own obligations list and evidence tree — for each instrument, so that each gate is simple. Per chapter `01`, what is the correct view?

- A. The proposal is correct. One gate per instrument is the only way to keep each regulator's expectations clean and avoid cross-instrument confusion.
- B. The proposal is incorrect but the fallback is acceptable: ship *one* gate and hope the cross-instrument mapping is right; if an obligation goes uncovered, fix it in the next release.
- C. Both failure modes are explicitly named. Separate gates duplicate evidence and drift against each other, so the release cadence collapses. A single gate without a mapping cannot answer an auditor when an obligation goes uncovered. The correct shape is *one* cross-jurisdictional obligation map per system, with one row per obligation and columns identifying the deliverable, the peer owner, and the sibling-framework clauses — an engineering artefact that the release-gate walks and the L50 architect reconciles across systems.
- D. The proposal is correct for EU + UK (shared GDPR heritage) but wrong for NYC, which requires its own gate because of the independent-bias-audit obligation.

## 2. Why the EU AI Act is the anchor

A new programme is deciding which framework to pick as the map's anchor. Options under discussion: EU AI Act, NIST AI RMF, ISO/IEC 42001, and SR 11-7 (banking model risk). The system is a GenAI assistant placed on the EU market and used by US enterprises. Per chapter `01`, what is the correct way to pick the anchor, and why?

- A. Pick NIST AI RMF because US procurement audiences speak RMF sub-category IDs, and the EU AI Act is too new to anchor against.
- B. Pick the EU AI Act. It is the only in-force horizontal AI regulation with obligations concrete enough to enumerate row-by-row; its obligation shape is what other jurisdictions are converging on; it carries a formal notified-body interface for a subset of high-risk cases (Article 43 / Annex VII) that forces the map into an audit-consumable shape; and its primary artefacts (Annex IV dossier, Annex V declaration, Article 72 plan) are already release-gate deliverables under other names. For a system with *no* EU exposure, re-pick (typically NIST RMF for US-only; ISO/IEC 42001 for an AIMS-certified institution; a sector rule for US-regulated finance / medical devices).
- C. Pick ISO/IEC 42001 because it is the only certifiable AI management system and auditors prefer it.
- D. Pick SR 11-7 because it has the longest operating history and the strictest enforcement; it will subsume the newer frameworks within a few years.

## 3. Annex IV is eight rows, not one

A map author produces one Article 11 row that reads: `deliverable: sysdoc/technical-documentation.pdf`, `deliverable_kind: document`. The row's `notes` field says "the full Annex IV content is inside the PDF." Per chapter `02`, what is the correct shape, and what breaks when Annex IV is collapsed into a single row?

- A. The row is fine. A single Annex IV deliverable is efficient and avoids row-count inflation. The PDF's internal sectioning preserves the Annex IV ordering for the auditor.
- B. Annex IV is a *numbered content list*, and each numbered item (1–8) is one map row. Items 4, 7, and 8 are cross-references to the Article 9 rows, the Article 47 declaration row, and the Article 72 post-market plan row respectively — typed as `deliverable_kind: cross-ref`. A map that collapses the eight items into one row loses the audit trail (a reviewer pointing at Annex IV item 5 "changes made through the lifecycle" cannot walk to a named deliverable and owner) and conflates the internal Annex IV dossier with the publicly-facing system card from `mod-105`, which is derived from Annex IV but is not the same document.
- C. Only items 1–3 need separate rows; items 4–8 can be bundled because they are cross-references anyway.
- D. The row is fine provided the PDF is signed and content-addressed; the Annex IV internal sectioning is a layout concern, not a schema concern.

## 4. Article 15(5) and AI 100-2

An Article 15 cybersecurity row on the map reads `cybersecurity-evaluation-report-v3.md` with `sibling_nist_rmf: [MEASURE-2.7]` and an evidence pointer. A reviewer asks: "the report runs an adversarial-example evaluation and a confidentiality-inference test — but there is no data-poisoning test, and the row says nothing about coverage of the AI 100-2 taxonomy branches." Per chapter `02` and chapter `03`, what is the correct response?

- A. The row is fine. `MEASURE-2.7` covers "security and resilience" at the characteristic level; the AI 100-2 taxonomy is a NIST internal reference and not a schema concern.
- B. The row is under-specified. Article 15(5) enumerates attack categories (data / model poisoning, adversarial examples, model evasion, confidentiality attacks) as sub-rows the map must carry. Chapter `03` adds that each cybersecurity sub-row is labelled with the specific AI 100-2 taxonomy branch (capability × knowledge × goal × specificity) the evaluation covers, so a reader can spot gaps. A row that evaluated evasion and inference but not poisoning should carry explicit poisoning sub-rows (status `open` or `waived-with-residual`), not an aggregated silence.
- C. The row should drop `MEASURE-2.7` and tag `MEASURE-2.6` only; cybersecurity is a robustness concern, not a security concern.
- D. The row is fine; poisoning is handled upstream by Article 10 data governance and does not need an Article 15 sub-row.

## 5. The GenAI Profile row block

A GenAI-augmented CV-screening system's map has every EU AI Act row cross-tagged to NIST AI RMF sub-categories and to GenAI-Profile (AI 600-1) risk categories in the `sibling_nist_ai_600_1` field. A reviewer asks where on the map the system records its hallucination-rate evidence, its content-provenance evidence, and its training-data-licensing posture — none of these have a one-to-one Article number. Per chapter `03`, what is the correct shape?

- A. These concerns are out of scope for this map; they live in the model card at `mod-105` and should not appear here.
- B. Add them as sub-rows under Article 10 (data governance), since all three touch data lineage.
- C. For GenAI systems, the map carries a *distinct* GenAI-Profile row block alongside the article-aligned rows, covering confabulation, harmful bias (GenAI output-side), human-AI configuration, information integrity (provenance / watermarking / C2PA), information security, IP, value-chain and component integration, obscene / degrading content, and environmental impact. Each row has its own peer-role owner (mostly `ai-risk-engineer`, with `ai-infra-security` on information security and `ai-governance-analyst` on value chain). The `sibling_nist_ai_600_1` field on the article rows is a *cross-tag*; the row block is the *first-class home* for GenAI-specific risks that do not align to an article.
- D. Add a single `genai-profile` row with all nine concerns in its `notes` field — a per-row expansion inflates the schema needlessly.

## 6. Clause 6.1 is planning; clause 8 is execution

An ISO/IEC 42001 auditor opens the map's `eu-ai-act.art15.robustness-report` row. It carries `sibling_iso_clauses: [ISO/IEC 42001:2023 6.1.2]` and nothing else. The deliverable is `robustness-evaluation-report-v3.md`. The auditor flags the row. Per chapter `04`, what is the audit finding, and what is the correct tag set?

- A. The row is fine; 6.1.2 is the AI risk assessment clause and robustness is a risk assessment activity.
- B. The row is fine but should also list the 42001 Annex A control under the Statement of Applicability; the current tag covers the clause and that is sufficient.
- C. Clause 6.1 activities (6.1.2 assessment, 6.1.3 treatment, 6.1.4 impact assessment) are *planning*; the operational execution of the evaluation lives under clause 8 (8.1 operational planning and control, 8.2 AI risk assessment application) and the performance evaluation lives under clause 9.1 (monitoring, measurement, analysis, evaluation). A row that only tags 6.1 has planned the evaluation but not shown it happened. The correct tag set for a robustness-report deliverable is `42001:2023 8.2`, `42001:2023 9.1`, the 25059 robustness characteristic, and the 24029-2 method clause — plus any Annex A control the SoA declares in-scope.
- D. The row should drop the ISO tags entirely and rely on the NIST RMF cross-tag; ISO clauses are an institutional audit concern separate from the release-gate.

## 7. Annex A controls are selectable per SoA

A reviewer notices that two systems' maps tag the same Article 10 data-governance obligation to different 42001 Annex A controls — one tags `A.7.2` (data for AI systems), the other tags `A.7.4` and `A.7.5`. The L50 architect queries the map and asks which is correct. Per chapter `04`, what is the right framing?

- A. One of them is wrong — the architect must pick a canonical Annex A control per obligation and enforce it across all maps.
- B. Both can be correct simultaneously if each organisation's Statement of Applicability (SoA) declares different Annex A controls applicable. Annex A is *selectable* — the SoA picks which controls apply, and a cross-tag onto a control the SoA excludes is a gap. The map should carry an `soa_status` sub-field on Annex A tags (`in-scope` / `excluded-with-justification`); the architect's reconciliation is "which controls are consistently selected across systems" (a signal for an enterprise-wide control), not "pick one and enforce."
- C. The Annex A cross-tag is optional; both maps should drop the Annex A fields and rely on the clause 4–10 tags only.
- D. The tag discrepancy indicates both maps are wrong; 42001 Annex A control IDs are globally fixed and do not vary by SoA.

## 8. NYC LL 144 and the independent-auditor requirement

A hiring product used by an NYC-based employer runs the AI Verify fairness test suite and produces a passing report with disparate-impact ratios per EEO-1 category. The release-assurance team proposes to attach that report to the `nyc-ll-144.bias-audit` row and mark it `covered`. Per chapters `05` and `07`, what is the correct view?

- A. Correct — a passing AI Verify fairness report satisfies the LL 144 audit, provided the EEO-1 categories match.
- B. The LL 144 bias audit requires an *independent* auditor "not involved in using, developing, or distributing the AEDT" and with no financial interest in the tool. An in-house AI Verify run cannot be the audit. The AI Verify fairness result can *feed* the independent auditor's work and attach to the row as supporting evidence — but the row is `covered` only when the independent auditor's report is issued, publicly summarised, and the 10-business-day candidate notice is in place. The map's `owner_role` for the audit is external; this role coordinates (via `mod-109` third-party interface) but does not produce the audit.
- C. Correct, provided the fairness test is configured to EEO-1 categories and the CI is reported; independence is a procedural nicety, not a schema requirement.
- D. Correct, provided the employer signs a declaration that the AI Verify report is "independent"; LL 144's independence standard is attestation-based.

## 9. "AIDA isn't enacted yet, so it's covered"

A map for a Canadian-available system marks `ca-aida.risk-mitigation.plan` as `status: covered` and cross-references `eu-ai-act.art9.plan`. The reviewer asks whether AIDA (Bill C-27) is actually in force. Per chapter `06`, what is the correct status, and why does the honest representation matter?

- A. `covered` is correct — AIDA tracks the EU AI Act Article 9 obligations closely and the cross-reference to the Article 9 plan discharges it.
- B. `covered` is correct — pre-populating the row is good readiness practice, and the status reflects the deliverable, not the instrument's enactment.
- C. AIDA is still in the parliamentary process. The row must use `status: pending-instrument` with `applies_when: "AIDA enacted"`, and should be pre-populated (so the gate is ready) without claiming the row is live. Marking it `covered` over-claims — an auditor reading "covered against AIDA" when AIDA is not law is a defensibility failure. The same honest treatment applies to Brazil's PL 2338, which has passed the Senate but is pending the Chamber of Deputies.
- D. The row should be deleted entirely until AIDA is in force; speculative rows pollute the map.

## 10. Where overlays genuinely add net-new rows

A global programme is extending its map across all seven non-EU jurisdictions from chapter `06`. The engineering lead proposes: "Most overlay rows cross-reference an EU AI Act row, so we can skip the net-new rows and let the shared deliverables discharge them." Per chapter `06`, which category of obligations is this stance wrong about, and where does it hold?

- A. The stance holds across all seven jurisdictions; the EU AI Act is close enough to a horizontal standard that shared deliverables are universally sufficient.
- B. The stance holds for risk-management, human oversight, transparency, record-keeping, post-market monitoring, and impact assessment — these frequently share deliverables with EU AI Act rows and the overlay row is a cross-reference. It fails for three categories that are almost always *net-new*: (i) *consumer-facing / individual-rights* obligations (UK GDPR Article 22 explanation, Quebec Law 25 automated-decision notice, Korean PIPA refusal-of-fully-automated-decisions, Brazil LGPD Article 20 review); (ii) *substantive content* requirements with no EU analogue (PRC CAC content-policy, Korean broad labelling of GenAI outputs); and (iii) *registration / filing / in-country-representative* obligations that are gate-preceding (PRC algorithm filing, Korean in-country representative, EU Article 49 registration, Colorado AG discrimination disclosure).
- C. The stance is wrong everywhere; every overlay row needs its own deliverable, cross-references always under-cover.
- D. The stance holds for consumer-facing rows (shared with GDPR Article 22) and fails only for substantive-content obligations in PRC.

## 11. The one-run-many-rows discipline and where it breaks

A programme configures AI Verify with its toolkit's default fairness, robustness, and explainability tests, runs the battery, and attaches the single report pointer to twelve rows across EU / US / AU / BR jurisdictions. A reviewer finds that the Colorado impact-assessment row claims to attach but the report's fairness test ran only against sex, not against age or disability — the row cannot defensibly rely on it. Per chapter `07`, what is the discipline that was violated, and where does the report also *not* substitute even when configured correctly?

- A. No discipline was violated; AI Verify's defaults are pre-aligned to Colorado and the age/disability gap is a minor configuration omission that can be fixed on the next cycle.
- B. The discipline violated is *requirements-first configuration*: the map is walked *before* the toolkit is configured, and every row that is a candidate for shared evidence lists the tests it needs — the toolkit configuration is the union. The matching *post-run coverage audit* should have caught the age/disability gap at ingest. Even when correctly configured, AI Verify does not substitute for: NYC LL 144 independent audit (prescribed methodology + independent auditor), CFPB reason-code fidelity (bespoke evaluation against "specific and accurate" standard), UGESP four-fifths with prescribed group definitions, ISO/IEC 42001 certified-body audit (requires a 42006-accredited body), and PRC substantive content-policy compliance (not testable via a generic toolkit). These rows carry `interop_gap` with a reason and a pointer to the parallel artefact that discharges them.
- C. The programme should drop AI Verify entirely and run per-jurisdiction evaluations instead; interoperability is not achievable.
- D. The toolkit's defaults are authoritative; the Colorado row is wrong to require age/disability — if the toolkit does not run it, it is out of scope.

## 12. The map's six status values and what `covered` means

An audit team reviewing the map sees a row with `status: covered`, no `evidence_pointer` resolved in the store, and a `signing_state.signed_at` three years in the past. The row's author argues "the deliverable is clearly in place — we own it, it exists, status is covered." Per chapter `08`, what is the correct view of the status enum and of `covered` in particular?

- A. The row is `covered` if the author declares the deliverable exists; signature age and pointer resolution are implementation concerns.
- B. The six status values are `covered | partial | open | waived-with-residual | not-applicable | pending-instrument`, and `covered` is *not a self-report*. It is verified at map-load: the evidence pointer resolves in the store, the signature verifies against a key valid at `generated_at`, and `status_last_verified` / `status_next_verify_by` are current. The release-gate script enforces these automated checks. A row whose pointer does not resolve or whose signature is stale is `partial` at best (deliverable exists but is incomplete / superseded) or `open` (no current deliverable). The anti-pattern name for the described row is "status-as-decoration" and chapter `08` names it directly.
- C. The row should be `not-applicable` because the signature is stale; `not-applicable` is the correct outlet for aged rows.
- D. The row should be `pending-instrument` because the signature is stale and effectively expired; `pending-instrument` is a signature-state value.

---

## Answer key

1. **C.** Chapter `01`'s "Motivation" is explicit that both failure modes — "separate release-gate for each instrument" and "single release-gate and *hopes* the mapping is right" — collapse in different ways. The chapter's "What the map is" section fixes the resolution: per-system, obligation-normal, deliverable-linked, owned per row, static enough to diff.
2. **B.** Chapter `01`'s "Why the EU AI Act is the anchor" enumerates these four reasons verbatim (only in-force horizontal AI *regulation* with enumerable obligations; obligation shape other jurisdictions converge on; formal notified-body interface; primary artefacts already deliverables). The same section names the re-pick rule for systems with no EU exposure.
3. **B.** Chapter `02`'s "Article 11 — Technical documentation (Annex IV)" table lays out the eight numbered items as rows, flags items 4 / 7 / 8 as `deliverable_kind: cross-ref`, and the trap paragraph names the collapse-into-one defect directly: "A map that collapses them into one row loses the audit trail. … The publicly-facing system card … is derived from it but is not the same document."
4. **B.** Chapter `02`'s Article 15 section requires sub-rows per attack category from paragraph (5) (data poisoning, model poisoning, adversarial examples, model evasion, confidentiality attacks). Chapter `03`'s "AI 100-2 — the adversarial-ML taxonomy overlay" section adds the taxonomy-branch labelling: "The map's cybersecurity sub-rows should identify which taxonomy branch each evaluation covers, so a reader can spot gaps."
5. **C.** Chapter `03`'s "GenAI Profile — the additional row block" section is explicit: "the map picks up a *distinct* GenAI Profile row block carrying the AI 600-1 risk categories that do not have a one-to-one Article number." The per-row owner mapping (ai-risk-engineer / ai-infra-security / ai-governance-analyst / platform-eng) is in the same section.
6. **C.** Chapter `04`'s "Traps in the ISO crosswalk" names this explicitly: "Clause 6.1 activities are *planning*, not *execution*. The plan lives under 6.1.2 / 6.1.3 / 6.1.4; the execution lives under 8.2 / 8.3. A row that only tags 6.1 has not actually shown its evaluation happened." The chapter's worked example for Article 15 robustness lists the correct full tag set (`42001:2023 8.2`, `9.1`, `25059 5.x robustness`, `24029-2 clause 7`).
7. **B.** Chapter `04`'s "Traps in the ISO crosswalk" names this: "Annex A is *selectable*. An organisation's Statement of Applicability picks the Annex A controls it applies. A cross-tag onto an Annex A control the SoA excludes is a gap; the map should carry an `soa_status` sub-field on Annex A tags." The L50 reconciliation logic in chapter `08` queries recurring Annex A controls across systems rather than enforcing a canonical pick.
8. **B.** Chapter `05`'s "NYC Local Law 144 rows" trap-list names the independent-auditor rule verbatim ("not been involved in using, developing, or distributing the AEDT" and "no financial interest in the tool"); the owner_role is *external*. Chapter `07`'s "When AI Verify is not enough" section lists LL 144 under "prescribed-methodology obligations do not substitute" and the one-run-many-rows worked example flags the row with "Feeds LL 144 independent audit; does not substitute for it."
9. **C.** Chapter `06`'s "Canada — AIDA" trap paragraph names it directly: "AIDA is *not enacted*. The map must record AIDA rows as `applies_when: 'AIDA enacted'` and mark `status: pending-instrument`. A row that reads as covered before the instrument is law over-claims." Chapter `08`'s status-enum definition lists `pending-instrument` as a legitimate value "pre-populated for readiness; not gate-blocking until the instrument is in force." Chapter `06` extends the same treatment to Brazil PL 2338.
10. **B.** Chapter `06`'s "Consolidated overlay pattern" and "Genuinely new rows the overlays add" sections enumerate the three net-new categories: consumer-facing / individual-rights (UK GDPR 22, Quebec Law 25, Korean PIPA refusal, Brazil LGPD 20), substantive content (PRC CAC, Korean GenAI labelling), and registration / filing / in-country representative (PRC algorithm filing, Korean in-country representative, EU Article 49, Colorado AG disclosure). The chapter is explicit that these "deserve their own peer-role owner and their own evidence artefact on the map."
11. **B.** Chapter `07`'s "The one-run-many-rows discipline" section names both disciplines (requirements-first configuration; post-run coverage audit). The "When AI Verify is not enough" section enumerates the five categories where the toolkit does not substitute even when configured correctly: finite test surface, prescribed-methodology obligations (LL 144, CFPB, UGESP), certified-body audits (42001 under 42006), substantive content obligations (PRC), and legal-counsel applicability calls. The `interop_gap` field in the schema (chapter `08`) is the place these are recorded.
12. **B.** Chapter `08`'s "Status semantics" section enumerates the six values and defines `covered` as "the deliverable exists, is current, is signed, and its evidence resolves." The "Anti-patterns" section names "status-as-decoration" directly: "`status: covered` is not a self-report. It is verified: the evidence pointer resolves, the signature verifies, the retention date is future. Automated checks in the release-gate script enforce this at map-load time."
