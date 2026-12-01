# The Google Gemini Dialect

## Motivation

Google ships Gemini with a different authoring philosophy from Anthropic and OpenAI. The [Gemini API prompt-design strategies guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) is written as a short, tactic-oriented checklist. The authoring surface centres on a top-level `system_instruction`, a list of multimodal `contents` (text, images, audio, PDFs, video), optional `tools`, and an increasingly rich response-schema surface.

This chapter drills four moves:

1. The Gemini message shape — `system_instruction` plus a `contents` list of role-tagged `parts`.
2. The core techniques from the Gemini prompt-design guide.
3. Gemini-flavoured few-shot authoring.
4. Gemini-native multimodal prompting at authoring altitude (deep multimodal lives in chapter 06).

The Gemini-specific surface — response schema, grounding tools (Google Search, URL context), the `thinking` parameter on reasoning-capable Gemini models — is covered here from the prompt-authoring angle; the ingestion and orchestration side is `context-engineer` / `applied-ai-engineer`.

## The Gemini message shape

The [Gemini API `generateContent` reference](https://ai.google.dev/api/generate-content) accepts, on each call:

- `system_instruction`: a string (or a single `Content` with `parts`). This carries the role, task framing, and policy — the Gemini equivalent of Anthropic's `system` field and OpenAI's `developer` message.
- `contents`: a list of `Content` objects. Each has a `role` (`user` or `model`) and a `parts` list. A `Part` can be text, inline image data, a file reference, audio, or a function call / function response.
- `tools`: optional, for function calling and built-in tools (Google Search grounding, URL context, code execution).
- `generation_config`: parameters like `temperature`, `max_output_tokens`, and — crucially for structured output — `response_mime_type` and `response_schema`.

A minimal text call:

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents="App froze and I lost my draft.",
    config={
        "system_instruction": (
            "You triage customer feedback for a mobile-app team. "
            "Return a JSON object with fields category, urgency, one_line_summary."
        ),
    },
)
```

Three primitives fall out of the API shape:

- **`system_instruction` is the right home for stable guidance.** It is a distinct field with its own role in the training surface; do not smuggle role framing into the first `user` turn.
- **Roles are `user` and `model`, not `user` and `assistant`.** When seeding a multi-turn exemplar block, the model's historical responses go in `role: "model"` turns. This is a trivial but real naming delta from Anthropic / OpenAI.
- **Parts are the atomic unit.** A single `user` content can hold a text part, an image part, and a file part — all in one turn. Multimodal prompting on Gemini is about *arranging parts*, not switching message types (chapter 06 drills this).

## Core techniques from the Gemini prompt-design guide

[The Gemini prompt-design strategies guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) is one of the most compact of the provider guides. The current tactics it recommends:

- **Give clear and specific instructions.** Name the task, the scope, and the format explicitly; the guide repeatedly emphasises that Gemini responds well to detailed task framing.
- **Include few-shot examples.** The guide calls out that examples are a stronger tool on Gemini than long prose instructions for shape-sensitive tasks (see the "few-shot" section below).
- **Add contextual information.** Supply background inside the prompt — reference documents, user history, prior-turn context — explicitly, not implicitly.
- **Assign a role.** "Act as a..." / "You are a..." as part of the system instruction.
- **Add response formatting instructions.** The guide recommends being explicit about the output shape (bullet list, JSON, headings, prose paragraph).
- **Use structured output (`response_schema`) for JSON tasks.** Gemini's response schema surface is a direct counterpart to OpenAI's Structured Outputs; see below.
- **Break down complex tasks.** The guide names the decomposition move explicitly — split a complex task into focused subtasks, then combine. Matches mod-102 chapter 04.
- **Experiment with generation parameters.** Temperature, top-K / top-P, max output tokens.

A Prompt Engineer who has read the Prompt Report and the Anthropic / OpenAI guides will find most of these familiar. The Gemini-specific inflections are: emphasise examples; prefer `response_schema` over prompted-JSON; use delimiters (code fences, XML-style tags, Markdown headings — Gemini is agnostic about which); place reference content *before* the task instruction in the user turn (consistent with Anthropic's long-context primacy, though less loudly documented).

## Gemini-flavoured few-shot

Gemini's few-shot idiom leans on seeding a `contents` list with alternating `user`/`model` turns rather than inline "Input/Output" pairs inside a single prompt. Both work; the alternating-turn style is what the guide shows and what matches the API primitives.

Example — the triage task with a 2-shot exemplar block as alternating turns:

```python
contents = [
    {"role": "user", "parts": [{"text": "App froze and I lost my draft."}]},
    {"role": "model", "parts": [{"text": '{"category":"bug","urgency":"high","one_line_summary":"freeze, data loss"}'}]},
    {"role": "user", "parts": [{"text": "Love the new theme!"}]},
    {"role": "model", "parts": [{"text": '{"category":"praise","urgency":"low","one_line_summary":"likes new theme"}'}]},
    {"role": "user", "parts": [{"text": "Where do I change my email on file?"}]},  # current turn
]

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=contents,
    config={"system_instruction": "..."},
)
```

Two disciplines:

- **Alternation is literal.** The API expects strict alternation of `user` and `model` turns in the exemplar block. If your exemplars don't naturally alternate (e.g., multi-step completions), collapse each exemplar into one `user` and one `model` turn.
- **Use the current turn as the last `user` turn.** Do not include a trailing `model` placeholder; Gemini continues after the final `user` turn.

The inline "Input: X / Output: Y" exemplar format inside a single `user` turn also works, especially for tasks where the exemplar is short and the shape is simple. Pick one style per prompt; do not mix.

## Structured output on Gemini

Gemini supports structured output through `generation_config`:

```python
response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents="App froze and I lost my draft.",
    config={
        "system_instruction": "You triage customer feedback for a mobile-app team.",
        "response_mime_type": "application/json",
        "response_schema": {
            "type": "object",
            "properties": {
                "category": {"type": "string", "enum": ["bug", "feature-request", "praise", "support-question"]},
                "urgency": {"type": "string", "enum": ["low", "medium", "high"]},
                "one_line_summary": {"type": "string", "maxLength": 100},
            },
            "required": ["category", "urgency", "one_line_summary"],
            "propertyOrdering": ["category", "urgency", "one_line_summary"],
        },
    },
)
```

Three Gemini-specific disciplines on schemas:

- **`response_mime_type` must be set.** `application/json` for a JSON object, `text/x.enum` for a single enumerated value (useful for pure classification).
- **`propertyOrdering` matters.** Gemini's schema surface documents `propertyOrdering` because the field order in the model's output can affect intermediate-reasoning quality — essentially, which fields the model "decides first." For dependent fields (e.g., `category` must be decided before `urgency` can be inferred), put the upstream field first.
- **Pydantic / typed-schema libraries work.** The Gemini SDK accepts a Pydantic model or a dict schema; the guide shows both.

See the [Gemini structured-output docs](https://ai.google.dev/gemini-api/docs/structured-output) for the current supported JSON Schema subset.

## System instructions in practice

Three disciplines on `system_instruction`:

- **Short is good.** Gemini's system-instruction field is at its best when it is a focused task statement, not a laundry list. Move the per-call inputs (today's date, tenant ID, user history) into the `user` turn, not into the system instruction.
- **Policy sits with role.** As on Anthropic and OpenAI, the policy ("never speculate beyond the documents", "decline requests that are outside the product scope") belongs in the system instruction, not in the user turn.
- **Role framing matters.** The Gemini guide repeatedly recommends an explicit role; a `system_instruction` that opens with "You are a..." is idiomatic.

## Thinking and reasoning on Gemini

Recent Gemini models (2.5-class and later) expose a `thinking` capability — the model allocates hidden reasoning tokens before emitting its visible output. The authoring consequence matches what we saw on OpenAI reasoning models and Anthropic extended thinking: when `thinking` is enabled, you generally do *not* also instruct the model to "think step by step." The prompt should specify the output and the constraints; the thinking happens inside the model.

The `thinking_config` surface (where exposed) typically offers a `thinking_budget` or similar parameter. Setting this is partly a product decision (latency, cost) and partly a prompt-side one (the task's reasoning depth). Check the current Gemini model docs when you adopt a new model: the parameter names and defaults evolve.

<!-- needs-research: Exact current parameter names and defaults for Gemini thinking capability. Pull from the Gemini thinking documentation at the model generation you ship on. -->

## Grounding and tools (prompt-authoring slice)

Gemini ships several built-in tools that live inside the `tools` array:

- **Google Search grounding** — the model can issue search queries and ground its answers in results.
- **URL context** — the model can fetch and read a specified URL.
- **Code execution** — the model can run Python in a sandbox.
- **Function calling** — user-defined tools, structurally similar to OpenAI's.

The prompt-authoring slice of these:

- **The system instruction says when to reach for which tool.** "If the user asks about current events, use Google Search grounding." "If the user provides a URL and asks about its content, use URL context." "If the user asks a math question, use code execution."
- **The user-facing framing of tool-augmented answers.** "Cite your sources inline." "If the search yielded no relevant results, say so plainly."

The tool orchestration — enabling Google Search, handling the search results, deduping — is `context-engineer` / `applied-ai-engineer`'s. The prompt text that instructs *when and how* the model uses the tool is ours.

## A worked Gemini prompt

Pulling the chapter together — a Gemini prompt for a product-FAQ assistant that grounds on supplied documents:

```python
from google import genai
from pydantic import BaseModel

class FAQAnswer(BaseModel):
    answer: str
    confident: bool
    cited_documents: list[str]

client = genai.Client()

system_instruction = """
You are a customer-support assistant for Mozart, a cloud-accounting SaaS.
Answer the user's question strictly from the supplied internal documents.

Rules:
- Never speculate beyond the documents.
- If the documents do not support an answer, set confident=false and
  say "Not covered in current documentation." in `answer`.
- Decline politely if the question is not about the product.
- Cite document filenames in `cited_documents`.
""".strip()

documents_block = "\n\n".join(
    f"## {doc.filename}\n{doc.text}" for doc in retrieved_documents
)

contents = [
    {"role": "user", "parts": [
        {"text": documents_block + "\n\n---\n\n" + "Question: " + user_question},
    ]},
]

response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=contents,
    config={
        "system_instruction": system_instruction,
        "response_schema": FAQAnswer,
        "response_mime_type": "application/json",
    },
)
```

Five moves from this chapter in one prompt: `system_instruction` for role and policy; Markdown headings as delimiters; documents-before-question ordering; `response_schema` + `response_mime_type` for structured output; Pydantic model as the schema source.

## Common mistakes

- **Smuggling role / policy into the first `user` turn.** `system_instruction` is a distinct field with distinct priority. Use it.
- **Mixing exemplar styles.** Alternating-turn exemplars and inline Input/Output exemplars both work; mixing them in the same prompt confuses the model.
- **Leaving `response_mime_type` unset when using a schema.** Without `application/json`, the schema is not enforced the way you expect.
- **Ignoring `propertyOrdering`.** When one field's value depends on another's, decide the upstream field first by listing it first.
- **Mixing "think step by step" with a Gemini thinking-enabled model.** Same lesson as OpenAI's reasoning models and Anthropic's extended thinking — pick one.
- **Dropping Claude-flavoured XML tags on Gemini unchanged.** Gemini accepts XML in prompts and will usually behave reasonably, but Markdown headings are at least as idiomatic and more readable to your teammates. Pick the destination's idiom.
- **Treating Gemini as a straight OpenAI port.** Role names (`user` / `model` vs. `user` / `assistant`), schema field (`response_schema` vs. `response_format`), and multimodal packaging (`parts` vs. content blocks) all differ.

## Scope-boundary reminder

- **`system_instruction` text, exemplar `user`/`model` pairs, `parts` arrangement in a multimodal turn, the sentence that tells the model when to use Google Search, and the semantic response schema** are ours.
- **Tool-wiring (enabling Google Search, URL context, code execution), file-upload pipelines (the Files API), retrieval and chunking, cache-layout for Gemini context caching** are `context-engineer` / `applied-ai-engineer`'s.
- **Model-version pinning** co-owned with `applied-ai-engineer`; we flag which Gemini generation our prompt was authored against.

## Summary

- Gemini's authoring surface: `system_instruction` for role / policy, `contents` list of `user`/`model` turns with `parts`, optional `tools` and `generation_config`.
- The Gemini prompt-design guide is a tactic checklist — clear instructions, few-shot examples, contextual information, role, format specification, structured output, decomposition, generation parameters. Match it against the Prompt Report vocabulary.
- Few-shot on Gemini is idiomatic as alternating `user` / `model` turns in the `contents` list; inline exemplars inside a single `user` turn also work.
- Structured output is set via `response_mime_type="application/json"` + `response_schema`; `propertyOrdering` matters when fields depend on each other.
- Thinking-enabled Gemini models (2.5-class and later) do internal reasoning; drop CoT scaffolding when enabled.
- Grounding tools (Google Search, URL context, code execution) are enabled in the envelope; the prompt text that governs when and how to use them is ours.
- Re-read the Gemini prompt-design strategies guide and the structured-output docs when you upgrade models.
