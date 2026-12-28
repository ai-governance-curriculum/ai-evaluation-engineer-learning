# Lab 03 — Auditor's Verifier-Walk Drill on a Signed Assurance Bundle

**Estimated duration:** 40 minutes.

## Objective

Chapter `06` draws the ten-step auditor's walk a regulator, notified body, or internal auditor performs against a signed assurance bundle, and chapters `04`–`05` give the per-sub-tree checks (provenance digests, MLSec attestations) that step 7 and step 8 of the walk unfold into. This lab drills the atomic *verifier-walk* skill: given a hand-crafted assurance-bundle manifest that contains six deliberately-planted defects (one per defect family a release-gate walker has to catch), walk the manifest top-to-bottom and name which step of the chapter `06` walk catches each defect, what the correct disposition is, and whether the walker blocks or escalates.

This lab is guided practice. It does **not** overlap with `exercise-04` (which builds the four provenance attestations and a `verify-provenance.py` from scratch) or `exercise-05` (which contracts the three MLSec artefact classes with the peer and extends the verifier). It operates on a single fixed manifest so you can concentrate on the walker's cross-check discipline — specifically chapter `06`'s "verification is mechanical and does not require trust in the provider."

## Prerequisites

- Chapter `06-signed-assurance-bundle-and-42001-records.md`, through the "Verification procedure — the auditor's walk" and "The signing story in detail" sections.
- Chapter `04-supply-chain-provenance.md`, through the "Interaction with the reproducibility bundle" and "Interaction with the release-gate" sections.
- Chapter `05-eval-set-exfiltration-and-contamination.md`, through the "Threading the clauses into the bundle" section (especially the "every clause is signed by the `ai-infra-security` peer's key (not by the release-assurance program's key — self-signing here is meaningless)" discipline).
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `verifier-walk.md` that pins the manifest below verbatim, runs the ten-step chapter `06` walk against it, and emits a defect table naming the six planted defects, the step that catches each, and the walker's disposition.

## Steps

### 1. Pin the manifest

Create `verifier-walk.md` and paste the manifest excerpt below. Do not edit it — the point of pinning is that you walk the exact bytes a hostile reviewer would hand you, not a reworded version.

```markdown
# Verifier-walk drill — pinned assurance-bundle manifest excerpt

System under release: `internal-assistant/rc-2026-05-07`, T2 deployment
(staged majority-production rollout, EU + US). Previous release candidate:
`rc-2026-04-19`.

Store canonicalisation rule in force: `canonicalisation-v1`.
Program's Fulcio-issued cert OIDC identity: `https://github.com/example-org/assurance-program/.github/workflows/release-gate.yml@refs/heads/main`.
Second-line reviewer's OIDC identity: `https://github.com/example-org/second-line/.github/workflows/sign-off.yml@refs/heads/main`.
`ai-infra-security` peer's signing OIDC identity: `https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main`.

## Top-level manifest (`manifest.json`, canonicalised)

```json
{
  "bundle_schema": "assurance-release-gate-bundle-v1",
  "bundle_id": "sha256:7001…",
  "produced_at": "2026-05-07T18:42:11Z",
  "producer": {
    "role": "release-assurance-program",
    "identity": "did:web:assurance.provider.example",
    "key_fingerprint": "SHA256:aaaa…"
  },
  "system_under_release": {
    "product": "internal-assistant",
    "release_candidate": "rc-2026-05-07",
    "surface_tier": "T2",
    "previous_release_candidate": "rc-2026-04-19"
  },
  "gate": {
    "criterion_set_version": "gate-criteria-v7",
    "criterion_set_digest": "sha256:6a01…",
    "walker_version": "gate-walker-v3.2",
    "decision_record_digest": "sha256:6b02…",
    "disposition": "promote",
    "signers": [
      { "role": "release-assurance-on-call", "identity": "did:web:on-call.example", "key_fingerprint": "SHA256:bbbb…" }
    ]
  },
  "evidence_index_snapshot_digest": "sha256:6c03…",
  "reproducibility_bundles": [
    { "criterion": "GATE-FA-01",     "digest": "sha256:74a1…" },
    { "criterion": "GATE-ROB-02",    "digest": "sha256:74b2…" },
    { "criterion": "GATE-TRANS-01",  "digest": "sha256:74c3…" },
    { "criterion": "GATE-SUPPLY-01", "digest": "sha256:74d4…" }
  ],
  "provenance_manifest": {
    "digest": "sha256:9900…",
    "ml_bom_model_digest":      "sha256:aa11…",
    "slsa_model_subject":       "sha256:aa99…",
    "slsa_evaluator_subject":   "sha256:def0…",
    "slsa_bundle_subject":      "sha256:7001…"
  },
  "mlsec_manifest": {
    "digest": "sha256:aa00…",
    "contamination_attestation": {
      "digest":               "sha256:aa01…",
      "dataset_digest":       "sha256:9ff2…",
      "model_digest":         "sha256:aa11…",
      "attested_at":          "2026-05-07T14:11:00Z",
      "valid_until":          "2026-05-21T14:11:00Z",
      "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main"
    },
    "exfiltration_attestation": {
      "digest":               "sha256:aa02…",
      "window_start":         "2026-05-07T10:00:00Z",
      "window_end":           "2026-05-07T14:00:00Z",
      "valid_until":          "2026-04-30T00:00:00Z",
      "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main"
    },
    "supply_chain_clauses": [
      { "artefact": "model",     "clause_digest": "sha256:aa03…", "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main" },
      { "artefact": "evaluator", "clause_digest": "sha256:aa04…", "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main" },
      { "artefact": "judge",     "clause_digest": "sha256:aa05…", "signer_oidc_identity": "https://github.com/example-org/assurance-program/.github/workflows/release-gate.yml@refs/heads/main" },
      { "artefact": "dataset",   "clause_digest": "sha256:aa06…", "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main" }
    ],
    "canary_attestation": {
      "digest":               "sha256:aa07…",
      "dataset_digest":       "sha256:9ff2…",
      "attested_at":          "2026-05-07T13:30:00Z",
      "valid_until":          "2026-05-21T13:30:00Z",
      "signer_oidc_identity": "https://github.com/example-org/ai-infra-security/.github/workflows/mlsec-attest.yml@refs/heads/main"
    }
  },
  "rollback_contract_digest":      "sha256:b100…",
  "post_market_handoff_digest":    "sha256:b200…",
  "assurance_case_freeze_digest":  "sha256:b300…",
  "signatures": [
    { "role": "release-assurance-program", "kind": "dsse", "digest": "sha256:c001…", "rekor_log_index": 12345678 }
  ]
}
```

## Reproducibility-bundle fragment — `GATE-SUPPLY-01` cross-reference

The reproducibility bundle for `GATE-SUPPLY-01` records:

- `lineage.model.digest`     = `sha256:aa11…`
- `lineage.dataset.digest`   = `sha256:9ff2…`
- `lineage.evaluator.image`  = `sha256:def0…`
- `bundle_id`                = `sha256:74d4…`
```

Expected: the file contains the manifest excerpt and the reproducibility-bundle fragment verbatim and nothing else yet.

### 2. Run the ten-step chapter `06` walk

Chapter `06`'s "Verification procedure — the auditor's walk" names ten steps. Walk each against the pinned manifest. Expected shape of the walk (fill yours first, then compare):

- **Step 1 — manifest hashes to `bundle_id`.** Mechanical; assume true for the exercise. (In practice: re-canonicalise and compare.)
- **Step 2 — layer-3 signature verifies against Fulcio-issued cert tied to the release-assurance program's OIDC identity.** The manifest records one DSSE signature by the release-assurance program at `sha256:c001…` with Rekor log-index `12345678`. Identity pins to the program's workflow-ref. Assume verifies.
- **Step 3 — Rekor inclusion proof at the recorded log-index.** Assume verifies.
- **Step 4 — layer-4 second-line signature.** **DEFECT FOUND.** The `signatures` array contains only the release-assurance program's signature. Chapter `06`'s "Layer 4" rule says the second-line reviewer signs independently at hard tiers; T2 majority-production rollout is a hard tier where mod-103 chapter `05`'s SR 11-7-shaped effective-challenge contract requires two signatures. The manifest has only one. Defect family: *missing second-line signature*.
- **Step 5 — every referenced digest resolves and its bytes hash correctly.** Mechanical; assume true for the exercise.
- **Step 6 — walk each reproducibility-bundle manifest.** Four bundles referenced; assume each verifies internally.
- **Step 7 — provenance attestations.** For each SLSA attestation, verify its DSSE envelope and check the `subject.digest` equals the corresponding reproducibility-bundle artefact digest.
  - `slsa_bundle_subject` = `sha256:7001…` matches the top-level `bundle_id`. OK.
  - `slsa_evaluator_subject` = `sha256:def0…` matches the reproducibility bundle's `lineage.evaluator.image`. OK.
  - `slsa_model_subject` = `sha256:aa99…` but the reproducibility bundle's `lineage.model.digest` = `sha256:aa11…`, and `ml_bom_model_digest` = `sha256:aa11…`. **DEFECT FOUND.** Chapter `04`'s "Interaction with the reproducibility bundle" says "Divergence between the ML-BOM's model version and the reproducibility bundle's model digest is a walker fail." Here the SLSA attestation's model subject does not match the reproducibility bundle or the ML-BOM. Defect family: *SLSA subject-digest divergence*.
- **Step 8 — MLSec attestations.** For each MLSec attestation, verify the peer's signature and the clause references.
  - **Contamination attestation.** `signer_oidc_identity` = the `ai-infra-security` peer's workflow-ref. OK. `dataset_digest` = `sha256:9ff2…`, which matches the `GATE-SUPPLY-01` reproducibility-bundle fragment. OK. `attested_at` = `2026-05-07T14:11:00Z`; `valid_until` = `2026-05-21T14:11:00Z`; the bundle is produced at `2026-05-07T18:42:11Z`. Within window. OK.
  - **Exfiltration attestation.** `signer_oidc_identity` = peer's workflow-ref. OK. `window_start` = `2026-05-07T10:00:00Z`, `window_end` = `2026-05-07T14:00:00Z`. **DEFECT FOUND.** `valid_until` = `2026-04-30T00:00:00Z`, which is *before* the bundle's `produced_at` (`2026-05-07T18:42:11Z`). Chapter `05`'s verifier discipline (and chapter `06`'s step 8) says a stale attestation hard-fails: "Reads each attestation's `attested_at` / `valid_until`; if the attestation is stale … → hard fail." Defect family: *stale MLSec attestation*.
  - **Supply-chain clauses.** Four clauses: model, evaluator, judge, dataset. Model, evaluator, dataset signed by `ai-infra-security`. OK. `judge` clause signer_oidc_identity = the release-assurance program's workflow-ref. **DEFECT FOUND.** Chapter `05` is explicit: "Every clause is signed by the `ai-infra-security` peer's key (not by the release-assurance program's key — self-signing here is meaningless)." Defect family: *MLSec clause self-signed by release-assurance*.
  - **Canary attestation.** Signed by peer, `dataset_digest` matches, within freshness window. OK.
- **Step 9 — walker's decision-record cross-check.** The decision record's per-criterion pass/fail must correspond to the evidence-index-snapshot digests. **DEFECT FOUND.** `gate.disposition = "promote"` while two MLSec attestations in the bundle are invalid (step 8). The walker cannot record `promote` while any hard criterion's evidence is failing; chapter `06` Layer 4 requires the decision to be derivable from the evidence. The disposition must be recomputed under the step-8 findings (likely `defer` or `promote-at-lower-tier` under the mod-103 chapter `05` runbook). Defect family: *walker decision inconsistent with evidence state*.
- **Step 10 — assurance-case-at-freeze parses as SACM and its `Artifact` references resolve into the evidence index snapshot.** Mechanical; assume true for the exercise.

A sixth defect, at the layer that spans several steps:

- **The `signers` array inside `gate`.** The only signer listed is the on-call release-assurance role. **DEFECT FOUND.** Chapter `06`'s manifest shape (the worked example) names *both* roles — `release-assurance-on-call` and `second-line-effective-challenge` — in the `gate.signers` array. At T2 under chapter `06`'s Layer 4 rule, the second-line role must appear here. Defect family: *gate RACI incomplete* (adjacent to defect #4, but at a different spot in the manifest; both describe the same missing-signature failure from different angles).

Append the walk and a defect table:

```markdown
## Walk (ten-step chapter `06` audit)

| Step | What was checked                                                       | Result                                                 |
|------|------------------------------------------------------------------------|--------------------------------------------------------|
| 1    | Manifest hashes to `bundle_id`                                         | Assumed OK                                             |
| 2    | Layer-3 signature verifies against program's Fulcio cert               | Assumed OK                                             |
| 3    | Rekor inclusion proof at recorded index                                | Assumed OK                                             |
| 4    | Layer-4 second-line signature present at hard tier                     | **DEFECT D1 — missing second-line signature**          |
| 5    | Every referenced digest resolves and re-hashes                         | Assumed OK                                             |
| 6    | Reproducibility bundles verify internally                              | Assumed OK                                             |
| 7    | SLSA subject digests match reproducibility-bundle artefact digests     | **DEFECT D2 — SLSA model subject divergence**          |
| 8    | MLSec attestations: signer identity + freshness + digest cross-checks  | **D3 — stale exfil; D4 — judge clause self-signed**    |
| 9    | Walker decision derivable from evidence state                          | **DEFECT D5 — `promote` inconsistent with D3+D4**      |
| 10   | Assurance case at freeze parses as SACM                                | Assumed OK                                             |

(Adjacent to D1, inside the `gate.signers` array: **D6 — RACI incomplete**;
same failure as D1 surfaced at the RACI layer rather than at the signatures
layer. Chapter `06` treats both views as the same finding.)

## Defect table

| ID  | Defect                                                                       | Catches at step | Walker disposition                                                                                                                                 |
|-----|------------------------------------------------------------------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| D1  | `signatures[]` has one DSSE envelope; no second-line (Layer 4) signature.    | Step 4          | Hard-fail. T2 is a hard tier; mod-103 chapter `05`'s effective-challenge contract requires the second-line signature before the bundle promotes.    |
| D2  | `slsa_model_subject` = `sha256:aa99…` ≠ reproducibility `lineage.model` (`sha256:aa11…`). | Step 7 | Hard-fail (chapter `04`'s "Divergence between the ML-BOM's model version and the reproducibility bundle's model digest is a walker fail" extends to any provenance / bundle digest divergence). |
| D3  | `exfiltration_attestation.valid_until` = `2026-04-30T00:00:00Z`, before bundle `produced_at`. | Step 8 | Hard-fail. Chapter `05` requires freshness; stale attestation blocks. Peer is notified via mod-102 chapter `06`; release defers or promotes at a lower tier per mod-103 chapter `05` runbook. |
| D4  | `supply_chain_clauses[judge].signer_oidc_identity` = release-assurance program, not peer. | Step 8 | Hard-fail. Chapter `05`: "self-signing here is meaningless." The clause must be re-signed by the `ai-infra-security` peer; until then, the hard criterion the clause discharges cannot resolve. |
| D5  | `gate.disposition = "promote"` while D3 and D4 are outstanding.              | Step 9          | Hard-fail. The walker's decision must be derivable from the evidence state; `promote` under failing MLSec evidence is the "frozen bundle" failure mode chapter `06` opens with. Recompute disposition to `defer` or `promote-at-lower-tier` per mod-103 chapter `05`. |
| D6  | `gate.signers[]` names only `release-assurance-on-call`; second-line absent. | Steps 4 + 9     | Hard-fail; same finding as D1 surfaced at the RACI column. The repair is the same single action: the second-line reviewer performs effective-challenge, signs, and the manifest is re-emitted with both signers present.                          |
```

### 3. Flag the one non-defect that looks like a defect

One manifest field *looks* wrong at first reading but is actually correct per the chapters; naming it is part of the drill.

- **The reproducibility-bundle digest for `GATE-SUPPLY-01` is `sha256:74d4…`, which also appears as the `slsa_bundle_subject`.** At first reading this looks like two different things with the same digest, which seems suspicious. In fact chapter `04` explicitly says the bundle-assembly SLSA attestation's subject is the bundle's own digest: "The bundle-assembly's SLSA attestation — the reproducibility bundle *itself* is a build output; the pipeline that stitched together the bundle emits its own SLSA attestation over the bundle bytes." Matching digests here is the *correct* cross-check, not a defect.

Append the non-defect note:

```markdown
## Non-defect (passes the walk)

- `reproducibility_bundles[GATE-SUPPLY-01].digest` = `sha256:74d4…` and
  `provenance_manifest.slsa_bundle_subject` = `sha256:7001…`: these are
  different digests (the `SUPPLY-01` reproducibility bundle vs the top-level
  assurance bundle). If they had been the same digest it would still be
  correct by chapter `04`'s "bundle-assembly SLSA attestation" rule — the
  SLSA attestation's subject is the bundle's own digest. A verifier that
  flags same-digest-across-attestations as a defect misreads chapter `04`.
```

### 4. Self-check against chapter `06`

Before closing the file, verify:

- Every defect is tied to a specific step of chapter `06`'s "verification procedure — the auditor's walk" (steps 1–10) or to chapter `04`'s / chapter `05`'s per-sub-tree cross-checks.
- No defect is reported as "advisory" or "soft" — chapter `06` is explicit that MLSec, provenance, and signature defects hard-fail.
- The walker's disposition for D5 cites the mod-103 chapter `05` runbook (defer or promote-at-lower-tier), not "override and promote anyway."
- The non-defect is named out loud; the walker is a mechanical procedure, and a verifier that flags correct patterns as wrong is a different failure mode.

Append the self-check:

```markdown
## Self-check

- Six defects named, one per walker-catchable family (missing signature,
  SLSA subject divergence, stale MLSec, self-signed MLSec clause,
  walker-decision inconsistency, incomplete RACI).
- Each defect cites the specific chapter rule it violates (chapter `04`
  cross-check, chapter `05` peer-signing, chapter `06` layer-4 signature,
  chapter `06` step-8 freshness, chapter `06` step-9 derivability).
- No defect routed to "advisory"; the walker is mechanical and blocks.
- D1 and D6 recognised as two surfaces of one finding; the repair is a
  single second-line sign-off.
- Non-defect named: identical digests across SLSA subject and bundle are
  correct by chapter `04`'s bundle-assembly rule.
- Walker disposition on D5 routes to mod-103 chapter `05`'s runbook
  (defer or promote-at-lower-tier), not to an exception approval — chapter
  `06`'s "frozen bundle" failure mode is what D5 would be if left in place.
```

## Expected output

A single `verifier-walk.md` file carrying the pinned manifest excerpt, the ten-step chapter `06` walk, a six-row defect table, the non-defect note, and a short self-check.

## Checkpoint

You pass this lab if:

- All six planted defects are found and each is tied to the correct step of chapter `06`'s auditor's walk (or to the chapter `04` / chapter `05` cross-checks that step 7 and step 8 unfold into).
- D3's staleness is caught not by inspecting `attested_at` alone but by comparing `valid_until` against the bundle's `produced_at`; chapter `05`'s freshness discipline is a time-window check, not a timestamp presence check.
- D4 is named explicitly as self-signed by the release-assurance program; chapter `05`'s "self-signing here is meaningless" sentence is cited verbatim or nearly so.
- D5 is understood as the "frozen bundle" / "walker decision not derivable from evidence" failure mode chapter `06` opens with, not as a soft disposition that can be overridden.
- D1 and D6 are both found and recognised as two surfaces of the same underlying finding (missing second-line effective-challenge), repaired by one action.
- The non-defect is named out loud; the walker is mechanical and a verifier that flags correct patterns is itself a defect family chapter `06` is written to avoid.

## Stretch (optional)

- Rewrite the manifest with all six defects repaired and emit the repaired manifest as `verifier-walk-repaired.md`. Note which repairs change the `bundle_id` (every digest-touching repair does, by chapter `01`'s immutability contract) and which do not (D5's disposition recomputation changes the `decision_record_digest` but could be absorbed into a re-emission with a new `bundle_id` superseding the old — chapter `06`'s "a change is a new bundle-id superseding the old one" rule from clause 7.5).
- Walk D3 all the way through the mod-102 chapter `06` escalation path: who is notified in what window, and what the release-owner's first move is. Chapter `05`'s "peer runbook interlock" section is the source; sketch the two-sentence Slack message the release-assurance program lead sends to the `ai-infra-security` peer lead naming the stale exfiltration attestation and the release-cycle's defer-or-demote decision deadline.
- Trace D2 upstream: if the SLSA model subject is `sha256:aa99…` but the reproducibility bundle's model digest is `sha256:aa11…`, which of the three chapter-`04`-defined SLSA attestations is wrong (`slsa-provenance-model.intoto.jsonl`, `slsa-provenance-evaluator.intoto.jsonl`, or `slsa-provenance-bundle.intoto.jsonl`)? Describe the fix: the attestation whose `subject.digest` is wrong gets re-generated by the builder (chapter `04`'s "Do not hand-author SLSA envelopes" discipline from exercise-04 applies) — the release-assurance program does not re-sign it.
