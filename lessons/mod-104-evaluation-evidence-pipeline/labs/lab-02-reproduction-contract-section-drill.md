# Lab 02 — Reproduction-Contract Section-by-Section Drill

**Estimated duration:** 45 minutes.

## Objective

Chapter `03` names six sections every reproduction contract has to carry: determinism assumptions, exact-match artefacts, documented sources of variance, statistical bands, divergence response, and legal terms. This lab drills the atomic *section-authoring* skill: for one fixed, pinned eval scenario, fill each of the six sections with content a third-party evaluator could actually use to decide whether their rerun reproduced the original.

This lab is guided practice. It does **not** overlap with `exercise-03` (which runs a real eval, builds a working bundle, writes a reproducer script, and emits a reproduction report). It operates on a single fixed scenario so you can concentrate on the six-section contract discipline — specifically the two chapter `03` failure modes it drills most directly: "irreproducible-because-implicit" (the sampler config lives in a `notes.md` nobody copies) and "irreproducible-because-un-runnable" (the re-runner lacks the environment to run it cold).

## Prerequisites

- Chapter `03-reproducibility-bundle-format.md`, through the "The reproduction contract" and "Deterministic execution" sections.
- Chapter `04-supply-chain-provenance.md`, through the "Vendor-hosted models" section — the pipeline-side envelope is what makes the cassette-replay path in chapter `03` possible.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `reproduction-contract.md` that walks the six chapter `03` sections against the pinned scenario below, with the honest determinism call for each piece of the run and a defensible statistical band where exactness is not available.

## Steps

### 1. Pin the scenario

Create `reproduction-contract.md` and paste the scenario below. Do not edit it — the point of pinning is that you write the contract for the exact run a re-runner would receive, not a reworded version.

```markdown
# Reproduction contract — scenario

System under release: `internal-assistant/rc-2026-05-07` (T2 deployment).
Primary model: open-weights `qwen2.5-0.5b-instruct` served locally.
Primary model digest: `sha256:aa11…` (safetensors).
Dataset: `harm-eval-set/v3.2`, 200 examples, licence permits redistribution.
Dataset digest: `sha256:9ff2…`.
Prompt template digest: `sha256:22bb…`.
Rendered per-example prompts digest: `sha256:33cc…`.
Evaluator: internal rubric scorer `rubric-scorer-v4`, Python 3.11 container.
Evaluator container digest: `sha256:def0…` (OCI image, pinned in bundle).
Primary sampler: greedy, `max_tokens=256`, no top-p / top-k.
Primary sampler digest: `sha256:47da…`.
Primary seed: `42`.
Judge: a hosted API model, snapshot `vendor-chat-2026-04-18`.
Judge prompt digest: `sha256:ab99…`.
Judge sampler: `temperature=0`, provider exposes a `seed` parameter (set to `7`).
Judge sampler digest: `sha256:48eb…`.
Recorded aggregate: pass-rate 0.87, 95% bootstrap CI [0.82, 0.91], n=1000 resamples.
Per-example scores digest: `sha256:55ee…`.
Aggregate payload digest: `sha256:66ff…`.
Reference hardware: Linux x86_64, CPU-only, Python 3.11.7, torch 2.4.0 (all pinned in container).
Container base image digest: `sha256:f00d…`.
```

Expected: the file contains the scenario and nothing else yet.

### 2. Section 1 — Determinism assumptions

Chapter `03` gives three typical determinism assumptions: greedy decoding on a fixed checkpoint (exact-reproducible up to hardware nondeterminism), sampled decoding with a fixed seed (exact-reproducible on the same runtime), LLM-as-judge (deterministic *only* for providers that expose a determinism guarantee).

Walk the scenario's pieces and classify each. Expected shape of the answers (fill yours first, then compare):

- **Dataset load** — exact-reproducible. The bundle ships the 200 examples; the re-runner hashes them under the pinned canonicalisation and confirms `sha256:9ff2…`. Any divergence is a bundle-integrity failure, not a reproduction failure.
- **Prompt render** — exact-reproducible. Given the template digest, the rendering function (shipped inside the evaluator container), and the dataset digest, the rendered outputs are a function of these three.
- **Primary model inference** — exact-reproducible *up to hardware nondeterminism*. Greedy decoding on a fixed safetensors checkpoint running in the pinned container is deterministic on the reference hardware; a different CPU, a different `torch` build, or a different BLAS kernel can produce bit-different floats. Chapter `03` names this as a documented source of variance (section 3).
- **Evaluator scoring** — exact-reproducible. Given the completions and the evaluator digest, the per-example scores are a function of these two.
- **Judge inference** — statistical band. The hosted provider exposes a `seed` parameter and `temperature=0`, which many providers document as "near-deterministic" but not *guaranteed* deterministic across snapshot rotations. The contract records what the provider commits to and falls back to a statistical band if the snapshot is retired.
- **Aggregate** — exact-reproducible *given* the per-example scores (bootstrap-CI is symbolic over those scores with a fixed resample seed).

Append section 1:

```markdown
## 1. Determinism assumptions

| Piece                     | Classification                                                       |
|---------------------------|----------------------------------------------------------------------|
| Dataset load              | Exact-reproducible — bytes shipped, hash confirms.                   |
| Prompt render             | Exact-reproducible — function of template digest + dataset + render fn. |
| Primary model inference   | Exact-reproducible up to hardware nondeterminism (see §3).           |
| Evaluator scoring         | Exact-reproducible — function of completions + evaluator digest.     |
| Judge inference           | Statistical band (see §4) — provider documents best-effort determinism only. |
| Aggregate (bootstrap CI)  | Exact-reproducible given per-example scores + resample seed.         |
```

### 3. Section 2 — Exact-match artefacts

Chapter `03`'s typical exact-match list: rendered per-example prompts, evaluator's per-example scores, purely-symbolic aggregates.

Append section 2:

```markdown
## 2. Exact-match artefacts

The re-runner's recomputed digests must equal the bundle's manifest digests
for each of the following, byte-exact:

- `prompt-render`         → bundle manifest `sha256:33cc…`
- `per-example-scores`    → bundle manifest `sha256:55ee…`
- `aggregate` (bootstrap) → bundle manifest `sha256:66ff…`

The reproducer's `reproduction-report.json` records pass/fail per digest.
Pass is byte-exact equality under `canonicalisation-v1`; any mismatch is
a divergence and §5 applies.

The primary model inference's output digest is **not** on this list —
hardware nondeterminism (§3) means byte-exact match cannot be assumed.
Score-level match on the aggregate is what carries the warrant.
```

### 4. Section 3 — Documented sources of variance

Chapter `03` names four typical variance sources: hardware nondeterminism, provider-side model snapshots, framework version drift, judge non-determinism. Walk each against the scenario.

Append section 3:

```markdown
## 3. Documented sources of variance

The following variance sources are expected and the re-runner is instructed
to tolerate them under the bands specified in §4:

- **Hardware nondeterminism.** Reference hardware is Linux x86_64, CPU-only,
  pinned `torch 2.4.0` inside container `sha256:def0…`. Different CPU
  microarchitectures, different BLAS kernels, or GPU execution can produce
  bit-different floats at greedy decoding. Expected magnitude: per-example
  score drift bounded by ±0.005 on the per-example rubric scale; aggregate
  drift bounded by the §4 band.
- **Judge snapshot rotation.** The judge snapshot is
  `vendor-chat-2026-04-18`. The provider rotates snapshots on an opaque
  cadence; a re-runner whose request returns a different snapshot ID in the
  response header has a documented variance on the record, and the §4 band
  applies rather than exact-match on judge outputs.
- **Framework version drift.** Running outside the pinned container
  (`sha256:def0…`) is at the re-runner's own risk; the contract makes no
  reproduction claim for environments the container does not own.
- **Judge non-determinism at `temperature=0`.** Even with `seed=7` and
  `temperature=0`, the provider does not contractually guarantee token-for-
  token determinism. Judge outputs are compared at the score level, not
  the token level.

Each variance source is named here so the re-runner can attribute a
divergence to a documented cause rather than guessing.
```

### 5. Section 4 — Statistical bands

Chapter `03` gives three typical band shapes: score-level (aggregate inside published CI), distribution-level (two-sample KS or equivalent), rate-level (binomial CI width scaled to n). The estimator comes from the model-evaluation engineer, not the release-assurance program.

Append section 4:

```markdown
## 4. Statistical bands

- **Score-level.** The re-runner's recomputed aggregate pass-rate must fall
  within the published 95% bootstrap CI of the original: `[0.82, 0.91]`.
  A rerun landing inside the band is "reproduced within band"; a rerun
  landing outside is a divergence per §5.
- **Judge-score band.** The re-runner's per-example judge scores must have
  a mean within ±0.02 of the original per-example mean (`0.87`) on the
  200-example set. Divergence beyond ±0.02 is a §5 divergence.
- **Estimator citation.** The 95% CI is the bootstrap-CI from
  `MOD-EVAL evidence-contract v1 §4`, n=1000 resamples, seed `42`. The
  contract pins the estimator; the release-assurance program cites it and
  does not invent its own.

If the re-runner cannot reach the provider snapshot `vendor-chat-2026-04-18`
(retired, access revoked, geo-blocked), the reproducer falls back to
cassette-replay mode: the recorded request / response envelope in the
bundle's `data/provenance/vendor-attestations/` discharges the judge call,
and the reproduction is *partial* — evaluator-and-aggregate determinism
only, not judge determinism. The report records which mode was used.
```

### 6. Section 5 — Divergence response

Chapter `03`'s divergence rule is the strongest discipline in the contract: log, attribute, do *not* iterate.

Append section 5:

```markdown
## 5. Divergence response

When a digest in §2 fails or a band in §4 is exceeded, the re-runner:

1. Logs the specific artefact whose digest did not match (or the band that
   was exceeded) and the magnitude of the numeric divergence.
2. Captures the re-runner's runtime environment: hardware model, kernel
   version, `torch` version, container digest actually used, provider
   snapshot ID actually returned.
3. Returns the divergence report to the release-assurance program under
   the mod-102 chapter `06` escalation path.
4. Does **not** attempt to tune the config, re-sample, or iterate to close
   the gap. The contract requires the re-runner to *run once and report*,
   not to make the numbers agree.

On receipt, the release-assurance program opens an audit finding. The
finding may route to mod-104 chapter `05` (eval-set exfiltration /
contamination — if the divergence correlates with eval-set rotation) or to
mod-102 chapter `05` (defeaters — if the divergence surfaces an unstated
assumption the case rested on). The re-runner's job ends at the report;
the release-assurance program's begins there.
```

### 7. Section 6 — Legal terms and scope

Chapter `03` names redistribution terms, confidentiality obligations, and the relationship to any independent-evaluator contract. Walk each.

Append section 6:

```markdown
## 6. Legal terms and scope

- **Dataset redistribution.** `harm-eval-set/v3.2` is shipped in the bundle
  under its documented licence (which the bundle carries in
  `data/dataset/LICENCE`). The re-runner may use it only to reproduce
  the eval described in this contract and may not redistribute.
- **Model redistribution.** `qwen2.5-0.5b-instruct` is shipped in the
  bundle under its upstream licence (carried in
  `data/model/LICENCE`). The safetensors file is the only form the bundle
  ships; any re-conversion to a pickle-based format voids the chapter `04`
  loader-side discipline and is outside the re-runner's permitted actions.
- **Judge-call privacy.** The bundle carries the recorded request / response
  envelopes for every judge call in `data/provenance/vendor-attestations/`.
  These envelopes contain eval-set content; the re-runner handles them
  under the same confidentiality obligations as the eval-set itself.
- **Scope.** This contract governs reproduction of the eval described
  above. It does not confer re-runner rights over the system-under-release
  more broadly, nor over any other release candidate's bundle. An
  independent-evaluator engagement under mod-109 is a separate contract;
  reproduction under this contract is *not* independent evaluation.
```

### 8. Self-check against chapter `03`

Before closing the file, verify:

- Every piece of the run has a determinism classification in section 1 (chapter `03` § "Determinism assumptions").
- Every artefact in section 2's exact-match list is a function of upstream digests only (chapter `03`'s "typical" exact-match list).
- Every variance source in section 3 corresponds to one of chapter `03`'s four typical sources (or a documented program-specific extension).
- Section 4 cites the estimator by reference; the release-assurance program does not invent the estimator (chapter `03`).
- Section 5 explicitly prohibits iteration-to-match (chapter `03`).
- Section 6 names dataset, model, judge-envelope, and scope terms (chapter `03`).

Append the self-check:

```markdown
## Self-check

- All six contract sections present; each section cites the chapter `03`
  rule it follows.
- Exact-match artefacts in §2 are all pure functions of upstream digests;
  no artefact that depends on hardware or on provider snapshots is on the
  exact-match list.
- Variance sources in §3 are the four chapter `03` names, mapped to the
  specific scenario fields (reference hardware, judge snapshot, container
  digest, judge non-determinism).
- Section 4's estimator is cited to `MOD-EVAL evidence-contract v1 §4`;
  the release-assurance program is not inventing the band.
- Section 5 names the §2-to-§5 or §4-to-§5 trigger explicitly; "do not
  iterate" is stated out loud.
- Section 6 covers redistribution, confidentiality, and scope.
```

## Expected output

A single `reproduction-contract.md` file carrying the pinned scenario, the six chapter `03` sections authored against it, and a short self-check. The file is long enough that a third-party evaluator could run against it without asking a follow-up question; short enough that a reviewer can read it in ten minutes.

## Checkpoint

You pass this lab if:

- Every piece of the run in section 1 has an honest determinism classification; the judge is a statistical band, not an exact match.
- Section 2's exact-match list excludes any artefact whose production depends on hardware or on a provider snapshot.
- Section 3 names the hardware baseline explicitly and the judge snapshot ID; neither is left to "the re-runner should figure it out."
- Section 4 cites the estimator to the model-evaluation engineer's evidence contract rather than deriving it inline.
- Section 5 says "do not iterate" out loud; the re-runner's loop terminates after one run.
- Section 6 covers all three of dataset, model, and judge-envelope terms, plus the scope limit against mod-109 independent evaluation.
- No section reads as "the re-runner will figure out the rest"; every section is specific enough to arbitrate a disagreement.

## Stretch (optional)

- Rework section 4 for a variant where sampled decoding is used (temperature `0.7`, top-p `0.9`, seed `42`, same n=200). Choose a defensible estimator (e.g., per-example sign-test on score deltas) and pin the acceptance region. Note how the exact-match list in section 2 shrinks when the primary inference is sampled rather than greedy.
- Fixture the cassette-replay path: write the three-line snippet of the `data/provenance/vendor-attestations/vendor-chat-2026-04-18.attest.json` that the reproducer loads when the judge snapshot is retired. Chapter `04`'s "Vendor-hosted models" section names the four fields the envelope carries (request payload digest, response payload digest, snapshot ID, relevant response headers); write out each with a plausible value.
- Walk section 5's trigger path for one specific divergence: the re-runner's aggregate is `0.79` (below the CI's `0.82` lower bound). Which chapter does the release-assurance program's audit finding route to — chapter `05` (contamination / exfiltration), or mod-102 chapter `05` (defeaters) — and what is the first-move the release-owner takes within the 1-business-day window from the mod-102 chapter `06` escalation?
