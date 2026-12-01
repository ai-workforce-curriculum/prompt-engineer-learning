# Tool- and Action-Shaped Prompts

## Motivation

A tool-shaped prompt is one that *interleaves the model's reasoning with external calls*: a search, a calculator, a database lookup, a function that lives in your application. The model produces a plan, picks a tool, writes the arguments, reads the result, and continues — a loop that keeps running until the task is done.

Two foundational papers anchor the pattern vocabulary:

- [Yao et al. — "ReAct: Synergizing Reasoning and Acting in Language Models" (arXiv:2210.03629, 2022)](https://arxiv.org/abs/2210.03629) — the **ReAct scratchpad**: alternating `Thought → Action → Observation` steps. This is the pattern that put "agent-shaped prompting" into product work.
- [Press et al. — "Measuring and Narrowing the Compositionality Gap in Language Models" (arXiv:2210.03350, 2022)](https://arxiv.org/abs/2210.03350) — the **self-ask** pattern: the model breaks a composite question into sub-questions it can answer, including by calling a search tool.

A related reference, worth knowing: [Schick et al. — "Toolformer" (arXiv:2302.04761, 2023)](https://arxiv.org/abs/2302.04761) — training-time tool-use. This defers to `fine-tuning-engineer`; we author only at inference time.

The important move in this chapter is drawing the slice this role owns. Tool use at the system level is a joint responsibility across `context-engineer`, `agentic-ai-engineer`, and the Prompt Engineer. We own the *text of the prompt* and the *shape of the scratchpad*. We do not own the tool catalog, the executor, or the agent loop.

## Core concept: the Prompt Engineer slice of tool use

Here is what a tool-using feature looks like as a stack:

```
┌─────────────────────────────────────────────────────────────────┐
│  Agent architecture: loop controller, step budget, replanning    │  ← agentic-ai-engineer
├─────────────────────────────────────────────────────────────────┤
│  Context envelope: tool definitions, retrieval, memory, caches   │  ← context-engineer
├─────────────────────────────────────────────────────────────────┤
│  Prompt text + scratchpad shape + tool-use instruction           │  ← Prompt Engineer (this role)
├─────────────────────────────────────────────────────────────────┤
│  Model API surface: function calling / tool_use / responses      │  ← provider
└─────────────────────────────────────────────────────────────────┘
```

The three layers above the model are a team, not one role. A Prompt Engineer who tries to own the agent loop is scope-creeping into `agentic-ai-engineer`. A Prompt Engineer who writes prompt text without understanding what the layers above and below look like cannot write a *good* prompt text, because tool-use prompts are about *shaping the handoff* between the model and the surrounding code.

The authoring deliverables for this role, on a tool-using feature, are:

1. **The system prompt** — role, task, available tools (described in prose, not just schema), when to call each, what to do with the result, when to stop.
2. **The scratchpad shape** — the `Thought / Action / Observation` labels (ReAct) or an equivalent convention; how the model externalises reasoning between tool calls.
3. **The tool-use instructions** — argument shape, error handling, "what to do if the tool returns empty," whether the model may chain tools.
4. **The final-answer prompt** — once the loop terminates, what the user-facing output looks like and what it *must not* contain.

The tool catalog itself (JSON schema of tool arguments), the executor, the step budget, and the result-formatting pipeline all live with context / agent / applied engineers.

## The ReAct scratchpad (Yao et al., 2022)

The ReAct paper introduced a simple, powerful pattern: the model alternates between *thinking* and *acting*, with observations interleaved. A single turn of reasoning looks like:

```
Thought 1: I need to find the capital of Costa Rica, then its population.
Action 1: search[capital of Costa Rica]
Observation 1: San José is the capital of Costa Rica.
Thought 2: Now I need the population of San José.
Action 2: search[population of San José Costa Rica]
Observation 2: The population is approximately 342,000.
Thought 3: I have both facts. Final answer below.
Action 3: finish[San José, population about 342,000]
```

This pattern — three roles alternating — is the heart of ReAct. The authoring moves this role owns:

1. **Label discipline.** Use `Thought N:`, `Action N:`, `Observation N:` as literal, parseable markers. Not "my reasoning is..." but `Thought 1:`. Downstream code parses on these markers; drift breaks parsing.
2. **A terminator action.** `finish[...]` or `return[...]` or a dedicated schema field — the model needs an explicit way to signal "I'm done, here's the answer." Without a terminator, loops hang or over-call.
3. **Tool-argument schemas in prose.** The system prompt describes each tool's signature (`search[query: string]`, `calculator[expression: string]`), when it fits, and what shape of observation to expect back. Reinforced by the executor's enforcement at the code level, but the model needs the prose to pick correctly.
4. **A failure-case policy.** "If the tool returns empty, try one reformulation. If still empty, respond with `finish[I could not find this information]`."

Authoring template:

```
System:
You are a research assistant for an on-call engineer. You have the following
tools available:

  search[query: string] -> short text snippet from an internal knowledge base.
  runbook[name: string] -> full text of the named runbook, or "unknown" if not found.
  finish[answer: string] -> the final answer to return to the user. Call this exactly
    once, as your last action.

Operate in strict ReAct form. On each turn, produce exactly one of:
  Thought N: <one-line reasoning on what to do next>
  Action N: <tool_name>[<args>]

After an Action, you will receive an Observation N: <result>. Continue with
the next Thought.

Rules:
- Do not invent observations. Wait for them.
- At most 6 steps. If you cannot answer in 6, finish with your best attempt
  and note what else would be needed.
- If a search returns empty, try one reformulation before giving up.
- Never call finish[] before you have at least one supporting observation,
  unless the user's question is purely factual and already answered.

User: <question>
Thought 1:
```

A few notes:

- The step budget is in the prompt *and* enforced by the controller. Belt-and-braces. The controller is the backstop; the prompt is the cooperating partner.
- The system prompt explicitly forbids "invent observations" — a known failure mode where models hallucinate the tool result and keep going. Provider function-calling features reduce this because the model emits a structured call rather than freeform text; still worth saying for freeform ReAct prompts.
- The final `Thought 1:` scaffold at the end primes the model to start in the right shape.

## Provider native function-calling vs. freeform ReAct

Modern model surfaces expose structured tool-calling:

- [Anthropic — Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview) — `tool_use` content blocks.
- [OpenAI — Function calling](https://platform.openai.com/docs/guides/function-calling) and the Responses API's tools surface.
- [Google — Gemini function calling](https://ai.google.dev/gemini-api/docs/function-calling).

On these surfaces, the model emits a structured *tool-call request* (JSON with function name and arguments), the application runs the tool, the application sends back a structured *tool result*, and the model continues. The ReAct pattern is still present — think, act, observe — but the "action" is a structured message, not a line of text.

For this role, the authoring implications:

1. **The system prompt still owns tool-use instructions in prose.** When to call which tool; argument style; what to do with results. The schemas are declared in code (owned by `context-engineer`), but the *behavioural guidance* is still prompt text.
2. **The scratchpad becomes less visible.** On native-function-calling surfaces, the model's reasoning between calls may be shorter or hidden. If you need an explicit reasoning trace between tool calls, instruct it: "Before each tool call, produce one sentence of reasoning explaining why this tool and these arguments."
3. **Freeform ReAct is still useful** when you are prototyping without the native API, running on an open-weight model that doesn't expose tool-calling cleanly, or evaluating prompt behaviour without the API's structured-decoding layer.

Rule of thumb: on managed-provider features, use native tool-calling and author the system prompt + behavioural guidance. On open-weight or research-y contexts, freeform ReAct scratchpads are fine.

## Self-ask (Press et al., 2022)

Self-ask is a specialisation: for multi-hop, question-answering-shaped tasks, the model explicitly asks itself follow-up questions, each of which may be answered by a search tool before composing the final answer.

The pattern looks like:

```
Question: Who was the president of the United States when Mount St. Helens erupted?
Are follow-up questions needed here: Yes.
Follow up: When did Mount St. Helens erupt?
Intermediate answer: May 18, 1980.
Follow up: Who was the president of the United States in May 1980?
Intermediate answer: Jimmy Carter.
So the final answer is: Jimmy Carter.
```

Two authoring pieces matter:

1. **The explicit "Are follow-up questions needed" gate.** The model has to decide whether decomposition is warranted; if not, it answers directly. This is the single-turn-vs-chain decision (chapter 04) made *inside* a prompt.
2. **The intermediate-answer slot.** Each follow-up becomes a sub-question that a search tool answers, and the sub-answer gets fed back into the context before the next follow-up.

When self-ask fits:

- Multi-hop QA where the sub-questions are naturally answerable by a lookup tool.
- Factual questions where the model should admit it doesn't know atomic facts and ask for them.

When it doesn't:

- Tasks that are not question-answering shaped (classification, summarisation, generation).
- Short factual queries the model already answers correctly.

Self-ask is often the right structure for RAG-augmented QA features — the "sub-question → search → sub-answer" loop maps cleanly onto retrieval tool calls.

## A worked example: internal-docs QA with tools

Feature: given a user's question, search the internal docs, and produce a short answer with inline citations.

Authoring cut (native function calling surface, Anthropic-flavored, pseudocode):

```python
system = """
You are the internal-docs assistant for an engineering team. You have these tools:

  search_docs(query: string): returns up to 5 passages with {doc_id, title, snippet}.
  open_doc(doc_id: string): returns full text of the doc.

Workflow:
1. If the question is a greeting or clearly off-scope, answer directly.
2. Otherwise:
   a. Think briefly about what to search for.
   b. Call search_docs with a focused query (<= 10 words).
   c. If a passage already answers the question, proceed to the final answer.
   d. If you need more detail, call open_doc on the most-promising doc_id.
   e. If both return nothing useful, try one reformulated search. If still
      nothing, respond with "I could not find this in the docs." and suggest
      where the user might look.

Final answer rules:
- Cite with [title] after each sentence that uses a retrieved fact.
- Do not invent facts. If a fact is not in retrieved text, do not state it.
- Keep answers under 150 words unless the question is genuinely complex.
"""
```

Notes on what this role authored:

- Scope (what to do, what is out-of-scope).
- Workflow in prose (not code).
- Tool-choice guidance (`search_docs` first, `open_doc` only when needed).
- Explicit failure-case policy (empty results).
- Output shape (citations, length, grounding rule).

Notes on what this role did *not* author:

- The `search_docs` and `open_doc` implementation (owned by applied/context engineers).
- The tool-call schema (JSON-schema definitions in the SDK call; owned by `context-engineer`).
- Retry/backoff on tool errors (owned by applied engineer).
- Step budget enforcement in the loop (owned by applied or agentic engineer depending on complexity).

This is the handoff the scope contract from mod-101 chapter 07 is supposed to make explicit.

## Reasoning-model surfaces and tool use

On reasoning-oriented surfaces (o-series, Claude extended thinking, Gemini 2.5 thinking), tool use has two interesting interactions:

1. **The model can plan tool calls inside its thinking channel before emitting the first tool_use.** Your prompt does not need to force a `Thought 1:` scaffold; the model will think first.
2. **Thinking tokens can be very expensive on heavy loops.** If the model is calling 20 tools and thinking between each, the thinking-token cost compounds. Sometimes the right move is a non-reasoning model for the actor role and reserve the reasoning model for a single planner or reflector call.

The Prompt Engineer picks per-step which model to prompt. Picking well is a budget / latency / correctness tradeoff that lives in the prompt design doc (mod-110) and the cost model (`applied-ai-engineer`'s share).

## Common mistakes

- **Mixing freeform scratchpad with native function calling.** Pick one. On a tool-calling API, don't force the model to also emit `Action N:` strings; it'll confuse the structured output.
- **Omitting the step budget from the prompt.** Even with a controller enforcing it, the model should know. Otherwise it will set up plans that require more steps than it's allowed.
- **No terminator action.** A loop with no explicit "I'm done" state is one race condition from hanging or spinning.
- **Allowing invented observations.** Must be explicitly forbidden in the prompt, especially for freeform ReAct. For native tool calling, the surface prevents it structurally but reminders still help.
- **Forgetting the grounding rule in the final answer.** The whole point of tools is to ground answers in tool output; without an explicit "do not state facts not in retrieved text" rule, the model will add fluent prose that reintroduces hallucination.
- **Owning the agent loop.** If you find yourself writing the controller, the step-budget enforcer, or the result formatter in code, you've crossed into `agentic-ai-engineer` / `applied-ai-engineer` territory. Hand it over.

## Scope-boundary reminder — the authoritative version

For tool-using features, the Prompt Engineer owns:

- System prompt (role, scope, workflow prose, failure policy, final-answer rules).
- Scratchpad shape (for freeform ReAct) or behavioural guidance (for native function calling).
- Tool-use prose (when to call each tool, argument style, result interpretation).
- Terminator action semantics in the prompt.

The Prompt Engineer does *not* own:

- Tool schemas as code (JSON schemas, Pydantic models) — `context-engineer`.
- Tool execution and sandboxing — `applied-ai-engineer`.
- Agent loop controller, step budgets, retry strategies — `agentic-ai-engineer`.
- Context envelope assembly (how retrieved passages or memory are injected) — `context-engineer`.
- Fine-tuned tool-use behaviour (Toolformer-style) — `fine-tuning-engineer`.

Co-owned:

- The protocol between prompt and application (what the model emits, what the application parses) — PE + `applied-ai-engineer`.
- Evaluation of tool-using behaviour end-to-end — PE + `ai-eval-engineer`.

mod-108 drills structured outputs and tool-call prompts in depth; mod-109 drills agent system prompts; this chapter covers the prompting-pattern slice only.

## Summary

- Tool-shaped prompts interleave reasoning with external calls. The archetype is [Yao et al.'s ReAct (arXiv:2210.03629)](https://arxiv.org/abs/2210.03629) — `Thought / Action / Observation` loops.
- [Press et al.'s self-ask (arXiv:2210.03350)](https://arxiv.org/abs/2210.03350) is the multi-hop-QA specialisation of the same pattern.
- The Prompt Engineer owns the prompt text, the scratchpad shape, the workflow prose, and the final-answer rules. Tool schemas, executors, agent loops, and envelope assembly defer to `context-engineer` / `agentic-ai-engineer` / `applied-ai-engineer`.
- On native function-calling surfaces, authoring is behavioural guidance in prose, not freeform scratchpad markers. Freeform ReAct stays useful for open-weight prototypes.
- Invariants to always include: explicit terminator, step budget echoed in the prompt, failure-case policy, grounding rule in the final answer.
