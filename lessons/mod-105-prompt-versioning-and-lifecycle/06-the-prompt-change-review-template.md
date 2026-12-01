# The Prompt-Change Review Template

## Motivation

The review template is the connective tissue of this module. The artifact fields of chapter 01, the lifecycle of chapter 03, the eval delta of chapter 04, and the canary plan of chapter 05 all converge into a single document the reviewer reads, the author defends, and the on-call engineer re-reads during an incident. The template is the forcing function that makes the discipline concrete: if the author cannot populate the fields, the change is not ready.

The learning objective is explicit: *author the prompt-change review template — context (what changed and why), eval delta (goldens, regressions, side-by-side), risk (new failure modes), rollout plan (canary slice, rollback trigger), owner (who gets paged)*. This chapter is the template, section by section, with a worked example and a short discussion of common failure modes.

## The template, section by section

Every prompt change — not just risky ones — fills out the same template. A uniform template is readable at a glance. The template is a section of the registry (if the platform supports it as a first-class field) or a Markdown file in a repo alongside the version (if the platform does not). Either way it is linked from the version record via the `review_template_ref` field introduced in chapter 01.

### Header

- **Prompt ID.** Stable slug.
- **Proposed version.** The semver (chapter 01).
- **Parent version.** Lineage pointer (chapter 01).
- **Author.** Named individual.
- **Owner.** Named individual — who gets paged if this version misbehaves. Often the author. Explicitly not a team or a channel.
- **Reviewer(s).** Named individuals. One minimum; two for MAJOR versions or safety-tagged prompts.
- **Date submitted / approved.** Timestamps.

### Section 1: Context

Two or three paragraphs, no bullet points. Answers:

- *What changed?* A natural-language description of the change, written for a reader who has not seen the diff yet. "Reworded the output format from free-form paragraphs to four explicit sections (Customer, Problem, What's been tried, Next step)." Not "polished prompt."
- *Why did it change?* The motivating incident, feature request, cohort complaint, or eval observation. Link the source. "Requested by support ops in #handoff-feedback on 2026-10-29; on-call engineers were re-parsing paragraphs into those four fields by hand."
- *What is explicitly out of scope?* Everything else in the prompt the author considered changing and deliberately left alone. "Refusal wording unchanged; moved to a separate version if needed."

Prose, not bullets, because prose forces the author to commit to a single narrative. Bullets let the author hide behind a list of plausible-sounding reasons.

### Section 2: Eval Delta

A link to the delta report (chapter 04) plus a one-paragraph summary. The reviewer reads the paragraph, scans the delta, and only drills into the full report if something looks off. Fields:

- Golden-set pass rate at both versions, with noise floor.
- Regression-fixture pass rate at both versions (both should be 1.00; if the proposed version misses a fixture, the change does not reach review).
- Pairwise side-by-side result at a sample size the author defends.
- Judge model and rubric version used.
- Link to the full delta report record.

### Section 3: Risk

A short enumerated list of the new failure modes the proposed version exhibits that the current production version does not, drawn from chapter 04's new-failure-mode inventory. Each item:

- **id** — stable short ID so it can be referenced later.
- **description** — one or two sentences, honest about user-visible impact.
- **mitigation** — either "mitigated by X" or "accepted because Y". Do not leave failure modes unaddressed.

For safety-tagged prompts, the risk section also references the mod-107 red-team fixture run and the output of the adversarial robustness check. mod-107 is the authoritative source; this section is a summary.

### Section 4: Rollout Plan

The canary plan from chapter 05, verbatim. Slice mechanism, ramp schedule, monitoring signals with baselines, automatic rollback triggers, page-a-human triggers, the rollback command, the rehearsal timestamp, and a link to the on-call runbook.

A rollout plan that reads "ramp up and watch metrics" is not a rollout plan. It is a hope. The reviewer sends it back.

### Section 5: Dependencies

The exact dependency pins (chapter 01) the proposed version is evaluated and canaried under:

- Provider.
- Model ID (exact string, not alias).
- Decoding config (temperature, top-p, max tokens, stop sequences, any reasoning-effort / thinking-budget parameter).
- Tool definitions in scope (if applicable; mod-108 / mod-109 are the authoritative modules).

If any pin is changing from the parent version, that fact is called out in Section 1 as part of "what changed."

### Section 6: Observability

A short section — three to five lines — describing how a reader of production logs can confirm which version of this prompt served a given request. mod-111 is the authoritative module for observability depth; this section captures:

- Where the prompt version is logged (field name, log stream).
- Where the prompt output is logged (same).
- Where production errors / refusals / schema failures for this prompt are aggregated (dashboard URL).
- Where live-traffic judge scores (if any) are stored.

The reader of this section during an incident is often not the author. They need to find the attribution without asking Slack.

## Worked example

The sections below are the review template for `support-handoff-summary@1.4.0`, continuing the running example.

```markdown
# Prompt Change Review: support-handoff-summary 1.3.1 → 1.4.0

**Prompt ID:** support-handoff-summary
**Proposed version:** 1.4.0 (MINOR)
**Parent version:** 1.3.1
**Author:** jferguson
**Owner:** jferguson
**Reviewer(s):** lrivera
**Submitted:** 2026-11-17
**Approved:** 2026-11-18

## 1. Context

We are switching the on-call handoff summariser from free-form paragraphs
to a four-field structured output: Customer, Problem, What's been tried,
Next step. The change is additive to the existing output shape in the
sense that every piece of information the current prompt can produce
still appears, but now in known labelled sections instead of prose.

The motivation is a repeated complaint from the support ops team in
#handoff-feedback: on-call engineers were re-parsing the paragraphs into
those four fields by hand before acting on the handoff. Moving the
structure into the prompt removes that re-parsing step and makes the
handoff scannable in the on-call tool's narrow summary panel.

Out of scope for this change: the refusal wording (handled by 1.3.1
unchanged), the input-shape contract (same `<thread>` XML envelope), and
the model / decoding config (same `claude-sonnet-4-6`, temperature 0.2).

## 2. Eval Delta

See [delta_report:eval-run-2026-11-17-14-22](./evals/support-handoff/1.4.0-delta.yaml).

Golden set (42 cases, judge claude-sonnet-4-6, rubric v2): 1.3.1 = 0.71
pass, 1.4.0 = 0.83 pass. Noise floor on current version is 0.03 across
five re-runs; delta of +0.12 is well above the floor. Regression fixtures
(86 cases): 1.00 pass on both. Pairwise side-by-side on 100 inputs
sampled from production logs 2026-11-10 to 2026-11-16: 1.4.0 wins 61,
1.3.1 wins 32, ties 7. Position bias check passed (results robust to
order swap).

## 3. Risk

- **handoff-nf-01** — On threads with no agent reply, 1.4.0 writes
  'unknown' to all four sections, which is correct per the instruction
  but reads curt. 1.3.1 produced a free-form paragraph that was correct
  and slightly friendlier. *Mitigation:* accepted. The on-call tool
  already labels this case as "no agent activity"; curt here is not
  misleading. Will re-evaluate if thumbs-down rate on this cohort rises.

- **handoff-nf-02** — Length distribution of 1.4.0 is lower than 1.3.1
  (p50 drops 30 tokens, p95 drops 80). Expected, but could affect any
  downstream consumer that was grepping for substrings in the paragraph
  form. *Mitigation:* confirmed with the on-call tool team (owner:
  jpark); they do not rely on prose grepping.

## 4. Rollout Plan

- **Slice:** percentage ramp.
- **Schedule:** 5% for 24h → 25% for 48h → 100%.
- **Baselines captured from:** `production@1.3.1` over the 14 days
  preceding 2026-11-18.
- **Monitoring signals:** refusal_rate, structured_output_validity,
  output_length_p50, output_length_p95,
  judge_rubric_score_sampled, thumbs_down_rate.
- **Automatic rollback triggers:**
  - structured_output_validity drops >2pp vs baseline over any 30min
    window at ≥500 samples.
  - refusal_rate rises >3pp vs baseline over any 30min window at ≥500
    samples.
  - provider_5xx_rate absolute >1% over any 15min window.
- **Page-a-human triggers:**
  - judge_rubric_score_sampled drops >5pt vs baseline over any 4h
    window at ≥100 samples (pages @oncall-prompt-eng).
  - thumbs_down_rate rises >2pp vs baseline over any 4h window at ≥200
    samples (pages @oncall-prompt-eng).
- **Rollback command:**
  ```
  registry label set --prompt support-handoff-summary \
      --version 1.3.1 --label production --clear-other canary
  ```
- **Rollback rehearsed in staging:** 2026-11-23T10:04:00Z — label moved
  from 1.4.0 back to 1.3.1 in staging, SDK picked up change within 60s
  across all app instances, dashboards flipped correctly.
- **Runbook:** [runbooks/prompt-rollback.md](../../runbooks/prompt-rollback.md).
- **On-call owner for this rollout:** jferguson (primary),
  lrivera (secondary).

## 5. Dependencies

- Provider: anthropic
- Model ID: `claude-sonnet-4-6` (exact; not `-latest`)
- Decoding:
  - max_tokens: 1024
  - temperature: 0.2
  - top_p: 1.0
  - stop_sequences: []
- Tool definitions: n/a (no tools in scope for this prompt).

No dependency pins changed from 1.3.1.

## 6. Observability

- Prompt version logged on every call as `prompt.version` in the
  `inference` log stream.
- Output logged on every call to the `inference_outputs` table
  (redaction applied).
- Production dashboard:
  [grafana/support-handoff](https://grafana.example.com/d/support-handoff).
- Live judge scores stored in `langfuse > traces > support-handoff`
  with the rubric tag.
```

A reviewer can read that top to bottom in under five minutes, and an on-call engineer can re-read Sections 4 and 6 at 3 AM without having to ask anyone a question.

## Common failure modes in the template

The template is only as useful as the discipline of filling it in honestly. The following failure modes recur:

- **"Context" is one sentence.** "Tightens the summariser." The reviewer sends it back. Context is prose that explains the change to a reader who has not seen it.
- **"Risk" is empty.** No change is risk-free. If the author genuinely cannot articulate a new failure mode, the reviewer asks for one. If none can be named, the reviewer looks harder at the eval surface — most likely the surface does not see the risks yet, and chapter 04's "expand the eval surface before merging" rule applies.
- **"Rollout Plan" is a bullet.** "Canary at 10% then full." Not a plan. The template has specific fields for a reason; the reviewer sends it back.
- **Dependency pins are copy-pasted from the previous version without being re-verified.** The reviewer should confirm that the author actually ran the proposed version under the pinned config — not under a dev environment with different flags.
- **The owner is a team.** "@prompt-eng". The reviewer sends it back. The owner is a human.
- **The reviewer and the author are the same person.** Allowed on very small teams, but it is a smell. Note it explicitly ("no second reviewer available this week; bar for change scope reduced accordingly") rather than hiding it.

The template is the review protocol. The protocol survives personnel turnover, Friday deadlines, and shipping pressure. That is the entire point.

## Variants: dry-run, hotfix, and rollback

Three variants of the template worth pinning down.

- **Dry-run.** A change the author wants to author and eval but not merge. The template is filled out as usual through Section 3 (Risk). Sections 4–6 are marked "dry-run — not shipping". The eval delta remains a useful artifact that can be referenced in a later proposal. Dry-runs are cheap; encourage them.
- **Hotfix.** A change that must ship inside the normal canary window — typically because production is already regressing and the hotfix is the rollback target of a failed canary, or because a production incident needs a narrowly-scoped fix. The template is the same shape; Section 4 defaults to a fixed-duration (two-hour) canary at a high percentage (50%) rather than the full ramp. The template explicitly captures *why* the hotfix path is being taken; "shipping pressure" is not a hotfix reason.
- **Rollback.** A rollback is a change too. It gets a template. Context describes the production regression that motivated the rollback. Eval delta compares the regressed version vs the rollback target (often the delta is positive on the regressed inputs by construction). Risk captures any user-visible impact of the rollback itself (e.g., users who became reliant on a new feature of the regressed version). Rollout plan is near-instantaneous. The purpose is that six weeks from now, nobody has to reconstruct *why* the rollback happened.

## Summary

- The review template is the connective tissue between artifact (ch 01), lifecycle (ch 03), eval gate (ch 04), and canary plan (ch 05). Every change — not just risky ones — fills it out.
- Six sections: Context (prose), Eval Delta (linked and summarised), Risk (enumerated failure modes with mitigation), Rollout Plan (verbatim canary plan with triggers and rollback command), Dependencies (exact pins), Observability (how to find which version served a request).
- The template is a forcing function; recurring failure modes include one-sentence context, empty risk, bulleted rollout plans, team owners, and reviewer collapse.
- Dry-run, hotfix, and rollback are first-class variants; each fills the same template with scope-appropriate defaults.
