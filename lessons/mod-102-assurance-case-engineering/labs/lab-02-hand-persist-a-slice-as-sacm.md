# Lab 02 — Hand-Persist a Four-Claim Slice as SACM JSON and Run the Three Standard Queries

**Estimated duration:** 60 minutes.

## Objective

Take a four-claim slice of the chapter-`02` / chapter-`03` worked case (one top claim, one decomposition argument, two sub-claims, one evidence leaf) and hand-write a syntactically valid, structurally valid SACM 2.2 JSON instance for it. Then run the three machine queries chapter `04` names ("which claims does artefact X support?", "which release-cases assume A?", "which evidence discharges obligation O?") against your instance using nothing more than `jq` or a text editor's search feature, and confirm the answers match a manual read of the case.

This lab drills the atomic *persistence* skill — identifiers, versions, relationship types, and query shape. It is *not* `exercise-03`: that exercise persists the entire case from exercises `01`–`02`, authors a v2 reflecting a real next release cycle, and produces a full v1-vs-v2 diff. This lab works on a single-page slice so you can concentrate on getting the metamodel right.

## Prerequisites

- Chapter `04-sacm-persistence-and-diff.md` (the five packages, the classes the chapter names, and the illustrative JSON instance).
- Chapter `03` through the `C1.1.15.a` leaf rendering (the slice you will persist).
- A terminal with a text editor, `jq` (recommended, `apt install jq` / `brew install jq`), and `python3` (as a JSON-validity fallback if `jq` is not available).

## Objective recap, in one line

Produce `sacm-slice.json`, a SACM 2.2 instance capturing four claims, one argument, one evidence node, and one assumption; then produce `queries.md` with the answers to three chapter-`04` queries pulled from your instance.

## Steps

### 1. Pin the slice

The slice you will persist is:

- `C1` — the top claim (the release discharges applicable obligations).
- `A1` — the top-level pilot-traffic assumption attached to `C1`.
- `C1.1.15` — the Article 15 sub-claim.
- `C1.1.15.a` — the per-class F1 leaf claim.
- `R1` — the argument reasoning (decomposition) that connects `C1.1.15` back toward `C1`.
- `R1.1.15.a` — the argument reasoning (concretion + evidence-incorporation) at the leaf.
- `E-eval-1` — the eval-report evidence discharging `C1.1.15.a`.
- `TP-Deployment-T2` — the terminology package scoping the top claim.

Chapter `04`'s illustrative JSON uses exactly this slice; read it once more before you start. You are persisting content the chapter defined — you are not inventing new claims.

### 2. Draft the JSON skeleton

Create `sacm-slice.json` with the top-level structure. SACM 2.2 names its packages `argumentPackages`, `artifactPackages`, and `terminologyPackages` at the root, and every element carries a stable `id`, a `content` string, and (for packages, artefacts, and assets) a `version`.

```json
{
  "sacm": "2.2",
  "argumentPackages": [],
  "artifactPackages": [],
  "terminologyPackages": []
}
```

Check it parses:

```bash
jq . sacm-slice.json > /dev/null && echo "valid JSON"
```

Expected: `valid JSON`. If `jq` is unavailable, `python3 -m json.tool sacm-slice.json > /dev/null` is equivalent.

### 3. Fill in the terminology package

The deployment-tier + jurisdiction scope from chapter `04` goes in `TerminologyPackage`:

```json
{
  "id": "TP-Deployment-T2",
  "content": "Deployment tier T2: US+EU, all users, release candidate rc-2026-07-a3c1. Jurisdictions in scope: US (SR 11-7), EU (AI Act Annex III §5(b))."
}
```

Add it to the `terminologyPackages` array.

### 4. Fill in the argument package

Append an `ArgumentPackage` carrying the four claims, the two reasonings, the asserted inferences linking premises to conclusions through a reasoning, and the asserted contexts linking the terminology package and the assumption to the top claim.

Chapter `04` is explicit about the booleans on `Claim`: `assumed=true` for an assumption node (a declared-unproven premise), `assumed=false` for a claim being argued; `toBeSupported=true` if the claim is decomposed further, `false` at a leaf. Follow those settings exactly.

```json
{
  "id": "AP-Aurelia-v3.2-T2",
  "version": "1.0.0",
  "content": "Release-case for Aurelia-v3.2 at deployment tier T2, decision date 2026-07-10. Slice for lab-02.",
  "claims": [
    {
      "id": "C1",
      "content": "The release of Aurelia-v3.2 at deployment tier T2 into US+EU discharges the applicable release-gate obligations on the evidence available as of 2026-07-10.",
      "assumed": false,
      "toBeSupported": true
    },
    {
      "id": "A1",
      "content": "Pilot traffic-mix (200 users, US, 2026-05-01 → 2026-06-30) fairly approximates T2 production traffic on the classes routed by the model.",
      "assumed": true,
      "toBeSupported": false
    },
    {
      "id": "C1.1.15",
      "content": "The release discharges Article 15 (accuracy, robustness, cybersecurity).",
      "assumed": false,
      "toBeSupported": true
    },
    {
      "id": "C1.1.15.a",
      "content": "Per-class F1 >= 0.85 on the calibration set within a 95% bootstrap CI, on the classes routed by the model.",
      "assumed": false,
      "toBeSupported": true
    }
  ],
  "reasonings": [
    {
      "id": "R1",
      "content": "Argument by per-obligation + per-framework discharge (decomposition)."
    },
    {
      "id": "R1.1.15.a",
      "content": "Concretion of 'accuracy on in-scope classes' via dataset-card-v2.1 §3, then evidence-incorporation."
    }
  ],
  "assertedInferences": [
    {
      "id": "AI-1",
      "premises": ["C1.1.15"],
      "conclusion": "C1",
      "reasoning": "R1"
    },
    {
      "id": "AI-2",
      "premises": ["E-eval-1"],
      "conclusion": "C1.1.15.a",
      "reasoning": "R1.1.15.a"
    }
  ],
  "assertedContexts": [
    {
      "id": "AC-1",
      "context": "TP-Deployment-T2",
      "target": "C1"
    },
    {
      "id": "AC-2",
      "context": "A1",
      "target": "C1"
    }
  ]
}
```

Add it to the `argumentPackages` array.

Structural checks before you move on:

- Every `premises` and `conclusion` entry in `assertedInferences` refers to an `id` that exists somewhere — either as a `Claim` or (for `E-eval-1`) as an `Artifact` you will add in the next step.
- Every `context` entry in `assertedContexts` refers to an `id` that exists — either a terminology package or an assumption claim.
- `A1` has `assumed=true` and `toBeSupported=false`; it is an assumption, not a claim to be argued.
- No two elements share an `id`.

### 5. Fill in the artifact package

Chapter `04` puts evidence in `ArtifactPackage` with `Artifact` elements holding one or more `ArtifactAsset` children carrying the version, storage reference, and digest. Participants, events, and techniques live on the `Artifact`.

```json
{
  "id": "AP-Aurelia-v3.2-T2-Evidence",
  "version": "1.0.0",
  "artifacts": [
    {
      "id": "E-eval-1",
      "content": "Eval report for rc-2026-07-a3c1, per MOD-EVAL evidence-contract v1.",
      "assets": [
        {
          "id": "asset-eval-report-pdf",
          "version": "v1.0.0",
          "storageRef": "artefact-registry://mod-eval/eval-report-rc-2026-07-a3c1.pdf",
          "digest": "sha256:PLACEHOLDER-eval-report-v1-0-0"
        }
      ],
      "participants": ["model-evaluation-engineer-lead@bank.example"],
      "events": ["EV-eval-run-2026-07-05"],
      "techniques": ["bootstrap-ci-95pct-per-class-f1"]
    }
  ]
}
```

Add it to the `artifactPackages` array. Confirm the file still parses:

```bash
jq . sacm-slice.json > /dev/null && echo "valid JSON"
```

### 6. Run query A — "which claims does artefact `E-eval-1` support?"

Chapter `04`'s first query: walk `AssertedInference` where `E-eval-1` is in `premises`, and list the `conclusion`.

```bash
jq -r '
  .argumentPackages[].assertedInferences[]
  | select(.premises | index("E-eval-1"))
  | .conclusion
' sacm-slice.json
```

Expected output:

```
C1.1.15.a
```

Create `queries.md` and record the query, the answer, and a one-line manual-read confirmation:

```markdown
## Query A — which claims does artefact E-eval-1 support?

Query: walk AssertedInference where "E-eval-1" is in premises; list conclusion.
Answer: C1.1.15.a
Manual confirm: C1.1.15.a is the leaf claim the eval report discharges in
the slice. Matches.
```

### 7. Run query B — "which release-cases assume `A1`-style premises?"

Chapter `04`'s second query: walk `claims` where `assumed=true` across `argumentPackages` and grep their `content`.

```bash
jq -r '
  .argumentPackages[]
  | .id as $pkg
  | .claims[]
  | select(.assumed == true)
  | "\($pkg)\t\(.id)\t\(.content)"
' sacm-slice.json
```

Expected output: one line, the `A1` assumption with its `ArgumentPackage` id and content.

Append to `queries.md`:

```markdown
## Query B — which packages carry assumption nodes?

Query: list claims with assumed=true across argumentPackages.
Answer: AP-Aurelia-v3.2-T2 carries A1 (pilot traffic-mix approximation).
Manual confirm: A1 is the single assumption in the slice. Matches.
```

### 8. Run query C — "which evidence discharges obligation `C1.1.15.a`?"

Chapter `04`'s third query: walk from the claim whose `content` maps to the obligation, follow inferences down to leaves, list the artefacts.

For this slice the obligation is already identified by claim-id, so the walk is: find every `AssertedInference` whose `conclusion` is `C1.1.15.a`, list its `premises`, and intersect with the `artifactPackages`' `artifacts` to get evidence.

```bash
jq -r '
  (.artifactPackages[].artifacts[].id) as $artifact_ids
  | [.argumentPackages[].assertedInferences[]
     | select(.conclusion == "C1.1.15.a")
     | .premises[]] as $premise_ids
  | $premise_ids - ($premise_ids - [$artifact_ids])
  | .[]
' sacm-slice.json
```

(If that one-liner makes your eyes glaze, the readable version is: find the premises of inferences whose conclusion is `C1.1.15.a`, then keep only those premises that also appear as artefact ids.)

Expected output:

```
E-eval-1
```

Append to `queries.md`:

```markdown
## Query C — which evidence discharges C1.1.15.a?

Query: from the obligation's claim, follow inferences to leaves, intersect
with artefact ids.
Answer: E-eval-1 (eval report rc-2026-07-a3c1, asset digest
sha256:PLACEHOLDER-eval-report-v1-0-0).
Manual confirm: the single evidence leaf in the slice discharges the single
accuracy obligation in the slice. Matches.
```

### 9. Structural self-check against chapter `04`'s acceptance guidance

Before closing the files, walk these checks explicitly (chapter `04` flags each one):

- **Every reference resolves.** For every `premises`/`conclusion` id in `assertedInferences` and every `context`/`target` id in `assertedContexts`, there is an element with that id somewhere in the instance.
- **Every id is unique.** `jq -r '.. | .id? // empty' sacm-slice.json | sort | uniq -d` should return nothing.
- **Every element carries a version.** The two packages and the one asset each have a `version`. (Claims and reasonings inherit the package version in this slice; in a larger case they can also carry their own.)
- **The digest is present.** The single `ArtifactAsset` has a `digest` field (placeholder is fine, as chapter `04` and exercise `03` both allow).
- **No duplicated load-bearing statement.** The per-class F1 threshold `0.85` appears in exactly one place — `C1.1.15.a`'s `content`. This is chapter `04`'s core diff-ability discipline, and it is already true for a four-claim slice if you resisted the urge to repeat the threshold in the evidence `content` string.

Run the duplicate-id check:

```bash
jq -r '.. | .id? // empty' sacm-slice.json | sort | uniq -d
```

Expected output: nothing (no duplicate ids).

## Expected output

Two files:

- `sacm-slice.json` — a syntactically valid, structurally valid SACM 2.2 JSON instance capturing the four-claim slice with one argument package, one artifact package, one terminology package, two reasonings, two asserted inferences, two asserted contexts, one artefact, and one asset.
- `queries.md` — three queries, three answers, three manual-read confirmations.

## Checkpoint

You pass this lab if:

- `jq . sacm-slice.json` parses the file (or `python3 -m json.tool` does, as a fallback).
- Every `AssertedInference.premises` and `.conclusion` id resolves to a `Claim` or an `Artifact` in the instance.
- Every `AssertedContext.context` and `.target` id resolves to an element in the instance.
- `A1` is marked `assumed=true` and `toBeSupported=false`; `C1.1.15.a` is marked `assumed=false` and `toBeSupported=true` (it is still decomposable, into the evidence).
- Query A returns exactly `C1.1.15.a`; query B lists exactly `A1`; query C returns exactly `E-eval-1`.
- No duplicate ids exist in the instance (`jq -r '.. | .id? // empty' sacm-slice.json | sort | uniq -d` is empty).

## Stretch (optional)

- Replace the placeholder digest with a real `sha256` digest computed against a local file (for example `echo "placeholder eval content" | shasum -a 256`), update the asset, re-run `jq . sacm-slice.json > /dev/null`, and re-run query A to confirm nothing changed in the graph answer (chapter `04`: evidence digest changes are "evidence diffs," not structural or content diffs).
- Add a second `ArtifactAsset` under the same `Artifact` (same eval report, re-signed by a second participant). Re-run query C — the answer should still be a single `E-eval-1` artefact, because multiple assets can live under one artefact version (chapter `04`, "Versioning" section).
- Add a second claim with `assumed=true` (for example an independence assumption about the judge). Re-run query B — the answer should now list two assumptions in the same `ArgumentPackage`. If query B hard-coded a package name or claim id, generalise it until it walks the whole instance.
- Hand-translate `sacm-slice.json` into an XMI sketch (OMG XMI 2.5.1 shape — `<xmi:XMI>` root, each element with `xmi:id` and `xmi:type="sacm:Claim"` / `"sacm:ArgumentReasoning"` / `"sacm:AssertedInference"` / etc.). Chapter `04` calls XMI the canonical serialisation; JSON is the practitioner convenience. You are not building schema-round-trippable XMI (that is an exercise-`03` stretch goal); you are just sketching enough of the mapping to confirm the metamodel is the same across serialisations.
