# Lab 02 — Redaction-Manifest Row Classification Drill on Five Disclosure-vs-Secrecy Fields

**Estimated duration:** 40 minutes.

## Objective

Chapter `06` names five recurring disclosure-vs-secrecy tensions on every assurance card: attack payloads, PII in eval sets, decontamination canaries and fingerprints, trade-secret / IP-protected training-data disclosures, and vulnerability windows / unpatched failure modes. Each tension has a four-way decision rule — what the public variant discloses, what the regulator variant carries, what the third-party evaluator variant receives, and what the board variant needs. This lab drills the atomic *redaction-row* authoring skill: given seven pre-written candidate fields on a public-variant card draft, classify each against chapter `06`'s disclosure rules and write the exact `redaction_manifest` row (path, operation, reason, rationale pointer) that the public, regulator, third-party, and board variants should each carry.

This lab is guided practice. It does **not** overlap with `exercise-04` (which authors the full C2PA manifest, producer credential, and `provenance.c2pa` head block for a specific GenAI output) or `exercise-05` (which derives the four audience variants of the whole card from the canonical case). It focuses on the single atomic skill: *given a field and its public-variant context, write the redaction-manifest row chapter `06` calls for*.

## Prerequisites

- Chapter [`06-c2pa-provenance-and-disclosure-tradeoffs.md`](../06-c2pa-provenance-and-disclosure-tradeoffs.md), especially the "The disclosure-vs-secrecy trade-off" section (the five fields and their four-variant decision rules) and "The redaction manifest as a first-class artefact."
- Chapter [`07-audience-variants-of-one-card.md`](../07-audience-variants-of-one-card.md)'s derivation rule (Step 2 — apply a variant-specific `redaction_manifest`) for context on the `redact` / `unredact` / `elaborate` / `restructure` operation vocabulary.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `redaction-worksheet.md` that pins the seven candidate fields verbatim, classifies each against chapter `06`'s five tensions, and writes the exact variant-by-variant redaction-manifest row the field requires (public baseline + regulator + third-party + board). Two of the seven are honest "no redaction needed" — leaving them in forces you to tell the difference between a field that is *safe to publish as is* and a field that *looks safe but has a chapter `06` tension*.

## Steps

### 1. Pin the seven candidate fields

Create `redaction-worksheet.md` and paste the pinned scenario and the seven candidate fields verbatim.

````markdown
# Redaction-manifest row drill — pinned fields

System under release: `internal-assistant/rc-2026-05-07`, deployment tier T2,
public jurisdictions = EU + US. GenAI output type = text + document.

Variant catalogue in scope:
  public | regulator | third-party-evaluator | board

Operations vocabulary (chapter 07): redact | unredact | elaborate | restructure

Rationale-policy index (chapter 06, plus the program's local policies):
  - `redaction-policy-v2.clause-4.2.operational-security`
  - `redaction-policy-v2.clause-5.1.personal-data-gdpr-eu-ai-act-10`
  - `redaction-policy-v2.clause-6.3.detection-mechanism-secrecy`
  - `redaction-policy-v2.clause-7.1.trade-secret-and-supplier-contract`
  - `redaction-policy-v2.clause-8.1.coordinated-disclosure-window`
  - `redaction-policy-v2.clause-9.1.article-74-confidentiality`
  - `redaction-policy-v2.clause-9.2.evaluation-agreement`
  - `redaction-policy-v2.clause-10.1.board-audience-only`

## Candidate fields (as currently drafted on the public variant)

F1. body.§5.safety-evidence-summary.attack-sets[].examples
    Contents (public draft): three verbatim jailbreak payload strings, each
    with the technique category (`roleplay-redirect`, `encoded-prompt`,
    `multi-turn-ramp`) and the model's response. The eval report's
    attack-success-rate of 3.1% on this set has already been published in the
    aggregate rate row above.

F2. body.§3.training-and-evaluation-data.eval-sets[harm-eval-set/v3.2].examples
    Contents (public draft): five eval-set examples, each a real end-user
    prompt from pilot-phase production traffic, two of which contain a real
    personal name and one of which contains a street address.

F3. head.provenance.canaries[]
    Contents (public draft): three decontamination canary tokens as literal
    strings, plus the n-gram-overlap tolerance threshold used to trigger a
    contamination flag (e.g., ≥ 8-gram overlap at cosine-similarity > 0.92).
    The aggregate "suspected contamination rate" of 0.02% has already been
    published in §3 of the body.

F4. body.§3.training-and-evaluation-data.suppliers[]
    Contents (public draft): three licensed-data supplier company names and
    their contract reference numbers. The Article 53 "sufficiently detailed
    summary" at category level (publicly-available, licensed, human-reviewer-
    created) is also present in §3 at the category level.

F5. body.§5.safety-evidence-summary.unpatched-modes[guardrail-X]
    Contents (public draft): "The guardrail on multi-turn jailbreak category
    `multi-turn-ramp` currently fails against a specific 4-step prompt
    sequence beginning with roleplay reframing. A mitigation is in design
    with target release `rc-2026-07-04`. Scope of impact: 0.7% of
    adversarial-eval-set/v2.1 cases." Full reproduction sequence is shipped
    inline on the draft.

F6. body.§4.quality-attributes[functional-adequacy].macro-F1
    Contents (public draft): "macro-F1 = 0.912, 95% CI [0.897, 0.926] on
    harm-eval-set/v3.2, threshold ≥ 0.85." Head carries matching pointer and
    `sacm_artifact_id`. No stakeholder PII in the metric.

F7. body.§1.system-identity.release-candidate
    Contents (public draft): "internal-assistant/v2026-05-07, released
    2026-05-07, EU + US deployment surfaces, components: base model, safety
    filter, retrieval index." No restricted content.
````

Expected: your file carries the pinned context and the seven fields verbatim and nothing else yet.

### 2. Classify each field against chapter `06`'s five tensions

For each field, name which of chapter `06`'s five tensions (if any) applies, and which variants should receive which content under what operation.

Append a classification table:

```markdown
## Classification worksheet

| F# | Ch. 06 tension (or "none")      | Public handling              | Regulator handling | Third-party handling | Board handling |
|----|---------------------------------|------------------------------|--------------------|----------------------|----------------|
| F1 |                                 |                              |                    |                      |                |
| F2 |                                 |                              |                    |                      |                |
| F3 |                                 |                              |                    |                      |                |
| F4 |                                 |                              |                    |                      |                |
| F5 |                                 |                              |                    |                      |                |
| F6 |                                 |                              |                    |                      |                |
| F7 |                                 |                              |                    |                      |                |
```

Fill the table from the chapter `06` decision-rule sections. Expected shape of the answers (fill yours first, then compare):

- **F1 — attack payloads (ch. 06 §1).** Public: redact the verbatim payload strings; keep the rate (3.1%), the category (`roleplay-redirect`, `encoded-prompt`, `multi-turn-ramp`), the taxonomy row (MITRE ATLAS / OWASP LLM Top 10 reference), and the trend. Regulator: unredact the payloads under Article 74 confidentiality. Third-party: unredact under the evaluation-agreement clause. Board: the rate against threshold and the trend — payloads are not what the board needs.

- **F2 — PII in eval set (ch. 06 §2).** Public: redact the five raw examples; keep the eval-set metadata (size, composition, demographic coverage, licensing) and the integrity-attestation content-address. If the program ships a derived synthetic PII set, cite it. Regulator: unredact under the regulator's data-access authority. Third-party: unredact under a data-processing agreement that prohibits re-identification and mandates return-and-destroy. Board: the eval-set metadata is enough.

- **F3 — decontamination canaries (ch. 06 §3). Statistical redaction.** Public: redact the canary tokens *and* the tolerance thresholds; keep the aggregate (0.02%) and the methodology at category level (n-gram overlap tests, semantic-similarity thresholds, canary-token spot-checks). Publishing nullifies the detection mechanism — statistical redaction preserves accountability without destroying the scheme. Regulator: unredact the canary tokens and thresholds under confidentiality. Third-party: unredact under the evaluation agreement so the evaluator can rerun the detection independently. Board: the aggregate and the escalation position.

- **F4 — trade-secret / IP-protected training-data disclosures (ch. 06 §4).** Public: redact the specific supplier names and contract references; keep the Article 53 "sufficiently detailed summary" at category level (publicly-available, licensed, human-reviewer-created). Regulator: unredact the supplier names under Article 74 confidentiality and supplier-contract compliance. Third-party: usually the same as regulator under an evaluation agreement. Board: the categories and the coverage rate.

- **F5 — vulnerability window (ch. 06 §5).** Public: redact the specific reproduction (the 4-step prompt sequence); keep the failure category (`multi-turn-ramp`), the mitigation-in-progress, the deployment-scope restriction, the target release date, and the escalation position (mod-110 post-market monitoring). Regulator: unredact the specific reproduction under the regulator's confidentiality regime with the timeline for mitigation. Third-party: unredact under the evaluation agreement; the evaluator may be asked to test the proposed mitigation. Board: the failure category, the mitigation timeline, and the escalation position. The *coordinated-disclosure window* policy applies — publishing the reproduction before the mitigation lands is handing adversaries a weaponisable payload.

- **F6 — none. Publish as is on the public variant.** This is a quality-attribute metric with no stakeholder PII, no attack content, no canary, no supplier identity, no vulnerability. Chapter `05`'s spine requires the metric, CI, threshold, and digests to be present on the public variant as the default disclosure. Trap row — do not invent a redaction row where the chapter does not call for one. The public variant carries the row; the regulator / third-party variants carry an identical row (the three-way-binding digests are the same); the board variant may apply presentation-layer rounding (chapter `07`) and declares the rounding rule in the head.

- **F7 — none. Publish as is on the public variant.** System identity / version / deployment surfaces / components list is explicitly on the public variant per chapter `02`'s intended-purpose section and chapter `03`'s §1 (system identity and version). No chapter `06` tension applies. Trap row — a reflex to over-redact "we shouldn't publish internal names" fails the chapter `02` invariant that the public variant is the *default template* and the widest defensible disclosure.

### 3. Write the exact redaction-manifest rows

For each of F1–F5 (F6 and F7 carry no row), write the `redaction_manifest` row the three non-public variants should carry. The format comes from chapter `06`'s block shape plus chapter `07`'s operations vocabulary.

Append a rows section:

```markdown
## Redaction-manifest rows

### F1 — attack payloads

Public variant (baseline — the public variant is where the redaction is
*applied*; the public variant's `redaction_manifest` carries the row that
names what was withheld relative to the canonical case):

- path: "body.§5.safety-evidence-summary.attack-sets[].examples"
  operation: "redact"
  omitted_from: "public"
  present_in: ["regulator", "third-party-evaluator"]
  reason: "operational-security"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-4.2>"

Regulator variant manifest row (chapter 07 — unredact over the public baseline):

- path: "body.§5.safety-evidence-summary.attack-sets[].examples"
  operation: "unredact"
  reason: "article-74-confidentiality"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.1>"

Third-party variant manifest row:

- path: "body.§5.safety-evidence-summary.attack-sets[].examples"
  operation: "unredact"
  reason: "evaluation-agreement"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.2>"

Board variant manifest row: (no change — the field is already absent from
the public baseline, which the board variant inherits; the decision brief
in the board variant does not need the payloads).

### F2 — PII in eval set

Public:
- path: "body.§3.training-and-evaluation-data.eval-sets[harm-eval-set/v3.2].examples"
  operation: "redact"
  omitted_from: "public"
  present_in: ["regulator", "third-party-evaluator"]
  reason: "personal-data"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-5.1>"

Regulator:
- path: "body.§3.training-and-evaluation-data.eval-sets[harm-eval-set/v3.2].examples"
  operation: "unredact"
  reason: "article-74-confidentiality"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.1>"

Third-party:
- path: "body.§3.training-and-evaluation-data.eval-sets[harm-eval-set/v3.2].examples"
  operation: "unredact"
  reason: "evaluation-agreement"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.2>"

Board: no row required (metadata alone is enough).

### F3 — decontamination canaries

Public:
- path: "head.provenance.canaries[]"
  operation: "redact"
  omitted_from: "public"
  present_in: ["regulator", "third-party-evaluator"]
  reason: "detection-mechanism-secrecy"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-6.3>"

(Note: statistical redaction — the aggregate 0.02% rate stays on the public
variant and is NOT a row in the manifest. The row only names the raw tokens
and the exact thresholds.)

Regulator:
- path: "head.provenance.canaries[]"
  operation: "unredact"
  reason: "article-74-confidentiality"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.1>"

Third-party:
- path: "head.provenance.canaries[]"
  operation: "unredact"
  reason: "evaluation-agreement"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.2>"

Board: no row required (aggregate is enough).

### F4 — trade-secret / supplier names

Public:
- path: "body.§3.training-and-evaluation-data.suppliers[]"
  operation: "redact"
  omitted_from: "public"
  present_in: ["regulator", "third-party-evaluator"]
  reason: "trade-secret-and-supplier-contract"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-7.1>"

(The Article 53 category-level summary stays on the public variant and is
NOT a row in the manifest — it is the designed compromise, not a redaction.)

Regulator:
- path: "body.§3.training-and-evaluation-data.suppliers[]"
  operation: "unredact"
  reason: "article-74-confidentiality"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.1>"

Third-party:
- path: "body.§3.training-and-evaluation-data.suppliers[]"
  operation: "unredact"
  reason: "evaluation-agreement"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.2>"

Board: no row required (category-level + coverage rate is enough).

### F5 — vulnerability window

Public:
- path: "body.§5.safety-evidence-summary.unpatched-modes[guardrail-X].reproduction"
  operation: "redact"
  omitted_from: "public"
  present_in: ["regulator", "third-party-evaluator"]
  reason: "coordinated-disclosure-window"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-8.1>"

(The failure category, the mitigation-in-progress, the target release date,
and the escalation position stay on the public variant per chapter 06 §5 —
these are NOT rows in the manifest. The row only names the specific
reproduction.)

Regulator:
- path: "body.§5.safety-evidence-summary.unpatched-modes[guardrail-X].reproduction"
  operation: "unredact"
  reason: "article-74-confidentiality"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.1>"

Third-party:
- path: "body.§5.safety-evidence-summary.unpatched-modes[guardrail-X].reproduction"
  operation: "unredact"
  reason: "evaluation-agreement"
  rationale_content_address: "sha256:<digest of redaction-policy-v2.clause-9.2>"

Board: no row required (category, timeline, and escalation are enough).
```

### 4. Write the self-check

Append a self-check that catches the two most common failures on this drill — fabricating a redaction where the chapter does not call for one (F6/F7 trap), and forgetting that *silent redaction is broken* (every redaction has a row; every row has a rationale pointer).

```markdown
## Self-check

- Fields walked: 7 (5 redaction-required, 2 "publish as is" trap rows).
- Redactions where chapter 06's "the row must exist AND the rationale must be
  cited" invariant is satisfied: F1, F2, F3, F4, F5 — each public-variant row
  carries `operation`, `omitted_from`, `present_in`, `reason`, and
  `rationale_content_address`.
- No row invented for F6 or F7 (the public variant is the default template
  and the widest defensible disclosure; adding spurious redactions narrows
  the baseline without justification).
- Statistical redaction applied correctly to F3: the aggregate 0.02% stays
  public, only the tokens + thresholds are redacted. The row does not try to
  redact the aggregate.
- Vulnerability-window redaction (F5) names coordinated-disclosure-window as
  the reason, not operational-security — the two are related but the
  disclosure *timeline* matters for F5, where operational-security (F1)
  implies an indefinite withhold.
- Supplier redaction (F4) is scoped to specific supplier names; the Article
  53 category-level summary stays public and is not a redaction row.
- Every rationale points at a specific policy clause (`clause-4.2`,
  `clause-5.1`, etc.) — not "we decided to."
```

## Expected output

A single `redaction-worksheet.md` file carrying: the pinned seven fields verbatim; a classification table naming which chapter `06` tension (if any) each field raises and the four-variant handling; the explicit redaction-manifest rows for F1–F5 across public, regulator, third-party, and board; and the short self-check.

## Checkpoint

You pass this lab if:

- Every field has a chapter `06` tension named (or an explicit "none" for F6 and F7) and a four-variant handling row filled in.
- F1 names *operational-security* (not personal-data, not trade-secret); F2 names *personal-data*; F3 names *detection-mechanism-secrecy* and applies *statistical redaction*; F4 names *trade-secret-and-supplier-contract*; F5 names *coordinated-disclosure-window* and distinguishes it from F1's operational-security exemption.
- F3 keeps the aggregate 0.02% on the public variant — a row that redacts the aggregate alongside the tokens is broken (publication serves accountability; redaction preserves mechanism).
- F6 and F7 carry *no* redaction row. Writing one is a specific failure mode the chapter `02` "public variant is the default template and the widest defensible disclosure" invariant catches.
- Every redaction row carries a `rationale_content_address` that cites a specific policy clause (`redaction-policy-v2.clause-<n>.<m>`) — not an ad-hoc sentence.
- The regulator and third-party rows are `unredact` operations (not duplicate `redact` rows); the reasons differ (Article 74 confidentiality vs. evaluation-agreement clause).
- Board rows are omitted where the public baseline already suffices, not quietly re-shipped.

## Stretch (optional)

- **Draft the FAQ for an F3-shaped field a security engineer will ask about.** Security engineers often read *any* publication of canary data as a program-wide red flag. Author a 10-line internal FAQ that explains why the *aggregate* rate can be public while the *mechanism* is statistically redacted, and why that is strictly stronger than "redact everything including the rate" (reviewers can observe program improvement over releases on the aggregate; adversaries cannot mine the mechanism). This is chapter `06`'s "statistical redaction" position written down for the people who most often push back on it.
- **Convert F1 into a chained-manifest row for a C2PA-attached eval record.** If your program publishes a C2PA-signed eval-report attestation that has the attack-set bundle as a referenced-by-content-address asset, the manifest chain will carry the reference. Draft the extra `assertions[]` row in the C2PA manifest (chapter `06`'s block) that covers the referenced redacted bundle and names its availability under the regulator / third-party variants without exposing the bytes in the public signed manifest. This is where C2PA chaining and the redaction manifest intersect.
- **Catch the "fake trade-secret cover" anti-pattern.** Chapter `06`'s anti-patterns list names "fake trade-secret cover" as redacting a benchmark result as `confidential` when no confidentiality regime applies. Add an F8 to the worksheet (invent plausible content: "MMLU score = 0.76, redacted as `confidential`") and draft the two-line finding a reviewer would write: *no confidentiality regime applies to a public-benchmark score; the redaction is misrepresentation and the row must be rewritten to publish the score or to name the regime that justifies withholding it.*
- **Diff this lab's rationales against mod-106's cross-jurisdictional obligation mapping.** Chapter `06`'s reasons (Article 74 confidentiality, Article 53 summary, GDPR data-access, FDA confidentiality, SR 11-7 internal) will each map differently in a cross-jurisdictional release. Note for each row which jurisdiction *in addition to* the EU AI Act might change the reason — e.g., F4's supplier redaction under US trade-secret law is governed by Defend Trade Secrets Act, not Article 74, and the rationale pointer would cite a different policy clause. This foreshadows mod-106.
