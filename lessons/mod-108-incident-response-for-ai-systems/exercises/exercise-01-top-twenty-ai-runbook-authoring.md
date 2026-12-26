# Exercise 01 — Top-Twenty AI Runbook Authoring

**Estimated effort:** 4 hours · **Output:** a runbook library with at least five fully-authored runbooks, plus a one-page cover note

## Objective

Produce a usable, environment-grounded fragment of the top-twenty AI-specific runbook library described in chapter 01. The deliverable is not twenty full runbooks — that would be a quarter of operational engineering compressed into an afternoon — but **five runbooks in production-ready detail**, chosen to cover three of the runbook library's three categories (serving-path, quality-path, infrastructure-path). Each runbook follows the seven-section shape (header, detection signals, confirm checklist, mitigation menu, handoff, user communication, fixture back-feed) and is specific to a product fleet real or realistic enough that the on-call could execute it at 3 AM without judgement calls.

A good deliverable is one the learner's would-be on-call peer can read without pre-explanation and be able to execute. A bad deliverable is a generic template filled with "TBD" or "the metric that would be relevant here." The exercise rewards specificity over coverage.

## Prerequisites

- Chapters 01 and 02 of this module (shape and command context for the runbooks).
- Access to (or plausible representation of) a model-backed service with observability signals. If you do not have a real service, use an illustrative RAG-chat product backed by a hosted model (OpenAI, Anthropic, or Vertex AI) with embedding and moderation routes.
- Familiarity with the SLI / SLO stack vocabulary from `mod-103` and the observability signals from `mod-104` so that the runbook's detection section references real metric names.

## Problem statement

Work in three parts.

### Part 1 — Pick the five runbooks

Choose five runbooks from the twenty described in chapter 01 §3, covering at least three of the categories named in chapter 01 §2 (serving-path, quality-path, infrastructure-path). The three categories are the fixed grouping from chapter 01 §2 — reproduced here so your selection can be checked against it:

| Category | Runbooks (chapter 01 §3) |
|---|---|
| `serving-path` | `rb-ttft-regression`, `rb-tpot-regression`, `rb-cache-hit-cliff`, `rb-preemption-spike`, `rb-structured-output-break`, `rb-streaming-stall` |
| `quality-path` | `rb-hallucination-rate-spike`, `rb-toxic-output-blast`, `rb-refusal-rate-spike`, `rb-tool-call-cascade`, `rb-embedding-drift`, `rb-judge-model-drift`, `rb-eval-set-poisoning`, `rb-retrieval-index-staleness` |
| `infrastructure-path` | `rb-provider-degraded-fallback`, `rb-gpu-driver-ecc-xid`, `rb-nccl-hang-straggler`, `rb-weight-corruption`, `rb-model-swap-rollback`, `rb-cost-blow-up` |

A balanced default set:

- Serving-path: `rb-ttft-regression` and `rb-cache-hit-cliff`.
- Quality-path: `rb-hallucination-rate-spike`.
- Infrastructure-path: `rb-provider-degraded-fallback` and `rb-gpu-driver-ecc-xid`.

Alternative sets are acceptable if they still cover the three categories. Justify the choice briefly in the cover note.

#### Selection manifest

Before authoring any runbook file, record the five-runbook choice in a `selection-manifest.md` (or an equivalent location in the learner's environment — a top block in the cover note is acceptable). The manifest is the parse contract that a reviewer joins against the category table above and against the five runbook filenames. The columns are fixed:

| rank | runbook_id | category | rationale |
|---|---|---|---|
| 1 | `rb-<slug>` (matches a cell in the category table above) | `serving-path` / `quality-path` / `infrastructure-path` | One-sentence why-this-runbook-matters-for-this-product (not "it's in the default set") |

Rules for the manifest:

- Exactly five rows. Fewer is a coverage failure; more is scope creep for a four-hour exercise.
- Each `runbook_id` value is drawn from the category table in this Part 1; no free-text runbook names.
- The `category` set across the five rows contains at least three distinct values drawn from `{serving-path, quality-path, infrastructure-path}` — bijection with the category requirement.
- The `rationale` is specific to the product named in the cover note (e.g., "our RAG chat surface shares a prompt-cache tier across every tenant, so a cache-hit cliff is a fleet-wide TTFT event, not a single-route one"). Generic rationales (e.g., "important runbook") are a parse error.
- The `runbook_id` values in the manifest match the filenames in `runbooks/` exactly — the slug is the join key the reviewer uses to walk from manifest → file → frontmatter `runbook_id` field.

### Part 2 — Author the runbooks

Each runbook is a Markdown file in a directory named `runbooks/` (or an equivalent location in the learner's environment). Each file begins with the YAML header from chapter 01 §4 (reproduced below as the parse contract) and includes all seven sections from chapter 01 §1, each introduced by a kebab-case `##` heading so a reviewer can walk the parse contract top-to-bottom. The section ordering and slugs are fixed:

| # | Section slug (`##` heading) | Required blocks | Chapter 01 reference |
|---|---|---|---|
| 1 | *frontmatter* | YAML block, ten fields | §1.1 + §4 |
| 2 | `detection-signals` | 2–5 signals, each with the four sub-fields (`name`, `shape`, `panel`, `expected_lag`) | §1.2 |
| 3 | `confirm-checklist` | 4–6 rows, each with the three sub-fields (`question`, `system`, `answer_space`) | §1.3 |
| 4 | `mitigation-menu` | 3–5 entries, each with the four tags (`blast_radius`, `reversibility`, `preconditions`, `time_to_effect`), ranked lowest-blast-radius-first | §1.4 |
| 5 | `handoff` | `handoff_payload` YAML block (eight keys) plus the two explicit severity-escalation lines (SEV-3 → SEV-2 and SEV-2 → SEV-1) | §1.5 |
| 6 | `user-communication` | One-paragraph status-page template with `<placeholder>` slugs, or the literal string `no-user-comms` with the reason slug (`internal-signal`, `legal-pr-owned-per-chapter-06`, `covered-by-related-runbook`) | §1.6 |
| 7 | `fixture-backfeed` | 1–3 candidates from the chapter 05 §1 six-class vocabulary, each on its own line with the surface it lands on | §1.7 |

Sections are not optional — a missing section is a parse error, not an omission. The multi-row sections (`detection-signals`, `confirm-checklist`, `mitigation-menu`) are authored as tables, not prose paragraphs; prose is not scannable at 03:00.

The frontmatter YAML template:

```yaml
---
runbook_id: rb-<slug>
title: <human-readable title>
symptom: <one-sentence symptom with the specific signal name>
severity_default: <SEV-1 | SEV-2 | SEV-3>
severity_ladder:
  sev2: <condition that escalates to SEV-2>
  sev1: <condition that escalates to SEV-1>
peer_owner: <peer-role-slug, not a person>
related_runbooks:
  - rb-<slug>
mod_105_class: <recognise-and-route class this maps to>
fixture_backfeed: [<alert | canary-prompt-set | eval-case | load-shape | chaos-experiment | runbook-amendment>, ...]
last_reviewed: <YYYY-MM-DD>
---
```

- **Header.** All fields above populated. `peer_owner` is a rotation slug, not a named human. `mod_105_class` is one of the recognise-and-route classes from `mod-105`.
  - `peer_owner` draws from the chapter 07 peer-role slug set (reproduced from chapter 01 §3 usage — pick one; compound owners go in the handoff section, not the header): `ai-infra-inference-engineer`, `ai-infra-performance`, `ai-infra-platform`, `ai-infra-pipeline`, `ai-infra-ml-platform`, `ai-eval-engineer`, `ai-risk-engineer`, `ai-engineering`, `finops`, `serving-gateway-owner`.
  - `related_runbooks` lists 1–5 entries, one slug per line. Each slug is drawn from the Part 1 category table — even if the learner did not author that runbook among the five, the slug must resolve to one of the twenty in chapter 01 §3 so a reviewer can walk the cross-reference back to a specification. An empty list is a parse error, and a free-text slug outside the twenty is a parse error — AI incidents rarely fire a single runbook (chapter 01 §3.3's cache-cliff / TTFT pairing is the canonical example), and the list is the on-call's cross-reference index at 03:00.
  - `mod_105_class` draws from the ten failure classes in `mod-105` chapter 01 §2: `silent-output-drift`, `hallucination-rate-spike`, `toxic-output-blast`, `refusal-rate-spike`, `prompt-cache-cliff`, `retrieval-freshness-regression`, `agent-tool-call-cascade`, `judge-model-drift`, `provider-degraded-mode`, `policy-safety-regression`. If the runbook class has no matching `mod-105` entry (the infrastructure-path hardware runbooks typically do not), set the value to `n/a` and name the grounding chapter in the body.
  - `fixture_backfeed` draws from the six-class vocabulary in chapter 05 §1: `alert`, `canary-prompt-set`, `eval-case`, `load-shape`, `chaos-experiment`, `runbook-amendment`. List 1–3 candidates; the specific entries land in the Fixture back-feed section.
  - `severity_ladder.sev2` and `severity_ladder.sev1` conditions draw from the trigger classes implicit in chapter 01 §3's example ladders. Each condition is one of the slugs below phrased in your workload's units (specific metric name, specific route tier) — not a free-text judgment like "if it gets worse":
    - `slo-burn-window-crosses` — the SLI's SLO-burn alert (chapter 06 of `mod-103`) fires at a tighter window. Example: "1-h burn-rate alert fires on an SLO-committed route" (chapter 01 §4 reference).
    - `scope-widens-beyond-cohort` — the symptom crosses from a single route / model / tenant to the fleet, to a shared surface, or to a top-tier revenue route (chapter 01 §3.1 and §3.3).
    - `safety-classifier-event-confirmed` — a safety-adjacent sample is confirmed real (not a classifier false positive). Chapter 01 §3.6 escalates on first-confirmed event, not aggregation.
    - `fallback-not-covering` — the primary mitigation fails and no redundancy absorbs the impact (chapter 01 §3.9).
    - `external-signal-arrives` — press, regulator, bug bounty, support-queue spike, or exec channel surfaces the incident ahead of internal detection (chapter 01 §3.6).
    - `correlated-runbook-fires` — a named related runbook (from the header's `related_runbooks` list) enters active state in the same window. Chapter 01 §3.3's cache-cliff / TTFT pairing is the canonical example. If this trigger slug appears in `severity_ladder.sev2` or `severity_ladder.sev1`, the workload-phrasing MUST cite at least one slug from the frontmatter's `related_runbooks` list verbatim (e.g., `correlated-runbook-fires: rb-cache-hit-cliff enters active state within the same 15-min window`). The cited slug is the join key between `related_runbooks` and the severity ladder — a `correlated-runbook-fires` escalation whose phrasing references no `related_runbooks` entry is a parse error.
- **Detection signals.** Specific metric or query names. Not "the time-to-first-token metric" — the exact name, dashboard panel, or PromQL / LogQL / DataDog / Honeycomb-shaped query. Each signal entry carries the four sub-fields from chapter 01 §1.2 as its parse contract:

  | Sub-field | Content |
  |---|---|
  | `name` | Exact metric / query identifier (e.g., `inference_ttft_seconds`, not "TTFT"). Mark `(proposed)` if not yet in the stack. |
  | `shape` | Threshold or anomaly shape — absolute value, relative to baseline, z-score, or EWMA burn. |
  | `panel` | Durable dashboard-panel link (named panel URL, not a Grafana ad-hoc URL). |
  | `expected_lag` | Expected delay between root cause and signal firing. |

- **Confirm checklist.** Four to six specific questions the on-call answers yes / no / unknown. Each row has the question, the system consulted, and the default answer space:

  | Sub-field | Content |
  |---|---|
  | `question` | Specific yes/no/unknown question (scope, correlation, baseline, upstream, downstream — the five from chapter 01 §1.3). |
  | `system` | The named system the on-call opens to answer it (dashboard, status page, deploy-event log, vendor ingestor, support queue). |
  | `answer_space` | `yes` / `no` / `unknown`. Free-form answers are not a checklist. |

- **Mitigation menu.** A ranked list of 3–5 mitigations. Each entry carries the four tags from chapter 01 §1.4:

  | Sub-field | Vocabulary |
  |---|---|
  | `blast_radius` | `user` (user-visible) · `dev` (dev / internal only) · `fleet` (fleet-wide). |
  | `reversibility` | `one-command` (single revert / breaker-close) · `coordinated-unwind` (requires peer handoff to reverse). |
  | `preconditions` | The signal or state that makes the mitigation safe (e.g., "prior version's eval score still green"). |
  | `time_to_effect` | Expected propagation time (e.g., `30 s` for a router breaker, `2–3 min` for pod restart, `10 min` for model-swap). |

  Rank by lowest-blast-radius-first, then one-command-first. Roll-back as the first entry is almost always wrong for AI incidents — see Starter guidance.

- **Handoff.** The specific rotation to page (by role, not by name), the structured payload shape to send them, and the explicit severity-escalation conditions. The payload shape is the chapter 01 §1.5 contract:

  ```yaml
  handoff_payload:
    incident_id: <IC-assigned ID>
    runbook_id: rb-<slug>
    symptom_window: <start_ts .. end_ts, UTC>
    scope: <routes / models / regions / cohorts affected>
    correlated_change: <deploy / config / vendor event in the window, or null>
    confirm_state: <summary of yes/no/unknown answers>
    mitigations_tried: [<mitigation_rank>, ...]
    next_decision: <the question the peer must answer>
  ```

  Severity-escalation conditions are explicit: name the metric / state transition that moves SEV-3 → SEV-2 or SEV-2 → SEV-1.

- **User communication.** A one-paragraph status-page template with named placeholders, or an explicit statement that this class does not require user-facing communication. For safety-adjacent runbooks (`rb-toxic-output-blast`, `rb-weight-corruption`), note that legal / PR owns the externally visible statement per chapter 01 §3.6 and chapter 06.
- **Fixture back-feed.** A one-line note gesturing to chapter 05's six-class decision tree with candidates specific to this runbook class. Name each candidate by its chapter 05 §1 class (`alert`, `canary-prompt-set`, `eval-case`, `load-shape`, `chaos-experiment`, `runbook-amendment`) and the surface it lands on.

#### Reference runbook skeleton

Every authored runbook substitutes into the skeleton below. If a section is missing from your file, or if its contents cannot be produced by filling in the slots here, the runbook does not conform to the parse contract. The skeleton is cross-referenced to the seven-section table at the top of Part 2.

**Frontmatter** — YAML block with all ten fields from the §4 template above.

**`## detection-signals`** — a table, one row per signal (2–5 total):

| signal | name | shape | panel | expected_lag |
|---|---|---|---|---|
| 1 | `<exact metric identifier, or (proposed)>` | absolute-threshold / relative-to-baseline / z-score / EWMA-burn | `<named dashboard panel URL>` | `<expected delay, e.g., 30 s, 2 min, 15 min>` |

**`## confirm-checklist`** — a table, one row per question (4–6 total), covering at minimum the five dimensions from chapter 01 §1.3 (`scope`, `correlation`, `baseline`, `upstream`, `downstream`):

| # | question | system | answer_space |
|---|---|---|---|
| 1 | `<scope question>` | `<named system>` | yes / no / unknown |

**`## mitigation-menu`** — a table, one row per mitigation (3–5 total), ranked lowest-blast-radius-first:

| rank | mitigation | blast_radius | reversibility | preconditions | time_to_effect |
|---|---|---|---|---|---|
| 1 | `<lowest-blast-radius option>` | user / dev / fleet | one-command / coordinated-unwind | `<signal / state that makes this safe>` | `<duration>` |

**`## handoff`** — the eight-key `handoff_payload` YAML block (same shape as in Part 2 above), followed by the two explicit severity-escalation lines:

- SEV-3 → SEV-2 on `<explicit metric or state transition>` — one of the six `severity_ladder` trigger slugs (`slo-burn-window-crosses`, `scope-widens-beyond-cohort`, `safety-classifier-event-confirmed`, `fallback-not-covering`, `external-signal-arrives`, `correlated-runbook-fires`) phrased in workload units.
- SEV-2 → SEV-1 on `<explicit metric or state transition>` — same vocabulary.

The two lines mirror the `severity_ladder.sev2` and `severity_ladder.sev1` fields in the frontmatter; a reviewer joins them on the slug to catch header-vs-body drift.

**`## user-communication`** — a one-paragraph template with `<placeholder>` slugs (`<route-or-feature-name>`, `<expected-restoration-window>`, `<reduced-capability-description>`), or the literal string `no-user-comms:<reason-slug>` where the reason is one of `internal-signal`, `legal-pr-owned-per-chapter-06`, or `covered-by-related-runbook:<rb-slug>`.

**`## fixture-backfeed`** — 1–3 bullet lines, each of the shape `- <class-slug>: <surface>`, where `<class-slug>` is one of the six chapter 05 §1 vocabulary slugs and `<surface>` is a concrete artifact pointer (dashboard panel URL, eval-set path, chaos-experiment ID, CI check name, runbook diff PR template). `TBD-<slug>` placeholders are not acceptable here — if the surface is not yet decided, pick the most plausible candidate and flag the uncertainty in the cover note's gap list.

A reviewer walking the file top-to-bottom sees the seven `##` headings in the Part 2 table order, every table has the required columns, and the frontmatter's `peer_owner`, `related_runbooks`, `severity_ladder.sev2`, and `severity_ladder.sev1` values join to the `handoff` section's paging rotation, cross-references, and severity-escalation lines respectively. Header-vs-body mismatch is the most common parse failure.

### Part 3 — Cover note

A one-page cover note (≤ 700 words) with the five sections below. The slugs are `##` or `###` headings (the cover note is short enough that either level reads fine) so a reviewer can walk the five parse-contract blocks top-to-bottom in the fixed order:

| # | Section slug | Required content |
|---|---|---|
| 1 | `product-and-fleet` | The product or fleet the runbooks are authored for (real or illustrative — name the product, the traffic shape, the model mix, and the surfaces that carry SLOs). If illustrative, pick the RAG-chat default from Prerequisites and commit to it — "a generic AI service" is not specific enough to ground a signal name. |
| 2 | `observability-stack` | The observability stack the signal names reference — the metrics backend (Prometheus / DataDog / Honeycomb / New Relic / Grafana Cloud), the trace backend, the LLM-trace surface (if any), the dashboard product. Name each product by its stack role; listing all products with no roles is not the parse contract. |
| 3 | `category-coverage-rationale` | Why the five chosen runbooks cover the three categories adequately for this product. Reference the `selection-manifest` rows by `runbook_id`, and name the specific failure modes this manifest *does not* cover that the learner judged acceptable for a first-pass library. |
| 4 | `gap-list` | A bullet list of gaps. Each bullet carries three sub-fields: `(proposed) signal name` — the metric or query identifier that is `(proposed)` in a runbook's detection-signals table; `where-it-lands` — the observability-stack surface named in §2 where the signal would live (e.g., "a new Prometheus recording rule on the serving gateway", "a Honeycomb derived column on the inference span"); `which-runbook-it-unblocks` — the `runbook_id` whose detection-signals row references the `(proposed)` marker. Also name the runbook(s) the learner would write next (from the Part 1 category table, outside the chosen five) and the signal(s) those runbooks would need before they can be executed. |
| 5 | `library-integration-plan` | How these five runbooks compose with the service's existing on-call runbook library (if any — if not, say so), and how the learner would introduce them without displacing existing documentation (name the directory structure, the alert→runbook link convention, the review-cadence integration from chapter 01 §5, and who owns the cross-review before the library goes live). |

Rules for the cover note:

- All five sections appear in the fixed order. A missing section is a parse error, not an omission.
- Every `(proposed)` detection-signal marker that appears in any of the five runbook files has a matching bullet in the `gap-list` section — the `(proposed)` string is the join key between the runbook's detection-signals table and the cover note.
- The `selection-manifest` rows (Part 1) and the `category-coverage-rationale` section (§3 above) agree on the five `runbook_id` values. Mismatch is a parse error.
- The ≤ 700-word budget is a hard cap; parse contracts above the fold, discursive prose below.

## Requirements

1. **Five runbooks, covering three categories.** Serving-path, quality-path, infrastructure-path — at least one from each.
2. **Every runbook has all seven sections.** Not optional.
3. **Detection signals name real-or-proposed metric names.** "The metric for X" is not enough; provide the exact identifier.
4. **Mitigation menu is ranked** by blast radius and reversibility, with pre-conditions and expected time-to-effect.
5. **Handoff is by role, not name.** `ai-infra-inference-engineer-oncall`, not Sam.
6. **YAML header parses.** Treat it as machine-readable; the CI test for runbook-vs-alert coverage reads this.
7. **Cover note is specific.** Not a template; a concrete narrative tied to the chosen product.

## Starter guidance

- Begin with the quality-path runbook — `rb-hallucination-rate-spike` is the one most learners find hardest, because the detection signal is a judge pipeline and the mitigations are capability-reducing. Writing it first calibrates the difficulty of the others.
- Write the fixture back-feed section last. Reading your own draft reveals the real candidates.
- A runbook whose mitigation menu's first entry is "roll everything back" is almost always wrong. Roll-back is a rare correct first move for AI incidents; the state involved (model weights, caches, indices) does not roll back the way container images do.
- A detection signal that no one in the environment can actually observe is not a detection signal. If the metric is not in the stack, write `(proposed)` and name it in the cover note's gap list.
- Steal from the vendor's engineering blogs. If OpenAI's or Anthropic's public write-ups describe a signal they monitored, your runbook can reference an analogous signal you would build.

## Acceptance criteria

- Five Markdown runbooks in `runbooks/` named `rb-<slug>.md`, each with parseable YAML header, all seven sections populated using the Part 2 section slugs (`detection-signals`, `confirm-checklist`, `mitigation-menu`, `handoff`, `user-communication`, `fixture-backfeed`) in that order, and the environment-specific content described above.
- Every runbook substitutes cleanly into the Part 2 reference skeleton — the `##` section headings appear in the fixed order, the three multi-row sections are authored as tables with the required columns, and no section is omitted.
- Coverage of serving-path, quality-path, and infrastructure-path categories, with at least one runbook per category drawn from the Part 1 category table.
- Every YAML header populates all ten fields from the §4 contract. `peer_owner` uses one of the ten chapter-reproduced peer-role slugs. `mod_105_class` is one of the ten `mod-105` chapter 01 §2 class slugs or the explicit `n/a` value. `fixture_backfeed` uses only the six class slugs from chapter 05 §1.
- `severity_ladder.sev2` and `severity_ladder.sev1` each name one of the six trigger slugs (`slo-burn-window-crosses`, `scope-widens-beyond-cohort`, `safety-classifier-event-confirmed`, `fallback-not-covering`, `external-signal-arrives`, `correlated-runbook-fires`) phrased in the workload's units. A free-text "if it gets worse" value is a parse error.
- The two severity-escalation lines in the `handoff` section repeat the `severity_ladder.sev2` / `severity_ladder.sev1` trigger slugs verbatim — the slug is the join key a reviewer uses to walk from header to body.
- The `peer_owner` slug in the frontmatter appears either in the `handoff` section's paging rotation or in a compound-owner line in that section; compound owners never land in the header.
- The frontmatter's `related_runbooks` field lists 1–5 slugs, each resolving to a runbook in the Part 1 category table. An empty list and any slug outside the twenty-slug category table are both parse errors.
- If a `severity_ladder.sev2` or `severity_ladder.sev1` condition names the `correlated-runbook-fires` trigger, its workload-phrasing cites at least one slug from the frontmatter's `related_runbooks` list verbatim — the slug is the join key between the two fields, and a `correlated-runbook-fires` escalation that cites no `related_runbooks` entry is a parse error.
- Every detection signal cites a real metric / query / panel identifier, or an identifier marked `(proposed)` with a matching gap entry in the cover note. Each signal entry includes all four sub-fields (`name`, `shape`, `panel`, `expected_lag`).
- Every confirm-checklist row has the three sub-fields (`question`, `system`, `answer_space`) and the answer space is restricted to `yes` / `no` / `unknown`.
- Every mitigation carries all four tags using the controlled vocabulary above: `blast_radius` ∈ {`user`, `dev`, `fleet`}, `reversibility` ∈ {`one-command`, `coordinated-unwind`}, `preconditions`, `time_to_effect`.
- Mitigation entries are ranked lowest-blast-radius-first. Roll-back appears as the first entry only when a correlated recent deploy is named in the preconditions.
- Every runbook includes the handoff payload block with all eight keys from the §1.5 contract and names the severity-escalation metric / state transition explicitly.
- Selection manifest (Part 1) is present with exactly five rows across the four parse-contract columns (`rank`, `runbook_id`, `category`, `rationale`). Every `runbook_id` matches a cell in the Part 1 category table; the `category` set across the five rows contains at least three distinct values; every `rationale` is specific to the product named in the cover note's `product-and-fleet` section.
- Cover note walks the five fixed sections in order (`product-and-fleet`, `observability-stack`, `category-coverage-rationale`, `gap-list`, `library-integration-plan`), each introduced by its `##` or `###` slug heading. A missing section is a parse error.
- Every `(proposed)` detection-signal marker in the five runbooks has a matching bullet in the cover note's `gap-list` section with all three sub-fields (`(proposed) signal name`, `where-it-lands`, `which-runbook-it-unblocks`) populated.
- The `runbook_id` set in the Part 1 selection manifest, the runbook filenames in `runbooks/`, and the `runbook_id` field in each frontmatter YAML are a three-way bijection — any mismatch is a parse error.
- No "TBD" or placeholder content in any of the five runbooks.
- Runbook IDs are stable, kebab-case, and prefixed `rb-`.

## Stretch goals

- **CI enforcement.** Write a small test (Python, shell, or the environment's CI language) that asserts every alert in the alert rules references a `runbook_id` present in the directory. Running this on PR catches alert / runbook drift.
- **Walk a real incident.** Pick a real past incident (from the function's history or a dissected public post-mortem) and demonstrate that one of your five runbooks would have been the right one, with a hypothetical IC execution trace.
- **Chaos-verify one runbook.** For one of the five, sketch a chaos experiment (`mod-109`) that would exercise the runbook's confirm checklist and mitigation menu in a staging environment.
- **Multi-persona dry-run.** Have a colleague who is not the author read one of the runbooks and execute the confirm checklist against a fake alert payload. Note where the runbook required clarification; revise.
- **Localise the status-page templates** into the languages the product supports. The communication section is often dropped from non-English surfaces; the stretch surfaces that gap.
