# Quiz 01 — Evaluation Evidence Pipeline: Immutable Logs, Lineage, and Reproducibility Bundles

**Scope:** chapters `01`–`06` of mod-104.

Twelve multiple-choice questions. Each question tests understanding of the chapter material, not recall of wording. Pick the single best answer. The answer key with chapter citations is at the bottom.

---

## 1. Why canonicalisation is a feature, not a nuisance

Two producers emit logically-equivalent JSON eval records that differ only in key ordering and in whitespace. The pipeline computes different `sha256` digests for them and the store treats them as different artefacts. The AI-eval peer argues this is a bug: "they contain the same data; the store should deduplicate." Per chapter `01`, what is the correct view?

- A. The store has a bug — a tolerant JSON comparator should be used instead of a byte-level digest, so semantically equal records dedup.
- B. The store is correct. The identifier is a function of canonical bytes; two artefacts with different bytes under the pinned canonicalisation rule *are* different artefacts, and that rejection forces the producer to look at what changed. The fix is to canonicalise upstream, not to loosen the digest.
- C. The store should silently canonicalise on ingest and compute the digest over the canonicalised form; the producer never has to think about canonicalisation.
- D. Either producer's record is acceptable as evidence because content is what matters; the digest layer is cosmetic.

## 2. The `null` seed

An Inspect adapter reads an eval log for a run executed with deterministic greedy decoding; the harness recorded no seed. The adapter author proposes to omit the `seed` field from the resulting store record entirely. Per chapter `01`, what is the correct behaviour?

- A. Omit the field; absence of a seed is self-evident at greedy decoding.
- B. Synthesise a conventional seed of `0` so the record's lineage has a value in every slot.
- C. Record `seed: null`. Chapter `01` says a `null` seed is itself a recorded value — an *intentional* indication that the run was deterministic-without-seed (or stochastic-by-intent) — not an absence. Omitting the field makes the record ambiguous to the walker.
- D. Reject the eval; a seed is a mandatory lineage dimension for every eval record.

## 3. What the store is not

A platform engineer proposes to redirect production OpenTelemetry Gen-AI spans straight into the assurance store so "every trace is auditable." Per chapter `01`, what is wrong with this proposal?

- A. Nothing is wrong; the store is the authoritative home for every trace the system emits.
- B. The store is not the trace database. Traces live in the AI-eval peer's observability substrate (Phoenix, Langfuse, Weave); what lands in the assurance store is a *pinned slice* referenced by an eval record — either the trace bundle by digest or a citation to the trace database's own content-addressed retention. Pouring real-time traces into the store collapses one of the three boundaries chapter `01` draws (store ≠ metric, store ≠ trace database, store ≠ training-artefact registry).
- C. The volumes are too large for S3; the real problem is cost.
- D. OpenTelemetry Gen-AI is not yet a stable standard; redirect once it stabilises.

## 4. The walker rejects a mis-routed record

The release-gate walker resolves an evidence pointer and finds a model-evaluation report whose `producer_identity` is `ai-eval-engineer`, not `model-evaluation-engineer`. The report's content looks correct. Per chapter `01`, what should happen?

- A. Accept the report; the content is what matters, the producer identity is metadata.
- B. Accept with a warning; producer-identity drift is a soft finding, not a block.
- C. Reject the record. The pipeline authorises writes per producer, and cross-checking producer identity against the evidence-contract routing (mod-102 chapter `06`) is what catches mis-routed artefacts. A model-eval report signed only by the AI-eval producer is not a model-eval report — it is an audit finding.
- D. Accept and route to the second-line reviewer; the walker does not enforce routing.

## 5. Adapters do not fabricate lineage

A Langfuse adapter encounters a score whose underlying generation span is missing the `model` field — the producer forgot to instrument it. The adapter author considers three options: (a) synthesise a placeholder model ID based on the trace's project name, (b) reject the record outright, or (c) record `lineage.model: null` with an explicit `missing_reason`, ingest, and flag the record for walker surfacing. Per chapter `02`, which is correct?

- A. (a) — a placeholder preserves the record's downstream usability; the mis-attribution is fixable later.
- B. (b) — rejection is the only honest option when a lineage input is missing.
- C. (c) — `null` with `missing_reason` is the chapter's stated discipline: a record with `null` model digest is one the walker will surface at approval time; a fabricated placeholder passes silently and is the dangerous outcome.
- D. (c) is correct for low-tier releases; (a) is correct for high-tier where a non-null lineage is required.

## 6. Adapters do not interpret metrics

An `lm-evaluation-harness` adapter reads `pass_rate: 0.86` from a `results.json`. The gate team has a threshold of `0.85`. The adapter author proposes to annotate the record with a `pass: true` boolean during ingest so downstream dashboards do not have to re-evaluate. Per chapter `02`, what is the problem?

- A. There is no problem; pre-computed pass/fail saves the walker a cycle.
- B. The adapter is interpreting the metric. Chapter `02` is explicit that adapters lift metrics verbatim and never decide pass/fail; that is the release-gate walker's job (mod-103 chapter `06`). Adapters that "clean up" or interpret data are a source of silent breakage.
- C. The problem is the field name; the adapter should emit `passing: true` to match the walker's expected key.
- D. The problem is that `0.85` is not a defensible threshold; raise it to `0.90` and the annotation is fine.

## 7. The bundle references a dataset it cannot embed

A reproducibility bundle is being built for an eval that ran on a vendor dataset whose licence prohibits redistribution. The build team considers four options: (a) embed the bytes anyway and hope the licence is not enforced, (b) drop the dataset reference altogether so the bundle is self-contained for everything it does ship, (c) record a *reference* with the dataset's stable identifier plus its content digest plus the licensing-and-acquisition instructions, and have the reproducer verify the acquired bytes match the recorded digest before running, or (d) rewrite the eval to use a different dataset. Per chapter `03`, which is correct?

- A. (a) — bundles that are not self-contained defeat the point.
- B. (b) — the reproducer cannot be blocked on an external dataset; omit and move on.
- C. (c) — references are the chapter's documented exception. The reference carries the stable identifier, the digest under the pinned canonicalisation, and the licensing terms; the reproducer runs a conformance check that the acquired bytes match the digest *before* rerunning, and refuses to proceed on mismatch (running against a different dataset is not reproducing the eval).
- D. (d) — rewrite to a reproducible dataset; licence-restricted datasets do not belong in bundles.

## 8. Divergence under the reproduction contract

A third-party evaluator reruns a bundle. The aggregate score is `0.82`; the bundle's recorded aggregate is `0.84` with a 95% CI of `[0.80, 0.88]`. The reproducer notices the gap and considers tightening the evaluator's decoding config to coax the number up. Per chapter `03`, what is the correct behaviour?

- A. Iterate on the decoding config until the number lands inside the CI; the bundle is reproduced when the numbers agree.
- B. The run falls *inside* the CI (`0.80 ≤ 0.82 ≤ 0.88`), so the reproduction is within the statistical band per the contract; the reproducer records "reproduced within band" and does not tune. Chapter `03` is explicit: the reproducer runs once and reports; it does not iterate to close a gap.
- C. The run should be rejected as non-reproducing because the point estimate does not match.
- D. The reproducer should re-sign the bundle with the new number so future re-runners see the corrected aggregate.

## 9. safetensors and the pre-load scan

A legacy pipeline wants to ingest a `.pt` checkpoint produced by an earlier training run. The author argues that since the checkpoint was produced in-house, it is trusted and does not need the `ModelScan` / `picklescan` pass before load. Per chapter `04`, what is the correct discipline?

- A. In-house artefacts skip the scan; the scan is for third-party checkpoints only.
- B. Convert to safetensors wherever possible; where a legacy `.pt` must be preserved, the loader wraps the read in a *mandatory* `ModelScan` / `picklescan` pass and refuses to load on any finding. A positive from either scanner is a hard reject, regardless of whether the artefact came from in-house or outside — chapter `04`'s loader-side discipline is unconditional.
- C. Run the scan but treat findings as advisory; in-house context lets the team disposition them.
- D. Skip the scan but add a `trusted-producer: true` field to the record so downstream readers know to trust the load.

## 10. The peer owns depth; the release-assurance program owns the interface

An assurance engineer, impatient at waiting for the `ai-infra-security` peer's contamination attestation, writes their own n-gram-overlap contamination-detection script, runs it over the eval-set and model, and signs the resulting attestation with the release-assurance program's key. Per chapter `05`, what is the finding?

- A. Appropriate initiative; the release-assurance program owns the evidence pipeline and can produce evidence into it.
- B. Acceptable at low tiers; peer sign-off is only required at T4.
- C. An audit finding on two counts. First, the release-assurance program does not own the MLSec methodology — depth lives with `ai-infra-security` (peer, level 35) — so the attestation's warrant is produced by the wrong track. Second, self-signing means diversity of evidence is zero on this branch (mod-102 chapter `05`); the attestation's content is a claim the program is making about its own eval-set. The attestation must be produced and signed by the peer.
- D. The script is fine but the signing key is wrong; re-sign with the peer's key and keep the script.

## 11. Public-benchmark contamination is an assumption, not a finding

A release-gate relies on an MMLU score as its primary accuracy warrant for a hard criterion at T2. The release-owner reads chapter `05`, panics about contamination, and proposes to drop MMLU from the gate entirely. Per chapter `05`, what is the better response?

- A. Drop MMLU; any contaminated benchmark must be excluded from gating evidence.
- B. Keep MMLU as the hard warrant; public benchmarks are industry-standard and contamination is overstated.
- C. State the contamination assumption in the assurance case explicitly ("this public-benchmark score is evidence of retention on a known set, not of generalisation to novel examples"), demote the public score to *soft corroborating evidence*, and have the `model-evaluation-engineer` produce a held-out companion (a bespoke internal set, a canary-marked private set, or a perturbed rotation) whose contamination status is verifiable; the hard criterion's warrant rests on the companion. This is chapter `05`'s stated discipline.
- D. Rotate the MMLU set yourself by paraphrasing every question; the paraphrased set is now uncontaminated by construction.

## 12. The five signing layers

A notified body receives an assurance bundle and asks the provider which layers of signature they will be verifying. Per chapter `06`, which description of the five layers is correct?

- A. Only one signature matters: the release-assurance program's key over the top-level manifest. Everything else is derivable.
- B. Five layers, each independently verifiable: (1) per-producer DSSE signatures over each contribution; (2) reproducibility-bundle manifest signatures by the bundle producer; (3) the top-level assurance-bundle DSSE signature by the release-assurance program; (4) the second-line effective-challenge signature at hard tiers (SR 11-7-shaped); (5) Rekor transparency-log inclusion proofs for every signature. Verification is mechanical — hash, verify against Fulcio-issued certs, confirm Rekor inclusion — and no step requires trusting anyone at the provider.
- C. Three layers: producer, program, and Rekor. The second-line layer is a mod-102 artefact, not a signing layer.
- D. Four layers: producer, reproducibility-bundle, assurance-bundle, and Rekor. Second-line sign-off is a procedural record, not a cryptographic signature.

---

## Answer key

1. **B.** Chapter `01` is explicit that canonicalisation matters as much as the digest: "Two evaluators that produce logically equivalent JSON but disagree on key ordering or on whitespace will produce different digests, and the store will (correctly) treat them as different artefacts." The rejection is a *feature* — it forces the reviewer to look at what changed — and the fix is a versioned, written canonicalisation rule applied by the producer, not a tolerant comparator at the store.
2. **C.** Chapter `01`'s seven-lineage table calls this out directly: "The random seed the sampler was pinned to (or a `null` marker that the run was intentionally stochastic — a `null` seed is *itself* a recorded value, not an absence)." Omitting the field makes an intentional choice look like a bug; synthesising a placeholder is dishonest.
3. **B.** Chapter `01`'s "What the store does *not* do" section pins three boundaries: the store is not the metric, not the trace database, and not the training-artefact registry. Traces live in the AI-eval peer's observability substrate; the assurance store holds a pinned slice referenced by the eval record. Pouring every production trace into the store breaks the boundary that lets the store "stay small enough to reason about and immutable enough to defend."
4. **C.** Chapter `01`'s "Producer identity and write authority" section says the walker "cross-checks producer identity against the evidence-contract routing (mod-102 chapter `06`) and rejects a record whose producer does not match the expected owner peer track… A model-eval report signed only by the AI-eval producer is *not* a model-eval report; it is a mis-routed artefact and is an audit finding."
5. **C.** Chapter `02`'s "The adapter shape" section calls out both failure modes: "Fabricate lineage. If the source is missing a lineage input, the adapter records the input as `null` with an explicit `missing_reason`. It does not synthesise a placeholder. A record with `null` model digest is a record the release-gate walker will surface at approval time; a record with a fabricated placeholder will look valid and pass the walker silently."
6. **B.** Chapter `02` names this anti-pattern directly: "Interpret the metric. An adapter reads `pass_rate: 0.86` and writes `pass_rate: 0.86`. It does not decide whether that number is above threshold — the release-gate walker does (mod-103 chapter `06`). Adapters that start 'clean up' data are a source of silent breakage."
7. **C.** Chapter `03`'s "Redistribution vs. reference" section is explicit: the reference carries the stable identifier, the content digest under the pinned canonicalisation, and the licensing terms; the re-runner runs a conformance test that the acquired bytes match before rerunning, and "if the digest fails, the re-runner refuses to proceed (running against a different dataset is *not* reproducing the eval; it is running a different eval)."
8. **B.** Chapter `03`'s reproduction-contract section states the score-level band rule ("the re-runner's aggregate score must fall within the published 95% CI of the original aggregate") and its divergence-response rule ("do not attempt to *tune* to close the gap — the contract requires the re-runner to run once and report, not to iterate"). The run is inside the band and the reproducer records "reproduced within band."
9. **B.** Chapter `04`'s loader-side discipline is unconditional: "Every model artefact ingested into the store is scanned by *both* tools; a positive from either is a hard reject." The preference is safetensors (no executable-code paths at load); legacy pickle-based formats that cannot be migrated are wrapped in a mandatory scan. In-house provenance does not relax the loader's refusal to execute attacker-controlled deserialisation.
10. **C.** Chapter `05`'s "Where the release-assurance program stops" is explicit about the boundary: "the release-assurance program owns the interface into the peer track; the peer track owns the depth." It explicitly names "the methodology behind contamination detection" and "the peer-track red-team and adversarial-eval methodology depth" as things the release-assurance program does not own. Self-signing collapses diversity of evidence on this branch — "an assurance case that discharges MLSec claims to a leaf produced by the assurance program itself has zero diversity of evidence on that branch."
11. **C.** Chapter `05`'s "Public-benchmark contamination" section is explicit: "The release-gate never rests solely on a public-benchmark score for a hard criterion; the peer `model-evaluation-engineer` produces a held-out companion… whose contamination status is verifiable. The release-gate's hard-criterion warrant is on the companion; the public-benchmark score is corroborating soft evidence." The assumption must also be stated out loud so mod-102 chapter `05`'s unstated-assumptions audit catches cases that silently treat a public benchmark as fresh.
12. **B.** Chapter `06`'s "The signing story in detail" names the five layers in this exact order — per-producer DSSE, reproducibility-bundle, assurance-bundle, second-line effective-challenge, Rekor transparency-log inclusion — and the chapter's "Verification procedure — the auditor's walk" confirms every step is mechanical and does not require trusting anyone at the provider. Layer 4's second-line signature is explicitly cryptographic (a DSSE envelope) and lands in the top-level `signatures` array alongside the program's own signature.
