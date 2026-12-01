# exercise-02: OpenAI Dialect With Structured Outputs and Reasoning Models

**Estimated effort:** 2 hours

## Objective

Author two OpenAI prompts from scratch, one against a classic chat model and one against a reasoning model. Both use Structured Outputs. The exercise forces you to feel the difference between the two authoring playbooks — classic chat models reward chain-of-thought scaffolding, reasoning models reward tighter specifications and reward it strongly.

By the end of this exercise you have:

- A classic-chat-model prompt (`prompts/02-openai-classic.md`) using `developer` role and `response_format` with a strict JSON schema.
- A reasoning-model prompt (`prompts/02-openai-reasoning.md`) using `developer` role, Structured Outputs, and a `reasoning_effort` setting.
- A short comparison of the two on an eval set you build.

Reinforces chapter 03 ("The OpenAI Dialect"). Fed forward into exercise 05 (cross-provider delta measurement).

## Prerequisites

- Finished chapter 03 of this module.
- An [OpenAI API key](https://platform.openai.com/docs/quickstart) and the `openai` Python SDK installed.
- Model access to both a current classic chat model (e.g., `gpt-4.1` or equivalent) and a current reasoning model (e.g., `gpt-5`, `o3`, or the current reasoning-class flagship). The specific model names evolve — check the [OpenAI models page](https://platform.openai.com/docs/models) at the time you do the exercise.
- A task shape that benefits from reasoning. Good candidates: tax or billing calculation; eligibility determination against a policy; multi-hop extraction from a document (e.g., "which clauses in this contract conflict with each other"); multi-step planning.

## Steps

1. **Pick the task and freeze the spec.** In `notes/02-openai.md`, write a two-paragraph spec: inputs, outputs, success criterion. The spec must be provider-neutral and model-neutral. Pick a task where the output is a structured JSON object with 3–8 fields, including at least one field whose value depends on reasoning over the input.

2. **Author the response schema.** In `src/schemas.py`, define a Pydantic model (or a JSON schema) representing the output. Use `Literal` / enums where possible. Include at least one field that is "the reasoning trace" or "the assumptions made" — somewhere the classic model can place its chain-of-thought and the reasoning model can place its explicit assumptions.

3. **Author the classic-chat-model prompt.** In `prompts/02-openai-classic.md`, produce a prompt in the chapter-03 idiom for classic chat models:
    - `developer` role carrying the stable instructions (role, task, output shape — with the schema restated in prose — and the degenerate case).
    - Markdown-section delimiters (`### Signals`, `### Rules`, etc.).
    - A chain-of-thought instruction: "Reason through the problem in the `reasoning` field before setting the other fields."
    - Optional: one or two few-shot exemplars as `user`/`assistant` pairs.

4. **Author the reasoning-model prompt.** In `prompts/02-openai-reasoning.md`, produce the reasoning-model variant *of the same spec*:
    - `developer` role carrying a tight specification: *what* the output is, *what makes it correct*, *what constraints apply*.
    - **No** "think step by step" / "show your work" / "reason before answering" scaffolding.
    - Reduce few-shot aggressively — zero or at most one exemplar. The GPT-5 prompting guide notes that excess few-shot can degrade reasoning-model accuracy; see with your own eyes.
    - Keep the output-shape fields (including the `assumptions_made` field if your schema has one) but remove any "reasoning" field that was coaching rather than substantive.

5. **Build the callers.** In `src/run_openai.py`, write a short script that calls each prompt via `client.chat.completions.parse(...)` (or `responses.parse`) with `response_format` / `response_schema` bound to the Pydantic model from step 2. For the reasoning model, set `reasoning_effort` explicitly (start with `medium`).

6. **Build the eval set.** In `eval/02-eval.yaml`, define 20 inputs for your task. Half should be "straightforward" cases (easy for either model); a quarter should be "subtle" (borderline reasoning); a quarter should be "edge" cases (missing input, ambiguous constraint, conflicting evidence).

7. **Run both prompts.** For each prompt, run against all 20 items. Record `(metric, p50 latency, p95 latency, total tokens, cost per call)` for each. For the reasoning model, also record `reasoning_tokens` if the API exposes it.

8. **Write the comparison.** In `notes/02-openai.md`, append sections for:
    - **Per-prompt eval table.** One row per prompt, with the metrics.
    - **Where the two agreed and where they diverged.** List the items where the two prompts produced different answers. For each, note which was correct.
    - **Classic-model-specific moves and reasoning-model-specific moves.** Enumerate: what did you keep in the classic prompt that you dropped from the reasoning prompt? What did you add to the reasoning prompt that would hurt the classic model?
    - **Reasoning-effort ablation.** Rerun the reasoning prompt with `reasoning_effort="low"` and `reasoning_effort="high"` on 10 items. Record the latency / cost / accuracy delta.

## Acceptance criteria

- `prompts/02-openai-classic.md` and `prompts/02-openai-reasoning.md` exist, both targeting the same spec.
- The classic prompt uses explicit CoT scaffolding; the reasoning prompt does not.
- Both prompts use Structured Outputs. The schema is the same across prompts.
- `src/schemas.py` defines the Pydantic / JSON schema.
- `src/run_openai.py` runs both prompts on the 20-item eval set.
- `notes/02-openai.md` includes the eval table, the agree-disagree inventory, the enumeration of model-specific moves, and the reasoning-effort ablation table.
- You can explain, out loud and without the notes, why "think step by step" is in one prompt and not the other.

## Stretch goals

- **Run the reasoning prompt on the classic model.** Does it do worse? Why? This is a cheap sanity check that the specification-not-scaffolding framing is as portable as the guide claims.
- **Try the Responses API.** If you built against Chat Completions, port to Responses (or vice versa). Note the authoring-surface differences.
- **Add a tool.** Give the classic prompt and the reasoning prompt the same `calculator` tool and rerun. Does the reasoning model use it differently? (Often, reasoning models call fewer tools because they do more arithmetic internally.)
- **Pair with exercise 05.** When you port this prompt to Anthropic and Gemini in exercise 05, you'll have a head-start if the specification in step 1 is cleanly provider-neutral. Revisit step 1 for portability before closing this exercise.
