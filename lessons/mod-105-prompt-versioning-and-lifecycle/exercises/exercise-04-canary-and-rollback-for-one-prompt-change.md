# exercise-04: Canary and Rollback for One Prompt Change

**Estimated effort:** 3 hours

## Objective

Simulate a full canary rollout and a forced rollback for a prompt change. Author the canary plan using chapter 05's structure, build a minimal routing shim that slices traffic between two label-resolved versions, wire up two or three monitoring signals, inject a regression into the canary version on purpose, and confirm that the rollback trigger fires and the rollback command restores production behaviour.

Reinforces chapter 05 ("Canary and Rollback").

## Prerequisites

- Finished chapter 05.
- The registry and the two prompt versions (`1.0.0` production and `1.1.0` candidate) from exercise-03.
- Python 3.11+ (or TypeScript).
- A local traffic-generation script you can write to produce ~50–200 inference calls over a short window against your prompt. A JSON list of 50 realistic inputs is enough.

## Steps

1. **Author the canary plan** for the `1.0.0 → 1.1.0` change, filling every field of chapter 05's example YAML. Save at `prompt-engineering-sandbox/rollouts/support-handoff-1.0.0-to-1.1.0.yaml`. Decisions you must make:
   - Slice mechanism (percentage, cohort, or feature flag) — defend the choice in a one-sentence comment.
   - Ramp schedule — for this exercise compress the real-time windows to minutes rather than hours.
   - Baselines — what you captured from `1.0.0` traffic in exercise-03.
   - At least three monitoring signals from chapter 05's list, each with a baseline and a threshold.
   - At least one automatic rollback trigger and one page-a-human trigger.
   - The exact rollback command for your registry.

2. **Build a routing shim.** Write `prompt-engineering-sandbox/registry_demo/router.py` that:
   - Takes the canary slice percentage as a parameter.
   - For each incoming request, uses a stable hash (e.g., on a per-request `user_id`) to decide which label to fetch — `production` or `canary` — such that the same user hits the same version across calls. (Do not randomly assign per-request; cohort stability matters.)
   - Calls the provider SDK with the fetched prompt.
   - Logs the resolved version, the input, and the output to a local file.

3. **Wire up the monitoring signals.** Add to the router (or a separate aggregator script) the computation of:
   - Refusal rate (or whatever safety signal applies to your prompt).
   - Structured-output validity rate (if your prompt produces structured output) or output-length p50/p95.
   - An LLM-as-judge rubric score run on a 20-case sample of matched inputs (same input, both versions) using the rubric from exercise-03.
   - Each signal must have a baseline captured from a `1.0.0`-only run of the same traffic.

4. **Run the canary.** With the router shim and your 50–200 input dataset:
   - 10% slice for a short duration (e.g., 2 minutes of simulated traffic).
   - 25% slice.
   - 50% slice.
   At each stage, compute the monitoring signals and compare canary vs baseline. Capture screenshots or export CSVs.

5. **Inject a regression.** Deliberately break `1.1.0` — modify the system prompt in the registry to produce invalid JSON on a specific input class (if your prompt is structured) or to over-refuse (if it is prose). Rerun the canary.

6. **Confirm the rollback trigger fires.** Walk through, by hand or with a tiny script, the automatic rollback trigger you wrote in step 1. Confirm its threshold is crossed. If it is not, your trigger is too loose; re-tune it and document the re-tuning.

7. **Execute the rollback.**
   - Run the rollback command exactly as written in step 1 — do not shortcut it, because the review template reader will not be shortcutting it either.
   - Measure how long the router takes to pick up the label change (cache TTL effect from chapter 03).
   - Rerun a small traffic sample and confirm all requests now serve `1.0.0`.

8. **Author a short rollback retro** at `notes/mod-105/04-rollback-retro.md`:
   - Which signal caught the regression first?
   - Was the automatic rollback trigger adequate, or did the page-a-human trigger fire first?
   - What is the new regression fixture (the input + expected output) that comes out of this rollback? Add it to `evals/regressions-v1.yaml` from exercise-03.
   - What is one thing you would change about the canary plan before the next rollout?

## Acceptance criteria

- `prompt-engineering-sandbox/rollouts/support-handoff-1.0.0-to-1.1.0.yaml` has every field of the chapter 05 example populated — no `TBD`s, no empty bullets.
- The routing shim hashes on a stable user ID so the same user sees the same version across calls. Running the same input ten times must return the same label.
- At least three monitoring signals are computed and compared against baselines captured from a `1.0.0`-only run.
- A deliberate regression is injected, the rollback trigger fires, and the rollback restores the pre-canary behaviour.
- The rollback command in the YAML is the literal command you executed in step 7 — no edits for readability.
- A new regression fixture is added to `evals/regressions-v1.yaml`.
- The rollback retro answers all four questions.

## Stretch goals

- Rehearse the rollback in staging first, before the canary ramps, and time it. Chapter 05 says this is the discipline; do not skip it on your real work.
- Swap the hashing-based slice for a cohort-based slice (e.g., simulate country codes on each input). Confirm the cohort is stable.
- Add a *dark-launch* variant — the canary version runs in shadow against 100% of traffic, its output is discarded, and the comparison is purely offline. Note the differences between dark launch and user-visible canary for the review template.
- Wire the monitoring signals into your registry's trace / observability pane (Langfuse traces, LangSmith traces, etc.) rather than computing them locally. Previews mod-111.
