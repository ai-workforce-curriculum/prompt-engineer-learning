# exercise-04: Decomposed Prompt vs Single-Turn — Decision Memo

**Estimated effort:** 3 hours

## Objective

For the feature you have been working on across exercises 01-03, decide whether the spec is one spec with one prompt or a stack of sub-specs with chained prompts. Prototype both versions on a small eval set, measure the three real costs chapter 06 names (latency, cost, observability), and produce a decision memo that defends your choice with numbers. The deliverable is a memo a lead engineer and a PM would read and either sign on or ask specific questions about.

Reinforces chapter 06 ("One Spec or Several: the Decomposition Decision"). Builds on mod-102 chapter 04 (decomposition pattern vocabulary) and feeds forward into mod-105 (the stack is the versioning unit), mod-106 (per-step eval surface), and mod-111 (per-step trace design).

## Prerequisites

- Exercises 01-03 complete.
- An eval harness capable of running at least 50 cases through a single prompt and a 2–4-prompt chain, recording per-call latency, per-call token counts, and pass/fail against expected outputs.
- A clear latency budget for the feature (from exercise-03 engineering conversation).
- Pricing data for the providers / models you will call, so cost can be reported in real dollars (not just token counts).

## Steps

1. **Enumerate the chapter-06 signals.** In `notes/04-signals.md`, walk the five decomposition signals against your feature and score each as *strong* / *moderate* / *weak*:
   - Task statement has more than one verb linked by "and."
   - Different sub-tasks have different success criteria.
   - Different sub-tasks reward different patterns.
   - Different sub-tasks have different reliability or cost targets.
   - Different sub-tasks are reused across features.
   Record the evidence behind each score — not just "strong" but "strong because success criteria for extraction, scoring, and generation are measured on different rubrics."

2. **Draft the single-turn version.** In `prompts/04-single-turn.md`, author the spec+prompt for a single-prompt implementation. Use the exercise-01 / 02 prompt as a starting point. If a single prompt is already clearly inadequate, still produce this version — it is the baseline you compare the chain against.

3. **Draft the chain version.** If the signals suggest decomposition, draft the chain in `spec/04-chain-master.md` + `spec/04-chain-step-<n>.md` per sub-step. Each sub-step is a complete seven-section spec, per chapter 06. Draft the chain diagram, the per-step-model table, and the failure-propagation policy. Draft the inter-step JSON schemas in `schemas/04-step<n>.json`.

   If the signals do *not* suggest decomposition, still produce a "plausible decomposed version" as a counterfactual — this is the version you argue *against* in the memo, and producing it forces you to show your work.

4. **Run both versions on 30-50 cases.** Use a subset of your exercise-02 goldens + 10-20 real-input samples. For each version, record per-case:
   - End-to-end latency (p50, p95) in ms.
   - Total cost in dollars (summing all provider calls).
   - Per-step latency and cost for the chain.
   - Pass/fail on your spec's success criteria.
   - Observability: how long did it take to figure out why a failed case failed? ("30s per failed case in the single-turn version; 15s per failed case in the chain version because the trace spans told us which step broke.")

5. **Measure the three costs from chapter 06.**
   - **Latency.** Both versions' p50 and p95. Is either over budget? For the chain, is the cumulative latency inside budget with a comfort margin?
   - **Cost.** Both versions' dollar cost per request. For the chain, how much of the cost is repeated inputs vs. de-duplicated by caching / pruning? If caching is on the roadmap but not yet live, what is the current cost vs. the projected cost?
   - **Observability.** For the chain, produce the per-step trace spec: span names, per-span fields, failure-span policy. For the single-turn, produce the output-level trace spec: input, output, latency, prompt version. Compare *what you could learn from each on a representative failure.*

6. **Produce the decision memo.** `notes/04-decision-memo.md`, 1-2 pages. Structure:
   - **Summary.** One sentence: single-turn or chain, and the key reason.
   - **Decision.** Which version you will ship, at which version number.
   - **Signals.** Table from step 1 with scoring and evidence.
   - **Numbers.** Latency / cost / observability data from steps 4-5, side by side.
   - **Chapter-06 defense.** Answer the four questions the master spec is required to answer: *why not one prompt / why this many steps / which costs are accepted at what measured level / what is the fallback-to-merged path?* (If you chose single-turn, invert these: why not a chain, why this one prompt, which risks are accepted, what is the path to decomposition if the single-turn fails.)
   - **Risks and open questions.** Specific places you expect the decision to be challenged, and your pre-authored rebuttal.
   - **Signers.** Names you will ask to sign; what their sign-off means.

7. **Pre-rebut the obvious pushbacks.** For each of these three pushbacks, write a short response:
   - "A chain is more debuggable." (Is it, in your trace infra? What does your step-5 observability analysis say?)
   - "A single prompt is simpler." (At what cost? Which of the five signals makes this a false simplicity?)
   - "We can always decompose later." (Can you? What is the cost of the eventual split vs. the cost of the current chain?)

8. **Author the alternate-choice contingency.** If your memo recommends single-turn, write a one-paragraph plan in `notes/04-fallback-to-chain.md` for *when* you would split (which observed failures would trigger the split, what the split would look like). If you recommend a chain, write a plan for *when* you would collapse back to single-turn (what per-step eval data would convince you the complexity tax isn't paying back).

## Acceptance criteria

- `notes/04-signals.md` has all five signals scored with evidence.
- Both a single-turn and a chain prototype exist, even if the chain version is a counterfactual.
- Numbers in the decision memo are *measured*, not estimated: p50 / p95 latency, dollar cost, and pass/fail come from actual runs.
- The chain version's inter-step schemas are complete and consistent (step N's output schema matches step N+1's input schema).
- The decision memo answers all four chapter-06 required questions.
- The pre-rebuttals to the three obvious pushbacks exist and are specific to your feature (not generic).
- The alternate-choice contingency plan exists and names specific trigger conditions.

## Stretch goals

- **Run a third version: Plan-and-Solve in one turn.** From [Wang et al. — "Plan-and-Solve Prompting" (arXiv:2305.04091)](https://arxiv.org/abs/2305.04091), the zero-shot planning + execution trigger is a middle ground between single-turn and multi-step chain. Prototype it, measure the same three costs, and add a row to the memo. In some tasks Plan-and-Solve collects most of the chain's benefit at single-turn cost.
- **Measure with and without prompt caching.** For Anthropic / OpenAI / Google surfaces that support prompt caching, run the chain version twice: once with every call fresh, once with static prefixes cached. The caching delta on a chain's cost can be dramatic; the memo is stronger with the number in it.
- **Assign heterogeneous models per chain step and re-measure.** If the chain has 3+ steps, try a cheap small model on step 1 (extraction) and a bigger model only on the generation / reasoning step. Measure the cost / quality tradeoff. This is the chapter-06 "per-step-model table" in practice.
- **Run a tabletop with an `applied-ai-engineer` peer.** Walk them through the chain's inter-step schema, the failure-propagation policy, and the retry logic. Capture their questions and corrections. The chain's success often rides on their judgment; the exercise is the first rehearsal.
- **Classify where the chain crosses the agent line.** If application code's logic for picking the next step grows beyond a static switch (e.g., "if step 2's confidence < 0.6, re-run step 2 with a different prompt"), you may have crossed into agent territory. In `notes/04-agent-boundary.md`, identify any such places in your chain and flag the handoff to `agentic-ai-engineer` and mod-109.
