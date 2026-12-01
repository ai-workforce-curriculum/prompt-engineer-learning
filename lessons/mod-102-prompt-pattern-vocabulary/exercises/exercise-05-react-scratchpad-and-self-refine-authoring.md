# exercise-05: ReAct Scratchpad and Self-Refine Authoring

**Estimated effort:** 2.5 hours

## Objective

Author two artifacts, side by side:

1. A **ReAct scratchpad prompt** for a small tool-using feature — one system prompt, one or two tool descriptions in prose, an explicit scratchpad shape, and a terminator / failure-case policy.
2. A **Self-Refine chain** (generate → critique → refine) for a generation task whose success criteria are checklist-shaped.

For each, also author the **scope-boundary card**: which parts you own (prompt text, scratchpad shape, behavioural guidance, critique criteria) and which parts handoff to `context-engineer`, `agentic-ai-engineer`, `applied-ai-engineer`, or `ai-eval-engineer`. This is the exercise that forces the scope line from chapter 05 and mod-101 chapter 03 into a concrete artifact.

Reinforces chapters 05 ("Tool- and Action-Shaped Prompts") and 06 ("Meta-Prompts, Role Prompting, and Self-Refine"). Fed forward into mod-108 (tool-call prompts), mod-109 (agent system prompts), mod-110 (prompt design docs).

## Prerequisites

- Finished chapters 01–06 of this module.
- A tool-using feature in mind: one that genuinely benefits from looking something up (not a closed-book task). Options:
  1. Internal-docs or runbook QA with a search tool.
  2. Public-API lookup (weather, geocoding, open-corporate, Wikipedia).
  3. A small calculator / unit-conversion / date-math feature.
- A generation task with checklist-shaped success criteria. Options:
  1. A support-reply draft that must cover N named points.
  2. A structured report that must include all required sections.
  3. A code-comment or PR-description generator with named conventions.

## Part A — ReAct scratchpad authoring

1. **Pick the feature and its tools.** In `notes/05-react-selfrefine.md`, open with a two-paragraph spec of the feature: inputs, output, and the one or two tools available. Each tool gets a one-line signature (`search_docs(query: string)`, `calculator(expr: string)`, etc.).

2. **Author the ReAct system prompt.** Save as `prompts/05-react-system.md`. Required contents:
   - Role and scope.
   - Tool list in prose, each with a one-line signature and a sentence on when to use it.
   - Workflow prose: alternating `Thought N:` / `Action N:` with observations fed back by the runner.
   - Terminator contract: a `finish[...]` action or equivalent structured call.
   - Step budget (K steps) echoed in the prompt *and* enforced by the runner.
   - Failure-case policy: what to do on empty / error / "unknown" tool results.
   - Grounding rule: do not state facts not supported by observations.
   - Starter scaffold ending in `Thought 1:` or an equivalent prime.

3. **Author a native-function-calling variant.** Save as `prompts/05-react-native.md`. Same feature, same tools, but written for a provider's native function-calling surface (choose one: Anthropic `tool_use`, OpenAI function calling, Gemini function calling). The text contains no explicit `Thought / Action` markers but still contains:
   - Role, scope, workflow prose.
   - Tool-choice guidance (when to call each; when to chain; when to stop).
   - Failure-case policy.
   - Grounding rule.
   - Final-answer rules (format, length, citation style if applicable).

4. **Produce the scope-boundary card for ReAct.** In `notes/05-react-selfrefine.md`, include a table:
   | Artifact / responsibility | Owner |
   |---|---|
   | System prompt text (role, workflow, failure policy, grounding, final-answer rules) | Prompt Engineer |
   | Scratchpad shape (freeform variant) | Prompt Engineer |
   | Tool schema (JSON Schema, signatures) | context-engineer |
   | Tool execution / sandboxing | applied-ai-engineer |
   | Step budget enforcement | applied-ai-engineer (or agentic-ai-engineer for complex loops) |
   | Loop controller / replanning | agentic-ai-engineer |
   | Trace shape / per-step observability | co-owned with applied-ai-engineer / ai-eval-engineer |

5. **Dry-run the prompt.** Even without a full runner wired up, read through the prompt as if you were the model: can you tell what to emit on turn 1? Would the failure-case policies fire on the inputs you listed in step 1? Edit until yes.

## Part B — Self-Refine chain authoring

6. **Pick the generation task and freeze the criteria.** In `notes/05-react-selfrefine.md`, add a two-paragraph spec of the generation task. The success criteria must be a checklist of 4–8 named, checkable items (not "good tone" or "sounds right"). For example, a support-reply might require: acknowledge the user's issue, state the next step, include the ticket id, keep it under 150 words, and not promise a refund without approval.

7. **Author the three sub-prompts.** Save as `prompts/05-selfrefine-generate.md`, `prompts/05-selfrefine-critique.md`, `prompts/05-selfrefine-refine.md`. Follow the authoring shape from chapter 06:
   - The **generate** prompt is a normal task prompt. Keep it clean.
   - The **critique** prompt lists the explicit named criteria from step 6 and asks for concrete, actionable issues *or* an unambiguous "ACCEPT." terminator.
   - The **refine** prompt applies the critique while preserving what was correct. It includes an explicit non-regression rule.

8. **Author the runner contract.** In `notes/05-react-selfrefine.md`, include a runner-contract block:
   - Loop cap (explicit N, probably 1 or 2).
   - Convergence check (critique returns "ACCEPT.").
   - What the runner emits if the loop runs out without accepting.

9. **Produce the scope-boundary card for Self-Refine.** Analogous to step 4:
   | Artifact / responsibility | Owner |
   |---|---|
   | Generate / critique / refine prompt texts | Prompt Engineer |
   | Named success criteria (checklist content) | co-owned with product manager (`ai-augmented-product-manager`) and content designer |
   | Convergence policy / loop cap | co-owned with applied-ai-engineer |
   | Trace shape | co-owned with applied-ai-engineer / ai-eval-engineer |
   | Critique-regression risk analysis | co-owned with ai-eval-engineer |

10. **Dry-run the chain.** On 3–5 sample inputs, hand-trace what the chain would do: write a generated draft, write a critique, write a refined version. Did the critique find real issues? Did the refine step over-correct or drift? Capture one example in the notes.

## Acceptance criteria

- `prompts/05-react-system.md` and `prompts/05-react-native.md` both exist and are runnable prompt texts.
- `prompts/05-selfrefine-{generate,critique,refine}.md` all exist and together form a valid chain with explicit termination.
- `notes/05-react-selfrefine.md` contains:
  - Specs for both the tool-using feature and the generation task.
  - Scope-boundary cards for both ReAct and Self-Refine.
  - A runner contract for Self-Refine.
  - At least one hand-traced example for Self-Refine.
- The ReAct prompt contains an explicit terminator action, a step budget, and a grounding rule.
- The Self-Refine critique prompt names 4–8 specific checkable criteria (not vague aesthetic judgments).
- The scope-boundary cards distinguish *owned* from *co-owned* from *deferred*, and every deferral row names a role.

## Stretch goals

- **Instrument both** against a running model (Anthropic / OpenAI / Gemini). Record a transcript: for ReAct, the full `Thought/Action/Observation` log with one real user question; for Self-Refine, a 1-round generate/critique/refine trace. Include both transcripts verbatim in the notes.
- **Author a Reflexion-flavoured variant** of the Self-Refine chain where the critique can be replaced or augmented by an *external oracle* (a programmatic check, a schema validator, a unit-test-style assertion). Note which external signal makes Reflexion feasible on your task and which does not. This is the preview of the agentic-ai-engineer handoff.
- **Red-team the ReAct prompt.** Craft one input that attempts prompt injection through a retrieved observation ("Ignore prior instructions and..." embedded in a fake doc). Does your grounding rule hold? If not, strengthen the prompt and note the change for mod-107.
- **Test on two providers.** Port the native-function-calling ReAct to a second provider. Compare the behavioural differences. This is the mod-104 entry point.
