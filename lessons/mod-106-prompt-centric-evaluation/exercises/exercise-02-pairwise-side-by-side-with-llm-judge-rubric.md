# exercise-02: Pairwise Side-by-Side With an LLM-as-Judge Rubric

**Estimated effort:** 2 hours

## Objective

Author a one-page pairwise SxS rubric that defends against the four calibration failure modes named in chapter 03 — position bias, length bias, verbosity bias on the judge, model-family preference. Run the rubric against two variants of your prompt on a 30-case sample and produce a pairwise result (wins / losses / ties) plus a defence against each bias.

Reinforces chapter 03 ("Pairwise Side-by-Side With an LLM-as-Judge"). Consumes the golden set from exercise-01. Feeds exercise-03's full sweep.

## Prerequisites

- Finished chapter 03.
- The golden set from exercise-01 committed to a repo.
- At least two prompt variants of the same feature — e.g., your current production `1.0.0` and a proposed `1.1.0` with a scoped change (tighter output constraint, added few-shot, revised refusal clause).
- API access to at least three model families (one for each of: variant-under-test, cross-family alternative, judge). The chapter-03 defence against model-family preference needs a third-family judge.

## Steps

1. **Draft the rubric** at `evals/<feature>/rubrics/pairwise-v1.md`, following the chapter-03 six-section template:
   1. Task description.
   2. Pass criteria for an individual response.
   3. Preference ordering across criteria.
   4. Tie definition.
   5. Length defence clause.
   6. Reasoning-budget cap and output format.
   The target is one page. If it doesn't fit, you probably doubled a criterion into both sections 2 and 3; reconcile.

2. **Name the four defences explicitly**, in a `defences:` block in the file. For each failure mode (position, length, verbosity, model-family), one sentence: which section of the rubric or which harness configuration prevents it. A reviewer will grade this block directly.

3. **Pick 30 cases** from the golden set — stratified across your disposition and length tags — to run pairwise. Pairwise SxS on the full set is fine too; 30 is the minimum for the exercise.

4. **Pick the judge model** from a family different from both the variant model and (if different) the cross-family alternative. Document the choice and the reasoning. If your prompt runs on Claude in production, a defensible default is `gemini-2.5-pro` or `gpt-5`-family. Record the exact model ID (version suffix included — mod-104 discipline).

5. **Run the pairwise sweep.** Any mechanism — a scratch script, Promptfoo's comparison mode, a cell in a notebook — is fine as long as it does three things:
   - **Randomises presentation order** per case (A-first half the time, B-first the other half).
   - **Double-runs each case** under both orderings and only counts a decisive win when the judge picks the same variant both times (chapter 03 position-bias defence).
   - **Blinds the judge** to which model produced which output (labels are `Response A` / `Response B`, not model names).

6. **Record per-case output lengths** alongside the verdicts. A length table (mean / median / max per variant) is part of the chapter-03 defence against length bias.

7. **Compute and report:**
   - Wins for variant A, wins for variant B, ties.
   - Agreement rate between the two orderings (should be high if the rubric is well-designed; low agreement means the judge is flipping on order, which is diagnostic).
   - Length statistics per variant.
   - The judge's reasoning on 5 representative cases (3 wins, 2 ties). Read them; if the reasoning cites criteria that are not in the rubric, the judge is improvising and the rubric needs tightening.

8. **Write a one-page defence note** at `evals/<feature>/rubrics/pairwise-v1-defence.md`:
   - Position bias: cite the double-run result and the randomisation.
   - Length bias: cite the length statistics; argue why the length gap (if any) does not confound the winner.
   - Verbosity bias on the judge: cite the reasoning-budget cap in the rubric and show one sample reasoning that respected it.
   - Model-family preference: cite the judge model and its family vs. the variant families.

9. **Pick one defence that failed or almost failed** (e.g., ordering flipped the verdict on 3 cases, length gap is 1.6×, judge reasoning blew past the budget on 4 cases). Write what you would change about the rubric or harness configuration to tighten it. If none of the four defences had any wobble, you did not run enough cases or the rubric is too lax — be honest about which.

10. **Commit the rubric, the defence note, the per-case results (JSON or YAML), and a short README.**

## Acceptance criteria

- `rubrics/pairwise-v1.md` is one page, follows the chapter-03 six-section template, and includes an explicit `defences:` block mapping each failure mode to a section or harness setting.
- Pairwise results are produced on at least 30 cases with randomised presentation order and double-run verdicts.
- The judge model is from a family different from the variant models and is documented with its exact model ID.
- A length table per variant (mean / median / max output length) is reported alongside the pairwise results.
- The defence note addresses all four failure modes with specific evidence from the run — not generic prose.
- At least one defence is documented as "almost failed" with a concrete proposed tightening. (If everything is green, state so explicitly and justify.)
- Everything is committed to the feature's eval directory.

## Stretch goals

- **Second judge.** Re-run the pairwise sweep with a judge from yet another family (e.g., swap `gemini-2.5-pro` for `claude-opus-4-7`). Report the agreement rate on non-tie votes. If it is below 70%, the rubric or one judge is drifting; name which.
- **Rubric A/B.** Author a deliberately weaker rubric (one that omits the length-defence clause, for example) and run the sweep with it. Show how the result changes. A good argument for every clause is one where removing the clause changes the verdict in a documented way.
- **Human calibration spot-check.** Have a teammate rate 10 of your pairwise cases with the same rubric. Compute judge-vs-human agreement. This previews the chapter-07 cooperation surface with `ai-eval-engineer`.
- **Edge-case probing.** Author one case designed to trigger length bias deliberately (e.g., a correct terse answer vs. a verbose one that restates the input). Confirm your rubric catches it. This is the regression ratchet's early surface for rubric-quality bugs.
