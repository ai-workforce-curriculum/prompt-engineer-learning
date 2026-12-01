# Authoring the Golden Set From Real Production Inputs

## Motivation

The golden set is the first eval a prompt change is gated on. It is also the artifact that teams most often get wrong, in the most predictable way: they author it the way they author unit tests — by sitting down at a keyboard and typing out the cases they *imagine* the prompt will see.

That failure mode is well-documented. Shankar et al.'s "[Who Validates the Validators?](https://arxiv.org/abs/2404.12272)" studied how practitioners build LLM evals and found the eval set is iterated more than the prompt, and the iteration is driven by reading real outputs. [Hamel Husain](https://hamel.dev/blog/posts/evals/) and [Eugene Yan](https://eugeneyan.com/writing/evals/) both insist, in nearly the same words, that eval sets come from *looking at your data*. The golden set this module defends is sourced from real production traces first, from realistic analogues second, from the author's imagination last.

## Core concept: bite-sized, high-signal, production-shaped

A golden set has three defining properties:

1. **Bite-sized.** 20–50 cases for a new feature; up to ~200 as the feature matures. Not 2,000. Small enough that a person can read every case and sign off on it; small enough that a sweep runs in minutes, not hours; small enough that a per-case regression is immediately noticeable.
2. **High-signal.** Each case exercises *one* decision the prompt is supposed to make. Duplicates, near-duplicates, and cases that test the same instruction clause as another case earn their keep or get cut. The question to ask per case: *if this case flipped from pass to fail, would I know what changed?*
3. **Production-shaped.** The inputs come from real production traces, or from a realistic-shape proxy if production access is not yet available. Not from the prompt's instruction wording. Not from a canonical "test fixture" the team re-uses.

These three properties together are what make the golden set the eval that catches regressions. A sprawling set catches noise. A keyboard-authored set catches cases the prompt was already written to handle.

## The five sources, in priority order

Rank-ordered by signal:

1. **Live production traces.** If the feature is already in production, the golden set is sampled from recent traces. 100 traces read, 20–50 selected. Sampling strategies worth running separately: uniform random, stratified by output disposition (success / warning / failure / refusal), stratified by user cohort (new vs. power user), stratified by input length.
2. **Pre-production dog-food traces.** If you are gating a first launch, the feature is being used internally. Sample from those. The authoring team's own usage is weakest; the broader internal cohort is stronger.
3. **Replayed traffic from a nearby production feature.** The next-best proxy: a feature that already exists, that handles inputs of approximately the same shape, that you can borrow a trace sample from. Document the delta — these are "near-production," not production.
4. **Pattern-matched realistic cases.** If no production or near-production traces exist, hand-craft cases from the specification (mod-103). Draft them *with* a subject-matter expert if you have one on the team. Document the provenance as "SME-authored"; flag them for replacement as soon as real traces arrive.
5. **LLM-synthesised cases.** Last resort. Use only to *extend* a real-trace-sourced set along a thin dimension (e.g., "we have five short inputs; generate 10 more short ones"), and only with human review of every generated case. mod-107 revisits adversarial synthesis; here, synthetic cases are a fallback, not a strategy.

The rule the exercise defends: **no golden-set case ships without a `provenance:` field**. If the field would read "I made it up," the case does not ship.

## Case structure: input, expected, pass criterion

A golden-set case has exactly three fields the author authors:

- `input` — the input the prompt will see. Shape it exactly as production shapes it (same wrapping, same escape handling, same preceding turns if multi-turn).
- `expected` (optional) — the expected correct output, or a sketch of what a correct output must contain. Useful for strict-assertion pass criteria; sometimes omitted for LLM-as-judge rubrics.
- `pass_criterion` — the predicate that decides whether an output passes. Written in one of three forms described below.

Plus bookkeeping the eval harness fills in or enforces:

- `provenance` — where the case came from (trace ID, SME name, synthesis note).
- `tags` — stratification labels so the sweep harness (chapter 05) can report per-cohort metrics.
- `authored_at`, `authored_by`, `version` — basic versioning.

### Three forms of pass criterion

Each case picks one:

1. **Strict assertion.** A deterministic predicate over the raw output: "output is valid JSON matching this schema," "output contains the substring 'unknown' when the `severity` field is unspecified in the input," "output does not contain the phrase 'as an AI language model'." Fastest to run, lowest ambiguity, best for structural and refusal cases.
2. **Reference match.** The output must semantically match a reference. Promptfoo exposes this as `assert: type: similar` with an embedding threshold, or `type: llm-rubric` with a judge model asking "does this match the reference?" Good for cases where there is one correct answer phrased flexibly.
3. **Rubric / LLM-as-judge.** A 1–3 sentence rubric per case, graded by a judge model. "A pass is a response that (a) includes exactly four labelled sections, (b) has no section longer than 40 words, and (c) writes 'unknown' for sections the thread does not cover." Used when the correctness surface is wider than a single reference — e.g., summarisation, explanation, instruction-following. Chapter 03 drills the calibration failure modes that make rubric criteria worth writing carefully.

The bias of the field is toward the strictest form the case allows. "If I can write this as a substring check, I do. If I can write it as a reference-match, I do. Only if I need semantic judgement do I reach for the rubric."

## A worked example

The running `support-handoff-summary` feature from mod-104 / mod-105. Golden-set case authored from a real production trace.

Promptfoo-native YAML:

```yaml
# evals/support-handoff/goldens-v1.yaml
description: >
  Golden set for support-handoff-summary feature.
  Sourced from production traces 2026-11-01 to 2026-11-14.
  20 cases. Re-authored when prompt v2 ships.

tests:
  - vars:
      thread: |
        [customer, 10:14] My export has been stuck on 'processing' for 3 hours.
        Order #A7812. Can you check what's wrong?
        [agent, 10:22] Looking at the export queue now. Can you confirm the
        file size you're trying to export?
        [customer, 10:24] About 4GB. Same size as last week which worked fine.
    assert:
      - type: is-json
      - type: javascript
        value: |
          const o = JSON.parse(output);
          return o.customer && o.problem && o.tried && o.next_step;
      - type: llm-rubric
        value: |
          Pass if: (a) 'problem' mentions both the stuck export AND order
          #A7812; (b) 'tried' mentions the agent asking for file size;
          (c) 'next_step' is a concrete action (not 'wait for reply');
          (d) every section is under 40 words.
    metadata:
      provenance: prod-trace-2026-11-03-14-22-01
      tags: [cohort:paid, length:medium, disposition:open]
      authored_by: prompt-eng-team
      authored_at: 2026-11-15
```

Note the shape: one strict assertion (valid JSON with the four required fields), one rubric (four correctness clauses), provenance pinned to a real trace ID, stratification tags for the sweep harness. Every case in the set has this shape.

## Sizing and the sampling budget

The 20–50 range is not a rule of thumb; it is a load-bearing choice. Three reasons to stay inside it at feature altitude:

- **Signal per hour.** A human reads ~30–60 real traces per hour with enough attention to pick the high-signal ones. 20–50 cases is the output of one or two focused sessions. 200 cases is a week-long project, and the marginal case is lower-signal than the first.
- **Harness cost.** A golden-set eval runs on every prompt change and typically on every PR that touches the prompt file. 50 cases × 3 variants × 2 models × a judge model per rubric-graded case is already ~300 judge calls per run. Multiplying this by 10 is a budget decision that needs sign-off.
- **Per-case review.** A pass-rate drop is only actionable if a human can read the failing cases in the review. A 2-case regression on a 20-case set is an obvious investigation. A 2-case regression on a 2,000-case set gets rounded to "noise."

Grow past 50 cases *only* via two mechanisms:

- **The regression ratchet** (chapter 06) adds a fixture per incident. These cases are not synthesised; they are the exact production failure.
- **A cohort / modality expansion** that the feature has acquired after launch (e.g., new user tier, new language). Add 10–20 cases per genuinely new cohort.

Inflating the set with keyboard-authored cases to "hit a number" is the anti-pattern this module exists to prevent.

## Stratification tags: cohorts as first-class

Every case carries `tags`. The sweep harness (chapter 05) reports per-tag pass rates separately, which is how you catch the common failure mode: *overall pass rate holds, but the paid-tier cohort regressed by 15 points*.

A minimum tag taxonomy for most features:

- **cohort** — user segment the input came from (`paid`, `free`, `enterprise`, `internal`).
- **length** — input length bucket (`short`, `medium`, `long`), because tokenisation and attention failure modes correlate strongly with length.
- **disposition** — what the production outcome *was* (`success`, `warning`, `failure`, `refusal`). Lets you check the prompt against inputs that empirically produced each outcome.
- **modality** — if the feature handles multiple surface shapes (text / image / audio), tag each.
- **language** — if the feature is multilingual.

Tags are not free text; the taxonomy lives alongside the golden set and is version-controlled. The sweep harness fails loudly when a case uses an unknown tag.

## Privacy and the trace-sampling pipeline

Production traces are user data. Three disciplines that are not negotiable:

- **PII redaction at ingestion.** Before a trace reaches the golden-set working directory, PII is redacted — usually by a pipeline the eval-engineer peer or the privacy/security team owns. The Prompt Engineer does not run this pipeline; they consume its output. If no such pipeline exists, that is a blocker to be escalated, not a reason to proceed by copying raw traces.
- **Retention aligned with the production dataset.** A trace in your eval set inherits the retention policy of the source dataset. If production deletes a trace at 30 days, the eval case built from it either gets re-authored from a current trace or purged at the same horizon.
- **Access-control the eval set.** Goldens live in the repo your team controls, with the same access list as production logs. "Eval data" does not escape the privacy boundary of "production data."

Governance depth defers to `ai-risk-engineer` and the privacy team. mod-107 revisits this when it enumerates the handling of adversarial prompts, which are privacy-sensitive in their own way.

## Common failure modes

The five modes the exercise is designed to surface:

- **Prompt-restated-as-eval.** Cases that assert what the prompt instruction already says in different words. Catches nothing. Rewrite by starting from a production trace.
- **The tiny "happy path only" set.** 10 cases that all look like the prompt's canonical example. Pass rate is 100% at every version, and the set catches nothing. Diversify by stratifying on `disposition` — include real failures and real refusals.
- **The giant hand-authored set.** 300 cases written in a sprint because "more is better." Author burnout, noisy pass rate, no per-case review. Cut back to 20–50 and keep the signal.
- **Pass criteria that are opinions.** "Pass if the output is good." Not a criterion. Rewrite as three specific clauses. Rubric-graded is fine; vague is not.
- **No stratification.** One pass rate at every version. You lose the ability to see the cohort regression. Add tags.

## Summary

- A golden set is 20–50 bite-sized, high-signal cases, sourced from real production traces or a documented proxy.
- Each case has an input, an optional expected output, and exactly one pass criterion in one of three forms (strict assertion, reference match, LLM-as-judge rubric).
- Every case carries provenance; cases with no provenance do not ship.
- Stratification tags (`cohort`, `length`, `disposition`, `modality`, `language`) are first-class — the sweep harness reports per-tag pass rates.
- Grow the set only via the regression ratchet (chapter 06) and documented cohort expansion. Do not inflate to "hit a number."
- Privacy and retention align with the source dataset; PII redaction is handled upstream by the owning peer.
- The failure mode to avoid above all others: writing the eval from the prompt's instruction wording instead of from real data.
