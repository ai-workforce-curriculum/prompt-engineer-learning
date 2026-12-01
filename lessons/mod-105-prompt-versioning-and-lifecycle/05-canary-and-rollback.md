# Canary and Rollback

## Motivation

A prompt change that has passed its eval delta and its review is not yet safe to ship. Offline eval sets, no matter how well authored, drift from the actual production input distribution — new user cohorts arrive, edge cases concentrate in specific slices of traffic, and some failure modes only present under the full population mix. The canary state exists to catch those failure modes with live traffic before the full population feels them, and the rollback mechanism exists to unwind the change when the canary does catch one.

The learning objective is explicit: *canary new prompts against a population slice; monitor model-specific signals; roll back safely when the regression shows*. Three design decisions make this work — how traffic is sliced, what signals are watched, and what triggers a rollback. This chapter pins all three down.

## Slicing production traffic

Three mechanisms for selecting the canary slice, each with different properties:

- **Percentage ramp.** A fraction of all production requests are routed to the canary version; the rest stay on production. Start at 1–5%, hold for a window, ramp to 25%, hold, ramp to 50%, hold, promote. The ramp is slow because the metric-of-interest signal is noisy at small-N and because, for low-volume prompts, 5% of traffic may take hours to produce a confident reading. Fast enough to be useful, slow enough to catch cohort-specific failures. Appropriate as the default.
- **Cohort slice.** A specific stable cohort (one country, one plan tier, one internal-tenant segment) is routed to the canary version; the rest stay on production. Appropriate when the prompt change is specifically motivated by that cohort's needs — a localisation change hitting only Spanish-locale users, a tightened refusal hitting only free-tier users. The cohort must be stable (the same users hit the same version across sessions), otherwise user-visible behaviour oscillates and the signal is unreadable.
- **Feature flag.** A user-level flag controls which version a given user sees. This is the escape hatch for high-risk changes where you want explicit control: internal dogfood first, then a named beta list, then opt-in beta, then opt-out beta, then full rollout. Slow and heavy; reserve for changes where the blast radius of a bad canary is genuinely production-breaking.

A canary slice is not a dark launch. Both versions are user-visible — the canary version is just user-visible to fewer users. Dark launching (running the new version in the shadow of the old one, discarding the new output, and comparing offline) is a different pattern worth knowing and worth not confusing with canary. Chapter 06 may reference it; mod-106 is where the eval mechanics of dark launch belong.

The slice mechanism lives in application code or at the gateway, not in the prompt registry. The registry's job is to resolve `canary` and `production` labels; the application's job is to decide which label a given request reads. mod-110 covers the coordination with the applied-AI engineer who ships this routing.

## What signals to watch

A prompt change that regresses in production will rarely announce itself with a blunt increase in errors. The regression is usually a drift in output distribution, which is why the eval-authoring work of mod-106 matters so much at this stage. The signals below are the ones that catch drifts before users complain.

These signals are not vendor-specific; they are properties of the LLM output that any team can compute from traces. mod-111 covers the observability plumbing; this chapter covers what to put on the dashboard.

- **Refusal rate.** The fraction of calls that produce a refusal (or a `safe_completion`-shaped output, or the configured guardrail trigger). A prompt change that accidentally tightens refusal wording will show up here as a step function. Compare canary vs production on the same traffic distribution over the same window.
- **Output-length distribution.** Mean, p50, p95, p99 of the output token count. A prompt change that unexpectedly makes the model more verbose (or more terse) shows up here. Verbosity costs money and user attention; terseness drops quality. Both are worth catching.
- **Structured-output validity rate.** For prompts that return JSON, XML, or a tool call, the fraction of calls whose output parses against the declared schema (mod-108). A regression here is almost always a prompt bug; it is also almost always invisible until you look.
- **Tool-call distribution.** For prompts that can emit tool calls, the frequency of each tool being called, the frequency of multi-tool calls, and the frequency of calls with no tool. A prompt change that makes the model lazy ("no tool needed, I can answer directly") shows up as a shift in this distribution.
- **Latency and token cost.** p50 / p95 / p99 latency and tokens-in / tokens-out per call. A change that moves these materially deserves scrutiny even if quality metrics look clean.
- **LLM-as-judge rubric score on sampled traffic.** A judge rubric authored in mod-106 run over a sample of canary and production outputs on matched inputs. This is the closest thing to a live-traffic version of the pairwise side-by-side from chapter 04; it is noisy at small-N and should not be the only signal.
- **User-visible signals.** Thumbs-up / thumbs-down rate, regenerate / retry rate, abandon rate. These are the loudest signals and the laggiest. By the time a thumbs-down trend is statistically visible, many users have had a bad experience. Watch them, but do not wait for them.

Each signal has a baseline on the current production version. The canary's signal is compared against that baseline, not against zero. "Refusal rate is 2%" is not alarming on its own; "refusal rate was 1% on production, is 4% on canary, with a sample size big enough to be a real difference" is.

## Rollback triggers

A rollback trigger is a pre-committed rule that fires a rollback automatically or pages a human to fire one. Deciding the triggers *before the canary ramp* is the point — the canary state is not when you want to be inventing the stop condition. The review template (chapter 06) is where the triggers get pinned in writing.

A workable default:

- **Automatic rollback.** The rollout tooling rolls back without human intervention if any of the following hold on canary over a defined sample window:
  - Structured-output validity rate drops by more than X points below production baseline (X is domain-specific; 2 points is a reasonable starting point for strict-JSON prompts).
  - Refusal rate increases by more than Y points above production baseline (Y depends on refusal class; set tighter on prompts with low baseline refusal rate).
  - Error rate / 5xx / tool-call-failure rate exceeds a hard ceiling.
- **Page-a-human.** The on-call engineer is paged when a softer signal degrades:
  - LLM-as-judge rubric score drops by more than N points on the sampled live traffic.
  - Thumbs-down rate or regenerate rate climbs above a threshold.
  - Output-length distribution shifts by more than Z standard deviations from baseline.

The point of the two-tier trigger is that unambiguous regressions (schema parse failures, refusals on obviously-benign inputs, 5xx) do not need a human; soft regressions (rubric scores drifting, length distribution widening) do. Automate the clear cases; page a human for the judgment calls.

A rollback is a one-field change. `registry.label("support-handoff-summary@1.4.0", clear="production")` and `registry.label("support-handoff-summary@1.3.1", set="production")`. The application picks up the change at the next cache TTL. No redeploy. Chapter 03's bundled-fallback-prompt pattern is the belt-and-braces backup for the registry-is-unreachable case.

## Rehearse the rollback before the canary

A rollback that has only been rehearsed in theory is a rollback that will fail in practice. Before the canary ramp:

- The rollback command is written down in the review template (chapter 06) exactly as it will be invoked.
- The rollback has been exercised in `staging` at least once — the staging label was moved back to the previous version to confirm the SDK picks up the change, the cache behaves, the monitoring dashboards flip back.
- The on-call rotation knows which runbook contains the rollback command. "Figure out how to roll back this prompt" is not a step on a runbook; it is a failure of planning.

Rollback rehearsal is one of the practices that distinguishes teams that ship prompts safely from teams that ship prompts hopefully.

## Example: a canary plan written into the review template

The canary plan is a section of the review template (chapter 06). As an illustration, here is the plan from the `support-handoff-summary@1.4.0` change:

```yaml
canary_plan:
  slice: percentage
  ramp:
    - percent: 5
      hold_hours: 24
    - percent: 25
      hold_hours: 48
    - percent: 100
      hold_hours: 0
  baseline_window_days: 14
  baselines_captured_from: production@1.3.1
  monitoring_signals:
    - refusal_rate
    - structured_output_validity
    - output_length_p50
    - output_length_p95
    - judge_rubric_score_sampled
    - thumbs_down_rate
  automatic_rollback_triggers:
    - name: structured-output-regress
      metric: structured_output_validity
      condition: drop_vs_baseline > 2pp over 30min window at >=500 samples
    - name: refusal-spike
      metric: refusal_rate
      condition: rise_vs_baseline > 3pp over 30min window at >=500 samples
    - name: 5xx-ceiling
      metric: provider_5xx_rate
      condition: absolute > 1% over 15min window
  page_a_human_triggers:
    - name: rubric-drift
      metric: judge_rubric_score_sampled
      condition: drop_vs_baseline > 5pt over 4h window at >=100 samples
    - name: thumbs-down-drift
      metric: thumbs_down_rate
      condition: rise_vs_baseline > 2pp over 4h window at >=200 samples
  rollback_command: |
    registry label set --prompt support-handoff-summary \
        --version 1.3.1 --label production --clear-other canary
  rollback_rehearsed_in_staging_at: 2026-11-23T10:04:00Z
  on_call_runbook_ref: runbooks/prompt-rollback.md
```

The review template is the forcing function. If the author cannot populate the fields above, they are not ready to canary. If the fields are populated but one of them is a vague "monitor the usual signals", the reviewer sends it back for specificity.

## Rolling forward from a caught regression

A rollback does not end the work. The regression that the canary caught is, by definition, a new regression fixture. The post-canary checklist:

- The input that produced the regression is added to the regression-fixture set (chapter 04).
- The new fixture is tagged with the prompt version that failed and the version that was rolled back to.
- The original change goes back to draft with an updated change note that acknowledges the regression and describes the mitigation.
- A short rollback retro — not a full incident retro — documents what signal caught the regression and whether the signal was adequate. mod-111 covers the incident-retro side.

The regression fixture is the permanent artifact of the canary. The rollback is only the stopgap.

## Summary

- A canary routes a controlled slice of production traffic to the new prompt version. Mechanisms: percentage ramp (default), cohort slice (motivation-specific), feature flag (high-risk escape hatch).
- The signals to watch are not vendor-specific — refusal rate, output-length distribution, structured-output validity, tool-call distribution, latency and cost, LLM-as-judge score on sampled traffic, user-visible signals.
- Each signal has a baseline on the current production version. The canary's signal is compared against that baseline.
- Rollback triggers are decided before the canary ramp, written in the review template, and split into automatic (clear regressions) and page-a-human (judgment calls).
- A rollback is a label move, not a redeploy. Rehearse it in staging.
- A regression caught by canary produces a new regression fixture, feeding chapter 04's ratchet. The rollback is the stopgap; the fixture is the permanent artifact.
