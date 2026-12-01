# The Eval-Gated Change Workflow

## Motivation

Chapter 03 named the eval state as the first gate a draft passes through on its way to production. This chapter is about the gate itself — the protocol for what "passing" means, what evidence a change must produce, and how the regression surface is grown. The rule the learning objective pins down is deliberately flat: *no eval, no merge; regression fixtures only ever grow*. The flatness is the point. A nuanced gate decays into "reviewer judgement" within a quarter; a flat gate survives.

mod-106 is the authoritative module for *how to author* evals — the golden set, the pairwise side-by-side rubric, the regression fixture, the harness. This chapter takes those artifacts as given and specifies the *gating protocol* around them in the context of a prompt change.

## Core rule: every prompt change produces a delta report

A prompt change that reaches review carries an attached *delta report* — a record comparing the proposed version against the current `production`-labelled version on the same evaluation surface. Without the delta report, the change does not reach review. Reviewers do not debate whether the change "seems better"; they read the delta.

A delta report has four sections:

1. **Golden-set pass rate at both versions.** The golden set is the bite-sized, high-signal task set authored from real production inputs (mod-106's chapter on golden sets). Report the pass rate under each version with the pass criterion spelled out; if the pass criterion is an LLM-as-judge rubric, cite the rubric version alongside.
2. **Regression-fixture pass rate at both versions.** The regression fixtures are the inputs that have *ever* produced a wrong output in production or in previous evals. Every fixture is expected to pass under both versions. A single regression on a previously-passing fixture blocks the merge.
3. **Pairwise side-by-side result against the current production version.** On a shared sample (typically 50–200 inputs), both versions produce outputs; a human or LLM-as-judge rubric picks a winner per pair. Report wins / losses / ties. mod-106 covers the calibration failure modes (position bias, length bias, verbosity, model-family preference) that the pairwise rubric must be defended against.
4. **New-failure-mode inventory.** A short list, authored by the person running the eval, of failure modes the new version exhibits that the old version did not. These feed the risk section of the review template (chapter 06).

The delta report attaches to the version in the registry (or, in Git-native workflows, as a PR artifact). A later reader should be able to open the version, open the attached delta, and decide for themselves whether the merge was defensible.

## The gating protocol

Flat decisions over subjective ones. The protocol below is the minimum; teams in high-stakes domains (health, legal, finance) add more. Nothing below is negotiable:

- **Any regression on the regression-fixture set blocks the merge.** A regression is a fixture that passed under the current production version and fails under the proposed version. One regression. Not three, not "material", not "unless the overall rate improved". One. The regression surface exists exactly because fixtures that caught past bugs are the fixtures most likely to catch the same bug recurring.
- **A golden-set pass rate that drops by more than the noise floor blocks the merge.** The noise floor is the variance of the golden set under the current production version when you re-run it with different random seeds / temperatures / LLM-as-judge instances. Below the noise floor, a drop is meaningless; above the noise floor, it is a reason to reject the change. mod-106's statistical-rigour section is where the noise-floor computation gets defended (that work defers to `ai-eval-engineer` for depth, per the mod-106 learning objectives).
- **A pairwise side-by-side that is at or below 50/50 is suspicious.** It does not block automatically; the author may defend a change whose pairwise result is tied as long as the change serves a different motivation (safety, cost, latency). But a tied pairwise alongside no measurable motivation means the change is not improving the artifact, and the reviewer should push back.
- **A new failure mode that the old version did not exhibit is a merge discussion, not a merge blocker.** It is the author's job to surface it in the review template; it is the reviewer's job to weigh whether it is acceptable given what the change buys.
- **An eval the author ran but did not attach is not an eval.** The delta report must be reproducible. The seed, the model used as judge, the rubric version, the dataset version — all pinned. mod-106 covers this at depth; here it is an input to the gate.

The protocol is deliberately bureaucratic. Bureaucracy is what prevents a shipping-pressure argument ("we need this out by Friday, the eval dropped by one point, call it noise") from winning.

## The regression fixture: a growing artifact

The second half of the learning-objective rule — *regression fixtures only ever grow* — is what turns the gate into a ratchet.

Every production incident that is traced to a prompt — mod-111 covers the trace work — produces, as part of its retrospective, at least one new regression fixture. A fixture captures:

- the input that produced the wrong behaviour in production,
- the expected correct output (or the correct refusal), and
- the pass criterion that distinguishes them.

The fixture is added to the regression set *under the prompt version that failed*. From that moment onward, no proposed version of the same prompt can be merged without passing that fixture. The fixture does not get removed when a new version passes it; it remains, forever, as evidence the class of failure is still prevented.

Two consequences of this discipline worth internalising:

- **The gate gets stricter over time.** After six months, every proposed version has to pass a larger regression set than the previous one did. This is the intent, not a side effect. A team's prompt quality is bounded by the density of its regression set.
- **The gate is cheap to add to, expensive to subtract from.** Removing a fixture is a safety decision, not a cost decision. It happens when the prompt's domain has moved so far that the fixture is no longer representative — not when the fixture is inconvenient. Removals require the same review template as any other change.

Pre-production bugs produce fixtures too. If an eval run catches a bug the author did not previously know about, that eval case becomes a regression fixture.

## Example: a delta report

Below is a representative delta report attached to the `support-handoff-summary@1.4.0` version from chapter 01. The format is illustrative — platforms and teams render it differently — but the sections are the same.

```yaml
delta_report:
  prompt_id: support-handoff-summary
  proposed_version: 1.4.0
  current_production_version: 1.3.1
  eval_run_id: eval-run-2026-11-17-14-22
  eval_harness: promptfoo@0.98.2
  judge:
    rubric_ref: rubrics/support-handoff/v2.yaml
    judge_model: claude-sonnet-4-6
  golden_set:
    dataset_ref: datasets/support-handoff/goldens-v3.yaml
    dataset_size: 42
    pass_rate_current: 0.71
    pass_rate_proposed: 0.83
    delta: +0.12
    noise_floor_current: 0.03
    verdict: pass
  regression_fixtures:
    dataset_ref: datasets/support-handoff/regressions-v3.yaml
    dataset_size: 86
    pass_rate_current: 1.00
    pass_rate_proposed: 1.00
    new_regressions: []
    verdict: pass
  pairwise_sxs:
    dataset_ref: datasets/support-handoff/live-sample-2026-11-17.yaml
    dataset_size: 100
    sampled_from: production-logs-2026-11-10-to-2026-11-16
    wins_proposed: 61
    wins_current: 32
    ties: 7
    position_bias_check: passed
    length_bias_check: passed
    verdict: pass
  new_failure_modes:
    - id: handoff-nf-01
      description: >
        On threads with no agent reply at all, the proposed version
        writes 'unknown' to all four sections, which is correct but
        reads as curt. Old version produced a free-form paragraph that
        was also correct and slightly friendlier. No downstream harm;
        surfaced for review visibility.
  overall_verdict: pass
```

A reviewer looking at this record sees, in under a minute: no regressions, a 12-point golden improvement above the noise floor, a decisive pairwise win on live traffic, and one new failure mode that is honest and not a blocker. The review discussion is about whether the new failure mode is acceptable — not about whether the change "feels" better.

## What to do when the eval is quiet

Sometimes a prompt change is motivated by a concern the current eval surface cannot detect. New user cohort, new jailbreak class that mod-107 surfaced, a cost-reduction change where output quality is held constant on purpose. The eval delta on the existing surface is flat.

The right move is not to merge the change on vibes. The right move is to *expand the eval surface before merging*:

- A cohort-expanding change grows the golden set with cases from that cohort first. The change is then measured against the new set.
- A safety-motivated change grows the regression fixtures with the adversarial inputs the change is defending against (mod-107's red-team fixtures). The change is then measured against the new set.
- A cost-motivated change adds a cost-and-latency column to the delta report and holds quality constant on the existing surface. If quality is held and cost drops, the change ships.

The eval surface is a product artifact under this role's ownership too. "The eval cannot see what I am trying to improve" is not an excuse to skip the eval; it is a sign that the eval must grow before the prompt does.

## The author's responsibility vs the reviewer's responsibility

A line that is worth drawing early and defending:

- **The author** is responsible for producing the delta report. They run the eval, they attach the artifacts, they describe the new failure modes honestly.
- **The reviewer** is responsible for reading the delta report and challenging it. They check that the eval was actually run (not stubbed), that the regression set is the current one, that the pairwise sample is drawn from recent traffic, that the new-failure-mode list is not evasive.

Both authors and reviewers are tempted to collapse the two roles in small teams or in a rush. Do not. The author's incentive is shipping; the reviewer's incentive is caution. The friction is load-bearing.

## The relationship with mod-106 and with the eval engineer peer

This chapter is a user of mod-106's outputs. mod-106 is the module in which goldens, regression fixtures, pairwise rubrics, and LLM-as-judge calibration are authored. This chapter is where those artifacts get wired into a prompt-change gate.

The boundary with `ai-eval-engineer` (peer, L30, AI Engineering, per mod-101 chapter 03) also matters here:

- **This role owns:** authoring the golden set for its prompt, authoring the pairwise rubric, authoring regression fixtures from incidents, running the delta report, interpreting it, defending the merge.
- **The eval-engineer peer owns:** the eval infrastructure at scale (judge-vs-human calibration at corpus scale, drift tracking, online eval infrastructure, statistical rigour like bootstrap confidence intervals, CI/CD integration for the eval harness, dataset version control at the platform level).

A prompt-change gate that leans on infrastructure beyond the Prompt Engineer's altitude is a sign to loop in the eval engineer, not a sign to skip the gate.

## Summary

- Every prompt change produces a delta report comparing the proposed version to the current production version on goldens, regression fixtures, and pairwise side-by-side.
- Any regression on the regression-fixture set blocks the merge. One regression blocks. The rule is deliberately flat.
- Regression fixtures only ever grow. Every incident produces at least one. Removing a fixture is a safety decision.
- Golden drops below the noise floor are meaningless; above are reasons to reject. The noise floor is pinned by re-running the current version.
- A pairwise side-by-side result at or below 50/50 is a discussion, not an automatic rejection — but it must be defended by a different motivation.
- When the eval surface cannot see the change, the eval surface grows before the prompt does.
- Author and reviewer are distinct roles with different incentives. The friction is the point.
- This chapter uses mod-106's artifacts; infrastructure depth defers to `ai-eval-engineer`.
