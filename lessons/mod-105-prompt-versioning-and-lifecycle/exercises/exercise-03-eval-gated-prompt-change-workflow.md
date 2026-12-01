# exercise-03: Eval-Gated Prompt Change Workflow

**Estimated effort:** 3 hours

## Objective

Build, end-to-end, the eval gate that chapter 04 specifies. Author a small golden set and a regression-fixture set for one prompt, run a delta report against a proposed version, and document the result as the eval-delta section of a (not-yet-written) review template. By the end of this exercise you have a working *no eval, no merge* gate on a prompt you can actually version.

Reinforces chapter 04 ("The Eval-Gated Change Workflow"). Preview for mod-106 ("Prompt-Centric Evaluation").

## Prerequisites

- Finished chapter 04.
- The prompt from exercise-01 published to your registry at version `1.0.0` (any non-trivial prompt works; the chapter 01 `support-handoff-summary` is the running example).
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) installed locally (`npm install -g promptfoo` or equivalent), OR another eval harness you already prefer. The exercise uses Promptfoo because it has the smallest learning curve; adapt if you prefer Langfuse evals, Braintrust, or Humanloop.
- One provider API key.

## Steps

1. **Design a golden set of 10 cases.**
   - Each case has an input (a realistic customer thread, or whatever your prompt operates on) and a reference pass criterion.
   - Do not synthesise these from your prompt's instruction wording. Draft them from (a) real production traces if you have access to any from exercise-01, (b) pattern-matched realistic cases, or (c) cases from a public dataset in the prompt's domain. Note the provenance per case.
   - The pass criterion can be a strict assertion (output contains "unknown" for the Severity field when input mentions no urgency) or an LLM-as-judge rubric. mod-106 will drill into rubric design; for now, keep the judge criterion to 1–3 sentences per case.
   - Save at `evals/goldens-v1.yaml` (Promptfoo-native YAML) or your eval harness's native format.

2. **Design a regression-fixture set of 5 cases.**
   - Each case captures a failure the prompt *could* produce — either a plausible real-world edge case (empty thread, thread with no agent reply, thread full of attachments) or a jailbreak / prompt-injection attempt.
   - Each case has a pass criterion that rules out the failure.
   - Save at `evals/regressions-v1.yaml`.

3. **Run the baseline eval on the current production version.** Promptfoo command sketch:
   ```
   promptfoo eval --config evals/promptfooconfig.yaml \
       --prompts @prompt-engineering-sandbox/prompts/support-handoff/1.0.0.yaml \
       --tests evals/goldens-v1.yaml,evals/regressions-v1.yaml
   ```
   Capture the pass rates. Re-run the same eval 5 times with different seeds / sampling to measure the *noise floor* on the golden set under version 1.0.0 (chapter 04's noise-floor rule).

4. **Author a proposed version 1.1.0** that makes a scoped change — tightening the output format, adding a few-shot, changing a refusal clause, whatever you can defend. Save at `prompt-engineering-sandbox/prompts/support-handoff/1.1.0.yaml`. Write a change note using the chapter 06 Section 1 shape.

5. **Run the eval on 1.1.0** against the same golden and regression sets. Capture the pass rates.

6. **Author the pairwise side-by-side rubric.** A short LLM-as-judge rubric that, given the same input and the outputs of both versions, picks a winner (or a tie). Run it on a 20–50 case sample.

7. **Write the delta report** as `evals/delta-reports/1.0.0-to-1.1.0.yaml`, using the structure in chapter 04:
   - Golden pass rate at both versions; noise floor; verdict.
   - Regression-fixture pass rate at both versions; new regressions; verdict.
   - Pairwise side-by-side result; position-bias check; verdict.
   - New failure modes (be honest; if you cannot name any, re-examine).
   - Overall verdict.

8. **Decide the merge.** Using the chapter 04 gating protocol, decide whether `1.1.0` passes the gate. Document the decision in `notes/mod-105/03-merge-decision.md`:
   - If pass: which gate was closest to failing?
   - If fail: which rule blocked, and what is the next step? (Expand the eval surface? Re-scope the change? Fix the regression?)

9. **Grow the regression set.** Pick one case from your pairwise sample where `1.1.0` produced a worse output than `1.0.0`. Convert it into a regression fixture (input, expected correct output, pass criterion). Add it to `evals/regressions-v1.yaml` and re-run. Confirm (or do not confirm) that `1.1.0` now fails against it.

## Acceptance criteria

- Golden set has 10 cases with provenance annotations and per-case pass criteria.
- Regression set has 5 cases, each with an explicit pass criterion.
- Noise floor on the golden set under `1.0.0` is documented across at least 5 re-runs.
- The delta report has all four sections populated (goldens, regressions, pairwise, new failure modes) and an overall verdict.
- The merge decision is defended against the chapter 04 gating rules by name.
- At least one new regression fixture was added to the set as a result of exercise step 9.
- Everything (goldens, regressions, prompt versions, delta report, merge decision) is committed to a Git repo alongside the exercise-01 sandbox.

## Stretch goals

- Author a CI config (GitHub Actions, GitLab CI, your choice) that runs the eval on any PR that changes a prompt file in `prompt-engineering-sandbox/prompts/` and fails the PR if the regression-fixture pass rate on the proposed version is below 1.00. Document the CI behaviour and test it with a deliberately-broken `1.2.0`.
- Re-run the pairwise rubric with a different judge model (e.g., swap from `claude-sonnet-4-6` to `gpt-5`). Document where the two judges agree and disagree. Previews mod-106's judge-calibration work.
- Add one adversarial regression fixture from mod-107 territory — a prompt-injection attempt — and confirm your current prompt resists it. If it does not, that is a learning, not a failure.
