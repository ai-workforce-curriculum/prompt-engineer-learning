# exercise-03: Promptfoo Sweep Across Prompt Variants × Models × Decoding Configs

**Estimated effort:** 2 hours

## Objective

Stand up a [Promptfoo](https://www.promptfoo.dev/docs/intro/) sweep configuration that runs the golden set from exercise-01 and (if you have one) the pairwise rubric from exercise-02 across *N* prompt variants × *M* models × *K* decoding configurations, and produces a report with per-cell pass rates, per-tag breakdowns, latency, and cost. Wire the sweep into CI as a required-status-check on prompt-file changes.

Reinforces chapter 05 ("Running Eval Sweeps With Promptfoo, Braintrust, Humanloop, and LangSmith").

## Prerequisites

- Finished chapter 05.
- The golden set from exercise-01 at `evals/<feature>/goldens-v1.yaml`.
- The pairwise rubric from exercise-02 at `evals/<feature>/rubrics/pairwise-v1.md` (optional but recommended).
- At least two prompt variants (`v1_0_0`, `v1_1_0`) checked in as separate files.
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) installed: `npm install -g promptfoo`, or run via `npx promptfoo`.
- API keys for at least two provider families (one for the production model, one for a cross-family alternative). The sweep is moot if you sweep only one family.

## Steps

1. **Project layout.** Create (or extend) an `eval/` directory in your feature repo with the structure from chapter 05:
   ```
   eval/
   ├── promptfooconfig.yaml
   ├── prompts/
   │   ├── v1_0_0.yaml
   │   └── v1_1_0.yaml
   ├── goldens/support-handoff-v1.yaml   # from exercise-01
   ├── regressions/                      # will fill in exercise-05
   └── rubrics/pairwise-v1.md            # from exercise-02
   ```
   Pin the two prompt variants as separate files, not two cells in one YAML — the harness cache keys off file identity.

2. **Author `promptfooconfig.yaml`** that sweeps:
   - **Variants:** `v1_0_0`, `v1_1_0`.
   - **Models:** production model plus one cross-family alternative. Pin the full version suffix (e.g., `claude-sonnet-4-6`, `gpt-5`, `gemini-2.5-pro`). Never use "latest" aliases.
   - **Decoding configs:** at minimum `temperature=0, max_tokens=<feature-appropriate>`. If your production feature ships at non-zero temperature, add that config too.
   - **Judge model** (`defaultTest.options.provider`): a model from a *third* family (chapter 03 defence against model-family preference).
   The chapter-05 worked example is a ready template.

3. **Run the sweep locally:**
   ```
   promptfoo eval \
       --config eval/promptfooconfig.yaml \
       --output eval/reports/local-$(date +%Y-%m-%d).json
   promptfoo view eval/reports/local-$(date +%Y-%m-%d).json
   ```
   Capture the report; read every failing case by hand.

4. **Verify the per-cell report** contains (per variant × model × decoding × tag):
   - Golden pass rate.
   - Per-criterion pass rate (decomposed).
   - Pairwise win rate against `v1_0_0` (if the pairwise rubric is wired in).
   - Latency p50 / p95.
   - Token cost per case.
   - Per-tag breakdowns (your stratification taxonomy from exercise-01).
   If any of these is missing, either extend the config or write a small post-processing script that augments the Promptfoo report; chapter 05 names all of these as non-negotiable.

5. **Measure the golden-set noise floor.** Re-run the sweep against `v1_0_0` only, five times, under different seeds (or judge-model instances if the judge is non-deterministic). Compute the standard deviation of the pass rate across the five runs. Record it as `eval/reports/noise-floor-v1_0_0.yaml`. This is the band chapter-04 and mod-105 chapter-04 use to decide whether a delta is real.

6. **Sweep decoding temperature deliberately.** Add a third decoding config (e.g., `temperature=0.7`) to one variant's run. Compare the pass rate at `temp=0` vs `temp=0.7`. Note the delta in the report. For feature paths that ship at non-zero temperature, this measurement is required; chapter 05 motivates why.

7. **Wire the sweep into CI.** Author a GitHub Actions workflow (or GitLab CI / your platform's equivalent) following the chapter-05 sketch. Minimum behaviour:
   - Trigger on PRs that change files under `prompts/` or `eval/`.
   - Run `promptfoo eval` against the config.
   - Fail the job if the regression-fixture pass rate on any proposed variant drops below 1.00 (chapter-06 and mod-105 chapter-04 rule). Even if you haven't written the regression set yet, write the gate — exercise-05 will fill it.
   - Comment the delta against `main` on the PR (Promptfoo's GitHub Action can do this; or post the JSON diff).

8. **Test the CI gate** by opening a deliberately-broken PR — e.g., a prompt that drops a required field — and confirming the gate fails loud. Remove the broken PR; keep the evidence (screenshot or run URL) in `eval/reports/`.

9. **Write a one-page sweep narrative** at `eval/reports/README.md`:
   - What the sweep covers (variants, models, decoding configs).
   - The noise-floor result.
   - The per-cell headline numbers.
   - One observation that surprised you — a cohort regression, a model-specific gap, a latency outlier. The surprise is the signal; if nothing surprised you, you did not sweep widely enough.

## Acceptance criteria

- `eval/promptfooconfig.yaml` sweeps at least 2 variants × 2 models × 1 decoding config, with a third-family judge and pinned model IDs.
- The sweep runs locally without manual intervention and emits a JSON report under `eval/reports/`.
- Per-tag pass rates are reported, not just aggregate.
- The golden-set noise floor is recorded under `v1_0_0` across 5 re-runs.
- One deliberate temperature sweep is reported.
- A CI workflow runs the sweep on PRs that touch prompt or eval files and enforces the regression-fixture gate (even if the regression file is still empty, the gate shape is present).
- A broken PR has been tested against the CI gate; evidence is captured.
- `eval/reports/README.md` names the sweep's surprise.

## Stretch goals

- **Second harness.** Mirror the same eval in [Braintrust](https://www.braintrust.dev/docs) or [LangSmith](https://docs.smith.langchain.com/) — this previews exercise-04. Report where the two harnesses agree and where their default behaviour differs (judge invocation defaults, caching semantics, cost accounting).
- **Three-variant tournament.** Add `v1_2_0` (another candidate) and run a pairwise bracket. Report the win-matrix.
- **Cache-invalidation audit.** Modify one line of `v1_1_0`'s prompt. Confirm the harness invalidates only the `v1_1_0` cells and re-uses the cached `v1_0_0` cells. If it over-invalidates, you are burning API budget; investigate.
- **Judge-model swap.** Re-run the sweep with a different judge model (same third family, different version). Report how the pairwise win rate shifts. Previews the chapter-07 judge-swap cooperation surface.
- **Cost accounting.** Instrument the report with per-case token cost. Identify the three cases with the highest cost under `v1_1_0`. If any are low-information, prompt-length optimisation may be warranted — but not before the eval delta passes.
