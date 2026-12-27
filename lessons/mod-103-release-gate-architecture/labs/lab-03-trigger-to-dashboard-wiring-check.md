# Lab 03 — Trigger-to-Dashboard-Observer Wiring Consistency Check

**Estimated duration:** 30 minutes.

## Objective

Chapter `05` names seven classes of rollback trigger and says every trigger must be "pre-committed, measurable at runtime, and *observed by the dashboard* (chapter `06`)." Chapter `06` says every runbook trigger "has a dashboard field it observes." This lab drills the atomic *wiring* skill: for each of the seven trigger classes, name the dashboard lane and field that observes it, and for each of the five dashboard lanes, record which triggers (if any) read from it. Then stress-test the mapping with three silent-failure scenarios and confirm the mapping surfaces each scenario rather than defaulting green.

This lab is guided practice. It does **not** duplicate `exercise-04` (which authors the full runbook including deferral / exception / effective-challenge procedures and a minute-by-minute reverse-drill table-top) or `exercise-05` (which builds a working dashboard slice with fixtures, source wiring, and a three-breakage red-team of the slice itself). This lab works on paper — two tables and three scenario traces — so you can concentrate on the *coherence* between runbook and dashboard without also building either artefact end-to-end.

## Prerequisites

- Chapter `05-release-gate-runbook.md`, "Rollback triggers" section — the seven trigger classes, their metric / threshold / persistence window / observer / authoriser shape.
- Chapter `06-release-gate-dashboard.md`, the five lanes (Scope, Evidence freshness, Pass criteria, Peer-track health, Runbook readiness) and their fields.
- A text editor. No tooling required.

## Objective recap, in one line

Produce a single `wiring-check.md` that cross-maps chapter `05`'s seven rollback-trigger classes to chapter `06`'s five dashboard lanes, records every observer field, and runs three silent-failure scenarios whose expected behaviour is a visible dashboard colour change rather than silent-green.

## Steps

### 1. Pin the seven triggers and the five lanes

Create `wiring-check.md` and paste the two source lists verbatim from chapters `05` and `06`:

```markdown
# Trigger-to-dashboard wiring check

## Sources (verbatim from chapters 05 and 06)

Chapter 05 rollback trigger classes:
T1. Safety-metric trigger — safety-benchmark metric exceeds pre-registered
    threshold by > epsilon on production traffic.
T2. Guardrail-effectiveness trigger — guardrail block-rate falls below a
    floor OR rises above a ceiling.
T3. Statistical-warrant trigger — primary functional-adequacy metric on
    production distribution slips below the CI lower-bound accepted at gate
    (with pre-registered persistence window).
T4. Drift trigger — distributional drift on named input features exceeds
    pre-registered drift-magnitude.
T5. Cybersecurity / integrity trigger — supply-chain integrity check
    (BOM digest, judge digest, model digest) fails post-promotion.
T6. Regulatory trigger — regulator or equivalent authority issues a notice
    that changes the deployment's compliance status.
T7. Serious-incident trigger — EU AI Act Article 73 (or equivalent) serious
    incident attributable to the release.

Chapter 06 dashboard lanes:
L1. Scope — release-in-scope, criterion-set version, assurance-case version,
    consumer-contract-set version, runbook version, effective-date window.
L2. Evidence freshness — per criterion: artefact ID/digest, freshness state
    (fresh/stale/missing), cadence, sign-off verification.
L3. Pass criteria — per criterion: metric, threshold, measured value, result
    (pass/soft-fail/hard-fail/deferred/exceptioned), 25059 dimension,
    MEASURE sub-category, EU AI Act article, framework-citation completeness.
L4. Peer-track health — per peer track: contract version, signed-through
    date, renegotiation state, open challenges, recent artefact-supply state.
L5. Runbook readiness — rollback contract state (tested-current / tested-stale
    / never-tested), rollforward test-set freshness, incident-response contact
    reachable, notification-path wall-clock visible, deferred/exception
    register counts, post-market handoff state.
```

### 2. Fill the forward map: each trigger → its observer field(s)

For each of the seven trigger classes from chapter `05`, name the dashboard lane and the specific field (or fields) that observes it at runtime. Some triggers are observed by more than one field; some triggers are observed by a dashboard field *and* an incident-source page (regulator notice, mod-110 incident detector).

Append:

```markdown
## Forward map: trigger -> observer field(s)

| Trigger | Dashboard lane(s) | Observer field(s) |
|---------|-------------------|-------------------|
| T1 Safety-metric       |                   |                   |
| T2 Guardrail-effectiveness |               |                   |
| T3 Statistical-warrant |                   |                   |
| T4 Drift               |                   |                   |
| T5 Cybersecurity / integrity |             |                   |
| T6 Regulatory          |                   |                   |
| T7 Serious-incident    |                   |                   |
```

Fill each row. Expected shape of the answers (do not read ahead — fill yours first, then compare):

- **T1 Safety-metric → L3 Pass criteria.** The safety-benchmark metric is a rubric row owned by the `ai-risk-engineer` (chapter `04`); its runtime value is one of the "measured value" fields in L3. Compared against the pre-registered threshold + epsilon, the row shows `pass` or `hard-fail`. Also surfaces in L2 if the safety-benchmark artefact freshness window is tight.
- **T2 Guardrail-effectiveness → L3 Pass criteria.** Guardrail block-rate (both floor and ceiling) is a measured-value field on the guardrail-eval criterion in L3. The guardrail criterion owner is the `ai-risk-engineer` per chapter `04`.
- **T3 Statistical-warrant → L3 Pass criteria.** The primary functional-adequacy metric's CI lower-bound on the production distribution is the L3 measured-value field for the `GATE-FA-*` hard-gate row (chapter `02`'s worked example). Persistence window is enforced by the dashboard's "measured value" field, not inferred.
- **T4 Drift → L3 Pass criteria *and* L5 Runbook readiness (post-market handoff).** Drift-magnitude on named features is a rubric row in L3 under the Adaptability dimension. The *source* of the drift signal is the mod-110 online-eval slice, whose readiness is an L5 field. Both lanes observe the trigger from different angles.
- **T5 Cybersecurity / integrity → L2 Evidence freshness *and* L3 Pass criteria.** Signature-verification of the ML-BOM / judge / model digests is the L2 `sign-off party and signature-verification state` field (chapter `06`); the pass-criteria result is reflected in an L3 row for the supply-chain criterion (chapter `04`'s `ai-infra-security` contract). The trigger fires on `unverified` in L2.
- **T6 Regulatory → L1 Scope *and* L4 Peer-track health.** A regulator notice that changes deployment's compliance status lands as (a) a revision to the effective-date window in L1 (the authorised window may close early), or (b) a renegotiation state change in L4 if the notice forces a consumer-contract renegotiation (chapter `04`'s renegotiation triggers). The underlying page comes from an incident-source outside the dashboard; the dashboard records the *consequence*.
- **T7 Serious-incident → L5 Runbook readiness.** Chapter `06` says L5 shows "Article 73 (or equivalent) notification path — the wall-clock and the contact set — visible and current." The trigger originates in mod-110's incident-detection; L5 is where the on-call sees the *notification obligation* clock the moment the incident is attributed to the release.

### 3. Fill the reverse map: each lane → which triggers read from it

Now walk the five dashboard lanes and record which trigger classes read from each. This is the chapter `06` consistency check — "every runbook trigger has a dashboard observer" — run in reverse, to catch a lane that has triggers reading from it the dashboard does not actually expose, or a lane the dashboard renders but no trigger reads.

Append:

```markdown
## Reverse map: lane -> triggers that observe from it

| Lane | Triggers that observe from this lane | Notes |
|------|--------------------------------------|-------|
| L1 Scope              |            |       |
| L2 Evidence freshness |            |       |
| L3 Pass criteria      |            |       |
| L4 Peer-track health  |            |       |
| L5 Runbook readiness  |            |       |
```

Expected shape:

- **L1 → T6** (regulatory notice closes the effective-date window).
- **L2 → T5** (signature-verification on supply-chain digests).
- **L3 → T1, T2, T3, T4, T5** (five of the seven; L3 is the busiest lane for trigger observation).
- **L4 → T6** (contract renegotiation forced by a regulatory shift).
- **L5 → T4, T7** (post-market handoff for drift; notification-path readiness for serious-incident).

Note the asymmetry in a one-line observation: **L3 Pass criteria carries five of the seven trigger classes**. Chapter `06` flags this implicitly when it says Lane 3 fail-states are the "don't sign" path. A dashboard build that under-invests in L3 — missing dimension grouping, or missing the measured-value field, or missing framework-citation completeness — breaks observation for most of the runbook.

### 4. Silent-failure scenarios (three)

Chapter `06`'s "Silent-failure protection" section names the most dangerous dashboard failure mode as rot-in-place: an observer whose source has quietly changed, leaving the field defaulted to green when the underlying signal is missing. Walk three scenarios against your wiring map and record (a) which trigger the scenario affects, (b) what the dashboard *should* show, and (c) what the dashboard *would* show if the silent-failure protection is not wired.

Append:

```markdown
## Silent-failure scenarios

### Scenario A — the ML-BOM observer stops updating

What breaks: the `ai-infra-security` peer's supply-chain attestation pipeline
is offline. No fresh ML-BOM / SPDX-AI attestation reaches the evidence store
for the current release candidate. The pinned trust root is still available;
signatures on the previous candidate's BOM still verify.

Trigger(s) affected: T5 (cybersecurity / integrity).
Lane(s) affected: L2 (sign-off / signature-verification), L3 (supply-chain
                  pass-criteria row).

With silent-failure protection:
- L2 field shows `missing` or `stale` on the ML-BOM row (chapter 06 L2
  fail-state: missing on a hard-gate row -> hard-fail).
- L3 supply-chain row shows `hard-fail` because the measured-value field
  cannot be resolved.
- Dashboard is red; on-call does not sign.

Without silent-failure protection (the defect):
- L2 field defaults to `fresh` because no new value replaces the previous
  value; the dashboard reads green.
- Trigger is not surfaced; on-call signs; T5 fires only after post-promotion
  integrity check runs, by which point the release is live.

Repair: enforce chapter 06's rule that every observer emits a heartbeat;
if the heartbeat is absent beyond its cadence, the field shows `stale` or
`no-signal`, never `green`.

### Scenario B — the drift detector's source changes schema

What breaks: the mod-110 online-eval slice's drift detector is upgraded; the
field name for drift-magnitude changes from `drift_mag` to `drift_score`.
The dashboard's L5 post-market-handoff field is pinned to the old field name.

Trigger(s) affected: T4 (drift).
Lane(s) affected: L3 (adaptability-dimension drift row), L5 (post-market
                  handoff).

With silent-failure protection:
- L5 post-market handoff field flags its source as pinned; the field
  reports `no-signal` because the query against the pinned source returns
  nothing. On-call sees red on L5 even if L3 drift row is `pass`.
- Chapter 06's "every observer's source is pinned" rule applies: source
  changes are dashboard-config changes with review.

Without silent-failure protection:
- The dashboard query silently returns null; the field renders empty and
  defaults to `pass` or `green`. T4 trigger is never surfaced.

Repair: pin sources; version source pins; schema changes to a pinned source
are dashboard-config changes, not silent upgrades.

### Scenario C — the regulator-notice page lands in an inbox the dashboard does not read

What breaks: a national-level EU AI Act supervisory authority sends a
notice that changes the deployment's compliance status. The notice lands
in the legal team's inbox. The dashboard has no observer for the regulator
inbox.

Trigger(s) affected: T6 (regulatory).
Lane(s) affected: L1 (effective-date window), L4 (consumer-contract
                  renegotiation state).

With silent-failure protection:
- The dashboard cannot observe an inbox directly, but it can observe a
  declared regulatory-notice register whose heartbeat is maintained by
  the legal / policy function. L1's effective-date window reads from
  that register. If the register has not heartbeat'd within its cadence,
  L1 shows `stale` on the effective-date field.
- This is the chapter 06 case where the trigger partly originates outside
  the dashboard (incident-source page) but the *consequence* is observed
  on the dashboard.

Without silent-failure protection:
- L1 effective-date silently stays `valid`; the on-call signs under an
  effective-date window the regulator notice has already closed.

Repair: declare an observer for every incident-source that can feed a
trigger, including regulator notices; wire it to the dashboard with a
heartbeat; the field reads `stale` if the register is not maintained.
```

### 5. Self-check against chapters `05` and `06`

Before closing the file, verify:

- Every one of the seven trigger classes has at least one lane / field pair in the forward map.
- Every one of the five lanes carries at least one trigger in the reverse map (or is explicitly marked "no direct trigger observation — observes scope / contract state"). L1 and L4 carry only T6; L5 carries T4 and T7; these asymmetries are chapter-sourced and expected.
- Each of the three silent-failure scenarios identifies a trigger, names the affected lane(s), and describes both the protected and unprotected outcome.
- No "defaulted-green" outcome is left as acceptable — chapter `06`'s rule is unambiguous.

Append the self-check:

```markdown
## Self-check

- Trigger coverage: 7/7 triggers mapped to at least one dashboard lane.
- Lane coverage: 5/5 lanes carry at least one trigger (L1 and L4 carry only
  T6; L5 carries T4 and T7; L3 carries five of the seven — the busiest lane).
- Silent-failure scenarios: 3 drafted, covering supply-chain (T5 / L2),
  drift (T4 / L5), and regulatory (T6 / L1).
- Every repair restates chapter 06's heartbeat + pinned-source rule.
- No defaulted-green outcome is tolerated.
```

## Expected output

A single `wiring-check.md` file, roughly one page, that:

- Pins chapter `05`'s seven trigger classes and chapter `06`'s five dashboard lanes verbatim.
- Contains a forward map (trigger → lane / field) and a reverse map (lane → triggers).
- Contains three silent-failure scenarios, each with the protected-outcome vs unprotected-outcome contrast and a repair line.
- Closes with a short self-check.

## Checkpoint

You pass this lab if:

- Every one of chapter `05`'s seven trigger classes has at least one chapter-`06` lane / field pair as its observer.
- The reverse map identifies L3 as the busiest observation lane (five triggers).
- Each of the three silent-failure scenarios states what the dashboard should show *and* what a defaulted-green dashboard would show, and the repair is the chapter `06` heartbeat + pinned-source rule.
- No scenario tolerates defaulted-green; no trigger is unobserved; no lane is dead weight.

## Stretch (optional)

- Author a **fourth silent-failure scenario** against L4 (peer-track health): the `ai-risk-engineer`'s consumer contract silently enters `in-renegotiation` after a peer-side methodology change that the dashboard's L4 tile does not pick up because its contract-version pin is stale. Walk the trigger (T6 or T1 depending on which criterion the contract discharges), the protected outcome, the unprotected outcome, and the repair. Chapter `04`'s renegotiation-triggers section is the source for what counts as a renegotiation event; chapter `06` L4's `in-renegotiation` state is the dashboard-visible consequence.
- Convert the forward map into a **dashboard-config schema sketch** — one JSON or YAML stub per observer field, with keys for `trigger_class`, `source`, `pinned_version`, `heartbeat_cadence`, and `fail_state_mapping`. This previews exercise `05`'s `dashboard-slice/` work.
- Walk the **audit-board** audience (chapter `06`'s board 4) and name which of the three silent-failure scenarios internal-audit would surface at a decision-record sampling pass. Chapter `03`'s clause-9.2 hook is the audit entry-point. Scenario A (supply-chain defaulted-green) is the classic finding — the decision record references an ML-BOM artefact ID that does not resolve, and the auditor catches it in one sample.
