# Exercise 05 — Error-Budget Policy and Burn-Alert Authoring

**Estimated effort:** 3 hours · **Output:** one Markdown file (~2000 words) — the full error-budget policy document plus the burn-alert configuration

## Objective

Produce the complete error-budget policy document from chapter 05 section 9 for the SLO stack you have been building in exercises 01–04. Then produce the Prometheus-shaped burn-rate alert configuration per SLI from chapter 06 section 5. The result is the operable artifact the on-call rotation reads during an incident — not a design discussion, not a conceptual essay.

Chapter 05 is the prerequisite. If you have not read it, do so before starting.

## Prerequisites

- Exercises 01, 02, 03, and 04 completed. (Your SLO stack must be complete and composed.)
- Chapters 05 and 06 of this module.
- Working knowledge of multi-window / multi-burn-rate alerting ([SRE Workbook, Chapter 5](https://sre.google/workbook/alerting-on-slos/)).

## Problem statement

You have a composed SLO stack across latency, quality, streaming-availability, and cost. The on-call rotation from `mod-102` chapter 03 exists but has no written policy against your specific SLIs. Author the policy and the alert config.

Author a Markdown file with these two parts.

## Part A — the policy document

The eight-section policy from chapter 05 section 9. Treat each section as a 2–4 paragraph artifact the primary on-call reads at 03:00.

### Section 1 — SLO surface

Compact restatement of the stack from exercises 01–04. No new SLIs; refer to those documents for detail. A single table is sufficient — the column slugs are the parse contract so a downstream review tool can diff the row set against your exercise-01/02/03/04 outputs:

| Column | Content |
|---|---|
| `sli` | SLI name, exactly as written in exercises 01–04 |
| `dimension` | `latency` / `quality` / `availability` / `cost` |
| `target` | SLO percentage (and p-level for latency) |
| `window` | Rolling window (28d default per chapter 06 §2) |
| `burn_alert_severity` | `page` / `ticket` (cost SLIs are `ticket`-only per chapter 04) |

### Section 2 — Freeze-targeting map

The per-SLI freeze map from chapter 05 §2. One row per SLI. Columns: `sli`, `change_types_frozen_on_burn`, `authorizes_exceptions` (usually the incident commander).

The `change_types_frozen_on_burn` column draws from this controlled vocabulary (reproduced from chapter 05 §2 — pick the applicable subset per SLI):

```
- serving-fleet-infra       (manifest / Helm / engine-version / HPA policy changes)
- engine-config             (batch size, scheduling, prefix-cache knobs)
- new-model-rollout         (any model-weight or model-id change on the surface)
- prompt-template-change    (system or template-level prompt edits)
- retrieval-index-pin       (index version / embedder change)
- provider-route            (fallback or primary-provider routing)
- fallback-path-change      (graceful-degradation path updates)
- guardrail-sidecar         (PII filter / policy engine changes)
- tool-schema-change        (tool-calling surface schema edits)
- constrained-decoding      (structured-output configuration)
- ui-contract               (format-drift-adjacent frontend changes)
- feature-deploy-on-surface (classical SRE feature deploy against the burning surface)
- does-not-freeze           (used for cost SLIs — negotiation trigger, not a freeze)
```

Address every SLI in your stack, including the cost SLIs (whose row is `does-not-freeze`, with the chapter 04 §5 negotiation path named in the authorization column).

### Section 3 — Allocation rule

Canary / feature / refactor split for the quarter, keyed to the three categories named in chapter 05 §3. Justify any deviation from the 40 / 40 / 20 default. The chapter's named phase templates (reproduce or document the per-team deviation):

| Phase | Canary | Feature | Refactor |
|---|---|---|---|
| Steady-state (default) | 40% | 40% | 20% |
| Early-stage rollout | 60% | 20% | 20% |
| Reliability pressure | 20% | 30% | 50% |

Write the split *per overall budget*, not per SLI. Per chapter 05 §3, pre-allocating budget per SLI ("quality budget for canaries, latency budget for feature deploys") is a mistake — the budgets burn in correlated ways and the pre-allocation becomes an accounting fiction.

### Section 4 — Burn bands

The four-band table from chapter 05 §2. Columns: `remaining_budget_band`, `canary_allowed`, `feature_deploy_allowed`, `refactor_allowed`, `additional_required_action`.

The four bands are fixed by chapter 05 §2 — reproduce the band thresholds exactly so a policy-as-code manifest (stretch goal) can enum against them:

```
- band-1: remaining ≥ 80%
- band-2: 50% ≤ remaining < 80%
- band-3: 25% ≤ remaining < 50%
- band-4: remaining < 25%
```

Be operable. "Canary allocation reduces by half" is vague. "At most one canary deploy per week; no new model rollouts; no new prompt templates; existing canaries continue" is operable. The chapter 05 §2 reference rendering (reproduce the *shape*, replace the specifics with your team's numbers):

| Band | Canary | Feature deploy | Refactor |
|---|---|---|---|
| `band-1` | normal cadence | normal cadence | normal cadence |
| `band-2` | reduced — one canary per week, no new model rollouts | unchanged | unchanged |
| `band-3` | halted (except rollbacks) | halted on this surface | doubled — this is where the fix lives |
| `band-4` | halted | halted | reliability sprint; SLO review called early |

Bands apply *per SLI* — do not collapse the stack into an aggregate-budget rule.

### Section 5 — Correlated-burn rule

Explicit rule per chapter 05 §4 case 3. The field slugs below are the parse contract — reproduce them as a block so a reviewer can diff the rule against the chapter's defaults without reading prose:

| Field | Chapter 05 §4 case 3 default | Notes |
|---|---|---|
| `correlation_window_hours` | `2` | 1h (tighter) and 4h (wider) are named chapter variants; name yours and the reason for the choice. 30 minutes misses slow-correlated incidents; 8 hours treats unrelated incidents as correlated — both are out of band. |
| `correlation_threshold` | `two-or-more-slis-under-50-pct-budget-and-time-correlated-within-window` | Reproduce this threshold verbatim as the slug. Do not substitute your own threshold (e.g., "any two burning" without the 50% gate) — the budget gate is what distinguishes correlated-burn from coincidental noise. |
| `ic_rotation` | — | Name the IC rotation and the paging mechanism (e.g., `PagerDuty rotation ai-sre-ic`, `Slack #ai-sre-incident`). Must match the IC rotation referenced in `mod-102` exercise-03 Section 2. |
| `ic_paging_order` | `ic-paged-before-single-slo-response` | The IC is paged *first*; single-SLO responses are gated on IC triage. Any other order is a parse error — flag it. |
| `eval_peer_coinvestigation_hook` | — | Required when any quality SLI is in the correlated set. Name the eval peer's channel or mark `peer-not-stood-up` and open an exception entry under Section 7. |
| `handoff_runbook_url` | — | Pointer from the single-SLI runbooks (`mod-108` top-twenty set) to the correlated-burn runbook. Placeholder path acceptable (e.g., `runbooks/correlated-burn-triage.md`); the point is the handoff is never attempted without one. |

An ambiguous correlation window is the most common failure mode here — the chapter 05 §4 case 3 warning. Name a number.

### Section 6 — Eval-peer coordination rule

The two rules from chapter 05 §5, parameterized for your workload. Reproduce both as named sub-rules with the field schemas filled so the on-call can scan them at 03:00:

#### Rule 1 — `gate-passing-release-can-be-rolled-back-by-on-call`

A gate-passing release that burns the production SLO can be rolled back by on-call without re-invoking the gate. The fields below are the parse contract:

| Field | Content |
|---|---|
| `rollback_mechanism` | Pointer at the `mod-112` rollback machinery (e.g., `model-registry-pin-revert`, `prompt-template-version-pin-revert`, `retrieval-index-pin-revert`, `canary-weight-to-zero`). One mechanism per release axis you promote on this surface. |
| `on_call_authority` | Must be `on-call-rotation` (not `eval-peer`, not `release-manager`). The whole point of Rule 1 is that the rollback does not round-trip the gate. |
| `artifact_set_filed_back` | The four-item set the on-call hands the eval peer post-rollback: `burning-traffic-slice`, `judge-calls-on-the-slice`, `pass-rate-differential-vs-gate`, `release-identifier`. Each item names a storage location (S3 path, warehouse table, trace-backend saved query); `TBD-<item>` with a follow-up note is acceptable. |
| `peer_channel` | The eval peer's rotation / channel for receiving the artifact set (e.g., `Slack #ai-eval-engineer`). If no peer exists, set to `peer-not-stood-up` and raise under Section 7. |

#### Rule 2 — `gate-failing-release-cannot-ship-by-spending-budget`

A gate-failing release cannot ship by invoking "we have budget." Budget authorizes risk on changes that have *passed* the gate; it does not override the gate itself (chapter 05 §5 Rule 2).

| Field | Content |
|---|---|
| `exception_path_reference` | The *single* channel for gate-failing-release ships is the Section 7 exception process — reference the Section 7 `who_grants` role explicitly. No other channel is permitted. |
| `permitted_scenarios` | The named scenarios from the Section 7 `trigger` controlled vocabulary that could legitimately invoke this path (chapter 05 §5 names `security-hotfix-overrides-release-gate` as the canonical case). Must be a subset of the three-slug Section 7 `trigger` vocabulary — any value not drawn from that vocabulary is a parse error. |
| `ineligible_scenarios` | At minimum: `missed-quarterly-targets`, `product-launch-deadline`, `competitor-release-pressure`. These are *never* valid triggers — list them so the policy forecloses on future handwaves. |

### Section 7 — Exception process

The five-element exception process from chapter 05 §7. The five elements are fixed by the chapter; reproduce them as named sub-headings with your team's values filled in. Four of the five columns draw from controlled vocabularies (reproduced verbatim from chapter 05 §7) so the Section 6 Rule 2 subset-check is diffable without reading prose:

| Element | Chapter 05 §7 default | Fill in |
|---|---|---|
| `who_grants` | `incident-commander-in-incident` (for in-incident exceptions) or `sre-lead-planned` (for planned exceptions). Must be drawn from the `who_grants` vocabulary below — not a named human. | your rotation / role |
| `duration` | `24-hour-time-box` or `48-hour-time-box`, auto-expires. Longer values require an entry under the `annual-policy-audit` cadence (Section 8) — the exception process is a short-TTL escape valve, not a permanent carve-out. | your value |
| `trigger` | Subset of the `trigger` vocabulary below. Each listed scenario is a named branch in the policy; an exception that cannot be named as a scenario *before* it is invoked is a policy gap, not an exception. | your scenarios |
| `logged_in` | `incident-channel` (for in-incident exceptions) or `slo-review-log` (for planned exceptions). The exception's logged existence is the artifact — silent exceptions are the chapter 05 §7 anti-pattern. | your channel / log |
| `reviewed_at` | At the next `monthly-slo-review` (Section 8); outcome is drawn from the `review_outcome` vocabulary below. A recurring exception is absorbed into the policy; a one-off is marked and closed. | your cadence / outcome |

The three named triggers are fixed by chapter 05 §7 — reproduce them as a block so the Section 6 Rule 2 `permitted_scenarios` subset-check is a byte-equal diff rather than a prose read:

```
- provider-outage-requires-non-gate-passing-fallback
    (serve traffic from a secondary provider whose model has not passed the eval peer's gate)
- security-hotfix-overrides-release-gate
    (a security fix must ship before the eval peer's gate can be re-run; chapter 05 §5 names this the canonical case)
- cost-burn-requires-capacity-add-without-slo-sign-off
    (a latency- or availability-driven capacity add exceeds the cost SLO before the sponsor can approve)
```

If your team identifies a candidate trigger that is not on this list, raise it to the `annual-policy-audit` in Section 8 — an undocumented trigger invoked ad hoc is the chapter 05 §7 failure mode. Do not add scenarios to the vocabulary mid-incident.

The supporting controlled vocabularies (reproduce verbatim):

```
# who_grants
- incident-commander-in-incident       (paired with trigger scenarios invoked during a live incident)
- sre-lead-planned                     (paired with trigger scenarios invoked outside an incident — e.g., a planned security hotfix)

# logged_in
- incident-channel                     (paired with who_grants = incident-commander-in-incident)
- slo-review-log                       (paired with who_grants = sre-lead-planned)

# review_outcome
- absorbed-into-policy                 (exception recurred; update Section 2 / Section 7 / Section 8 at the review)
- marked-one-off                       (exception did not recur; close at the review with no policy change)
```

The `who_grants` and `logged_in` vocabularies are pair-locked: an in-incident exception is granted by the IC and logged to the incident channel; a planned exception is granted by the SRE lead and logged to the SLO review log. Any other pairing is a parse error.

An exception that cannot be named as a scenario before it is invoked is a policy gap, not an exception.

### Section 8 — Review cadence

Three cadences — `monthly-slo-review` and `quarterly-allocation-refresh` are fixed by chapter 06 §6 (the latter is item 7 of the standing agenda, held at the first monthly review of each quarter); `annual-policy-audit` is fixed by chapter 05 §9. Reproduce all three as a parse-contract table so a reviewer can diff attendance and scope against the chapter defaults without reading prose:

| Cadence | Frequency | Scope | `required_attendees` | `required_inputs` | `required_outputs` |
|---|---|---|---|---|---|
| `monthly-slo-review` | Every month | Chapter 06 §6 standing agenda — SLI health snapshot, burn-event review, exception log, target-adjustment proposals, new / retired SLIs, policy adjustments | `primary-on-call-for-surface`, `secondary-on-call-for-surface`, `sre-lead`, `business-sponsor-for-surface`; add `eval-peer` when any quality SLI is on the agenda; add `capacity-planning-owner` when any cost or latency SLI is on the agenda | SLI health snapshot from Grafana; burn-event list from Alertmanager; exception log from Section 7 | Minutes in the chapter 06 §6 shape — attendees, target changes with justification, SLIs added / retired, exception resolutions, action items with owners and dates |
| `quarterly-allocation-refresh` | First `monthly-slo-review` of each quarter | Section 3 allocation revisit — move between `steady-state`, `early-stage-rollout`, `reliability-pressure` templates, or defend a per-team deviation | Monthly attendee list; `business-sponsor-for-surface` sign-off is required for any split change | Prior-quarter budget-burn actuals per SLI; next-quarter roadmap from the sponsor | Section 3 allocation table updated in the policy document, with the chosen phase template named and the sign-off recorded |
| `annual-policy-audit` | Once per year | Full policy walk-through — freeze-targeting map, correlation window, exception patterns, cadence attendance, controlled-vocabulary drift (new change types to add to Section 2, retired roles to drop from Section 8) | Monthly attendee list plus any role that chaired an exception during the year | Twelve months of minutes; Section 7 exception ledger; incident post-mortems referencing budget | Revised policy with sections changed, deprecated clauses flagged, and the next-year audit date set |

Attendee slots are drawn from the controlled vocabulary in chapter 06 §6 (one role per attendee slot — rotate-named humans do not belong in the policy):

```
- primary-on-call-for-surface
- secondary-on-call-for-surface
- sre-lead
- business-sponsor-for-surface
- eval-peer                            (required when any quality SLI is on the agenda)
- capacity-planning-owner              (required when cost or latency SLIs are on the agenda)
```

The `business-sponsor-for-surface` attendance is load-bearing per chapter 06 §6 — without the sponsor, the review drifts into an internal SRE conversation and the SLOs decouple from the business contract. State the sponsor explicitly in the `required_attendees` column for every cadence.

## Part B — the burn-rate alert configuration

Prometheus-shaped alert rules, one YAML block per SLI. Per SLI, three rules: fast-burn (page), medium-burn (page), slow-burn (ticket). Cost SLIs omit fast-burn per chapter 04.

The three-rule contract (reproduced from [SRE Workbook, Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) §"Multiwindow, Multi-Burn-Rate Alerts" — the long/short windows and multipliers are the parse contract, not a suggestion):

| Rule | Budget burn | Long window | Short window | Burn-rate multiplier | Severity |
|---|---|---|---|---|---|
| `fast-burn` | 2% of 28d budget in 1h | 1h | 5m | `14.4 × (1 - target)` | `page` |
| `medium-burn` | 5% of 28d budget in 6h | 6h | 30m | `6 × (1 - target)` | `page` |
| `slow-burn` | 10% of 28d budget in 3d | 3d | 6h | `1 × (1 - target)` | `ticket` |

Both the long and short windows must breach the multiplier before the rule fires — the two-window guard from chapter 06 §5 is non-negotiable. Single-window burn-rate alerts are noisy.

The field slugs below are the parse contract — every rule block carries all required fields in this shape (every label is required unless marked optional):

| Field | Required? | Content |
|---|---|---|
| `alert` | required | The alert name in PascalCase, SLI-prefixed and burn-rate-suffixed (e.g., `ChatTTFTCacheMissFastBurn`). Must match the `slo` label slug up to casing. |
| `expr` | required | The PromQL expression with the two-window guard (`and` between the long- and short-window burn-rate checks, following the chapter 06 §5 example shape). The threshold multiplier is computed against *this* SLI's target — see below. |
| `for` | optional | Pending duration before firing. Default `0s` for the two-window pattern (the two-window `and` already filters noise). Set only if your paging platform requires it. |
| `labels.severity` | required | `page` for fast- and medium-burn; `ticket` for slow-burn. Cost SLIs are `ticket` across all rules per chapter 04. |
| `labels.slo` | required | The SLO slug, matching the Section 1 `sli` column exactly. |
| `labels.surface` | required | Product surface the alert fires against (e.g., `chat`, `rag`, `agent`). |
| `labels.runbook` | required | Runbook URL — placeholder path acceptable (e.g., `runbooks/ttft-cache-miss-burn.md`), the point is the alert is never fired without one. |
| `labels.co_owner` | conditional | Required for quality SLIs (`ai-eval-engineer` channel per chapter 07). Recommended for cost SLIs (`capacity-planning-owner`). |
| `annotations.summary` | required | One-line description for the on-call. The alert name is machine-readable; the summary is human-readable at 03:00. |

The threshold multiplier is *computed against the specific SLO target* — a fast-burn threshold of `14.4 × (1 - 0.999) = 0.0144` on a 99.9% SLO becomes `14.4 × (1 - 0.97) = 0.432` on a 97% SLO (chapter 02 §4). Copy-pasting one threshold across the stack is the fastest way to a broken alerting system.

### Threshold-computation worksheet

Before writing the YAML, fill this table for every SLI in Part A Section 1. The arithmetic is the audit trail: a reviewer walking Section 1 → the worksheet → the YAML can confirm that no threshold was transplanted from a different SLI. One row per SLI; the column slugs are the parse contract:

| `sli` (matches Section 1) | `target` | `fast_burn_threshold = 14.4 × (1 − target)` | `medium_burn_threshold = 6 × (1 − target)` | `slow_burn_threshold = 1 × (1 − target)` |
|---|---|---|---|---|
| *illustrative — 99.9% availability SLO* | `0.999` | `0.0144` | `0.006` | `0.001` |
| *illustrative — 97% quality SLO* | `0.97` | `0.432` | `0.18` | `0.03` |
| *…one row per SLI in your stack…* | | | | |

Rules for the worksheet:

- One row per SLI listed in Section 1. The row set must be a bijection with Section 1 — if the row count differs, that is a parse error (either a Section 1 SLI is un-alerted, or an alert exists for an SLI that is not in the SLO surface).
- The `sli` column value matches the Section 1 `sli` slug exactly and also matches the `labels.slo` value on the corresponding YAML rule set — this is the three-way join key (Section 1 ↔ worksheet ↔ `labels.slo`).
- Cost SLIs leave `fast_burn_threshold` as `—` per chapter 04 (no fast-burn rule is authored), and keep the `medium_burn_threshold` and `slow_burn_threshold` columns populated. Both cost rules carry `labels.severity: ticket`.
- The rendered numbers are the right-hand-side of the `>` in each `expr` long- and short-window check — paste them into the YAML, do not re-derive them inline.

The two illustrative rows above show the math *shape*; replace with your workload's targets from exercises 01–04. If any target in Section 1 is not expressible as a single decimal (e.g., a p-level SLI where the target is "p95 ≤ 1000 ms"), the worksheet row for that SLI uses the ratio-based proxy from chapter 02 §4 (`SLI value = good_events / valid_events`) — the `target` column holds the ratio, not the latency bound. Mark the proxy transformation in the row so a reviewer can trace it back to Section 1.

### Reference YAML shape

Reproduced from chapter 06 §5; replace the SLI-specific terms with your workload's:

```yaml
- alert: <SLI-PascalCase><BurnRatePascalCase>
  expr: |
    (
      sum(rate(<sli>_bad_total[<long_window>]))
      / sum(rate(<sli>_valid_total[<long_window>]))
    ) > (<multiplier> * (1 - <target>))
    and
    (
      sum(rate(<sli>_bad_total[<short_window>]))
      / sum(rate(<sli>_valid_total[<short_window>]))
    ) > (<multiplier> * (1 - <target>))
  labels:
    severity: page | ticket
    slo: <slo-slug-from-section-1>
    surface: <product-surface>
    runbook: runbooks/<sli>-burn.md
    co_owner: ai-eval-engineer     # quality SLIs only
  annotations:
    summary: "<sli> <burn-rate> — <budget-fraction> of 28d budget in <long_window>"
```

The two-window `and` is the guard — both operands must evaluate true for the rule to fire. Removing the `and` produces single-window alerts, which chapter 06 §5 and the [SRE Workbook](https://sre.google/workbook/alerting-on-slos/) explicitly warn against.

The YAML does not have to be deployable against your real cluster; it has to be *readable and correct* for the SLI targets you set in exercises 01–04. A reviewer should be able to drop the rule into a Prometheus config and it should parse.

At minimum, produce rules for five SLIs covering at least three dimensions (e.g., TTFT-cache-miss, hallucination, partial-success, cost-per-1M-output-tokens, structured-output-conformance). If you want to cover the full stack, do so.

## Requirements

- **Policy document has all eight sections.** No TBD, no placeholder.
- **Section 1 table uses the five column slugs given** (`sli`, `dimension`, `target`, `window`, `burn_alert_severity`).
- **Freeze-targeting map addresses every SLI** in the stack, including cost (`does-not-freeze`). The `change_types_frozen_on_burn` entries draw from the 13-slug controlled vocabulary in Section 2.
- **Allocation rule names one of the three phase templates** (steady-state / early-stage rollout / reliability pressure) or documents a per-team deviation with reason.
- **Burn-band table uses the four fixed bands** (`band-1` through `band-4`) with the exact thresholds given. Each row names specific numbers (canary cadence, deploy count, authority) — no handwaves.
- **Correlated-burn rule fills all six parse-contract fields** in Section 5 (`correlation_window_hours`, `correlation_threshold`, `ic_rotation`, `ic_paging_order`, `eval_peer_coinvestigation_hook`, `handoff_runbook_url`). The `ic_rotation` value must match the IC rotation referenced in `mod-102` exercise-03 Section 2.
- **Eval-peer coordination rule reproduces both numbered sub-rules** using the slug headings (`gate-passing-release-can-be-rolled-back-by-on-call`, `gate-failing-release-cannot-ship-by-spending-budget`). Rule 1 fills all four fields (`rollback_mechanism`, `on_call_authority`, `artifact_set_filed_back`, `peer_channel`). Rule 2 fills all three fields (`exception_path_reference`, `permitted_scenarios`, `ineligible_scenarios`) and the `permitted_scenarios` set is a subset of Section 7 `trigger`. If no peer exists, `peer_channel = peer-not-stood-up` and an exception entry is raised under Section 7.
- **Exception process names all five elements** (`who_grants`, `duration`, `trigger`, `logged_in`, `reviewed_at`), and each element draws its value from the Section 7 controlled vocabulary: `who_grants` and `logged_in` are pair-locked (`incident-commander-in-incident` ↔ `incident-channel`; `sre-lead-planned` ↔ `slo-review-log`); `trigger` is a subset of the three-slug `trigger` vocabulary; `reviewed_at` outcomes are drawn from the `review_outcome` vocabulary.
- **Review cadence table fills all three cadences** (`monthly-slo-review`, `quarterly-allocation-refresh`, `annual-policy-audit`) across the five parse-contract columns (`scope`, `required_attendees`, `required_inputs`, `required_outputs`, plus frequency). Attendees are drawn from the six-slug controlled vocabulary in Section 8, including the `business-sponsor-for-surface`.
- **Threshold-computation worksheet is filled for every Section 1 SLI** before any YAML is written. One worksheet row per Section 1 SLI (bijection); each row carries the arithmetic (`14.4 × (1 − target)`, `6 × (1 − target)`, `1 × (1 − target)`) and the rendered threshold. Cost SLIs leave `fast_burn_threshold` as `—`.
- **Alert YAML parses** (even if not deployed). Each rule mirrors the reference shape at the end of Part B — the two-window guard pattern is explicit (`and` between the long- and short-window burn-rate checks). Thresholds are *pasted from the worksheet row for that SLI*, not re-derived inline.
- **Every alert carries all required Part B fields** — `alert`, `expr`, `labels.severity`, `labels.slo`, `labels.surface`, `labels.runbook`, `annotations.summary`. `labels.co_owner` is present for all quality SLIs.
- **The `labels.slo` value on each alert matches the Section 1 `sli` slug exactly** — this is the join key a reviewer uses to walk from alert back to SLO definition. A mismatch is a parse error.
- **Three-minute decision ladder visible.** A new primary on-call reading the policy for the first time should resolve action for the five-step ladder (SLI → band → correlation? → dimension → permitted actions) within three minutes.

## Starter guidance

- Chapter 05 section 8 walks a worked example end-to-end. Use it as the shape; do not copy the numbers.
- The hardest section to write is section 5 (correlated-burn). Spend extra time there. The correlation-window number is a design decision — too tight (30 minutes) and you miss slow-correlated incidents; too loose (8 hours) and you treat unrelated incidents as correlated. Justify your choice.
- For the allocation rule, be realistic. A team shipping its first SLO stack is probably not in equilibrium; the first quarter's split may be 20 / 20 / 60 (heavy reliability investment) until the stack is stable. Note that you expect to re-set in the second quarter review.
- For the exception process, look at how your organization handles emergency-change authority outside the SRE team. Rhyme with that; a standalone escape valve that nobody has seen before will not survive its first use.
- Burn-rate alert thresholds are the most common bug in operable policies. Compute them fresh per SLO. A fast-burn threshold of `14.4 × (1 - 0.999) = 0.0144` on a 99.9% SLO becomes `14.4 × (1 - 0.97) = 0.432` on a 97% SLO — a 30× difference. Copy-pasting one threshold across the stack is the fastest way to a broken alerting system.
- For the alert YAML, model on the chapter 06 section 5 example. The two-window guard pattern (`and` between the long and short window) is non-negotiable; single-window burn-rate alerts are noisy.

## Acceptance criteria

- Markdown file is self-contained and ≤ 2500 words.
- Part A has all eight sections populated, each using the parse-contract column slugs / sub-headings given above.
- Part B has three alert rules per SLI for at least five SLIs (cost SLIs omit `fast-burn`).
- Threshold-computation worksheet precedes the YAML in Part B, with one row per Section 1 SLI, arithmetic shown, and rendered thresholds.
- Every alert rule has a threshold value computed against its specific SLO (not a generic number) using the `14.4` / `6` / `1` multipliers from Part B. Each `expr` threshold matches the worksheet row for that SLI and multiplier exactly.
- Every alert rule mirrors the reference shape — the two-window `and` guard is syntactically present in the `expr` field.
- Every alert rule carries the `severity` / `slo` / `surface` / `runbook` / `annotations.summary` fields, plus `co_owner` for quality SLIs. Every `labels.slo` value matches a row in the Section 1 table and a row in the worksheet (the three-way join key).
- A primary on-call can resolve a hypothetical burn (pick any SLI, any band) in three minutes against the policy without asking.
- Correlated-burn rule fills all six parse-contract fields from Section 5, including the `ic_paging_order = ic-paged-before-single-slo-response` value.
- Eval-peer coordination rule uses the two slug sub-headings (`gate-passing-release-can-be-rolled-back-by-on-call`, `gate-failing-release-cannot-ship-by-spending-budget`) and fills every field in both parse contracts. `permitted_scenarios` under Rule 2 is a subset of Section 7 `trigger`.
- Cost SLIs appear in the freeze map as explicit `does-not-freeze` entries with the chapter 04 §5 negotiation path named, not omitted.
- Exception process addresses all five fixed elements (`who_grants`, `duration`, `trigger`, `logged_in`, `reviewed_at`). Every element value is drawn from the Section 7 controlled vocabularies; `who_grants`/`logged_in` pairings honor the pair-lock (`incident-commander-in-incident` ↔ `incident-channel`, `sre-lead-planned` ↔ `slo-review-log`); Section 6 Rule 2 `permitted_scenarios` is a subset of the three-slug Section 7 `trigger` vocabulary.
- Review-cadence table has all three cadence rows (`monthly-slo-review` / `quarterly-allocation-refresh` / `annual-policy-audit`) populated across the parse-contract columns. The `business-sponsor-for-surface` slot is present in every cadence's `required_attendees` cell.

## Stretch goals

- **Policy-as-code manifest.** Encode the burn-band table from section 4 as a machine-readable YAML or JSON manifest your deploy tooling could consume to auto-gate rollouts at specific bands. Chapter 05 did not require this; the exercise rewards it.
- **Policy walk-through with three hypothetical incidents.** Append a short appendix: resolve three scenarios under the policy — a cost-only burn, a correlated latency+quality burn traced to a provider, and a hallucination-only burn traced to a prompt regression. Each scenario should resolve to a clear action within the three-minute ladder.
- **Peer review simulation.** Have the policy reviewed by someone who does not share your mental model — a product engineer, a classical SRE, the eval peer — and capture one surprising objection in the appendix with your revision.
- **Policy legibility test.** Time how long it takes a reader to find the response to "hallucination rate burning at 40% budget, no other SLIs burning." If longer than three minutes, restructure. A tested policy is better than a comprehensive one.
