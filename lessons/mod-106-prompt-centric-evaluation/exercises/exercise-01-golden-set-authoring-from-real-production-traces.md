# exercise-01: Golden Set Authoring From Real Production Traces

**Estimated effort:** 2 hours

## Objective

Author a 20-case golden set for one feature's prompt, sourced from real production traces (or the best available proxy per chapter 02's five-source hierarchy). Every case has a documented provenance, a stratification-tag set, and one pass criterion in one of the three forms. By the end of the exercise, you have the first eval artifact a prompt change can be gated on.

Reinforces chapter 02 ("Authoring the Golden Set From Real Production Inputs") and feeds exercise-03 (Promptfoo sweep) and exercise-05 (regression fixture).

## Prerequisites

- Finished chapters 01 and 02 of this module.
- A prompt you can actually version — either the `support-handoff-summary` example used across chapters, the prompt from mod-105 exercise-01, or any non-trivial prompt from your own work.
- Access to at least one of the five source types from chapter 02:
  1. real production traces for the feature,
  2. pre-production dog-food traces,
  3. replayed traffic from an adjacent production feature,
  4. SME-authored realistic cases,
  5. LLM-synthesised cases (fallback only).
- A text editor, a repo to commit into, and ~60–90 minutes of focused reading time *before* you start authoring.

## Steps

1. **Read before you author.** Pull 80–120 real (or best-proxy) inputs for the prompt. Read them. Do not start authoring the golden set yet. On a scratch note, mark each input with a tentative disposition: `success`, `warning`, `failure`, `refusal`. Note three or four cases that surprised you — those are the highest-signal candidates.

2. **Design the stratification taxonomy.** Pick 3–5 tag dimensions from chapter 02's minimum set (`cohort`, `length`, `disposition`, `modality`, `language`) that are meaningful for your feature. For each dimension, enumerate the exact label values. Save this taxonomy at `evals/<feature>/tags.yaml`. The sweep harness will enforce it later.

3. **Pick 20 cases.** From the 80–120 you read, select 20 that:
   - Cover every disposition value (at least 2–3 cases per disposition).
   - Cover the `length` spectrum (short, medium, long) deliberately.
   - Include at least 2 real production failures or refusals. The "happy path" trap in chapter 02 lives here.
   - Each exercises one decision the prompt makes. No near-duplicates — if two cases would fail or pass for the same reason, cut one.

4. **Author each case** at `evals/<feature>/goldens-v1.yaml`, with the three fields from chapter 02 — `input`, optional `expected`, `pass_criterion` — plus metadata (`provenance`, `tags`, `authored_by`, `authored_at`). The chapter-02 worked example (`support-handoff-summary`) is the format template; your harness's YAML dialect (Promptfoo is the default; Braintrust / Humanloop / LangSmith equivalents in exercise-04) is fine.

5. **Pick pass criteria deliberately.** For each case, decide: strict assertion, reference match, or LLM-rubric (chapter 02's three forms). Err toward the strictest form the case allows. A target distribution worth hitting for a 20-case set: ~8 strict, ~4 reference, ~8 rubric. The exact mix depends on your feature; the discipline is making the choice consciously per case.

6. **PII-scrub every case.** Replace customer identifiers, internal URLs, email addresses, and any other PII with stable fakes. If this step requires more than a search-and-replace on your 20 cases, your feature's source pipeline lacks a redaction layer and that is a blocker to escalate — note it in your write-up but do *not* commit un-redacted traces.

7. **Write a short provenance note** at `evals/<feature>/README.md` describing: where the cases came from, the date range of the source traces, the sampling method (random, stratified, hand-picked-on-signal), and known gaps (which cohorts or dispositions you could not cover from the current source).

8. **Dry-run the set** against your current production prompt. You do not need a full sweep harness yet — a scratch script that calls the model on each `input` and manually checks each `pass_criterion` is enough. Capture the pass rate per case. This is your baseline for exercise-03.

9. **Red-pen your own set.** Read every case again as if you were reviewing someone else's set. For each one, answer: *if this case flipped from pass to fail, would I know what changed?* Cases that fail this question get rewritten or cut.

10. **Commit.** Everything in `evals/<feature>/` goes into the repo. Include the tag taxonomy, the goldens YAML, and the provenance note.

## Acceptance criteria

- `evals/<feature>/goldens-v1.yaml` contains exactly 20 cases.
- Every case has a `provenance` field that is not `"made up"`. Cases sourced from real traces cite a trace ID or a date range; SME-authored cases name the SME; synthesised cases are called out as such.
- Every case has 2–5 stratification tags matching the published taxonomy at `evals/<feature>/tags.yaml`.
- Every disposition value is represented by at least 2 cases.
- At least 2 cases are real production failures or refusals (not happy paths).
- No two cases share a pass criterion that is tested by another case (no duplicates).
- Pass criteria are distributed across all three forms (strict / reference / LLM-rubric); not all 20 are rubrics.
- No raw PII in committed files. PII redaction is defensible to a reviewer.
- A `README.md` exists alongside the goldens YAML describing provenance, sampling, and known gaps.
- A baseline pass-rate measurement against the current production prompt is recorded in the README.

## Stretch goals

- **Noise-floor measurement.** Re-run the baseline 5 times under different seeds / sampling and record the per-case variance. Write the noise floor into the README. Feeds the chapter-04 gating discipline that exercise-03 relies on.
- **Cohort coverage audit.** Map your 20 cases onto a 2×2 grid of two of your tag dimensions (e.g., `cohort` × `length`). Identify which cells are empty; propose 5 cases that would fill them. You do not have to author them yet, but name them.
- **Pre-register a growth plan.** Write a one-paragraph note on how the set will grow to 42 cases over the next quarter — which new cohorts you expect to add, which incidents from mod-111 you would convert into regression fixtures. Previews chapter 06.
- **Peer review.** If you have a teammate or colleague, have them read 5 of your cases cold and tell you what each case is testing. If they can't name it in one sentence, the case is not high-signal enough — rewrite.
