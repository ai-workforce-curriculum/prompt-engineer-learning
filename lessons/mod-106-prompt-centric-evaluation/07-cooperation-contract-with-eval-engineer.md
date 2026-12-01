# The Cooperation Contract With `ai-eval-engineer`

## Motivation

mod-101 chapter 03 drew the altitude boundary between this role and its AI Engineering peers in the abstract. This chapter makes it concrete for the single most adjacent peer: `ai-eval-engineer` (level 30, AI Engineering). Both roles own eval. The boundary is *altitude* — feature altitude vs. platform altitude — and the module objectives call out five specific infrastructure capabilities that defer up the altitude line.

A team that gets this boundary right ships prompts with gated evals and uses the eval-engineer peer as leverage for rigour at scale. A team that gets it wrong either has two people duplicating the feature-altitude eval work, or has a Prompt Engineer building bootstrap CIs and judge-vs-human calibration pipelines and under-shipping the prompt artifact.

## The two altitudes

Side by side, so the altitudes are visible:

| | Prompt Engineer (feature altitude) | `ai-eval-engineer` (platform altitude) |
|---|---|---|
| **Scope** | One feature's eval surface. One golden set, one pairwise rubric, one regression set, one sweep config. | The eval *programme* across the product. The harness itself. The judge infrastructure. The dataset platform. |
| **Judge model** | Picks a judge model from the "wrong family" heuristic (chapter 03). Reports judge-vs-self agreement across re-runs. | Calibrates judge-vs-human at corpus scale. Runs judge-model periodic re-benchmark. Owns the judge-model swap procedure. |
| **Statistical rigour** | 5-run noise floor (chapter 04). Reports deltas against it. | Bootstrap confidence intervals. Power analysis. Significance testing. Runs multi-seat panel studies. |
| **Online vs offline** | Offline eval. Sweep at PR-time. Report delta. | Online eval. Live traffic sampling, judge-in-production, drift tracking, canary analysis platform. |
| **CI/CD integration** | Wires the feature's eval into the feature's PR gate. (Chapter 05.) | Owns the org-wide eval-gated CI/CD platform. Flaky-eval quarantine. Cross-repo required-status-check management. |
| **Dataset management** | Versions one feature's goldens and regressions in the feature's repo. | Owns the dataset platform — cross-feature dataset catalogue, privacy pipeline, retention enforcement at the dataset level. |
| **Reports published** | Per-prompt-change delta reports. Monthly feature-quality snapshot. | Org-wide eval dashboards. Programme health reports. Judge-calibration study write-ups. |

Both roles are peers at L30. Neither one escalates to the other — they cooperate. The contract below names that cooperation explicitly.

## The five deferrals the learning objectives call out

The module objectives enumerate five infrastructure capabilities that defer up to `ai-eval-engineer`. Each of them has a concrete handoff surface:

### 1. Judge-vs-human calibration at scale

**What it means:** periodically, the judge model used across evals is re-calibrated against a panel of human raters on a stratified corpus sample. The study produces an agreement-rate measurement, a per-criterion decomposition, and a go/no-go for the current judge.

**What the Prompt Engineer does:** sits on the human-rater panel for their feature's rubric when asked. Adopts the recalibrated judge model when it swaps. Flags their own feature's rubric for inclusion in the next panel study when the rubric has drifted or the judge model is swapping.

**What defers:** designing the panel study, computing inter-rater agreement, running the study, writing the go/no-go recommendation.

### 2. Online eval

**What it means:** sampling live production traffic and grading it in near-real-time with the judge model. The signal catches drift that an offline sweep (run only on PRs) will miss — model-provider updates, cohort composition shifts, retrieval-corpus drift.

**What the Prompt Engineer does:** uses the online-eval signal when triaging a live incident (mod-111). Uses the feature's online-eval dashboard as a secondary monitoring surface alongside latency and error rate.

**What defers:** building the online-eval sampler, the judge invocation pipeline, the dashboard, the alerting thresholds.

### 3. Eval-gated CI/CD platform work

**What it means:** the mechanism by which an eval failure blocks a merge across every repo in the organisation, not just one feature's. Cross-repo required-status-check management, flaky-eval quarantine, eval-cost budgeting at org altitude.

**What the Prompt Engineer does:** uses the CI integration the platform provides. Follows the chapter-05 CI sketch pattern on their own repo. Opens an issue with the eval-platform team when their feature's gate is misbehaving.

**What defers:** building the cross-repo gating platform, maintaining the required-status-check registry, quarantining flaky evals, the budget dashboard.

### 4. Drift tracking

**What it means:** long-horizon measurement of whether a feature's eval signal is trending even when no prompt change has shipped. Drift can come from the model (provider updates), the dataset (user population shifts), or the judge (judge-model updates). The platform watches these independently.

**What the Prompt Engineer does:** receives a drift alert on their feature. Investigates whether the trend is a real quality movement or a judge/dataset shift. If it is a real quality movement, opens a prompt-change initiative.

**What defers:** the drift-tracking pipeline, the trend analysis, the per-feature alert thresholds, the dashboard.

### 5. Statistical rigour (bootstrap CIs, power analysis)

**What it means:** turning a pass-rate delta into a defensible statistical claim. Bootstrap confidence intervals, significance tests, power analysis to size the eval set honestly.

**What the Prompt Engineer does:** reports pass rates with the 5-run noise floor (chapter 04). Flags runs whose deltas look close to the band and asks for the eval-engineer's statistical read when they do. Does not publish p-values or CIs they have not computed with the eval engineer.

**What defers:** the statistical methodology, the implementation, the confidence-interval machinery baked into the harness, the corpus-wide significance tests for major judge/model swaps.

## What this role pulls back, deliberately

The boundary is symmetric. There are capabilities the eval-engineer peer should *not* be doing on behalf of this role, because taking them away weakens the prompt-authoring loop:

- **Authoring the golden set.** The Prompt Engineer reads the traces and picks the cases. The eval engineer provides the sampling pipeline and the privacy redaction; the Prompt Engineer provides the taste.
- **Writing the pairwise rubric.** The rubric is a prompt-authoring artifact. If the eval engineer is writing the rubrics, the Prompt Engineer has outsourced craft that is the whole point of the role.
- **Deciding whether a feature-level eval delta is defensible.** The eval engineer helps with the measurement; the Prompt Engineer makes the ship / don't-ship call under the mod-105 chapter 04 gate.
- **Turning an incident into a regression fixture.** The eval engineer owns the fixture platform; the Prompt Engineer authors the fixture's content from the retro.

When these drift up to the eval-engineer peer "because they're better at it," two things happen: the prompt artifact gets worse (because taste is eroded), and the eval-engineer peer gets overloaded with feature-level work that keeps them out of the platform-level work that is their comparative advantage.

## The cooperation-contract document

Every feature with non-trivial LLM behaviour writes one. Short — one page. Lives in the feature's repo alongside the prompt sandbox and the eval config. Minimum sections:

1. **Feature name and owners.** Who holds the Prompt Engineer role for this feature; which eval engineer is the named peer.
2. **The eval surface this role owns for this feature.** Golden-set path, regression-set path, pairwise rubric path, sweep config path. Links.
3. **The infrastructure capabilities this feature relies on from the platform.** Which of the five deferrals above are in play. Example: "online eval sampler catches drift between sweeps; drift-tracking dashboard is `url/to/feature-drift`; on alert the Prompt Engineer investigates per the runbook at `url/to/runbook`."
4. **The handoff surface for incidents.** When a production incident hits this feature, how the fixture gets authored and who signs off on it. Usually a one-line reference to mod-111's incident-retro template plus chapter 06's fixture authoring loop.
5. **Judge model selection and swap.** Which judge model this feature's rubrics currently use. What happens on the next judge-model swap — who re-verifies the rubrics' pass rates stayed stable.
6. **Escalation paths.** When the Prompt Engineer needs statistical rigour on a borderline eval delta. When the eval engineer catches a drift and needs a Prompt Engineer to prioritise an investigation.
7. **Review cadence.** How often the contract itself is re-read (quarterly is a defensible default), signed off by both peers.

## A worked example (one feature's contract)

```markdown
# Cooperation contract — support-handoff-summary

**Prompt Engineer:** Alex (owner), Mina (backup).
**ai-eval-engineer peer:** Jordan.
**Last reviewed:** 2026-11-01. Next review: 2027-02-01.

## Eval surface owned by Prompt Engineer

- Goldens: `eval/goldens/support-handoff-v1.yaml` (42 cases, v1).
- Regressions: `eval/regressions/support-handoff-v1.yaml` (8 fixtures,
  one per incident 2026-08 through 2026-11).
- Pairwise rubric: `eval/rubrics/support-handoff-pairwise-v2.md`.
- Sweep config: `eval/promptfooconfig.yaml`.

## Platform capabilities this feature relies on

| Capability | Owner | Where |
|---|---|---|
| PII redaction on trace sampling | ai-eval-engineer / privacy | `platform/trace-redaction/` |
| Online eval sampler | ai-eval-engineer | dashboard: `.../feature/support-handoff/online` |
| Drift-tracking alerts | ai-eval-engineer | PagerDuty service `prompt-drift-support-handoff` |
| CI gating runner | ai-eval-engineer | `required-status-check: prompt-eval` |
| Judge-vs-human calibration study | ai-eval-engineer | quarterly; next: 2027-01 |

## Incident-to-fixture handoff

mod-111 incident retro → chapter-06 fixture authoring loop.
Fixture is authored by Alex / Mina within 72h of incident containment;
Jordan reviews the fixture's criterion and confirms ingestion.

## Judge model

Current: `gemini-2.5-pro` (third-family relative to prod model
`claude-sonnet-4-6` and cross-family `gpt-5`).
On swap: Jordan runs the judge-swap recalibration study; Alex re-signs
off on the rubric; both update this document.

## Escalation paths

- Borderline delta (<2σ of the noise floor): Alex pings Jordan; Jordan
  runs bootstrap CI on the delta within one business day.
- Drift alert: Jordan pages the current Prompt Engineer on-call; the
  investigation runbook is at `runbook/support-handoff-drift.md`.
- Disagreement on fixture removal: both peers read the mod-105 chapter 06
  review template together; escalate to the AI Engineering staff peer if
  unresolved.

## Review cadence

Quarterly, jointly. The review covers: eval surface drift, platform
capability changes, judge-model status, open incident fixtures.
```

This document is one page. It does not invent new process; it names which pieces of existing process this feature is using. The point is to make the altitude boundary explicit so neither side under-delivers.

## Common failure modes in the contract

- **Contract exists but is stale.** Re-reading it is on the calendar; if it is not, the quarterly cadence slips and the contract becomes a document nobody reads. The review cadence is non-negotiable.
- **Contract names a peer who is no longer on the team.** The named peer is a role, but the backing name must be current. On a role transition, both sides update the contract.
- **Contract specifies too much.** Replicating the full mod-105 chapter 06 review template inside the contract is wasted paper. The contract points *to* the template; it does not replicate it.
- **Contract is one-sided.** If only the Prompt Engineer signed, the eval engineer is not bound by it. Both sign.

## Summary

- Both roles own eval. The boundary is *altitude* — feature altitude vs. platform altitude.
- Five infrastructure capabilities defer to `ai-eval-engineer`: judge-vs-human calibration at scale, online eval, eval-gated CI/CD platform work, drift tracking, statistical rigour (bootstrap CIs, power analysis).
- Four capabilities stay with the Prompt Engineer and should not drift up: golden-set authoring, pairwise rubric authoring, ship/don't-ship decisions, authoring the fixture content from an incident retro.
- Every non-trivial LLM feature gets a one-page cooperation contract naming the eval surface, the platform dependencies, the incident handoff, the judge-swap behaviour, and the escalation paths — signed by both peers, reviewed quarterly.
- A contract that is not read is a contract that is not binding. The cadence is the artifact.
