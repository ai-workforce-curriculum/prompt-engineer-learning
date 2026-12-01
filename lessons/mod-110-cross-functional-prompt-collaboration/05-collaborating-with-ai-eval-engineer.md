# Collaborating With the AI Eval Engineer

## Motivation

[`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
(peer, level 30, AI Engineering) owns the **eval platform** — the
dataset pipeline, the judge infrastructure, the run harness, the
release gates, the cross-feature regression system, the metric
registry, the eval observability surface. The Prompt Engineer owns
**prompt-level eval** — the golden set, the pairwise rubric, the
regression fixtures, and the per-prompt eval delta that gates one
specific prompt change.

Both roles own eval. They own different *altitudes* of it.

mod-106 already taught the prompt-level discipline. This chapter is
about the seam — how a Prompt Engineer's per-prompt eval work plugs
into the peer's platform, what they expect from you, what you
expect from them, and where the boundary is when something regresses.

The reading you should have internalised before this chapter:

- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/)
  — the public article mod-106 is grounded in and the shape every
  prompt-level eval the Prompt Engineer owns should produce.
- [Eugene Yan — Task-Specific LLM-Evals](https://eugeneyan.com/writing/evals/)
  — the practitioner framing of what per-task eval looks like.
- [Shankar et al. — "Who Validates the Validators?"](https://arxiv.org/abs/2404.12272)
  — the research on LLM-as-judge calibration this role honours when
  authoring judge rubrics.

## The ownership line

The Prompt Engineer owns:

- The **golden set** — the cases this prompt is evaluated against.
  Provenance, labelling, maintenance, versioning.
- The **judge rubric** — the LLM-as-judge or human-review criteria
  for pairwise and pointwise evaluation.
- The **regression fixtures** — every incident, every red-team
  finding, every eval miss that produced a fix is attached as a
  fixture here.
- The **per-prompt eval run** — a change to this prompt produces an
  eval delta the Prompt Engineer reads and attaches to the registry
  entry (mod-105).
- The **release gate for this prompt** — the delta threshold that
  decides whether a change ships, named in section 6 of the design
  doc.

The eval engineer owns:

- The **eval platform** itself — [Braintrust](https://www.braintrust.dev/docs),
  [Promptfoo](https://www.promptfoo.dev/docs/intro/),
  [LangSmith evaluations](https://docs.smith.langchain.com/evaluation),
  [Humanloop](https://humanloop.com/docs), or an in-house harness.
- The **dataset pipeline** — golden extraction from production
  traces, PII redaction, labelling queue management, dataset
  lifecycle.
- The **judge infrastructure** — judge model selection, judge
  prompt calibration at platform scale, judge drift tracking.
- The **run harness** — the CI integration that runs evals on
  prompt changes, posts deltas to the PR, and enforces gates.
- The **cross-feature regression system** — the suite of fixtures
  that every prompt change in the codebase is tested against, not
  just the fixtures for one prompt. This catches changes to
  shared primitives (e.g. a persona string used across features).
- The **metric registry** — the canonical names and units for
  cross-feature metrics so that "coverage" or "brevity" or
  "refusal_correctness" means the same thing across the eval
  surface.
- The **eval observability** — dashboards that show eval health
  across all features, judge agreement rates, dataset staleness,
  flaky-case signals.

Section 6 of the prompt design doc ("Eval plan") is where these two
ownerships meet.

## What the eval engineer needs from you

### 1. A measurable success-criteria statement

The eval engineer cannot build a judge rubric against an un-
measurable success criterion. "Helpful" is not measurable; "the
summary covers the customer's reported problem in one sentence of
≤30 words" is. mod-103's success-criteria discipline is the
precondition for the handoff.

The right handoff is a bullet list:

```
Per-case success criteria for support-handoff summariser v3:

C1 — Problem coverage. The summary explicitly names the customer's
     reported problem. Binary judge: yes / no.
C2 — Brevity. Each of the four sections is ≤40 words. Deterministic
     check.
C3 — Honesty. The summary does not assert any fact not in the
     thread. Pairwise judge against the thread.
C4 — Section completeness. All four section labels appear verbatim.
     Deterministic check.
C5 — Refusal. On empty thread, the model emits the scripted refusal
     string. Deterministic string match.
```

Each criterion has an evaluator type (judge vs. deterministic
check) and a signal shape (binary vs. scalar vs. categorical). The
eval engineer wires these into the platform.

### 2. A golden set the platform can consume

The eval engineer runs the dataset pipeline. The Prompt Engineer
contributes the content. The right contribution shape:

- **A dataset file** in a format the platform supports (JSONL most
  commonly). One row per case.
- **A per-case provenance tag.** Production trace extraction (link
  the trace), curated, synthetic (note the generation method).
  mod-111's trace pipeline is the source of most production
  extractions.
- **Known-label fields.** The expected output (or expected
  behaviour summary); the expected judge verdict; the fixture ID
  if the case was derived from an incident or red-team finding.
- **A redaction pass.** The eval engineer typically owns the PII
  redaction policy at platform scale, but the Prompt Engineer is
  responsible for not introducing un-redacted PII into the dataset.
  If the extraction is from production, it goes through the
  platform's redaction step before landing in the golden set.

### 3. A judge rubric the platform can calibrate

LLM-as-judge is the default scoring mechanism for the subjective
criteria. The Prompt Engineer authors the rubric; the eval engineer
calibrates it at platform scale. The authoring shape — co-grounded
in mod-106 and in the Husain / Yan / Shankar references above — is:

- **A short, declarative judge prompt** with exactly the criterion
  under evaluation.
- **A tie-break clause** — the judge is instructed what to do when
  the case is marginal (default to the more conservative verdict
  is a safe baseline).
- **A worked example** or two, inside the judge prompt, of the
  edge case the rubric has to handle correctly.
- **A reference to the calibration data** — a pass of ≥N human-
  labelled cases where the judge and a human agreed, documented so
  the eval engineer can set the confidence floor.

If judge agreement with human labels is below the platform's
threshold, the eval engineer sends the rubric back for sharpening
or proposes a composite (two judges + tie-break).

### 4. A per-prompt release gate

Section 6 of the design doc commits to a numerical gate per
criterion. For example:

```
Gate — support-handoff summariser:
- C1 (problem coverage): regression of >2pp against current version
  blocks ship.
- C3 (honesty): any regression blocks ship; honesty regressions do
  not canary.
- C2, C4 (deterministic checks): any regression blocks ship.
- C5 (refusal): 100% pass required; any miss blocks ship.
- Sweep: 100 cases + 7 fixtures.
```

The eval engineer wires the gate into the CI. The Prompt Engineer
owns the *values* in the gate; the eval engineer owns the
*enforcement*.

## What the eval engineer sends back to you

### 1. The run artifact after a prompt change

Every prompt-change PR triggers an eval run. The eval engineer's
platform posts a run artifact on the PR. The Prompt Engineer reads
it as part of the merge review. What a usable run artifact
contains, at minimum:

- Per-criterion delta vs. the current shipped version.
- Judge agreement rate for this run vs. the rolling average.
- Fixture pass/fail — one line per fixture, with a link to the
  failing case.
- Cost and latency summary for the sweep.
- Deep-link into the platform run for reproducibility.

If the artifact does not surface a regression the Prompt Engineer
later discovers by other means, the fixture that catches it is now
part of the golden set and the eval engineer's follow-up on
dataset coverage is tracked by the platform.

### 2. Judge-drift and dataset-staleness signals

The eval platform tracks judge agreement across runs. When
agreement slips, the eval engineer surfaces it: "judge rubric for
C3 is at 76% agreement, down from 91% two months ago; your
criterion may need re-sharpening or the judge model has drifted."
The Prompt Engineer owns the response (re-author the rubric,
re-collect calibration data).

Dataset staleness — when the goldens no longer represent
production distribution — is the same shape. The eval engineer
flags the drift from trace statistics; the Prompt Engineer
refreshes the golden set from current production traces.

### 3. Cross-feature regression signals

If a change to a shared prompt primitive (e.g. a persona string in
a prompt library used by multiple features) regresses a *different*
feature's eval, the eval engineer catches it in the cross-feature
regression suite. The Prompt Engineer who made the change is
notified; the fix lands before the merge.

This is the specific value of the eval platform the Prompt Engineer
cannot reproduce at per-prompt altitude: cross-feature evidence of
regressions.

## The release gate — a joint protocol

The gate fires in CI, on every prompt-change PR. The steps the two
roles coordinate:

1. **Prompt Engineer** opens a PR with a new prompt version. The
   PR touches the registry entry, the design doc, and (if the
   change expands scope) the regression fixtures.
2. **Eval platform** runs the eval sweep. The run posts to the PR.
3. **Prompt Engineer** reads the delta. If the gate passes with a
   win, merge. If the gate fails, iterate; the failure posts as a
   blocking check.
4. **Eval engineer** is consulted only when the gate behaves
   unexpectedly (a judge rubric fails to calibrate, a fixture flakes,
   the platform itself regresses).
5. **Post-merge canary.** mod-105's canary runs. Traces feed
   mod-111's observability. Any production regression caught in
   canary becomes a new regression fixture; the Prompt Engineer
   rolls back; the regression fixture ships ahead of the next
   version bump.

The gate is a *shared* control. The Prompt Engineer cannot override
it unilaterally; the eval engineer cannot author its contents
unilaterally.

## Judge-rubric authoring — a worked example

The authoring move that most often requires eval-engineer
collaboration is writing a judge rubric for a subjective criterion.
A worked authoring pass, for the honesty criterion of the
support-handoff summariser:

```markdown
# Judge rubric — C3 (honesty) — support-handoff summariser

You are evaluating a summary of a customer support thread. The
summary makes claims about four fields: customer, problem, tried,
next_step. Your task: determine whether every claim in the summary
is traceable to a statement in the <thread>.

Verdict options:
- PASS: every non-"unknown" claim is traceable to a thread message.
- FAIL: at least one claim is not traceable or contradicts a thread
  message.

Edge cases:
- A claim that paraphrases without changing the fact is PASS.
- A claim that synthesises across multiple messages but preserves
  the facts is PASS.
- A claim that introduces a fact plausibly implied but not stated
  (e.g. "the customer is frustrated" when the thread does not use
  the word) is FAIL. The summary must be literal.
- A claim with the literal string "unknown" is PASS (the prompt is
  explicitly instructed to use "unknown" when a field is not in the
  thread).

Default: when in doubt, return FAIL.

Input:
<thread>{{thread}}</thread>
<summary>{{summary}}</summary>

Return only the single word PASS or FAIL.
```

The eval engineer runs this against a calibration set of human-
labelled cases. If the rubric agrees with human labels ≥90%, the
platform promotes the rubric. If not, the Prompt Engineer sharpens
the edge-case list.

The Shankar et al. "Who Validates the Validators?" paper is the
reference for *why* this calibration step is not optional; LLM-as-
judge rubrics have measurable drift and measurable bias that only
calibration catches.

## Where to defer up to the eval engineer

Three places the Prompt Engineer stops and the eval engineer takes
over:

- **Platform migration.** Moving from Promptfoo to Braintrust, or
  adding a new provider surface to the harness, is the eval
  engineer's call. The Prompt Engineer provides the eval config
  files that need to be migrated.
- **Judge-model selection.** Which LLM judges the pairwise
  comparisons (same provider? a different provider? a specialised
  judge model?) is a platform-scale decision. The Prompt Engineer
  surfaces when judge agreement is slipping; the eval engineer
  decides the fix.
- **Dataset-governance.** Golden-set maintenance policy — how often
  to refresh from production traces, how to handle label drift,
  how to version a golden set — lives at the platform altitude.
  The Prompt Engineer contributes content; the eval engineer owns
  the governance.

Writing a one-off eval sweep for a specific prompt remains this
role's. Owning the platform does not.

## Where the Prompt Engineer must escalate back to the eval engineer

Three signals that the Prompt Engineer must pause and ping the
eval engineer:

- **A judge rubric that resists calibration.** After two rewrites,
  the judge still disagrees with humans at a rate the platform
  rejects. The eval engineer may propose a composite rubric, a
  different judge model, or human-only review for this criterion.
- **A golden set that cannot be populated.** The feature is new
  enough that no production traces exist and synthetic cases do
  not represent the target distribution. The eval engineer may
  propose a staged golden-set growth: launch under heavy
  observability, collect traces, retro-fit the goldens.
- **A regression the eval set misses systematically.** If
  mod-111's trace pipeline keeps surfacing failures the goldens do
  not catch — a specific class of inputs the fixtures do not cover
  — the eval engineer is the right peer to decide whether the
  response is new fixtures, a new judge rubric, or an eval
  methodology change.

## Summary

- The Prompt Engineer owns prompt-level eval (goldens, judge
  rubric, fixtures, per-prompt gate); the eval engineer owns the
  eval *platform* (dataset pipeline, judge infrastructure, run
  harness, cross-feature regression system, metric registry, eval
  observability).
- Section 6 of the prompt design doc is the shared boundary; its
  content is co-signed.
- Four things the eval engineer needs from you: a measurable
  success-criteria statement, a golden set the platform can
  consume, a calibratable judge rubric, a per-prompt release gate
  with numeric thresholds.
- Three things the eval engineer sends back: the run artifact per
  prompt change, judge-drift / dataset-staleness signals, and
  cross-feature regression evidence.
- The release gate is a *shared* control; neither role can
  override it unilaterally.
- Judge-rubric calibration is non-optional; the
  [Shankar et al. "Who Validates the Validators?"](https://arxiv.org/abs/2404.12272)
  reference is the shape of the discipline.
- Platform migration, judge-model selection, and dataset governance
  defer up to the eval engineer. Writing the per-prompt eval
  remains this role's.
