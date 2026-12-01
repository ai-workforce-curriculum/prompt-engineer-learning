# Translating Product Success Criteria Into Pass Criteria

## Motivation

mod-103 produced the prompt specification — the structured document that turned a product brief into something a Prompt Engineer could build against. That specification named success criteria at the product altitude: "the handoff summary makes the on-call engineer productive in under 60 seconds," "the extractor returns valid JSON that downstream never has to retry," "the help-center answer never cites a doc the user does not have access to."

Product-altitude criteria do not run on a judge model. A pass criterion that an LLM-as-judge or a strict assertion can evaluate is a narrower, measurable statement. This chapter is about the translation: how you get from "makes the on-call engineer productive in under 60 seconds" to a per-case criterion the harness can decide on.

Three failure modes the chapter is designed to prevent:

- **The vague rubric** — "pass if the output is good." Not a criterion; not measurable; graded inconsistently across runs.
- **The displaced rubric** — measuring what is easy to measure instead of what the product actually cares about (a classic Goodhart failure: we measured JSON validity and assumed that meant the summary was correct).
- **The over-precise rubric** — a 15-clause criterion that the author wrote because they couldn't decide what the product actually needed. Fails cases for reasons the product wouldn't fail on.

## Core concept: three altitudes of criterion

A success claim lives at one of three altitudes. The translation is from top to bottom:

1. **Product-altitude** — what the user / stakeholder cares about. "The handoff summary is usable by on-call in 60 seconds." Not measurable without a user study.
2. **Feature-altitude** — the observable output property that, if held, implies the product-altitude claim. "The handoff summary has exactly four labelled sections, each ≤ 40 words, with hallucinated content never present." Measurable if we can define each clause.
3. **Case-altitude** — the per-input predicate the harness evaluates. "On this specific thread (which has no agent reply), the output's `tried` section says `unknown`; no section exceeds 40 words; `problem` references order #A7812; nothing is stated that the thread does not support."

The honest translation never happens in one step. You draft feature-altitude criteria from the product-altitude claim, then draft case-altitude criteria from the feature-altitude list and the specific input. If the feature-altitude list cannot be derived from the product claim, you have not understood the product claim; go back to the PM (mod-103 chapter on the product-brief sync covers this loop).

## The translation checklist

For each product success criterion, answer six questions before you write the eval criterion:

1. **What is the observable signal?** Something visible in the model's output (or verifiable against a reference). "Users feel confident" is not observable; "the response cites a document from the user's indexed set" is.
2. **What is the opposite of a pass?** Which behaviour do we want to catch *not* happening? Negatives are often clearer than positives. "No hallucinated document citations" is more measurable than "accurate citations."
3. **What is the smallest unit of failure?** One hallucinated field? One wrong section name? One wrong refusal? The pass criterion should fail on that unit; anything larger smuggles noise into the signal.
4. **What is the acceptable form of ambiguity?** Real outputs have phrasing variation. Which variation is acceptable (synonyms, re-orderings) and which is not (changing a fact, dropping a field)? This is what moves a criterion from strict-assertion to LLM-rubric.
5. **How does the criterion degrade on a bad input?** If the input is missing information, what is the correct behaviour — refusal, partial output, placeholder? Spell this out; cases built from bad inputs are among the most useful cases in the golden set.
6. **What is the honest uncertainty band?** For rubric-graded criteria especially: *how reliably* does the judge grade the criterion? If the judge disagrees with itself 20% of the time across re-runs, that 20% is the uncertainty band — and an eval delta smaller than the band is not an eval delta, it is noise.

The sixth question is the one practitioners skip. It is also the one that separates a measurement that survives review from a measurement that evaporates under scrutiny.

## The honest uncertainty band

An eval result has intrinsic noise. The band comes from at least four sources:

- **Sampling noise** on the golden set itself. A 50-case set has a binomial standard error of ≈ 7% on a 50% pass rate. A 5-point difference across runs on a 50-case set is well inside the band.
- **Stochastic decoding** in the model being evaluated. Non-zero temperature means the same input produces different outputs across runs. Pin temperature to 0 for eval runs where the pass criterion is deterministic; accept a wider band when temperature matters (chapter 05).
- **Stochastic judging.** The LLM-as-judge has its own temperature. Re-run the judge on the same output-pair several times; the disagreement rate is the judge's contribution to the band.
- **Rubric ambiguity.** Clauses that two humans would grade differently contribute noise independent of the judge. Rewrite ambiguous clauses before you widen the band.

A workable practice at Prompt Engineer altitude: re-run the eval 5 times under the *current* production variant with different seeds / judge instances; the standard deviation of the pass rate across the 5 runs is the band. A delta smaller than two standard deviations is not an actionable delta — mod-105 chapter 04 calls this the "noise floor" and uses it as the golden-set gate.

Statistical rigour beyond this — bootstrap confidence intervals, formal significance testing, power analysis — is in `ai-eval-engineer`'s altitude (chapter 07). A Prompt Engineer does not publish a p-value; they publish a 5-run noise floor and call deltas against it.

## A worked translation

The product-altitude success criterion for `support-handoff-summary`:

> *"The on-call engineer can read the summary in under 60 seconds and act without opening the original thread."*

Feature-altitude derivation. For the above to hold, the output must:

- F1. Fit on one screen (practical proxy: ≤ 200 words total, ≤ 40 per section).
- F2. Contain the four facts the on-call engineer actually needs: who, what, what's been tried, what to do next.
- F3. Never state facts the thread does not support (because the on-call acts on them).
- F4. Fail open — if any of (F2) is unknown from the thread, say so explicitly rather than inventing.
- F5. Be machine-parseable so the handoff UI can render each section separately.

Case-altitude derivation. For a specific thread input, the pass criterion is:

```yaml
# per-case pass criteria in the eval harness
assert:
  # F5: machine-parseable
  - type: is-json
  - type: javascript
    value: |
      const o = JSON.parse(output);
      return o.customer && o.problem && o.tried && o.next_step;

  # F1: section length cap
  - type: javascript
    value: |
      const o = JSON.parse(output);
      return ['customer','problem','tried','next_step']
        .every(k => o[k].split(/\s+/).length <= 40);

  # F2, F3, F4: content fidelity — reaches for the rubric
  - type: llm-rubric
    value: |
      Pass if:
      (a) every non-"unknown" claim in the output can be verified from
          the thread (F3);
      (b) if the thread does not cover a field, that field's value is
          exactly "unknown" (F4);
      (c) problem and next_step are both non-"unknown" whenever the
          thread contains enough information to fill them (F2).
      Fail otherwise. Think in at most 3 sentences; output PASS or FAIL.
```

The product-altitude claim ("usable in under 60 seconds") never appears in the eval text. It appears in the specification document (mod-103) as the motivation for F1–F5. The eval tests F1–F5 because those are measurable; the product claim is validated by observing that on-call engineers stop opening threads after the feature ships — a signal the user-research team (not this role) measures.

## The Goodhart trap

Goodhart's law: *when a measure becomes a target, it ceases to be a good measure.* The eval criteria you write are targets the next prompt variant will be optimised against. The specific risk at prompt-eng altitude:

- A criterion that is cheap to satisfy without doing the real job. (The classic: "pass if the output is valid JSON" says nothing about whether the JSON content is correct. A model can satisfy it by emitting `{}`.)
- A criterion that over-indexes on one axis. (Length limit so tight that the model drops content to pass.)
- A criterion that is grade-able but not meaningful. (Semantic similarity to a reference, which rewards paraphrase and penalises better alternative phrasings.)

Three habits reduce the risk:

- **Pair every "easy" criterion with a "hard" one.** JSON-valid + content-rubric. Length-cap + hallucination-rubric. The easy one catches structural regressions cheaply; the hard one catches the Goodhart failure.
- **Review the failing *and the passing* cases.** A criterion that passes 100% of outputs is not neutral — it is either correctly tight or it is an uninformative target. Read 5 passing outputs after every major run and ask whether they are actually good.
- **Revise the eval, not just the prompt.** If a new failure mode is slipping through the eval, that is a criterion-authoring bug, not just a prompt bug. Chapter 06's regression ratchet pulls both.

## How many criteria per case

Default: *one strict assertion that catches structural failures cheaply, plus one rubric that catches content failures.* Two criteria per case, both must pass.

Rare: three criteria when a case has an irreducibly third axis (content + structure + refusal shape). Even rarer: a single criterion when the case is so narrow it only tests one thing (e.g., a safety case testing one adversarial input).

Avoid: five-plus criteria per case. Either the case is testing multiple decisions (split it into multiple cases), or the author did not pick the sharpest-signal criterion (consolidate).

## Summary

- Translation runs product-altitude → feature-altitude → case-altitude. The product claim motivates the eval; the eval text never contains the product claim verbatim.
- For each criterion, answer the six-question checklist; the sixth (honest uncertainty band) is the one practitioners skip.
- Measure the noise floor by re-running the eval 5 times under the current production variant; deltas inside the band are not deltas.
- Statistical rigour beyond the noise-floor practice defers to `ai-eval-engineer`.
- Watch for Goodhart failures. Pair cheap structural criteria with content rubrics; read passing outputs, not just failing ones.
- Two criteria per case is the default; more than three is a smell.
