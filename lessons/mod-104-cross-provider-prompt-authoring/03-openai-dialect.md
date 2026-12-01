# The OpenAI Dialect

## Motivation

OpenAI ships two message-shaped surfaces at the same time — the long-standing [Chat Completions API](https://platform.openai.com/docs/api-reference/chat) and the newer [Responses API](https://platform.openai.com/docs/api-reference/responses) — plus a distinct set of authoring idioms for its reasoning models (o-series and the GPT-5-class). A Prompt Engineer who writes against OpenAI has to know which surface to author on, which role names apply, when Structured Outputs replaces best-effort JSON, and what to do differently on a reasoning model.

This chapter drills five moves:

1. The message shape — Chat Completions vs. Responses, and the `developer` / `system` / `user` / `assistant` / `tool` role stack.
2. The OpenAI prompt-engineering guide's core techniques (tactics from [the guide](https://platform.openai.com/docs/guides/prompt-engineering)).
3. Structured Outputs — strict JSON-schema conformance as a first-class authoring surface.
4. Reasoning-model idioms — what *stops* working when you move from a classic chat model to an o-series or GPT-5-class model.
5. Tool/function role and the prompt-side of function calling.

The envelope-level mechanics of function dispatch, parallel-tool orchestration, and schema-registration are `context-engineer`'s; the prompt text that tells the model how to use its tools is ours.

## Chat Completions vs. Responses

OpenAI currently supports two message-oriented APIs:

- **Chat Completions** (`POST /v1/chat/completions`): the long-established interface. Inputs: `messages` (list of `{role, content}`), optional `tools`, `response_format`, `temperature`, etc. The workhorse for most production prompts shipped before late 2024.
- **Responses API** (`POST /v1/responses`): OpenAI's forward surface, introduced to unify chat, assistants, tools, retrieval, and reasoning. Inputs are a flattened `input` list and a richer set of built-in tools (web search, file search, computer use). OpenAI recommends Responses for new work; see the [Responses vs. Chat Completions guide](https://platform.openai.com/docs/guides/responses-vs-chat-completions).

For this role, the authoring surface is similar enough that we treat the dialect as one thing with two packagings. The portable primitives:

- **System / developer message** carrying role, task framing, and policy.
- **User messages** carrying per-call inputs.
- **Assistant messages** carrying model outputs (and, if present in a prior turn, the tool-call prompts).
- **Tool messages** carrying tool execution results.

A minimal call on Chat Completions:

```python
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-5",
    messages=[
        {"role": "developer", "content": "You are a customer-support triager..."},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
)
```

And on Responses:

```python
response = client.responses.create(
    model="gpt-5",
    input=[
        {"role": "developer", "content": "You are a customer-support triager..."},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
)
```

The authoring content is the same. The API shape is not. When you deliver a prompt artifact, tag which surface it was authored against.

## The developer / system / user / assistant / tool stack

OpenAI expanded the role vocabulary around GPT-4.1 and the Responses API. The current roles and their purposes, per the [prompt-engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) and the [model spec](https://model-spec.openai.com/):

- **`system`** — the historical top-of-prompt role. Still accepted on most models.
- **`developer`** — the recommended role for instructions written by the developer / operator of the system. On current models, `developer` messages have higher instruction-following priority than `user` messages. Use this for role, task framing, output shape, and policy on new prompts.
- **`user`** — the end-user turn. Content here is treated with lower instruction priority than `developer`.
- **`assistant`** — model outputs. For few-shot exemplars, you can seed the conversation with `user`/`assistant` pairs.
- **`tool`** — the role carrying a tool-call result back into the conversation. Pairs with the `tool_calls` field on a preceding assistant message.

The practical consequence: on current OpenAI models, author your stable instructions as a `developer` message, your exemplars as `user`/`assistant` pairs, and your tool results as `tool` messages. If you are porting a long-standing prompt that uses `system`, the migration is usually a role-name change with no content edits — but re-check against the destination model's prompt-engineering guide, since the guidance on this evolved.

## Core techniques from the OpenAI prompt-engineering guide

[The OpenAI prompt-engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) organises its recommendations into six tactics. Each maps cleanly onto a Prompt Engineer decision from mod-102 and mod-103:

1. **Write clear instructions.** The guide lists several concrete sub-tactics: include details in the query, ask the model to adopt a persona, use delimiters to indicate distinct parts of the input, specify the steps required, provide examples, and specify output length.
2. **Provide reference text.** Instruct the model to answer using a provided reference text and to cite passages from it. This is the OpenAI version of Anthropic's long-context-tips recommendation.
3. **Split complex tasks into simpler subtasks.** Use intent classification to route queries; for dialogue that requires very long conversations, summarise or filter previous turns; summarise long documents piecewise.
4. **Give models time to think.** Instruct the model to work out its own solution before rushing to a conclusion; use inner monologue; ask the model whether it missed anything on previous passes.
5. **Use external tools.** Embedding-based search for efficient retrieval, code execution for math, and function calling to give the model access to specific capabilities.
6. **Test changes systematically.** Evaluate against gold-standard answers.

The OpenAI guide is, in effect, a cross-check against the mod-102 vocabulary with OpenAI-flavoured examples. Read it once in full; then use it the way you use the Prompt Report — as a reference you reach for by decision.

Idiomatic OpenAI uses delimiters (triple quotes, XML tags, Markdown headings, or dashed separators) to separate instructions from content. The recommendation is not XML-specifically; it is "delimiters, pick one, be consistent." On OpenAI, Markdown with `### Section` headings is at least as common as XML tags.

## Structured Outputs

[Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) is OpenAI's schema-enforcement feature. When you supply a JSON schema and set the strict flag, the API guarantees that the model's output conforms to the schema — no best-effort parsing, no fallback to prose. This is a material behavioural difference from Anthropic's JSON authoring, which uses prefill + prompt-level schema spec + client-side parsing.

Authoring surface:

```python
from openai import OpenAI
from pydantic import BaseModel, Field
from typing import Literal

class TriageResult(BaseModel):
    category: Literal["bug", "feature-request", "praise", "support-question"]
    urgency: Literal["low", "medium", "high"]
    one_line_summary: str = Field(max_length=100)

client = OpenAI()
response = client.chat.completions.parse(
    model="gpt-5",
    messages=[
        {"role": "developer", "content": "Triage the customer feedback below."},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
    response_format=TriageResult,
)
parsed: TriageResult = response.choices[0].message.parsed
```

Three authoring disciplines around Structured Outputs:

- **Schema and prompt describe the same contract.** The schema enforces structure; the prompt still has to say *what* to put in each field. A schema with a `category` enum is not a substitute for the prompt sentence "pick the single best category for the primary intent of the message."
- **Enumerated fields beat open strings.** Every time you can express a field as a `Literal`/enum, do. The schema can rule out spelling drift that the prompt would otherwise have to re-close.
- **Tool calls get the same schema guarantees.** When a tool's `parameters` schema is marked strict, the arguments the model emits for the tool call are schema-conformant. Tool-schema authoring is `context-engineer`'s; the prompt sentence that tells the model *when and why* to call the tool is ours.

Structured Outputs replaces three prior idioms on OpenAI:

- `response_format: {type: "json_object"}` — "JSON mode", best-effort, still available but superseded for most use cases.
- Few-shot "always respond with JSON shaped like..." instructions — still fine as supplementary guidance; now redundant for the structural guarantee.
- Client-side retry-on-parse-fail — still a defensive measure, but should be much rarer on supported models.

See [the Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs) for the current model-support matrix and the schema-authoring constraints (supported JSON Schema features, required fields, no additional properties, etc.).

## Reasoning-model idioms: o-series and GPT-5-class

OpenAI's reasoning models — the o-series (o1, o3, …) and the GPT-5 reasoning-class — change the authoring playbook in one important way: they do their own reasoning, and most chain-of-thought scaffolding is at best redundant and at worst counter-productive. The primary docs are [OpenAI's reasoning-models guide](https://platform.openai.com/docs/guides/reasoning) and the [GPT-5 prompting guide (OpenAI Cookbook)](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide).

What to carry into authoring:

1. **Drop "think step by step."** The reasoning-model guide is explicit: do not instruct these models to think step by step, show their work, or produce a scratchpad before answering. They already do, internally. External CoT scaffolding is at best wasted tokens.
2. **Prefer specifications over scaffolding.** Where you'd previously nudge a classic model with "explain your reasoning, then answer," author a specification: *what* the answer looks like, *what makes it correct*, *what you've already tried*. Reasoning models reward dense specification; they do not reward hand-holding.
3. **Use the reasoning-effort parameter where supported.** Several reasoning models expose a `reasoning_effort` parameter (`low`, `medium`, `high`). Pick it based on the latency / accuracy trade-off for the feature. Document the choice in the prompt artifact.
4. **Developer messages still do their job.** Role, output shape, and policy belong there as on classic models.
5. **Watch few-shot carefully.** The GPT-5 prompting guide notes that overly long few-shot blocks can actually degrade reasoning-model accuracy on some tasks by over-constraining; some tasks that benefited from 8-shot on GPT-4 are better zero-shot or 2-shot on GPT-5.
6. **Latency is different.** Reasoning tokens are billed and time-consumed; plan the UX (streaming, loading states, timeout policies) around that. The UX decision sits with product; the prompt-side input is "this prompt will typically take Ns at this reasoning-effort level."

Example — a classic-model prompt that needs a rewrite for a reasoning model:

```
# Classic-model prompt (works on GPT-4.x):
You are a tax-calculation assistant.
Think step by step about the user's situation.
First list the applicable deductions. Then compute the tax owed.
Return your reasoning, then the final answer.
```

Rewritten for a reasoning model:

```
# Reasoning-model prompt (o-series / GPT-5-class):
You are a tax-calculation assistant.

Task: compute the user's federal tax owed for the stated tax year.

Return JSON:
{
  "applicable_deductions": [{"name": string, "amount_usd": number}],
  "taxable_income_usd": number,
  "tax_owed_usd": number,
  "assumptions_made": [string]
}

Rules:
- Use the user's filing status and tax year.
- If the user did not provide a required input, list it in "assumptions_made" with the value you assumed.
- Do not compute state tax.
```

No "think step by step." The reasoning happens inside the model; the prompt specifies the answer shape and the rules.

## Function calling and the `tool` role

The prompt-side of function calling is a small, specific authoring surface. On Chat Completions and Responses, tools are declared via a `tools` parameter (list of `{type: "function", function: {name, description, parameters}}`), and the model produces tool calls as part of the assistant message. The orchestration — dispatching the call, running the function, returning the result — is application / context code and belongs to `applied-ai-engineer` / `context-engineer`.

What this role authors:

- **The `description` field on each tool.** The sentence (or two) the model reads to decide *when* to call this tool. This is prompt text. It belongs in your prompt artifact and should be versioned with the rest of the prompt.
- **The `description` on each parameter.** Same discipline — this is prompt-shaped content, not schema glue.
- **The developer message's tool-use policy.** "If the user asks for live weather, call `get_weather`. If multiple tools apply, prefer the one that answers in the fewest calls. Never call `send_email` without an explicit confirmation turn." That policy text is ours.

What we hand off:

- **The JSON Schema for parameters.** Schema authoring, registration, and versioning is `context-engineer`'s. We can co-author the *semantic* shape (what the fields are, what the enums are); the schema file lives in the envelope repo.
- **The dispatcher that runs the function and returns a `tool` message.** Entirely out of scope.

Multi-tool and parallel-tool-call idioms (where a model issues multiple tool calls in one turn) are described in the OpenAI function-calling guide. Our prompt-side responsibility is to say, in the developer message, when parallel calls are preferred (e.g., "when summarising multiple documents, you may call `read_document` in parallel for all document IDs before writing the summary").

## System-level tactics from the GPT-5 prompting guide

The [GPT-5 prompting guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide) adds a handful of tactics specific to the current generation of OpenAI's reasoning-class models. Carry these into authoring:

- **Be explicit about the task boundary.** State what the model should and should not do; reasoning-class models follow negative instructions more reliably than classic models and reward sharper scopes.
- **Prefer "specification" to "coaching."** Describe the output; do not coach the model through its reasoning.
- **Cost the reasoning tokens.** High reasoning effort can add significantly to both latency and token count; set it to the minimum level that hits your accuracy bar.
- **Avoid over-long context when it isn't needed.** Reasoning-class models can reason over long context, but adding more context than the task requires can degrade accuracy on tightly-scoped tasks.
- **Use the API's built-in reasoning features over prompt scaffolding.** If the model exposes an `effort`, a `summary`, or a built-in critic, use that rather than reproducing the behaviour in the prompt.

Re-read this guide when you upgrade OpenAI model generations; the idioms shift.

## A worked OpenAI prompt

An idiomatic OpenAI prompt for the customer-support triage task, on a classic chat model with Structured Outputs:

```python
from openai import OpenAI
from pydantic import BaseModel, Field
from typing import Literal

class TriageResult(BaseModel):
    category: Literal["bug", "feature-request", "praise", "support-question"]
    urgency: Literal["low", "medium", "high"]
    one_line_summary: str = Field(max_length=100)

client = OpenAI()
developer_message = """
You triage customer feedback for a mobile-app team.

### Signals
- Unexpected behaviour or crashes -> category=bug
- Request for new capability -> category=feature-request
- Positive sentiment with no ask -> category=praise
- "How do I..." / "Where is..." -> category=support-question
- Mentions of data loss, security, or app-unusable -> urgency=high

### Degenerate case
If the message is empty or in a non-English script you cannot read, set
category="support-question", urgency="low", one_line_summary="unparseable".
""".strip()

response = client.chat.completions.parse(
    model="gpt-5",
    messages=[
        {"role": "developer", "content": developer_message},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
    response_format=TriageResult,
)
```

Three moves from this chapter in one prompt: `developer` role for stable instructions, Markdown-section delimiters, and Structured Outputs enforcing the schema.

## Common mistakes

- **Shipping on JSON mode when Structured Outputs is available.** JSON mode is best-effort; Structured Outputs is enforced. On supported models, there's no reason to stay on JSON mode.
- **Keeping "think step by step" on a reasoning model.** Delete it. Reason-ing models reward specification, not scaffolding.
- **Author-ing with the `system` role on a model that recommends `developer`.** Behavioural impact is usually small; prompt-review and portability reads worse. Use the current recommended role.
- **Letting the schema do the prompt's job.** A schema with a `category` enum does not teach the model *which category applies to a given input*. The prompt sentence still has to say that.
- **Treating tool `description` strings as throwaway.** They are prompt text. Review them; version them; test them.
- **Porting an OpenAI prompt verbatim to Anthropic or Gemini.** The Markdown-section scaffolding usually survives; Structured Outputs does not; `developer` role does not; `reasoning_effort` does not. Re-author.

## Scope-boundary reminder

- **Developer-message text, exemplar `user`/`assistant` pairs, tool `description` text, response-format schema (semantically), stop sequences, reasoning-effort choice** are ours.
- **Function dispatch code, schema file layout, tool registry, retrieval wiring, parallel-tool orchestration** are `context-engineer` / `applied-ai-engineer`'s.
- **Model-version pinning** is co-owned with `applied-ai-engineer`; we flag which model generations our prompt was authored against.
- **Latency / cost / routing** across OpenAI models is `applied-ai-engineer`'s; our contribution is per-model expected behaviour.

## Summary

- OpenAI exposes Chat Completions and Responses; the authoring content is the same, the API shape is not. Tag which surface a prompt was authored against.
- Roles on current OpenAI models: `developer` for stable operator instructions, `user` for end-user input, `assistant` for model output (and for few-shot exemplars), `tool` for function results.
- The OpenAI prompt-engineering guide gives six tactics. Read it as a cross-check against the mod-102 vocabulary; delimiter-based (Markdown headings or XML tags) sectioning is idiomatic.
- Structured Outputs enforces JSON-schema conformance; prefer it over JSON mode on supported models. The schema does not replace the prompt sentence that tells the model what to put in each field.
- Reasoning models (o-series, GPT-5-class) reward specification, not scaffolding. Drop "think step by step." Use `reasoning_effort` where exposed.
- The `tool` role and function-calling have a small but important prompt-authoring surface — the tool `description`, the parameter `description`, and the policy for when to call which tool. Ours. Dispatch code is not.
- Re-read the GPT-5 prompting guide and the reasoning-models guide when you upgrade across OpenAI generations.
