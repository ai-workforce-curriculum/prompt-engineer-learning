# Why Prompt-Centric Eval Comes First

## Motivation

A prompt is a piece of product behaviour expressed in text. Like any other piece of product behaviour, it can be wrong, it can regress, and it can degrade as the world around it changes. The only way to know whether your prompt is doing the job it is supposed to do — not whether it *reads* like it should, but whether it *produces outputs* that meet the product's success criteria — is to measure it.

That measurement discipline is what this module teaches. [Hamel Husain's "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) is the canonical modern statement of the stance: *the thing that separates a toy LLM feature from a shipped one is the eval loop*. Every subsequent chapter is a specific technique for building that loop at the altitude a Prompt Engineer owns — the feature altitude, not the platform altitude.

mod-105 took the eval loop as given and wired it into a prompt-change gate. This module is where the artifacts behind that gate actually get authored: the golden set, the pairwise side-by-side rubric, the regression fixtures, the sweep harness, the write-up.

## Core concept: four artifacts, one loop

A prompt-centric eval surface for one feature has four artifacts, and they compose into one loop:

1. **Goldens** — a small, high-signal task set of real production-shaped inputs with a pass criterion per case. Chapter 02 is dedicated to this artifact. Goldens answer "does this prompt do the job on cases that look like the job?"
2. **A pairwise side-by-side rubric** — a single-page, LLM-as-judge rubric that, given the same input and the outputs of two prompt variants, picks a winner (or a tie). Chapter 03 is dedicated to this artifact. Side-by-side answers "is the proposed variant preferred over the current production variant on live-shaped traffic?"
3. **Regression fixtures** — the growing set of inputs that have *ever* produced a wrong output in production or in a previous eval. Chapter 06 is dedicated to this artifact. Regressions answer "is the proposed variant still safe against every class of failure we have seen before?"
4. **The sweep harness** — one of [Promptfoo](https://www.promptfoo.dev/docs/intro/), [Braintrust](https://www.braintrust.dev/docs), [Humanloop](https://humanloop.com/docs), or [LangSmith](https://docs.smith.langchain.com/) — that runs the first three artifacts against *N* variants × *M* models × *K* decoding configs and reports per-cell metrics. Chapter 05 is dedicated to this artifact.

The loop is: author goldens → run the harness → measure → find a failure → add a regression fixture → author a variant that fixes it → re-run → ship when the gate passes → when production catches the next failure (mod-111), add it back to the regression set. The loop is open on the top end (goldens and regressions only grow; the harness report only gets more detailed) and closed on the gating end (chapter 04 and mod-105 define the gate).

## Why *prompt-centric*

Not every eval a product team runs is prompt-centric. End-to-end feature eval also measures UI copy, retrieval precision, tool-call correctness, latency, cost. Business-metric eval measures user satisfaction, task completion, retention. Safety eval measures harm rates against a red-team corpus.

The Prompt Engineer owns the *prompt-centric* slice: holding everything else fixed (same retrieval, same tools, same schema, same model where possible), does changing the prompt text move the output quality metric? That isolation is what lets a prompt change be defended as "this change improved the artifact" rather than "something upstream got better and the prompt change happened to coincide."

This has two concrete consequences for how you run the harness:

- **Pin everything that isn't the prompt.** Model ID including version suffix, decoding config (temperature, top_p, max_tokens, seed if the provider supports it), tool catalogue, retrieval-set snapshot. mod-104 drew the model-ID pinning discipline; mod-106 inherits it and extends it to the whole harness run.
- **Sweep the variables that matter.** The three variables the harness always sweeps are prompt variant, model (at minimum, the production model plus one cross-family alternative), and decoding temperature. Others (retrieval top-k, tool subset, schema wording) are swept when the change the Prompt Engineer is defending touches them.

Depth beyond this — judge-vs-human calibration at corpus scale, drift tracking, online eval infrastructure, bootstrap confidence intervals, CI/CD platform work for the eval harness — defers to the eval-engineer peer. Chapter 07 draws the cooperation line.

## The Husain stance: "look at your data"

Before any technique: *the single most important habit* is reading outputs. Husain and the modern practitioner canon (Eugene Yan, Shreya Shankar's work on production ML monitoring, Chip Huyen's *AI Engineering*) are all unanimous on this. Eval is the formal structure; *looking* is where the eval comes from.

Concretely, before you author a golden set, you read 100 recent production traces for the prompt you are evaluating. Before you author a pairwise rubric, you read 20 real head-to-heads between the current prompt and a candidate variant. Before you add a regression fixture, you read the trace of the incident that caused it.

If you skip the reading, the eval you author is a measurement of the *prompt you imagined*, not the prompt that is running in production. Shankar et al.'s "[Who Validates the Validators?](https://arxiv.org/abs/2404.12272)" makes the empirical case: practitioners iterate their eval criteria more than they iterate their prompts, and the iteration is driven by reading outputs. Build the muscle before you build the harness.

## The per-feature scope

An eval surface is authored *per feature*, not per prompt. A feature usually contains more than one prompt (planner, executor, reflection, output-shaper), and the eval surface measures the feature's user-visible output, which is a composition. Chapter 04 is where translating product success criteria down to per-prompt pass criteria gets drilled.

The sizing question students ask most often: *how many golden cases are enough?* The answer chapter 02 defends is **20–50 cases per feature to start**, growing via the ratchet from chapter 06. More than that at the start is overkill and discourages reading each case; fewer leaves the pass-rate signal too noisy to act on. The eval-engineer peer worries about statistical power at platform scale. The Prompt Engineer worries about *signal density* at feature scale.

## What this module does *not* cover

Explicitly out of scope, deferred to the named peer or to another module:

- **Judge-vs-human calibration at corpus scale**, bootstrap confidence intervals, drift tracking, online eval systems, eval-platform CI/CD — defer to `ai-eval-engineer`. Chapter 07.
- **Red-team and adversarial safety eval** — mod-107 is the authoritative module. This module's regression fixtures include adversarial cases, but the systematic safety eval programme lives in mod-107.
- **Agent-trajectory eval** (step-by-step planner / actor / reflection correctness over long horizons) — mod-109 picks up the thread; this module covers single-turn prompt eval and the simple multi-turn cases a single feature produces.
- **Benchmark curation, academic eval suites, leaderboard interpretation** — read the links in `resources.md` for context, but these are not what ships a product feature.

## Summary

- A prompt-centric eval surface has four artifacts: goldens, a pairwise side-by-side rubric, regression fixtures, a sweep harness.
- The loop is open at the top (goldens and regressions grow) and gated at the bottom (chapter 04 and mod-105 define the merge gate).
- The Prompt Engineer owns this loop at feature altitude; platform-scale eval infrastructure defers to `ai-eval-engineer` (chapter 07).
- Before you author any of these artifacts, read 100 real traces. The Husain stance — "your AI product needs evals" — is downstream of the "look at your data" discipline.
- Start with 20–50 golden cases per feature. Grow via the regression ratchet, not by inflating the initial set.
- Red-team and adversarial safety eval are mod-107's job; agent-trajectory eval is mod-109's. This module is single-feature prompt-centric eval.
