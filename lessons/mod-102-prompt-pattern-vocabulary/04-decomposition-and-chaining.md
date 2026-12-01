# Decomposition Prompts and Prompt Chaining

## Motivation

Reasoning elicitation (chapter 03) puts the reasoning *inside one turn*. Decomposition does the opposite: it *breaks the task into smaller subtasks* and puts those on separate turns, or on separate scaffolded sections of the same turn. Decomposition is what you reach for when a task is simply too many things for one prompt to handle well.

Three primary sources anchor this chapter:

- [Zhou et al. — "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (arXiv:2205.10625, 2022)](https://arxiv.org/abs/2205.10625) — the Least-to-Most pattern: first decompose into subproblems, then solve them in order, feeding each solution forward.
- [Khot et al. — "Decomposed Prompting: A Modular Approach for Solving Complex Tasks" (arXiv:2210.02406, 2022)](https://arxiv.org/abs/2210.02406) — Decomposed Prompting (DecomP): a decomposer prompt that routes subproblems to specialised sub-prompts.
- [Wang et al. — "Plan-and-Solve Prompting" (arXiv:2305.04091, 2023)](https://arxiv.org/abs/2305.04091) — a zero-shot variant: produce a plan, then execute it.

Alongside those is the practitioner concept of **prompt chaining**: using the output of one LLM call as a structured input to the next. This is heavily documented in the provider canons — [Anthropic — Chain prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts), the [OpenAI Cookbook](https://cookbook.openai.com/), and Lilian Weng's [Prompt Engineering essay](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/).

The Prompt Engineer's job for the family: recognise when a task is *shaped* for decomposition, author the sub-prompts, and defend the one-turn-vs-chain tradeoff against latency, failure propagation, and operability.

## Core concept: the per-subtask failure rate compounds

A single prompt doing five things has to get all five right in one pass. If each of the five subtasks has p=0.9 reliability, the end-to-end reliability is 0.9^5 ≈ 0.59. A chain of five prompts, each doing *one* thing well at p=0.95, is 0.95^5 ≈ 0.77. The chain is still imperfect, but the bottleneck has moved from "model couldn't juggle five things" to "subtasks have to be reliable individually," which is a much more fixable failure mode.

Decomposition is about moving the failure modes to a place where you can address each one in isolation. That has costs — more calls, more latency, more plumbing — and benefits — observability, independent iteration, cleaner evals.

## Least-to-Most (Zhou et al., 2022)

Least-to-Most has two phases:

1. **Decomposition.** Ask the model to produce a list of sub-questions in increasing order of difficulty.
2. **Sequential solving.** Solve each sub-question in order, feeding the answer to the next sub-question into the next prompt turn.

The paper's headline result is on compositional generalisation benchmarks (SCAN, DROP, GSM8K): Least-to-Most solved problems containing more compositional structure than any example in the prompt, where plain CoT failed.

Authoring template (two prompts, run in sequence):

```
# Prompt A — decompose
System: Given a problem, list the sub-problems that must be solved first,
in order from simplest to most complex. Number them. Produce nothing else.

Problem: <problem>
```

```
# Prompt B — solve one sub-problem, carrying prior answers
System: You are solving one sub-problem. The original problem is:
<problem>

Previously solved sub-problems and their answers:
<carried context>

Current sub-problem:
<sub-problem N>

Solve this sub-problem. Produce the answer on a line starting with "Answer:".
```

Prompt B is called once per sub-problem, each time with the prior answers accumulated into the carried context. The final sub-problem's answer is the overall answer.

When Least-to-Most fits:

- Problem is clearly compositional: the hard version is the easy version applied more times.
- Solving sub-problems in order *unblocks* the harder ones — the answer to sub-problem 2 is an input to sub-problem 3.
- You can tolerate the latency of N sequential calls.

When it doesn't fit:

- The sub-problems do not have a natural ordering (they are independent). Use fan-out chaining instead.
- The decomposition step itself is the hard part and the model gets it wrong. In that case, author the decomposition yourself — it becomes a static chain (below), not model-produced decomposition.

## Decomposed Prompting (Khot et al., 2022)

Decomposed Prompting (DecomP) adds a routing dimension on top of Least-to-Most. A single **decomposer** prompt reads the input, produces a program of sub-operations, and each sub-operation is handled by a dedicated **sub-prompt** specialised for that operation. The paper describes it as "modular prompting": each sub-prompt is a reusable, independently-evaluable primitive.

A concrete shape:

```
# Decomposer
System: You are a planner. Given the problem, emit a program as an ordered
list of operations. Each operation is one of:

  extract(text, field): pull a field from a block of text
  classify(text, categories): assign one of the given categories
  compare(a, b, criterion): compare two values on a criterion
  summarise(text, length): summarise under a length cap

Emit one operation per line in the form: step N: op_name(args).
```

```
# Sub-prompt: extract
System: Extract the specified field from the text. Produce only the extracted
value, nothing else.

Text: <text>
Field: <field>
```

```
# Sub-prompt: classify
System: Choose exactly one of the given categories. Produce only the chosen
category, nothing else.

Text: <text>
Categories: <categories>
```

Three things DecomP buys you that Least-to-Most does not:

1. **Reusable sub-prompts.** `extract`, `classify`, `compare`, `summarise` are shared primitives across features. Version them once in the prompt registry (mod-105), test them once in the eval suite (mod-106), reuse them everywhere.
2. **Independent debugging.** When a chain produces a wrong answer, tracing which *sub-prompt* failed is straightforward because each has its own trace span (mod-111).
3. **Heterogeneous models per step.** The classification sub-prompt might run on a fast cheap model; the summarisation sub-prompt on a bigger one. The decomposer picks the plan; the runner picks the model per step.

When DecomP fits:

- You are shipping multiple features that share the same sub-operations.
- You need per-step observability for operational / incident reasons.
- Different sub-operations have different reliability or cost targets.

When it doesn't:

- The feature is one-off and the decomposer + N sub-prompts is overkill vs. a single turn.
- Sub-operations are too tightly coupled to be modularised.

## Plan-and-Solve

[Wang et al. — "Plan-and-Solve Prompting" (arXiv:2305.04091, 2023)](https://arxiv.org/abs/2305.04091) is the zero-shot cousin of Least-to-Most. Instead of asking a model to produce sub-problems, you give it a trigger phrase like:

> "Let's first understand the problem and devise a plan to solve it. Then, let's carry out the plan and solve the problem step by step."

...which coaxes planning and execution out in one turn. The paper reports it outperforms zero-shot CoT on several reasoning benchmarks because the plan step catches errors that an unplanned trace makes.

This is a cheaper, single-turn variant worth trying before escalating to a full Least-to-Most or DecomP chain.

## Prompt chaining as the practical shape

"Prompt chaining" is the practitioner term for using the output of one LLM call as a structured input to the next. It subsumes all of the above and shows up in every provider's docs:

- [Anthropic — Chain prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts) frames it as "breaking complex tasks into smaller subtasks" and gives examples including validation, summarisation chains, and multi-step extraction.
- The [OpenAI Cookbook](https://cookbook.openai.com/) has dozens of chained-call examples (RAG pipelines, multi-step agents, structured extraction with validation).
- Lilian Weng's [prompting essay](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) treats chaining as a core technique, often paired with self-criticism (chapter 06).

Four chain shapes a Prompt Engineer should recognise:

1. **Pipeline (A → B → C).** Each step transforms the output of the previous one. Example: extract facts → classify entities → format as report.
2. **Fan-out, then merge (A → {B1, B2, B3} → merge).** The first step splits the input into independent sub-items; parallel calls handle each; a final step merges. Example: decompose a complex question into sub-questions, answer each in parallel, synthesise.
3. **Generate + validate (A → validator → maybe A).** One prompt produces a candidate; a second prompt checks constraints; on failure, re-call A with the critique. This is the bridge to Self-Refine (chapter 06).
4. **Router + specialists (A routes → one of B1..Bn).** A classifier prompt picks the specialist; the specialist produces the answer. This is DecomP-shaped.

Every chain introduces at least three things the role authors explicitly:

- **The interface between steps.** What exact shape does step N produce, and what shape does step N+1 consume? JSON is often the right answer (mod-108). Strings-with-markers are the wrong answer unless the parser is robust and versioned.
- **The failure-propagation policy.** When step N fails or returns off-spec, does step N+1 get called with a degraded input, or does the chain halt, or does it retry step N? The spec needs this.
- **The observability shape.** Each step produces a trace span with inputs, outputs, timing, and prompt version. Picked up again in mod-111.

## One turn or a chain: the actual decision

The decision is almost never "is decomposition better than one turn in general." It is "for *this feature, this latency budget, this failure mode*, does splitting the task pay back the complexity tax?"

A defensible rubric:

| Observation | Try | Why |
|---|---|---|
| Task is simple, model gets it right, latency is tight | One turn, no decomposition | Lowest-complexity thing that works |
| Model gets some sub-pieces right, others wrong, in one turn | Still one turn — try CoT or Plan-and-Solve first | A trigger phrase is cheaper than a chain |
| Specific sub-task is reliably broken; other sub-tasks are fine | Extract just that sub-task into its own call | Minimise the blast radius |
| Task is clearly multi-step with ordered dependencies | Least-to-Most chain | Each step feeds the next |
| Sub-operations are reusable across features | Decomposed Prompting with shared sub-prompts | Reuse and per-step evals |
| Sub-operations are independent and parallelisable | Fan-out + merge chain | Parallelism wins latency |
| You need per-step validation | Generate + validate chain | Isolates the validation logic (see chapter 06 for self-refine) |

Factors that push toward one turn:

- Tight latency budget (<2s user-facing).
- High per-call fixed cost (you're already paying for a big model with a big context).
- Simple parsing contract (you don't want to maintain an inter-step schema).

Factors that push toward a chain:

- Observability requirement for post-hoc debugging.
- Different models for different steps (cheap for classify, big for synth).
- Independent iteration on sub-prompts without regressing the whole chain's evals.
- Reliable sub-prompt reuse across features.

## A worked example: contract-review assistant

Feature: given a sales contract, produce a review note listing non-standard clauses, risk level, and suggested redlines.

One-turn version:

```
System: You are a contract reviewer. Given the contract, produce a JSON object
with { non_standard_clauses: [...], risk_level: "low|medium|high",
redlines: [...] }. Be precise.

User: <contract>
```

Fine for short, standard-ish contracts. Fails when:

- Contract is long (model loses track of specific clause numbers).
- Risk-level calibration drifts (model is inconsistent at borderline cases).
- Redline language needs house style (which the generic model doesn't always produce).

Chain version (DecomP-shaped):

```
# Step 1 — extractor
Output: list of clauses with ids, texts, and types.

# Step 2 — non-standard filter
Input: clauses from step 1
Output: subset flagged as non-standard with a reason.

# Step 3 — risk scorer
Input: non-standard clauses
Output: per-clause risk (low/medium/high) + aggregated risk.

# Step 4 — redline writer
Input: non-standard clauses + risk + house-style guide
Output: redline text per clause in house style.

# Step 5 — aggregator
Input: outputs of 2, 3, 4
Output: the final review-note JSON.
```

Tradeoffs of the chain here:

- +4 calls of latency (maybe 10–30s end-to-end vs. 3–5s).
- Each step is independently evaluable: step-1 extraction accuracy, step-3 risk calibration, step-4 style adherence.
- When a bad review ships, the incident retro (mod-111) can identify which step failed, not just "the prompt failed."
- The redline writer can use a bigger, more careful model; the extractor can use a fast cheap one.

For a legal-review feature where the review-note goes to a human reviewer, the chain is the better choice. For a real-time risk gauge in a UI, the one-turn is probably right.

That is the kind of defense this role owns in product conversations.

## Common mistakes

- **Chaining when CoT in one turn would do.** The chain has real cost; don't pay it if the model already succeeds with a reasoning trace.
- **Letting the inter-step interface be free-form text.** Prose-to-prose chains are fragile. Commit to a JSON schema between steps (mod-108).
- **Not specifying what happens on partial failure.** Which step gets retried? What is the fallback if a step produces an off-spec output?
- **Chaining for the sake of observability without owning the traces.** If the trace spans don't exist in your observability stack (mod-111), the chain's debugging benefit is theoretical.
- **Decomposing the easy part.** Decomposition should move the failure mode to a fixable place; if the hard sub-problem stays in one monolithic sub-prompt, the chain didn't help.
- **Confusing "a chain" with "an agent."** Chains are deterministic. Agents have model-controlled control flow. We author both (chapters 05 and mod-109), but confusing them in a design conversation undermines the scope boundary with `agentic-ai-engineer`.

## Scope-boundary reminder

- **Sub-prompt texts** — fully ours.
- **Inter-step JSON schema and failure-propagation policy** — co-owned with `applied-ai-engineer`; this role authors the schema at the prompt-text level, the engineer wires it into application code.
- **Orchestration (chain runner, retries, step-skip logic)** — defers to `applied-ai-engineer` / `context-engineer` for deterministic chains, to `agentic-ai-engineer` for anything with model-driven branching.
- **Reusable sub-prompt registry entries** — ours, with `applied-ai-engineer` on the integration side (mod-105).

## Summary

- Decomposition moves failure modes from "one prompt juggling everything" to "individually-fixable sub-prompts."
- [Zhou et al. Least-to-Most](https://arxiv.org/abs/2205.10625): decompose, then solve in order; the model does the decomposition.
- [Khot et al. Decomposed Prompting](https://arxiv.org/abs/2210.02406): decomposer routes sub-ops to reusable specialist sub-prompts; good when sub-ops are shared.
- [Wang et al. Plan-and-Solve](https://arxiv.org/abs/2305.04091): zero-shot decomposition-shaped trigger in one turn.
- Prompt chaining shapes to recognise: pipeline, fan-out+merge, generate+validate, router+specialists.
- One turn vs. chain is a per-feature decision: latency, observability, reuse, per-step modelling needs.
- Author sub-prompts, interfaces between steps, and failure-propagation policy. Defer chain controllers and model-driven branching to the right peers.
