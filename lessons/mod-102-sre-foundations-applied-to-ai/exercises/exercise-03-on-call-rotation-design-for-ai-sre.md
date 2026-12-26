# Exercise 03 — On-Call Rotation Design for an AI SRE Team

**Estimated effort:** 2 hours · **Output:** one Markdown file (~1500 words) + a hand-off template

## Objective

Design the on-call rotation that enforces the error-budget policy from exercise 02. The output is two artifacts:

1. A **rotation-design document** — shape, roles, escalation ladder, on-call-health metric plan, paging policy — for the team you have been carrying through this module.
2. A **hand-off checklist template** your team will use at every rotation hand-off.

Both artifacts should be operable by a team member reading them cold.

## Prerequisites

- Chapter 03 of this module.
- Exercises 01 and 02 (same workload + same policy).

## Problem statement

You have the SLI stack (exercise 01) and the policy that governs budget spend (exercise 02). You have not yet designed the rotation that executes the policy in real time. This exercise produces that design.

Work against a concrete team size — pick one of the three canonical cases:

- **Case A — small team (4–6 engineers).** Single-region default.
- **Case B — medium team (7–12 engineers).** Single-region with mature pager discipline, or early FTS if overnight volume justifies.
- **Case C — large team (≥ 13 engineers).** FTS-eligible across two or three regions.

Pick the case that matches your workload; if your workload is small (which it probably is), do not fight the math and pick Case A.

## Requirements

### Artifact 1 — Rotation-design document

#### Section 1 — Shape

Name your team size + region strategy. Justify in two sentences against chapter 03 §1. The section slugs below are the parse contract — reproduce them as sub-headings so a reviewer can locate each fact without reading prose:

| Slug | Content |
|---|---|
| `case` | One of `case-a` (4–6 engineers, single-region) / `case-b` (7–12 engineers, single-region or early FTS) / `case-c` (≥ 13 engineers, FTS-eligible). |
| `headcount` | Integer engineer count available for the rotation, excluding managers and SMEs not in the pager fan-out. |
| `region_strategy` | One of `single-region` / `fts-two-region` / `fts-three-region`. The three canonical FTS region triples named in chapter 03 §1 are `americas,emea,apac`; name yours if you deviate. |
| `overnight_cap_mechanism` | Required when `region_strategy = single-region`. Names how you cap overnight pages below the SRE Book's "≤ 2 interrupts per overnight shift" threshold ([SRE Book Ch. 11 — Being On-Call](https://sre.google/sre-book/being-on-call/)). Examples: auto-remediation surface list, change-window freeze, provider-status silencing. |
| `handoff_cadence_hours` | Required when `region_strategy` is FTS. The 8–12 hour window from chapter 03 §1; name your value and the reason for the choice. |
| `pager_tuning_precondition` | Required for *any* FTS proposal. One of `tuned` (business-hours actionable-rate ≥ 70% and ≤ 2 actionable pages per 24h sustained four weeks) / `not-tuned` (→ do not split; stay single-region and tune first). This encodes the chapter's "did you tune the pager before splitting?" anti-pattern test. |

A `case-a` plus `region_strategy = fts-two-region` combination is a parse error — flag it and revert to single-region. The chapter's "common anti-pattern" ("splitting into FTS before page volume is tuned") is what this field blocks.

#### Section 2 — Three roles

Per chapter 03 §2, write one sub-section per role — `primary`, `secondary`, `incident-commander` — in that exact order. Each sub-section is a half-paragraph job description your rotation member will read on their first shift, followed by a four-field parse contract so a reviewer can diff numeric SLAs without reading prose:

| Field | Applies to | Chapter default | Notes |
|---|---|---|---|
| `mtta_business_hours_minutes` | primary | `5` | Reproduce or state per-team deviation with reason. |
| `mtta_overnight_minutes` | primary | `15` | Reproduce or state per-team deviation with reason. |
| `incident_declaration_threshold_minutes` | primary | `30` | "Declare incident if the page is not resolved within this window of triage" (chapter 03 §2). |
| `fanout_window_minutes` | secondary | `10` | Pager fan-out from primary to secondary if unacknowledged. |
| `secondary_shadow_function` | secondary | `rolling-incident-shadow` | Reproduce or state alternative (e.g., `adjacent-oncall-rollup`). |
| `shift_length_hours` | primary, secondary | `12` for single-region business-hours; `8` for single-region overnight; the FTS `handoff_cadence_hours` from Section 1 for FTS primaries | Shift length anchors the `page-volume` and `sleep-disruption` targets in Section 4 — a "≤ 2 interrupts per overnight shift" target is meaningless without naming the shift length. Per [SRE Book Ch. 11 — Being On-Call](https://sre.google/sre-book/being-on-call/), a sustained continuous on-call shift > 24h is a shape defect regardless of page volume; reject values > 24. |
| `ic_rotation_scope` | incident-commander | `shared-across-sre-and-adjacent-senior` | One of `dedicated-sre` / `shared-across-sre-and-adjacent-senior` / `shared-cross-org`. |
| `ic_paging_trigger` | incident-commander | `on-declared-incident` | Names the condition that pages the IC — not every page escalates. |
| `ic_authority_on_budget_spend` | incident-commander | `arbiter-of-three-way-canary-feature-refactor-split` | References the three-way spend decision from exercise 02; the IC is the arbiter when the budget bands collide with in-flight change traffic. |

Each role's half-paragraph description must weave in that role's fields — a role whose description does not cite its own numeric SLA is incomplete. The IC sub-section must name the exception-grant authority from exercise 02 §7 (the IC is the grantor during an in-incident exception); if your exercise 02 output assigned that authority elsewhere, document the deviation here.

#### Section 3 — Escalation ladder (model-aware)

A table with eight rows, one per symptom class from chapter 03 §5. The column slugs are the parse contract — a downstream review tool diffs the rows against the eight-symptom / seven-peer-SME contracts below:

| Column | Content |
|---|---|
| `symptom` | One of the eight slugs from the parse contract below. |
| `sre_side_triage_steps` | The reversible first-pass steps the primary runs before escalation — ≤ three bullet-length steps per row. |
| `escalation_trigger` | The explicit condition that escalates (chapter 03 §2 default: "unresolved 30 min after triage" for incident declaration; name the per-symptom condition — e.g., "XID 79 confirmed on ≥ 2 pods in the pool" for `gpu-fault`). |
| `peer_sme` | Exactly one slug from the seven-slug controlled vocabulary below. |
| `page_channel` | The specific channel / rotation handle (e.g., `PagerDuty rotation inference-engine-sme`, `Slack #ai-infra-engine-oncall`). `TBD-<peer>` is an acceptable placeholder with a follow-up note; "the inference-engine peer" is not. |

The eight symptom classes to cover (reproduced from chapter 03 §5 as the parse contract — the table must contain one row per symptom):

```
1. classical-infra           (CPU / memory / network / scheduler / 5xx)
2. gpu-fault                 (XID, DCGM alarm)
3. serving-engine-misbehave  (vLLM OOM, SGLang scheduler thrash, TRT-LLM engine crash)
4. kernel-regression         (new engine release with slow FlashAttention path)
5. quality-regression        (hallucination spike, judge-pass-rate burn)
6. model-artifact-handoff    (promotion from training to serving)
7. provider-degradation      (vendor outage or degraded mode)
8. guardrail-misbehave       (PII filter / policy engine misclassification)
```

The peer-SME column draws from this controlled vocabulary (reproduced from chapter 03 §5 and the `mod-101` deferral map — pick exactly one per row):

```
- platform-sre              (cloud / scheduler / network infra)
- ai-infra-performance      (GPU faults, kernel regressions)
- ai-infra-inference-engineer (serving-engine knob fluency)
- ai-eval-engineer          (quality-signal methodology)
- ai-infra-ml-platform      (artifact promotion, registry handoff)
- ai-infra-security         (guardrails, PII, policy)
- vendor-support            (provider-side degradation)
```

Fill in the actual names / channels / rotations for your team — "Slack `#ai-infra-engine-oncall`" or "PagerDuty rotation `inference-engine-sme`," not "the inference-engine peer." If you do not know the real channel, use a placeholder `TBD-<peer>` and note it as a follow-up to resolve.

##### Per-peer-SME runbook paragraphs

Chapter 03 §5 pairs the table above with a one-paragraph runbook per peer SME — not one per symptom row, but one per *unique* `peer_sme` slug referenced across the eight rows (duplicates collapse). Write that block here. Each paragraph is introduced by its `peer_sme` slug as a `######` heading so a reviewer can walk the parse contract top-to-bottom, and each paragraph fills the four fields below in the exact order and with the exact field slugs — a paragraph that omits a field or renames a slug is a parse error:

| Field | Content |
|---|---|
| `how_to_page` | The exact invocation the primary uses. Reproduce the value from this peer's rows in the Section 3 `page_channel` column — the two sections join on this field, so a conflict between the paragraph's `how_to_page` and any Section 3 row's `page_channel` for the same `peer_sme` slug is a parse error. |
| `what_to_send` | The minimum context the peer needs to pick up the diagnosis on their rotation. The four-element payload is the parse contract (chapter 03 §5): `incident_id`, `affected_slo` (slug from exercise 01), `hypothesized_failure_class` (one of the eight symptom slugs from Section 3), and `what_you_have_already_tried` (a one-sentence summary of the `sre_side_triage_steps` already run). Named as the parse contract so the primary at 03:00 is not inventing the hand-off payload under load. |
| `expected_response_window` | The peer rotation's own MTTA on their pager (not your primary's MTTA). Reproduce the peer's published value or state the per-team deviation with reason; `TBD-<peer>` is acceptable with a follow-up note; "ASAP" is not. If the peer is `vendor-support`, name the vendor's published acknowledgement SLA from the support contract tier you hold, or `TBD-<vendor>` if that contract is still being negotiated. |
| `what_they_will_ask_for` | The telemetry / logs / repro the peer will request before they can pick up the diagnosis — pre-collected by the primary so the hand-off is clean (chapter 03 §5). Be specific per peer: for `ai-infra-inference-engineer`, a `GET /metrics` scrape from the affected engine pod plus the engine's startup args; for `ai-infra-performance`, `nvidia-smi` output plus the DCGM / GPU-Operator event stream for the affected node; for `ai-eval-engineer`, the judge-model identifier, the prompt-template version in flight, and the last 100 scored samples; for `ai-infra-security`, the guardrail-engine version and a representative misclassified prompt/response pair; for `ai-infra-ml-platform`, the artifact ID, the promotion-pipeline run ID, and the model registry entry. "The usual logs" is not acceptable — this field is what the peer reads first, so naming it imprecisely defeats the point of pre-collection. |

Rules for the per-peer runbook block:

- One paragraph per *unique* `peer_sme` slug in Section 3. If two symptom rows route to `ai-infra-performance`, the peer gets one runbook paragraph — not two. In practice this produces three to seven paragraphs depending on how many of the seven-slug peer vocabulary your Section 3 rows reference.
- Every unique `peer_sme` slug referenced in Section 3 has a matching paragraph here; a referenced slug with no paragraph is a parse error. A paragraph for a slug that no Section 3 row references is scope creep — delete the paragraph, or revisit Section 3 to confirm the slug belongs on the route.
- The four fields render as `field_slug: value` lines inside the paragraph (or a four-row mini-table under the heading) so a reviewer can diff numeric SLAs and context-payload fields without reading prose. A paragraph that buries the fields in continuous prose is a parse error — the review tool joins on the field slugs.

#### Section 4 — On-call-health metrics

A dashboard spec table with one row per metric from chapter 03 §4. The column slugs are the parse contract so the review-cadence ritual (exercise 02 §6) can locate each metric by name:

| Column | Content |
|---|---|
| `metric` | Exactly one of the four slugs in the parse contract below. |
| `source` | The system or survey that emits the number. Draw from the controlled vocabulary: `pagerduty-analytics`, `opsgenie-reports`, `grafana-oncall`, `google-form-shift-survey`, `pagerduty-postmortem-dropdown`, `ticket-closure-dropdown`. Pre-existing systems are preferred over new surveys; a self-report form that nobody fills in is worse than a coarser auto-collected number. |
| `target` | Numeric or band. Reproduce the chapter default or state the per-team deviation with reason. |
| `review_trigger` | The condition that escalates to a pager-tuning or shape-review action. Must name the window length (e.g., "two consecutive weeks"). |
| `owner` | The accountable role, not a rotation. Draw from: `sre-engineering-manager`, `sre-tech-lead`, `sre-slo-review-chair`. Per the chapter, the metrics owner is not the rotation member being measured. |

The four metrics to cover (parse contract — one row per metric, exact slugs):

```
- page-volume        (pages/week, stratified business-hours vs overnight, and by alert source)
- actionable-rate    (fraction of pages that produced a meaningful response)
- sleep-disruption   (overnight pages per week per rotation member, with post-shift self-report)
- cognitive-load     (post-shift 1-5 exhaustion self-report)
```

The chapter's default targets and review triggers (reproduce or document your deviation):

| Metric | Default target | Default review trigger |
|---|---|---|
| `page-volume` | ≤ 2 interrupts per shift | Any shift with > 2 interrupts sustained over two weeks |
| `actionable-rate` | ≥ 70% actionable | < 50% actionable over a 4-week window → pager-tuning sprint |
| `sleep-disruption` | ≤ 2 overnight pages / week / primary | > 2 for two consecutive weeks → overnight-page audit |
| `cognitive-load` | Modal response 1–3 | Pattern of 4s and 5s over two consecutive shifts → reshape |

For each row, name the `source` (which system or survey emits the number — PagerDuty, Opsgenie, a Google Form) and the `owner` (usually the SRE team's engineering manager, not the on-call rotation itself).

#### Section 5 — Paging policy

Enumerate the five paging-policy rules from chapter 03 §6, specialized to your SLOs from exercise 01. Reproduce the rule list verbatim as sub-headings — the slugs are the parse contract so the policy is scannable at 03:00 and so a downstream reviewer can diff each rule independently:

1. **`burn-rate-alert-thresholds`** — the fast / medium / slow numbers, keyed to each SLO from exercise 01 and derived per the [SRE Workbook, Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) "Multiwindow, Multi-Burn-Rate Alerts" table. The three-rule contract is fixed; reproduce the multipliers per SLO:

   | Rule | Long window | Short window | Burn-rate multiplier | Severity |
   |---|---|---|---|---|
   | `fast-burn` | 1h | 5m | `14.4 × (1 - target)` | `page` |
   | `medium-burn` | 6h | 30m | `6 × (1 - target)` | `page` |
   | `slow-burn` | 3d | 6h | `1 × (1 - target)` | `ticket` |

   Cost SLIs omit `fast-burn` (chapter 02 §4; the cost SLO is a negotiation signal, not a halt signal). Quality SLIs *must* use the two-window guard — single-window burn-rate alerts on constructed judge signals produce the actionable-rate collapse chapter 03 §4 warns against.

2. **`multi-window-silencing`** — the second-window requirement for each alert: the fast-burn rule fires only when *both* the 1h and 5m windows breach the multiplier; the medium-burn rule fires only when *both* the 6h and 30m windows breach. No single-window page is allowed to reach the primary. The three fields below are the parse contract so a reviewer can diff the implementation independently of the burn-rate numbers in Rule 1:

   | Field | Default | Notes |
   |---|---|---|
   | `implementation_mechanism` | `prom-and-composition` | One of `prom-and-composition` (an `and` binary operator between two recording-rule series — see [Prometheus querying operators](https://prometheus.io/docs/prometheus/latest/querying/operators/)) / `alertmanager-inhibit-rule` (two Alertmanager alerts composed via `inhibit_rules` so the long-window alert suppresses the short-window alert's single-window state — see [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/#inhibit_rule)) / `paging-platform-native-two-window` (an alert rule in the paging platform that encodes the two-window check natively) / `recording-rule-with-multiwindow-expression` (a single recording rule that encodes both windows inline, per the [SRE Workbook, Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) "Multiwindow, Multi-Burn-Rate Alerts" example). Values outside this four-slug set are a parse error. |
   | `single_window_firing_policy` | `rejected-at-ingress` | One of `rejected-at-ingress` (the paging layer drops a single-window firing event before it reaches the primary) / `routed-to-ticket` (single-window events demote to a ticket queue reviewed next business day; acceptable for `slow-burn` severity only) / `logged-not-paged` (retained for retroactive alert-tuning review but never pages). A `rejected-at-ingress` policy paired with a `logged-not-paged` audit trail is the chapter default — the point is the primary never sees a single-window page. |
   | `recording_rule_window_names` | — | Name the Prometheus recording-rule series for each window (e.g., `job:slo_error:ratio_rate1h`, `job:slo_error:ratio_rate5m`, `job:slo_error:ratio_rate6h`, `job:slo_error:ratio_rate30m`) so Rule 3's correlation layer and Section 4's `actionable-rate` review can join on the same series names. A placeholder `TBD-<window>` is acceptable with a follow-up note; "the 5-minute series" is not. |

3. **`correlated-signal-silencing`** — the implementation of the exercise-02 reconciliation rule inside the paging layer. The four fields below are the parse contract — fill each:

   | Field | Default | Notes |
   |---|---|---|
   | `correlation_window_hours` | `2` | The chapter default; name yours if you deviate (1h = tighter, 4h = wider). |
   | `suppression_rule` | `silence-dependent-fire-primary-as-incident` | Which alert is silenced and which fires as the incident. Name the dependency direction (e.g., "if availability SLI and quality SLI burn within window, silence quality-burn page and fire availability-burn as the incident, because quality is downstream of availability"). |
   | `arbiter_role` | `incident-commander` | The role that decides correlated-vs-independent. Must match the `ic_rotation_scope` field from Section 2. |
   | `handoff_runbook_url` | — | Placeholder path acceptable (e.g., `runbooks/correlated-burn-triage.md`); the point is the arbiter is never asked without one. |

4. **`provider-status-ingestion`** — which provider status pages are ingested, through what channel. Name each provider from the controlled vocabulary below (one row per provider actually on your workload's critical path — do not list providers you do not depend on):

   ```
   - openai                (status.openai.com)
   - anthropic             (status.anthropic.com)
   - google-genai          (status.cloud.google.com — Vertex / Gemini section)
   - aws                   (health.aws.amazon.com)
   - azure                 (status.azure.com)
   - azure-openai          (status.azure.com — Azure OpenAI Service section)
   - self-hosted-fleet     (internal status board; use when you serve from your own fleet only)
   ```

   Per provider, name the integration path — one of `status-page-webhook-to-paging-stack`, `rss-feed-to-correlation-engine`, `scraped-feed-to-correlation-engine`, or `manual-slack-rebroadcast` (the last is a gap, not a solution; flag it).

5. **`change-window-routing`** — how a declared deploy / model-promotion / prompt change window disables or re-routes the alerts on the burning surface for its duration. The three fields below are the parse contract:

   | Field | Content |
   |---|---|
   | `declaration_mechanism` | One of `deploy-tag`, `pr-label`, `manual-on-call-command`, `change-management-api-call`. |
   | `default_window_length_minutes` | The default duration (chapter does not fix a number; name yours and justify). |
   | `routing_target` | One of `deployer-oncall` (the deploy owner takes the alert; the primary is the escalation), `silenced-with-timeout` (alert is suppressed for the window but auto-restored), `continues-to-primary-with-deploy-context` (no re-route; the alert annotation carries the deploy ID). The chapter default per §6 is `deployer-oncall`. |

Each rule is one short paragraph beyond the parse-contract table; the primary on-call must be able to scan the whole policy in under three minutes.

### Artifact 2 — Hand-off checklist template

A six-section Markdown template matching chapter 03 section 3, ready to be copy-pasted by the outgoing on-call into a durable channel. The six sections (parse contract — exact order, exact slugs as the section anchors):

```
1. open-incidents
2. open-pages
3. known-bad-state
4. in-flight-changes
5. slo-budget-state
6. recent-post-incident-actions
```

Each section has a short prompt (one or two lines of italic guidance) naming the fields the outgoing on-call fills in. The per-section field schemas are the parse contract — a downstream hand-off tracker (and the stretch-goal simulation drill) reads these fields:

| Section | Required field slugs | Field notes |
|---|---|---|
| `open-incidents` | `incident_id`, `current_state`, `next_action`, `next_action_owner`, `expected_resolution_time` | `current_state` draws from the vocabulary `investigating` / `mitigating` / `monitoring` / `awaiting-vendor` — the four states most teams see in practice. `expected_resolution_time` is an ISO-8601 timestamp or the explicit `unknown`. |
| `open-pages` | `alert_name`, `firing_since`, `resolved_but_not_root_caused`, `notes` | `firing_since` is ISO-8601; `resolved_but_not_root_caused` is a boolean. A page that has been firing > 24h without an incident declaration is a hand-off smell — flag it in `notes`. |
| `known-bad-state` | `component`, `nature`, `intentional_or_awaiting_fix`, `expected_normalization_time` | `intentional_or_awaiting_fix` is one of `intentional` / `awaiting-fix`. Required; a known-bad state without this field produces the "incoming on-call pages on expected noise" failure mode chapter 03 §3 warns about. |
| `in-flight-changes` | `change_id`, `type`, `owner`, `window` | `type` draws from `deploy` / `model-promotion` / `prompt-template` / `provider-route` / `capacity-reshape` / `config-flag-flip`. `window` is an ISO-8601 interval. |
| `slo-budget-state` | `slo`, `budget_remaining_pct`, `current_band` | One row per SLO at `< 50%` budget remaining. `current_band` references the exercise-02 band slugs (reproduce whichever slug set you used — `band-1` through `band-4` if you followed the mod-103 convention, or your own named bands). SLOs above 50% are omitted to keep the hand-off scannable. |
| `recent-post-incident-actions` | `fix_landed`, `affected_surface`, `confused_behavior_window` | `confused_behavior_window` is an ISO-8601 interval naming how long the fix could still produce surprising behaviour (cache rewarm, metric lag, etc.); the incoming on-call uses this to disambiguate fresh pages against the burning surface from residual noise. |

The template is a fillable form — placeholders in `<angle brackets>`, inline guidance in short italics, no example data baked in. Empty sections are written as the literal `_none_` (not deleted — deleted sections are indistinguishable from "outgoing on-call forgot"). Target a 3-minute fill time; a template that takes 15 minutes to complete will be skipped.

## Starter guidance

- Resist the urge to design FTS before you need it. Case A is the honest answer for most Year-One AI SRE teams, and the pager-tuning work is more valuable than the rotation-splitting work at that stage.
- The escalation ladder rows are a translation of mod-101's deferral map into on-call language. If you have the mod-101 exercise 01 output, lift the peer owners directly.
- The on-call-health metrics are not vanity metrics — they drive the policy decisions on toil-reduction sprints (chapter 01 section 3). Wire them into the same SLO-review ritual as the error-budget policy.
- The hand-off checklist is the shortest artifact but the most-read one. A template that takes 15 minutes to fill in will be skipped; a template that takes 3 minutes will be adopted. Err toward brevity.

## Acceptance criteria

- Markdown file is self-contained and ≤ 2000 words total across both artifacts.
- Section 1 (Shape) names all six parse-contract fields (`case`, `headcount`, `region_strategy`, `overnight_cap_mechanism` or `handoff_cadence_hours`, `pager_tuning_precondition`), and the `pager_tuning_precondition` value is `tuned` for every FTS proposal.
- Section 2 (Three roles) contains a half-paragraph job description per role in the order `primary` / `secondary` / `incident-commander`, and each sub-section cites its role-specific numeric fields from the parse-contract table. The `shift_length_hours` field is populated for primary and secondary with a value ≤ 24; values > 24 are rejected as shape defects. The IC sub-section names the exception-grant authority from exercise 02 §7 (or documents the deviation).
- Section 3 (Escalation ladder) has one row per symptom from the eight-class list, each row's `peer_sme` entry draws from the seven-slug controlled vocabulary, and each row's `page_channel` names a specific handle (or a `TBD-<peer>` placeholder with a follow-up note — "the inference-engine peer" is not acceptable). The per-peer-SME runbook block follows the table with one paragraph per *unique* `peer_sme` slug referenced in Section 3 (duplicates collapse); every unique slug has a matching paragraph and every paragraph corresponds to at least one row's slug (bijection on the set of unique `peer_sme` values, not on the eight rows). Each paragraph renders the four fields in order with the exact slugs `how_to_page`, `what_to_send`, `expected_response_window`, `what_they_will_ask_for`; the `how_to_page` value matches the Section 3 `page_channel` column for every row that routes to that peer; `what_to_send` names the four-element payload `incident_id` / `affected_slo` / `hypothesized_failure_class` / `what_you_have_already_tried`; `what_they_will_ask_for` is peer-specific (not "the usual logs"). A paragraph that omits a field, renames a slug, or conflicts with Section 3 on `page_channel` is a parse error.
- Section 4 (On-call-health) reproduces the four metrics (`page-volume`, `actionable-rate`, `sleep-disruption`, `cognitive-load`) in exact slug form, with each row's `source` drawn from the controlled vocabulary and each row's `owner` naming an accountable role (not a rotation).
- Section 5 (Paging policy) enumerates all five rules from chapter 03 §6 in the exact slug form (`burn-rate-alert-thresholds`, `multi-window-silencing`, `correlated-signal-silencing`, `provider-status-ingestion`, `change-window-routing`). The `burn-rate-alert-thresholds` table is populated with per-SLO multipliers; the `multi-window-silencing` section fills all three fields (`implementation_mechanism` from its four-slug vocabulary, `single_window_firing_policy` from its three-slug vocabulary, `recording_rule_window_names`); the `correlated-signal-silencing` section fills all four fields (`correlation_window_hours`, `suppression_rule`, `arbiter_role`, `handoff_runbook_url`) and names the IC role matching Section 2's `ic_rotation_scope`; the `provider-status-ingestion` list draws from the seven-slug provider vocabulary; the `change-window-routing` section names a `declaration_mechanism` from its four-slug vocabulary.
- Artifact 2 (Hand-off checklist) contains the six sections from the parse contract in exact order and slugs (`open-incidents`, `open-pages`, `known-bad-state`, `in-flight-changes`, `slo-budget-state`, `recent-post-incident-actions`), with each section's placeholder fields present using the field slugs from the schema table. Empty sections are the literal `_none_`, not deleted.
- A new team member can read both artifacts in 15 minutes and understand how the rotation works.

## Stretch goals

- **Pager-tuning retrospective template.** Author the retrospective format your team will run when actionable-rate drops below 50%. Cite one historical example (real or hypothetical) of what the output of that retrospective looks like.
- **Compensation / sustainability section.** Add a short appendix on shift compensation, overnight-page caps, and PTO / shift-swap policy. This is the part of the rotation most likely to be omitted from the technical design and most likely to determine whether the rotation is sustainable at two years.
- **Cross-team hand-off.** If your team shares incidents with product teams (which it will), author the one-paragraph protocol for *product* ↔ *SRE* hand-off during a cross-team incident.
- **Simulation drill.** Walk two incidents from exercise 02's hypothetical-scenario appendix (if you did the stretch there) through the rotation design. Who pages whom, what does the hand-off look like at shift change if the incident is still open? Any gaps revealed should be closed by revising the design.
