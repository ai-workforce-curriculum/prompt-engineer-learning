# Running Eval Sweeps With Promptfoo, Braintrust, Humanloop, and LangSmith

## Motivation

The golden set (chapter 02), the pairwise rubric (chapter 03), and the per-case pass criteria (chapter 04) are text files until a harness runs them. The harness's job is to execute *N* prompt variants against *M* models under *K* decoding configurations across the entire eval surface, collect per-cell outputs, grade each output against the pass criteria, and emit a report the Prompt Engineer can read.

Four credible harnesses cover the Prompt Engineer altitude: [Promptfoo](https://www.promptfoo.dev/docs/intro/), [Braintrust](https://www.braintrust.dev/docs), [Humanloop](https://humanloop.com/docs), and [LangSmith](https://docs.smith.langchain.com/). Each is actively maintained and each has a documented eval loop. Pick one, learn it end-to-end, and the techniques transfer; this chapter uses Promptfoo as the worked example because its config is the most readable on the page and it has the smallest learning curve. The exercise (exercise-04) asks you to re-run one eval in Braintrust or LangSmith to confirm the portability.

## Core concept: one eval run, three sweep axes

A run of the harness fixes a golden set and a regression set, and sweeps three axes:

1. **Prompt variant.** The thing being compared. `v1.0.0` (current prod), `v1.1.0` (candidate), plus any longer-term experiments.
2. **Model.** Pinned model IDs including version suffix (mod-104's discipline). At minimum: the production model, plus one cross-family alternative (so you can tell "the prompt regressed" from "the model regressed").
3. **Decoding config.** Temperature, top_p, max_tokens, seed. Temperature 0 (or seed-pinned) is default for eval; non-zero only when the production feature uses non-zero and the variability is part of the behaviour.

The output is a grid: *variant × model × decoding-config × case → output + per-criterion verdict*. Per-cell metrics include pass rate, average latency, average token cost, and (for the pairwise sweep) win rate against a baseline.

The full-grid report is the artifact mod-105 chapter 04 calls the "delta report" and gates the prompt change on. This module authors it; mod-105 wires it into the gate.

## What the harness must give you

Non-negotiable features for a Prompt Engineer:

- **Declarative config in VCS.** The run is reproducible from a config file checked into the repo. Not a cell in a hosted UI, not a one-off script. Every sweep run can be re-done by someone else from the config alone.
- **Pinned model IDs.** The config pins `claude-sonnet-4-6` (or whatever), not `claude-latest`. The eval report records the exact ID that was called.
- **Per-case assertions in multiple forms.** Strict assertions, reference-match, LLM-as-judge rubrics (chapter 04). The three forms compose.
- **Pairwise comparison mode.** First-class support for pairwise SxS with a judge model (chapter 03). Position-randomisation ideally built in.
- **Caching with invalidation keys.** Re-running an eval does not re-call the model on unchanged (prompt, input, model, decoding) cells. The cache key must include the prompt text — a change to the prompt invalidates its row.
- **Report diffing.** Two runs can be compared cell-by-cell. The diff is what the delta report in mod-105 chapter 04 attaches to a change.

Nice-to-have: web viewer for failing cases, Slack/webhook alerts, CI integration. These are productivity multipliers, not gating features.

## Promptfoo as the worked example

[Promptfoo](https://www.promptfoo.dev/docs/intro/) is an open-source eval runner (BSD-2-Clause) that fits the shape above. Install:

```
npm install -g promptfoo
```

Project layout for the running `support-handoff-summary` feature:

```
eval/
├── promptfooconfig.yaml           # the sweep config
├── prompts/
│   ├── v1_0_0.yaml                # current production variant
│   └── v1_1_0.yaml                # candidate variant
├── goldens/
│   └── support-handoff-v1.yaml    # 42 cases from chapter 02
├── regressions/
│   └── support-handoff-v1.yaml    # 8 fixtures from chapter 06
└── rubrics/
    └── pairwise-v2.md             # chapter 03 pairwise rubric
```

The sweep config:

```yaml
# eval/promptfooconfig.yaml
description: >
  support-handoff-summary sweep.
  Variants: v1.0.0 (prod), v1.1.0 (candidate).
  Models: claude-sonnet-4-6 (prod), gpt-5 (cross-family).
  Decoding: temperature=0, max_tokens=1024.

prompts:
  - file://prompts/v1_0_0.yaml
  - file://prompts/v1_1_0.yaml

providers:
  - id: anthropic:messages:claude-sonnet-4-6
    config:
      temperature: 0
      max_tokens: 1024
  - id: openai:chat:gpt-5
    config:
      temperature: 0
      max_tokens: 1024

tests:
  - file://goldens/support-handoff-v1.yaml
  - file://regressions/support-handoff-v1.yaml

defaultTest:
  options:
    provider:
      # judge model from a *third* family (chapter 03, model-family defence)
      id: google:gemini-2.5-pro
      config:
        temperature: 0

outputPath: eval/reports/
```

Two Promptfoo mechanisms the Prompt Engineer uses heavily:

- **`assert: type: llm-rubric`**, with a rubric string or file pointer. The judge model (pinned at the `defaultTest.options.provider` level, or per-case) grades each output.
- **Comparison mode.** `promptfoo eval --prompts prompts/v1_0_0.yaml prompts/v1_1_0.yaml` emits a side-by-side report; the web viewer (`promptfoo view`) renders winners per case.

The full run:

```
promptfoo eval --config eval/promptfooconfig.yaml \
    --output eval/reports/2026-11-17-14-22.json

promptfoo view eval/reports/2026-11-17-14-22.json
```

The JSON report is the artifact that feeds mod-105 chapter 04's delta report.

## Choosing between Promptfoo, Braintrust, Humanloop, LangSmith

All four cover the Prompt Engineer altitude. Their emphases differ. Consult vendor docs for current features; the summary below reflects their positioning as of this writing and is deliberately shallow because the landscape moves.

- **Promptfoo** — open-source, config-in-repo, CLI-first. Default choice for teams that want the eval harness to live in a Git repo and run in CI without a hosted service. Weakest on hosted collaboration features; strongest on reproducibility.
- **Braintrust** — evals-first SaaS, with a prompt playground and dataset management. Default choice for teams that want a hosted eval history with per-run drill-down. Strong per-run artifact UX.
- **Humanloop** — prompt-management + eval hybrid; its eval runner is tightly coupled with its prompt registry (mod-105 chapter 02). Default choice when you have already picked Humanloop as the registry.
- **LangSmith** — part of the LangChain ecosystem; evals integrate with LangChain traces. Default choice when the production feature is instrumented with LangChain and you want the eval harness to share that trace surface.

Second-order considerations:

- **Judge-model cost control.** A rubric-graded sweep of 50 goldens × 2 variants × 2 models × 1 judge model is ~200 judge calls per run. Hosted services with prepaid judge credits (Braintrust, Humanloop) make this predictable; self-hosted runners (Promptfoo) pass the API bill through directly.
- **CI integration.** Promptfoo has a stable GitHub Action; the hosted services expose CI webhooks. Confirm the chapter-06 regression gate can be wired into your repo's required-status-check list on whichever you pick.
- **Dataset version control.** All four support versioned datasets; the depth varies. Treat this feature as table stakes — your goldens and regressions versions need to be pinned to a specific sweep run.
- **Trace linkage.** mod-111 covers production traces. If your traces live in one platform (e.g., Langfuse) and your eval harness in another, you need an ID join path. If you can keep them in the same vendor, do.

No one harness is "right" across all teams. Pick one at feature altitude for the depth you need today; the prompt artifact and the eval artifacts are portable across harnesses because the three sweep axes are the same.

## Per-cell metrics worth reporting

The report the delta needs (per variant × model × decoding-config × tag):

- **Golden pass rate.** Fraction of golden cases passing *every* criterion.
- **Per-criterion pass rate.** Decomposed, so a drop in content-rubric vs. a drop in structural assertion is readable at a glance.
- **Regression-fixture pass rate.** Should be 1.00 under any variant that is a merge candidate (mod-105 chapter 04's flat rule).
- **Pairwise win rate** against the current production variant (chapter 03). With ties.
- **Latency p50 / p95.** Prompt changes that double p95 latency are a user-visible regression even when pass rates hold.
- **Token cost per case.** Average input + output tokens. Cost-motivated changes live or die on this column (mod-105 chapter 04 explicitly permits a tied pairwise if cost is the motivation).
- **Per-tag breakdowns** (chapter 02 stratification). The report shows overall and per-cohort pass rates side by side.

The sweep report is JSON; the human-facing view is a table. A report that cannot be read in under three minutes is a report the reviewer skips.

## Sweeping models deliberately

Even when the production model is fixed, every sweep includes at least one cross-family alternative. Two reasons:

1. **Telling "prompt regressed" from "model regressed."** A prompt change evaluated only on the production model confounds the two. If both models produce the same delta, the change is in the prompt; if only one does, you have model-specific overfitting.
2. **Cheap option on a model swap.** When the feature is eventually ported to a new model (a provider change, a cost decision, a new capability), you already know how the prompt performs on the candidate.

The cross-family model is not necessarily the highest-quality model; it is the one whose prompt-adherence behaviour is most different from the production model. If production is Claude, the cross-family default is GPT-5 or Gemini 2.5 Pro. If production is GPT-5, the cross-family default is Claude Sonnet or Gemini. mod-104 chapter 02 (provider cross-walk) is the reference for which pairs produce the most informative deltas.

## Sweeping decoding configs

Temperature 0 (or seed-pinned) is the default for eval runs. Three reasons to sweep temperature deliberately:

- **Validating a non-zero production temperature.** If the feature ships at `temperature=0.7`, run the eval at 0 *and* at 0.7. The 0 run tells you the prompt's baseline; the 0.7 run tells you the variance the user actually sees.
- **Reasoning-model reasoning budget.** For reasoning models (OpenAI o-series, Claude extended thinking), the "decoding config" also includes the reasoning-budget parameter. Sweep two budgets (minimal, generous) at least once per major prompt change.
- **Sampling-based consistency metrics.** Running the same input *k* times at non-zero temperature and reporting the fraction that all pass the criterion is a self-consistency signal. Chip Huyen's *AI Engineering* chapter on evals calls this out as a cheap, decision-useful metric. Use sparingly; it quadruples run cost.

## CI wiring

An eval that does not run on every prompt-changing PR is an eval that regresses silently. Minimum CI integration:

```yaml
# .github/workflows/prompt-eval.yml (sketch; vendor-specific details vary)
on:
  pull_request:
    paths:
      - "prompts/**"
      - "eval/**"
jobs:
  prompt-eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g promptfoo
      - name: Run sweep
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          promptfoo eval \
              --config eval/promptfooconfig.yaml \
              --output eval/reports/pr-${{ github.event.pull_request.number }}.json
      - name: Enforce regression-fixture gate
        run: |
          # Fail the job if any regression fixture dropped from pass to fail.
          node eval/scripts/enforce-regression-gate.js \
              --report eval/reports/pr-${{ github.event.pull_request.number }}.json \
              --baseline eval/reports/production.json
```

Platform-level depth — eval-gated CI/CD across many prompts, judge-model cost accounting at org altitude, flaky-eval quarantine, parallelisation across many repos — defers to `ai-eval-engineer` (chapter 07). The CI sketch above is feature-altitude: one feature, one repo, one gate.

## Common failure modes

- **Running the sweep on cached outputs.** The harness cache invalidates on prompt change; verify it does. A stale cache produces false "no regression" reports. Promptfoo exposes `--no-cache`; use it when investigating a surprising report.
- **Letting the judge see the model name.** Chapter 03 defence against model-family bias. Promptfoo's pairwise view labels outputs "Response A" / "Response B" by default; confirm your harness does the same.
- **Running the eval only when a change is proposed.** The eval should run on a weekly cadence against the *current* production variant too, so drift in the judge model or the dataset gets caught on schedule, not when a PR surfaces it.
- **Reporting only the aggregate pass rate.** Per-tag and per-criterion breakdowns are where cohort regressions live. The aggregate hides them.

## Summary

- A sweep has three axes: variant, model, decoding config. The report is a grid.
- Four credible harnesses (Promptfoo, Braintrust, Humanloop, LangSmith); pick one at feature altitude; the artifacts port across.
- Non-negotiable harness features: config-in-VCS, pinned model IDs, multiple assertion forms, pairwise mode, caching with invalidation, report diffing.
- Per-cell metrics: golden pass rate, per-criterion breakdown, regression-fixture pass rate, pairwise win rate, latency p50/p95, token cost, per-tag breakdowns.
- Always include one cross-family model in the sweep; sweep temperature deliberately when the feature uses non-zero.
- CI runs the sweep on every prompt-changing PR and enforces the regression-fixture gate as a required status check.
- Platform-altitude eval infrastructure (cross-repo gating, flaky-eval quarantine, judge cost at org altitude) defers to `ai-eval-engineer` (chapter 07).
