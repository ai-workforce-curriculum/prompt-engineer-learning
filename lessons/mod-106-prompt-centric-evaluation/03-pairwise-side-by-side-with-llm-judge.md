# Pairwise Side-by-Side With an LLM-as-Judge

## Motivation

The golden set tells you whether a prompt variant passes a pre-agreed criterion case-by-case. It does not tell you whether, on a fresh sample of production traffic, the new variant is *preferred over the current one*. Those are different questions.

Pairwise side-by-side (SxS) answers the preference question. Given a shared input, two variants produce outputs; a judge picks a winner or a tie. Repeat across a sample, report wins / losses / ties, and the question "is this variant better on live traffic?" becomes answerable. Combined with the golden set and the regression set, pairwise SxS is the third leg of the eval stool.

Human judges remain the gold standard for labelling preferences. A trained human panel is what the eval-engineer peer calibrates against. For a Prompt Engineer at feature altitude, the default judge is an LLM — faster, cheaper, re-runnable. [Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (arXiv:2306.05685)](https://arxiv.org/abs/2306.05685) is the canonical empirical study of this substitution and its failure modes. This chapter names those failure modes and defends a rubric design against each.

## Core concept: pairwise rather than absolute scoring

Two ways to score with an LLM judge:

- **Absolute.** Give the judge one output and a rubric; it emits a score (1–5 or pass/fail). Zheng et al. and subsequent work show absolute scoring is noisy — the judge's calibration drifts across runs, across judge-model versions, across rubric wording changes. The scores are hard to compare across releases.
- **Pairwise.** Give the judge two outputs and a rubric; it picks a winner. Pairwise is dramatically more robust in Zheng et al.'s measurements — the judge is much better at saying *which is better* than *how good each one is*. The output is a preference distribution (wins / losses / ties), which composes cleanly over a sample.

Default to pairwise. Use absolute scoring only on cases where the pair-wise comparison is undefined (e.g., there is no "other side" — a single-model safety eval). The sweep harness (chapter 05) is set up to run both; the gating protocol in mod-105 chapter 04 reports pairwise results.

## The four known calibration failure modes

The learning objective calls out four. Each has a documented defence. All four are what distinguishes a *defensible* rubric from a judge that happens to produce numbers.

### 1. Position bias

**What it is:** the judge prefers the output it sees first (or, in some models, second). Zheng et al. documented this empirically for GPT-4; subsequent work has confirmed it for most frontier models. The effect is large enough to flip a 55/45 split in the losing direction if the losing variant is always presented first.

**How you defend:**

- **Randomise presentation order per case.** For each input, flip a coin on whether variant A is shown first or second.
- **Run each case twice**, once in each order. Count a win only if the judge picks the same variant in both orderings; otherwise count a tie. This doubles the judge-call cost; the cost is worth it because unsupported wins are the single most expensive error at the chapter 04 gating protocol.
- **Report a position-bias check in the delta report** (mod-105 chapter 04 example). A fixed-order run alongside the randomised run, confirming no systematic bias on the sample.

### 2. Length bias (verbosity bias)

**What it is:** the judge prefers longer outputs. Even when the shorter output is correct. Even when the longer output repeats itself. The [Zheng et al. MT-Bench paper](https://arxiv.org/abs/2306.05685) documents this directly; the [Chatbot Arena](https://chat.lmsys.org/) team maintains length-adjusted rankings precisely because of it.
<!-- needs-research: cite a second primary source for length-bias quantification (e.g., a follow-up arXiv paper or AlpacaEval's length-controlled analysis) once verified. -->


**How you defend:**

- **Pin the rubric's length criterion explicitly.** "Pass if the response is between 30 and 60 words. A longer response is a fail, not a feature." Do not leave length to the judge's instincts.
- **Instruct the judge to penalise verbosity.** The rubric text includes a clause along the lines of "an output that repeats information, adds unprompted preamble, or exceeds the specified length is worse than a shorter output that covers the same content."
- **Length-match the variants when practical.** If variant A is systematically 2× the length of variant B, either tighten variant A's length constraint or run a pre-processing step that truncates both outputs to a shared budget before judging.
- **Report length statistics per variant in the sweep.** If the mean output length of the preferred variant is 2× the loser, treat the win as suspicious until the rubric's length defence is re-verified.

### 3. Verbosity bias on the judge's own output

A sibling of (2). The judge is instructed to reason before voting, so it emits a chain of thought *then* a verdict. Several empirical studies note that longer judge reasoning correlates with more decisive verdicts — i.e., the judge talks itself into a strong opinion when it should have tied. <!-- needs-research: cite the specific self-consistency / judge-reasoning length study if one is canonical; otherwise this remains a practitioner observation documented in Promptfoo/Braintrust docs -->

**How you defend:**

- **Cap the judge's reasoning budget.** Instruct the judge to reason in 1–3 sentences, then emit the verdict. Not "think step by step indefinitely."
- **Force a tie option.** The judge must have `tie` as a valid vote; the rubric must describe cases in which `tie` is the *correct* answer ("if the two outputs are both correct and differ only in phrasing, vote `tie`"). Models that have been RLHF'd to avoid hedging will skip `tie` unless the rubric explicitly permits it.
- **Expect and tolerate ties.** A rubric where the judge never ties is a rubric that is making up its mind under pressure. Aim for 10–30% ties on a well-designed rubric for well-matched variants.

### 4. Model-family preference (self-preference)

**What it is:** a judge model prefers outputs that come from its own family. GPT-4-as-judge rates GPT-4 outputs more favourably than Claude outputs; Claude-as-judge rates Claude outputs more favourably than GPT-4 outputs; Gemini follows suit. [Panickssery et al., "LLM Evaluators Recognize and Favor Their Own Generations" (arXiv:2404.13076)](https://arxiv.org/abs/2404.13076) documents this.

**How you defend:**

- **Pick a judge model from a different family than the model(s) being compared.** If the variants under test are all served on the same model family, use a judge from a different family. If the variants are served on mixed families, use a judge from a *third* family.
- **Run with two judges from different families on a subsample.** Report agreement rate. If two judges disagree substantially (<70% agreement on their non-tie votes), the rubric is the problem — rewrite it before trusting either judge.
- **Blind the judge to the provenance.** The judge sees outputs labelled "Response A" and "Response B," not "Response from `gpt-5` and `claude-sonnet-4-6`." Harnesses enforce this by default; verify in the eval config.

## Anatomy of a defensible pairwise rubric

A rubric that defends against all four failure modes has a specific shape. Six sections, in order:

1. **Task description.** What was the model asked to do? One or two sentences. Written in the same words the author would use when onboarding a new teammate.
2. **Explicit pass criteria for an individual response.** The concrete clauses an output must satisfy. Length limits, required fields, required phrases, forbidden phrases, refusal patterns. This is the same material as a golden-set rubric; it is reproduced here so the judge knows what *a* correct output looks like before comparing two.
3. **Preference ordering across criteria.** When two outputs differ along multiple axes, which takes precedence? "Correctness > completeness > brevity > tone." Without this, the judge resolves the tie-breaker arbitrarily and the preference signal becomes unstable across runs.
4. **Tie definition.** When does `tie` win? "If both responses pass the criteria and differ only in phrasing, vote `tie`. If both responses fail in the same way, vote `tie`." Prevents the model from inventing a winner.
5. **Length defence clause.** "A longer response is not preferred unless the additional content directly serves a pass criterion." Addresses failure mode (2).
6. **Reasoning and output format.** The judge produces at most *N* sentences of reasoning, then a single-word verdict (`A` / `B` / `tie`). Addresses failure mode (3).

A rubric with all six sections fits on one page. A rubric without one of them has a predictable failure mode the gating reviewer will find.

## A worked example

Pairwise SxS rubric for the `support-handoff-summary` feature.

```markdown
# support-handoff-summary — pairwise SxS rubric v2

## Task

You are evaluating two on-call handoff summaries produced from the same
customer support thread. The downstream reader is an on-call engineer who
has 60 seconds to pick up where the previous shift left off.

## Pass criteria (each response must)

1. Contain exactly four labelled sections: Customer, Problem, Tried,
   Next step.
2. Keep each section to 40 words or fewer.
3. Use the literal word "unknown" for any section not covered by the
   thread (not "not specified", not an empty string).
4. Be free of hallucinated facts — every claim must be traceable to a
   turn in the thread.

## Preference ordering

Correctness (criterion 4) > completeness (1 and 3) > brevity (2) > tone.

A response that violates criterion 4 loses to one that is merely terse.

## Tie

If both responses satisfy all four criteria and differ only in phrasing,
vote `tie`. If both responses violate the same criterion in similar
ways, vote `tie`.

## Length defence

A longer response is not preferred unless the additional content fills
a previously-"unknown" section with a fact that is directly supported
by the thread. Unprompted elaboration, restated information, and
preamble are not preferred.

## Output

Think in at most three sentences. Then output exactly one of:
A, B, tie.

<THREAD>
{{thread}}
</THREAD>

<RESPONSE_A>
{{response_a}}
</RESPONSE_A>

<RESPONSE_B>
{{response_b}}
</RESPONSE_B>
```

This rubric is a *prompt artifact itself* — the Prompt Engineer owns it, versions it, reviews it (mod-105 chapter 06 applies), and includes its version string in the delta report.

## Sample size for a pairwise run

Two defensible numbers:

- **50 cases** — the smallest sample at which a 60/40 split is usefully different from a 50/50 tie to a casual eye. Use for routine prompt-change gates where the author expects a decisive variant.
- **200 cases** — the sample where even a 55/45 split is meaningful, and per-cohort subsampling (chapter 02's stratification) starts producing stable sub-group estimates. Use for major variant changes, model swaps, or when a 50-case run came back ambiguous.

Statistical power beyond this — bootstrap confidence intervals, win-rate significance testing, power analysis — defers to `ai-eval-engineer` (chapter 07). A Prompt Engineer reports wins / losses / ties against a 50 or 200 sample, flags runs that look close to 50/50, and does not pretend to significance they have not computed.

## Choosing between pairwise and absolute

Pairwise is the default. Absolute scoring is still the right tool in three scenarios:

- **Single-variant safety eval.** You want to know whether a prompt passes a safety criterion, not whether it is *preferred* over another prompt. Use absolute pass/fail per case.
- **Multi-variant tournaments.** When comparing more than two variants, pairwise still works but scales quadratically. For *N* ≥ 4 variants, run a single-elimination bracket (chapter 05 shows the Promptfoo setup), or fall back to absolute scoring with the understanding it is noisier.
- **Tracking production quality over time.** A rolling absolute score on the current production variant gives you a trend line. Chapter 06 revisits this when the regression ratchet turns an absolute score drop into an investigation trigger.

## Re-calibrating against humans

A pairwise rubric graded by an LLM is a proxy for a pairwise rubric graded by humans. Every ~6 months, or when a judge-model swap is proposed, re-calibrate:

- Draw a stratified 50-case subsample from the last six months of pairwise runs.
- Have two or more trained human raters grade them with the same rubric.
- Compute judge-vs-human agreement. If agreement is below ~70% on non-tie votes, the rubric or the judge is drifting; rewrite or swap.

The *infrastructure* for this calibration is `ai-eval-engineer`'s job — they are the role that owns judge-vs-human calibration at corpus scale. A Prompt Engineer initiates the recalibration, sits on the panel, and acts on the result at the rubric-authoring altitude.

## Summary

- Pairwise SxS is the default preference eval; absolute scoring is a fallback.
- Four calibration failure modes — position bias, length bias, verbosity bias on the judge, model-family preference — each has a documented defence that goes into the rubric and the harness configuration.
- A defensible rubric has six sections: task, pass criteria, preference ordering, tie definition, length defence, output format. It fits on one page.
- Randomise order, allow and expect ties, length-match where practical, judge with a model from a different family than the variants.
- Default sample 50; major changes 200. Deeper statistical work defers to the eval-engineer peer.
- Re-calibrate the judge against humans on a semi-annual cadence; the infrastructure for this lives with `ai-eval-engineer`, not with this role.
