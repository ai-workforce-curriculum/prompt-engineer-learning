# exercise-04: Braintrust (or LangSmith / Humanloop) Eval Harness Setup

**Estimated effort:** 2 hours

## Objective

Re-run the exercise-03 Promptfoo sweep on a *different* eval harness — one of [Braintrust](https://www.braintrust.dev/docs), [LangSmith](https://docs.smith.langchain.com/), or [Humanloop](https://humanloop.com/docs) — to prove that the eval artifacts (golden set, pairwise rubric, regression set) are portable across tools, and to experience first-hand where the three harnesses diverge in default behaviour.

Reinforces chapter 05's harness-neutral stance. The learning objective here is not to prefer one tool; it is to confirm the *artifacts* are the first-class product and the *harnesses* are swappable infrastructure.

## Prerequisites

- Finished chapter 05.
- Exercise-03 complete, with a working Promptfoo config and a produced report.
- An account on one of:
  - [Braintrust](https://www.braintrust.dev/) — SaaS, evals-first.
  - [LangSmith](https://smith.langchain.com/) — SaaS, LangChain ecosystem.
  - [Humanloop](https://humanloop.com/) — SaaS, prompt-management + eval hybrid.
  The free tier of each is sufficient.
- The same API keys and model access from exercise-03.

## Steps

1. **Pick a target harness** and document the choice at `eval/<harness>/README.md` with one paragraph: why this one, what you are expecting to be different from Promptfoo.

2. **Port the golden set** from `eval/goldens/support-handoff-v1.yaml` into the target harness's native format.
   - Braintrust: a dataset (via `braintrust` SDK or the Dataset UI). Each row is one case.
   - LangSmith: a dataset (via `langsmith` SDK or the UI). Each example has `inputs` and optional `outputs`.
   - Humanloop: an evaluation dataset.
   Keep a mapping note: Promptfoo's `vars` → target harness's `inputs`; Promptfoo's `assert` → target harness's evaluators / scorers.

3. **Port the pass criteria.** The three forms in chapter 02 map as follows:
   - Strict assertion: each harness has a code-based scorer. Author each as a Python function in the target harness's conventions.
   - Reference match: use the harness's built-in semantic-similarity scorer (if any) or a judge-based rubric.
   - LLM-rubric: each harness has a judge-based scorer; translate the rubric text.
   Document any clauses you could not port — those are a boundary-of-the-harness finding.

4. **Port the pairwise rubric** from exercise-02 into the harness's pairwise mode (Braintrust: pairwise eval mode; LangSmith: pairwise comparison evaluator; Humanloop: their comparison workflow).

5. **Pin the models** — same model IDs, same decoding config, same judge model as exercise-03. If the harness wants to inject its own defaults for any of these, override them. Reproducibility across harnesses is the whole point.

6. **Run the sweep.** Capture the result under `eval/<harness>/reports/`.

7. **Compare the two reports** cell-by-cell (`eval/reports/<promptfoo-report>.json` vs the target harness's export). Author a one-page comparison at `eval/<harness>/comparison.md`:
   - Headline pass rates: should match within the noise floor you measured in exercise-03. If they do not, name three possible reasons (judge non-determinism, different default temperature, scorer semantics, model-ID resolution).
   - Pairwise results: should match within the position-bias noise. Report any disagreement.
   - Per-tag breakdowns: do both harnesses support your tag taxonomy? If not, name the gap.
   - Latency and cost: if the harness exposes these, record them; if not, that is a finding.

8. **List five divergences between Promptfoo and your target harness** in `comparison.md`. For each, mark whether it is: a feature gap (the harness doesn't do X), a defaults difference (both support X but one defaults it differently), or a semantics difference (same name, different behaviour). The chapter-05 non-negotiables are a good spine to walk along.

9. **Commit the harness config, the mapping notes, the reports, and the comparison document.**

## Acceptance criteria

- `eval/<harness>/` contains the target harness's config / dataset / evaluator definitions, derived from the exercise-03 artifacts.
- The target harness produces a report on the same 20 golden cases plus the same pairwise 30-case sample.
- Headline pass rates match exercise-03's within the noise floor; any larger gap is explained in writing.
- The pairwise win-rate matches exercise-03's within the position-bias noise.
- `comparison.md` lists 5 concrete divergences between Promptfoo and the target harness, each classified as feature gap / defaults / semantics.
- At least one divergence is surfaced as a *risk* — a place where porting an eval between harnesses could change the gating verdict without the author noticing.
- All configs are checked in; no run artifacts live only in the hosted service.

## Stretch goals

- **Third harness.** Repeat the port on a third harness. Three-way comparison exposes defaults the two-way does not.
- **CI integration.** Wire the target harness into the same CI job as Promptfoo (chapter 05 CI sketch). Both report on the same PR; the required-status-check is their *intersection* — a PR passes only if both agree. This is a defensible setup when transitioning harnesses mid-feature.
- **Judge calibration drift.** Run the pairwise eval on the same 30 cases three times across a week. Report how much the pairwise win rate drifts in the hosted harness (where you may not control the judge's underlying model version). Previews a chapter-07 concern: harness-owned judge updates are a drift signal the Prompt Engineer must track.
- **Harness-neutral artifact format.** Propose a YAML schema (sketched, not implemented) that both Promptfoo and your target harness could consume directly for the golden set. Where does each harness's format resist the schema? That is the real portability boundary.
