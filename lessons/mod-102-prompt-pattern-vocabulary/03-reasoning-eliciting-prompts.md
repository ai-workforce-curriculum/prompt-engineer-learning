# Reasoning-Eliciting Prompts

## Motivation

A base instruction-tuned model, asked a reasoning-heavy question, defaults to a short, confident, often wrong answer. Four techniques — each introduced by a cited paper and each with a distinct cost profile — change that behaviour by *making the model write intermediate work before committing to a final answer*. They are the "Thought Generation" and "Ensembling" families in [the Prompt Report](https://arxiv.org/abs/2406.06608), and they are the single most-cited cluster of prompting techniques in product work.

The four this chapter drills:

- **Chain-of-Thought (CoT)** — [Wei et al. — "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (arXiv:2201.11903, 2022)](https://arxiv.org/abs/2201.11903). Few-shot exemplars that each include an explicit reasoning trace, then let the model write its own trace before answering.
- **Zero-shot CoT** — [Kojima et al. — "Large Language Models are Zero-Shot Reasoners" (arXiv:2205.11916, 2022)](https://arxiv.org/abs/2205.11916). The same effect, triggered without exemplars by a single trigger phrase like "Let's think step by step."
- **Self-Consistency** — [Wang et al. — "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (arXiv:2203.11171, 2022)](https://arxiv.org/abs/2203.11171). Sample N CoT traces at non-zero temperature, pick the most common final answer.
- **Tree-of-Thoughts (ToT)** — [Yao et al. — "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (arXiv:2305.10601, 2023)](https://arxiv.org/abs/2305.10601). Generate multiple candidate thoughts at each step, evaluate them, and search over a tree of reasoning paths.

The Prompt Engineer's job for each: author the prompt-text slice correctly, know which task shapes it fits, and defend when its cost / latency earns its keep.

## Core concept: "elicit, don't demand"

Karpathy's "State of GPT" framing from mod-101 chapter 05 — *instruction-following is a trained behaviour, not an architectural guarantee* — lands hardest here. You cannot order the model to reason. You can only *elicit* reasoning by giving it room to produce intermediate tokens before the final answer, and by making the *shape* of those tokens easy to produce given what the model has seen in pretraining.

The four techniques are all ways of giving the model that room:

- CoT shows the model examples of what reasoning looks like for this task.
- Zero-shot CoT swaps the examples for a trigger phrase the model recognises from pretraining.
- Self-Consistency pays for more samples to get a confidence signal over the reasoning.
- Tree-of-Thoughts pays for structured search over reasoning branches instead of a single linear trace.

They are ordered by cost. A disciplined Prompt Engineer tries them in that order on a task, and stops at the first one that meets the target.

## Chain-of-Thought (Wei et al., 2022)

CoT is few-shot ICL with reasoning steps in each exemplar. The original paper tested it on grade-school math (GSM8K), symbolic reasoning, and commonsense tasks, and reported very large gains on math in particular when applied to sufficiently large models.

Authoring template:

```
System: Given a word problem, think step by step, then give the final answer
on a new line starting with "Answer:".

Example:
Problem: Roger has 5 tennis balls. He buys 2 more cans of tennis balls.
Each can has 3 tennis balls. How many tennis balls does he have now?
Reasoning: Roger started with 5. Two cans times 3 balls each is 6 more.
5 + 6 = 11.
Answer: 11

Example:
Problem: The cafeteria had 23 apples. If they used 20 to make lunch and
bought 6 more, how many apples do they have?
Reasoning: Start with 23. Used 20, so 3 are left. Then bought 6 more, so
3 + 6 = 9.
Answer: 9

Problem: <user problem>
Reasoning:
```

Two authoring moves that matter:

1. **Terminate the reasoning cleanly.** The `Answer:` prefix on a new line gives downstream parsers something to anchor. Without it, you get prose and no reliable extraction point.
2. **Match the reasoning granularity of the exemplars to the task.** If exemplars reason in one step, the model will too. On harder problems, write exemplars that genuinely show multi-step decomposition.

CoT's strongest signal is on tasks whose correct answer depends on *several facts combined with a short deduction*: arithmetic, unit conversion, multi-hop extraction, policy-rule application, structured eligibility decisions.

CoT's weakest signal is on:

- **Simple classification** where the answer is one of a small fixed set and the model is already confident. CoT here just adds latency.
- **Pure recall** where there is nothing to "reason about" — the model either knows the answer or does not; prolonging the output does not help.
- **Open-ended generation** where there is no *right answer* for the reasoning to lead to. CoT does not sharpen creativity.

## Zero-shot CoT (Kojima et al., 2022)

Kojima et al.'s one-line result: on sufficiently capable models, adding a single phrase like **"Let's think step by step."** before the answer produces CoT-shaped reasoning *without any exemplars at all*. On GSM8K with the models they tested, it took zero-shot accuracy from ~18% to ~40% — about three-quarters of the gain of full few-shot CoT, at zero exemplar cost.

Authoring template:

```
System: Given a word problem, think step by step, then give the final answer
on a new line starting with "Answer:".

Problem: <user problem>
Let's think step by step.
```

Two subtleties:

1. **The trigger phrase matters.** "Let's think step by step" is the Kojima et al. phrasing; "think carefully," "explain your reasoning," "walk through this" all behave *similarly* but not identically. Pick one phrase, evaluate it, and stick with it. Modern instruction-tuned models will often behave CoT-style on any reasonable trigger, but reproducibility requires a fixed phrase.
2. **Modern instruction-tuned and reasoning models may already produce reasoning tokens.** OpenAI o-series and Claude's extended-thinking modes produce an internal reasoning trace by default or on request. Zero-shot CoT as a prompt-text technique is still useful on non-reasoning models (most GPT-4-class, non-thinking Claude, Gemini Flash) and when you want the reasoning to be *visible in the response* rather than hidden in a reasoning channel. Interactions with native reasoning features defer to mod-108 / mod-109.

When to pick zero-shot CoT over few-shot CoT:

- Exemplars are expensive to write or maintain.
- The task framing is well-known enough that pretraining has a strong prior.
- You need to launch fast and will add exemplars later only if the ablation shows headroom.
- The failure modes of the task are not about *shape* (which few-shot would fix) but about *depth of reasoning* (which the trigger phrase alone can unlock).

## Self-Consistency (Wang et al., 2022)

Self-Consistency is an *ensemble over CoT samples*, not a prompt-text change by itself. The move is:

1. Sample N CoT traces at non-zero temperature (typically T between 0.5 and 1.0, N between 5 and 40).
2. Extract the final answer from each trace.
3. Pick the most common final answer (majority vote). Ignore the reasoning traces for the vote itself.

Wang et al. report consistent gains over single-sample CoT on math and reasoning benchmarks, with diminishing returns past roughly N=20–40 samples.

Authoring template at the prompt-text level:

```
System: Given a word problem, think step by step, then give the final
answer on a new line starting with "Answer:".
<optionally: few-shot CoT exemplars>

Problem: <user problem>
Let's think step by step.
```

...and then the *runner* calls the model N times at non-zero temperature and votes on the `Answer:` lines. The prompt text itself is identical to CoT.

Three authoring decisions this role still owns:

1. **The answer extraction contract.** The majority vote only works if the final answer is extractable. Standardise the `Answer:` prefix, or require a structured output with an `answer` field.
2. **The equivalence predicate for voting.** For numeric answers, exact match may be too strict (`"11"` vs `"11 tennis balls"`). For free text, you may need canonicalisation. For JSON answers, you may need to vote per-field rather than on the whole object. Spell this out alongside the prompt.
3. **Fallback when the vote is tied.** If no majority emerges, do you re-sample, fall back to the lowest-temperature run, or escalate? The spec needs this answered.

When to pick Self-Consistency:

- Reasoning-heavy task where the single-CoT answer is often wrong *in different ways* across samples — signals the model knows the answer with some probability and voting recovers it.
- Downstream consumer tolerates 5–40x per-call latency and cost for this call.
- Answer extraction is reliable enough to aggregate.

When *not* to pick it:

- Latency-sensitive user path (chat with sub-second response targets).
- Open-ended generation (summaries, suggestions) where "majority answer" has no clean meaning.
- Low-value calls where the extra spend doesn't pay back in error-rate reduction.

Self-Consistency is often best positioned as an *offline* technique — used in eval runs (mod-106) to establish a ceiling, used in batch pipelines where latency is cheap, or used selectively on high-value user turns (e.g., the "compute" step in a decision workflow).

## Tree-of-Thoughts (Yao et al., 2023)

ToT generalises CoT from a linear reasoning trace to a *tree of reasoning branches*. At each step, the model proposes several candidate next thoughts; a value function (another LLM call, or a programmatic check) scores them; search (BFS, DFS, or beam) decides which branches to expand. The paper demonstrates ToT on tasks where Chain-of-Thought struggles — Game of 24, creative writing with constraints, mini-crosswords.

ToT is where this chapter crosses the boundary from *prompt-text patterns* into *orchestration code around the prompt*. The pieces a Prompt Engineer still owns:

- **The "thought generator" prompt** — asks the model to propose K candidate next thoughts given the current state.
- **The "evaluator" prompt** — scores or ranks candidate thoughts.
- **The "final answer" prompt** — produces the answer given a chosen reasoning path.

The piece we do *not* own:

- **The search controller** — the BFS/DFS/beam logic, pruning, branch budget. This is orchestration code and defers to `agentic-ai-engineer` or `applied-ai-engineer`.

Prompt-text skeletons:

```
# Thought-generator prompt
System: You are solving <task>. The current reasoning state is:
<state>

Propose exactly K distinct next thoughts, numbered 1..K. Each thought should
advance the solution in a different direction. Return one thought per line in
the form:
  <n>. <thought>
```

```
# Evaluator prompt
System: You are evaluating candidate next thoughts for <task>. The current
state is:
<state>
Candidate thoughts:
<numbered list>

For each candidate, rate on a scale from 1 (unpromising) to 5 (very promising),
with one short reason. Return as:
  <n>. score=<1-5>. reason=<...>
```

When to pick ToT:

- The task has a *clear value function* — you can score an intermediate state. Game-of-24-style tasks, path-planning, constraint-satisfaction, structured search.
- Chain-of-Thought + Self-Consistency at N=40 is still short of the target and the task has search structure.
- Latency budget tolerates minutes or compute budget tolerates dozens of calls per user turn.

When not to pick it:

- No clean way to score an intermediate state — you'll end up with an LLM evaluator whose judgment is itself the bottleneck.
- Real-time user-facing feature where multi-second latency is unacceptable.
- The task has no branching structure (summarisation, translation, chatty generation).

ToT is often the *wrong* reach in product work. It deserves a place in the vocabulary, but on most product features, CoT + Self-Consistency or CoT + Decomposition (chapter 04) is the better bet.

## Defending the choice: when does the extra cost earn its keep

The four techniques are ordered by cost:

| Technique | Extra calls per user turn | Extra tokens per call | Who pays the complexity tax |
|---|---|---|---|
| Zero-shot CoT | 0 | +50-500 output tokens | None beyond latency |
| Few-shot CoT | 0 | +hundreds of input tokens (exemplars) + output tokens | Exemplar maintenance |
| Self-Consistency | N-1 extra | Each call = CoT cost | Answer-extraction + voting code |
| Tree-of-Thoughts | 10s–100s | Each call = partial-state cost | Search controller code (defers out) |

A defensible rubric:

| Observation | Try | Why |
|---|---|---|
| Fast model, short task, acceptable accuracy | No reasoning elicitation (zero-shot direct) | Don't add cost you don't need |
| Small gap; shape is fine; depth of reasoning is the issue | Zero-shot CoT | Zero exemplar cost, often recovers most of the gap |
| Zero-shot CoT still short; task has subtle reasoning patterns | Few-shot CoT | Exemplars teach the pattern |
| CoT works some of the time; answer varies across samples | Self-Consistency with modest N (5–10) | Vote on the thing the model already sometimes gets right |
| Clean value function exists; task is combinatorial search | Tree-of-Thoughts (coordinate with `agentic-ai-engineer`) | Structured search over reasoning paths |
| Task is open-ended / creative | None of the above | Reasoning elicitation doesn't help; look to decomposition (chapter 04) instead |

The decision rubric in chapter 07 compresses this and the ICL rubric into a single table.

## Interaction with reasoning-model surfaces

Modern reasoning-oriented model surfaces (OpenAI o-series, Claude extended thinking, Gemini 2.5 thinking) produce internal reasoning before their visible answer. On those surfaces:

- **Explicit CoT in the prompt is often redundant**, sometimes counter-productive (the model does its own reasoning well; your prompt shouldn't contradict it).
- **Self-Consistency as sampling across runs** still works, with the same cost/benefit tradeoff — but the API for controlling thinking budget and visibility is provider-specific. mod-104 and mod-108 pick this up.
- **Tree-of-Thoughts in the prompt** is almost always wrong on a reasoning-model surface; the model is already doing branched reasoning internally. If you want it to externalise, you want structured outputs for the branches, not ToT-shaped exemplars.

The rule: if the model has a native reasoning channel, let it do the reasoning and prompt only for the *answer shape and the signals*. If the model does not, apply these techniques to elicit the reasoning you need.

## Common mistakes

- **Adding "think step by step" and claiming CoT.** That's zero-shot CoT. Call it that; run an ablation; cite Kojima et al. The vocabulary discipline from chapter 01 matters here most.
- **Using Self-Consistency without an extractable answer field.** If you cannot reliably pull one unambiguous answer out of each trace, you cannot vote.
- **Running Self-Consistency on temperature=0.** You'll get N identical samples and a "majority" of one trace. Non-zero temperature is load-bearing.
- **Letting the reasoning leak into user output.** For user-facing features, decide whether the trace is shown or hidden — and if hidden, make sure the parser strips it cleanly.
- **Reaching for ToT because it's exotic.** ToT is rarely the right tool on a product feature. Most "ToT-shaped" problems are better served by decomposition (chapter 04) or by handing the search loop to `agentic-ai-engineer`.
- **Ignoring the latency cost for user-facing paths.** CoT is +500ms–2s typical; Self-Consistency multiplies. UX constraints are a real reason to pick zero-shot direct, even when CoT would lift accuracy.

## Scope-boundary reminder

- **CoT and zero-shot CoT** are pure prompt-text patterns — fully ours.
- **Self-Consistency** is a prompt-text pattern + a sampling and voting loop. The prompt and the extraction contract are ours. The sampling / voting runner is orchestration code and defers to `applied-ai-engineer` / `context-engineer` for plumbing.
- **Tree-of-Thoughts** is a prompt-text pattern + a search controller. We own the three prompts (thought generator, evaluator, final answer). The controller is agent-architecture and defers to `agentic-ai-engineer`.

## Summary

- Four techniques, in increasing cost order: [CoT (Wei et al.)](https://arxiv.org/abs/2201.11903), [zero-shot CoT (Kojima et al.)](https://arxiv.org/abs/2205.11916), [Self-Consistency (Wang et al.)](https://arxiv.org/abs/2203.11171), [Tree-of-Thoughts (Yao et al.)](https://arxiv.org/abs/2305.10601).
- Try them in that order on a reasoning-heavy task; stop at the first one that meets the target.
- Reasoning elicitation helps tasks that combine facts with a short deduction. It does not help pure recall, simple classification, or open-ended generation.
- On reasoning-model surfaces (o-series, extended thinking), let the model's native channel do the reasoning; don't double it up in the prompt.
- Self-Consistency and ToT cross the boundary from prompt-text into orchestration code. Author the prompt-text slice correctly; defer the controller to the right peer role.
