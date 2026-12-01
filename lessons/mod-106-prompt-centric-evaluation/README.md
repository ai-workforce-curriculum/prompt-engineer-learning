# mod-106-prompt-centric-evaluation: Prompt-Centric Evaluation — Goldens, Side-by-Side, Regressions

**Estimated effort:** 14 hours

The sixth module of the track. mod-105 took the eval loop as given and wired it into a prompt-change gate. mod-106 is where the artifacts behind that gate get authored — the golden set sourced from real production traces, the pairwise rubric with its documented defences against known judge failure modes, the regression fixtures that grow forever, the sweep harness that runs them, and the honest write-up that closes the cycle.

The learning objective pins the altitude: this role owns prompt-centric eval at *product-feature* altitude. Infrastructure depth — judge-vs-human calibration at corpus scale, online eval, eval-gated CI/CD platform work, drift tracking, bootstrap confidence intervals and the like — defers to the `ai-eval-engineer` peer. Chapter 07 draws that cooperation line concretely.

## Learning objectives

- Author golden-set evaluations — bite-sized, high-signal task sets authored from real production inputs (not synthetic) — as the first eval a prompt change is gated on.
- Author pairwise side-by-side evaluations with LLM-as-judge rubrics; understand the known calibration failure modes (position bias, length bias, verbosity, model-family preference) and defend the rubric design against them.
- Run eval sweeps on prompt variants with [Promptfoo](https://www.promptfoo.dev/docs/intro/), [Braintrust](https://www.braintrust.dev/docs), [Humanloop](https://humanloop.com/docs), and [LangSmith](https://docs.smith.langchain.com/) eval harnesses; track metrics per variant per model per decoding config.
- Translate product success criteria into measurable eval outcomes — what a 'pass' looks like per task, what the honest uncertainty band is.
- Build regression fixtures from every production incident (feeds back into mod-111) so the eval suite grows denser with each shipped change.
- Draw the ownership line with `ai-eval-engineer` (peer, level 30, AI Engineering) — this role owns prompt-centric eval at product-feature altitude; infrastructure (judge-vs-human calibration at scale, online eval, eval-gated CI/CD platform work, drift tracking, statistical rigour like bootstrap CIs) defers to that peer; document the cooperation contract.
- Author one [Hamel-Husain-style "your AI product needs evals"](https://hamel.dev/blog/posts/evals/) write-up for the feature — what eval you built, what it caught, what it still can't catch.

## Chapters

1. [Why Prompt-Centric Eval Comes First](01-why-prompt-centric-eval-comes-first.md) — the Husain stance; the four eval artifacts; the per-feature scope; what defers to `ai-eval-engineer` and to other modules.
2. [Authoring the Golden Set From Real Production Inputs](02-golden-set-authoring-from-production.md) — the five sources ranked by signal; the three forms of pass criterion; the 20–50 case sizing; stratification tags; privacy discipline.
3. [Pairwise Side-by-Side With an LLM-as-Judge](03-pairwise-side-by-side-with-llm-judge.md) — pairwise as default; the four known calibration failure modes and the documented defence for each; the six-section rubric template; sample-size guidance.
4. [Translating Product Success Criteria Into Pass Criteria](04-product-criteria-to-pass-criteria.md) — the three altitudes of criterion; the six-question translation checklist; the honest uncertainty band; the Goodhart trap.
5. [Running Eval Sweeps With Promptfoo, Braintrust, Humanloop, and LangSmith](05-eval-sweeps-with-promptfoo-and-peers.md) — three sweep axes; harness feature requirements; a worked Promptfoo config; per-cell metrics; cross-family model sweep discipline; CI wiring.
6. [The Regression-Fixture Ratchet](06-regression-fixtures-from-incidents.md) — the four-field fixture; the six-step authoring loop; adversarial fixtures; why removal is a safety decision; the handoff with mod-111.
7. [The Cooperation Contract With `ai-eval-engineer`](07-cooperation-contract-with-eval-engineer.md) — the two altitudes side-by-side; the five infrastructure capabilities that defer up; the four this role deliberately keeps; a one-page contract template.
8. [The "Your AI Product Needs Evals" Write-Up](08-your-ai-product-needs-evals-writeup.md) — the five-section template modelled on Hamel Husain's essay; the Husain register; publishing decisions; quarterly cadence.

## Exercises

- [exercise-01](exercises/exercise-01-golden-set-authoring-from-real-production-traces.md) — Golden-set authoring from real production traces (2h).
- [exercise-02](exercises/exercise-02-pairwise-side-by-side-with-llm-judge-rubric.md) — Pairwise side-by-side rubric authoring with bias defences (2h).
- [exercise-03](exercises/exercise-03-promptfoo-sweep-across-prompt-variants.md) — Promptfoo sweep across prompt variants × models × decoding configs (2h).
- [exercise-04](exercises/exercise-04-braintrust-or-langsmith-eval-harness-setup.md) — Re-run one eval on Braintrust or LangSmith to prove portability (2h).
- [exercise-05](exercises/exercise-05-regression-fixture-from-one-incident.md) — Regression fixture authored from one simulated or real incident (2h).
- [exercise-06](exercises/exercise-06-cooperation-contract-with-eval-engineer.md) — Cooperation contract with `ai-eval-engineer` for one feature (2h).

## Resources

See [resources.md](resources.md) for the full external-reference list.
