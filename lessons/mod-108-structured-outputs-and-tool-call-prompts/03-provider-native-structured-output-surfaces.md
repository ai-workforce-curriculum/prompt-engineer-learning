# Provider-Native Structured Output Surfaces

## Motivation

Chapter 02 picked an enforcement mechanism. This chapter drills the
provider-native surfaces that give you a structural guarantee without
your application re-implementing one: OpenAI Structured Outputs,
Anthropic `tool_use` as the structured-output path, Gemini controlled
generation (`response_schema`), and the open-weight equivalents
(`outlines`, `xgrammar`, `lm-format-enforcer`).

mod-104 introduced each surface at dialect altitude. This chapter is
where the authoring details live: what the schema looks like in each
dialect, what the provider actually enforces, what it does not, and
what the prompt text has to carry when the schema can't.

The learning objective pairs this chapter with chapter 02 (choice of
mechanism) and chapter 04 (tool-call prompts). The structured-output
surface and the tool-use surface are the same mechanism on most
providers — `tool_use` is just structured output with a dispatch
intent.

## OpenAI Structured Outputs

The [OpenAI Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs)
is the primary reference and is kept current by OpenAI. Read it; this
section is the authoring projection onto it.

### Three ways to use it

- **`response_format=<Pydantic model>` via `client.chat.completions.parse(...)`
  or `client.responses.parse(...)`.** The SDK converts the Pydantic model
  to a strict JSON Schema, registers it, and parses the response back
  into an instance. This is the idiomatic Python path.
- **`response_format={"type": "json_schema", "json_schema": {...,
  "strict": true}}` on Chat Completions or Responses.** Raw JSON Schema
  path. Use this when the schema is authored in another language, or
  when you need a schema shape Pydantic doesn't express cleanly.
- **Strict tools.** Each `tools[i]` entry has a `parameters` schema;
  setting `strict: true` enforces the schema against the tool
  arguments. Chapter 04 is where this gets its own treatment.

A minimal Pydantic-based call:

```python
from openai import OpenAI
from pydantic import BaseModel, Field
from typing import Literal

class TriageResult(BaseModel):
    category: Literal["bug", "feature-request", "praise", "support-question"]
    urgency: Literal["low", "medium", "high"]
    one_line_summary: str = Field(max_length=120)

client = OpenAI()
response = client.chat.completions.parse(
    model="gpt-5",
    messages=[
        {"role": "developer", "content":
            "You triage customer feedback for a mobile-app team. "
            "Produce exactly the schema the application requested. "
            "If the category is ambiguous, pick the one that best "
            "matches the primary intent of the message."},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
    response_format=TriageResult,
)
parsed: TriageResult = response.choices[0].message.parsed
```

### The supported JSON Schema subset

Structured Outputs enforces a defined subset of JSON Schema. The
subset's details are versioned in the guide; the stable rules as of
authoring:

- **`additionalProperties: false` is required on every object.** The
  parser rejects the schema at registration time without it. Pydantic
  sets this for you; raw JSON Schema users must set it explicitly.
- **Every property must be marked `required`.** Optional-via-absence is
  not supported; use `Union[T, None]` (which maps to `"type": ["T",
  "null"]`) for an optional field.
- **Enums are supported;** use `Literal` in Pydantic or `enum` in raw
  JSON Schema.
- **Nested objects, arrays of objects, and recursive references via
  `$ref` and `$defs` are supported** up to a published depth and
  property-count limit. Check the current guide for the number.
- **Not supported** (as of the current subset): `oneOf` with
  discriminator mapping in all shapes, some `format` validators,
  conditional `if`/`then`/`else`, and `patternProperties`. Where you
  need these, either simplify or move the invariant to a post-hoc
  validator.
- **Union-of-objects is best expressed via a tagged discriminator.**
  Pydantic's `Discriminator` + `Tag` idiom produces a schema that
  Structured Outputs accepts; Field union without a tag often does
  not.

Authoring consequence: when you write a Pydantic model for a
Structured-Output use, you are *also* writing against the subset. The
subset is small; author-time rejection is instant and the error
messages are informative. Ship the model against a test call before
depending on it.

### What the prompt still has to carry

The schema constrains structure. The prompt still carries meaning.

- **The semantic description of each field.** `category: Literal[...]`
  enforces the vocabulary; the prompt sentence "pick the single best
  category for the primary intent of the message" tells the model how
  to choose.
- **The worked example.** Structured Outputs doesn't suppress the
  benefit of a few-shot; it supplements it. For enum classification,
  one or two exemplars sharpen the taxonomy understanding more than
  schema alone.
- **The unknown / escape path.** A nullable field or an enum variant
  like `"unknown"` lets the model opt out when the input doesn't
  match. The schema enforces that the model *can* emit it; the prompt
  tells the model *when* to emit it.
- **The format constraints the schema can't state.** "ISO-8601 with a
  `Z` suffix," "amount rounded to two decimal places." Put them in the
  field `description` and recheck in a Pydantic validator.

### Typical authoring mistakes

- **Rich prose descriptions that fight the schema.** `urgency: Literal["low","medium","high"]`
  with prose "use 'high' or 'HIGH' as appropriate" produces errors at
  schema-registration time; the prompt mentioning `HIGH` wastes
  tokens. Keep prose in service of the schema, not fighting it.
- **Deep nesting.** The subset has a depth limit. If your schema is
  deeper, either flatten it (preferred) or split the extraction into
  two calls.
- **One-megabyte prompts around a two-field schema.** Structured
  Outputs doesn't suppress prompt-length discipline; the model still
  attends more reliably to shorter prompts. Edit for the same reasons
  as any other prompt.

See the [OpenAI Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs)
and the [JSON mode vs. Structured Outputs section](https://platform.openai.com/docs/guides/structured-outputs#json-mode-vs-structured-outputs)
for the current support matrix and limits.

## Anthropic `tool_use` as the structured-output path

Anthropic does not expose a Structured-Outputs-equivalent surface in
the sense OpenAI does. The idiomatic way to get a schema-constrained
output on Claude is to [define a tool whose `input_schema` is the
desired output schema, and force the model to call that
tool](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
via `tool_choice`.

### The pattern

```python
import anthropic

client = anthropic.Anthropic()

triage_tool = {
    "name": "record_triage",
    "description": (
        "Record the triage result for one customer feedback message. "
        "Always call this tool exactly once and nothing else."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "category": {
                "type": "string",
                "enum": ["bug", "feature-request", "praise",
                         "support-question"],
                "description": "Primary intent of the message.",
            },
            "urgency": {
                "type": "string",
                "enum": ["low", "medium", "high"],
                "description": "Urgency implied by content.",
            },
            "one_line_summary": {
                "type": "string",
                "description": "Single-sentence recap for ops.",
            },
        },
        "required": ["category", "urgency", "one_line_summary"],
    },
}

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=512,
    system=(
        "You triage customer feedback for a mobile-app team.\n"
        "- Call record_triage with the result; do not reply in prose.\n"
        "- If the category is ambiguous, pick the one that best "
        "  matches the primary intent."
    ),
    tools=[triage_tool],
    tool_choice={"type": "tool", "name": "record_triage"},
    messages=[
        {"role": "user", "content": "App froze and I lost my draft."}
    ],
)
# response.content is a list; find the tool_use block.
tool_use = next(b for b in response.content if b.type == "tool_use")
result = tool_use.input  # dict matching input_schema
```

### What Anthropic enforces, and what it doesn't

- **The arguments match the `input_schema`.** Anthropic's [tool-use
  documentation](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
  describes the enforcement; the model emits `tool_use` blocks whose
  `input` validates against the schema. Enum constraints, required
  fields, type constraints are honoured.
- **`tool_choice = {"type": "tool", "name": "..."}` forces the model
  to call that specific tool.** Combined with `input_schema`, this is
  the structural guarantee: the output *is* a schema-conformant
  argument bag.
- **Anthropic's schema support is broader than OpenAI's subset on some
  features, narrower on others.** Check the current Anthropic docs
  for the supported JSON Schema features before authoring an unusual
  schema.
- **Semantic requirements still land in validators / eval.** Same as
  OpenAI — the schema is structural.

### Authoring differences from OpenAI

- **The tool `description` matters more.** On OpenAI, a strict
  response schema does not need a "when to use" sentence — the schema
  *is* the response format. On Anthropic, the tool's `description`
  is what tells the model "this is the output surface; call it." The
  system prompt also carries the policy clause ("always call
  record_triage"); the tool description adds a terse functional
  summary.
- **Prefill is available as a backup.** Where you'd use Structured
  Outputs on OpenAI, you can also lean on Anthropic's [prefill
  pattern](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
  by prefilling the assistant turn with `{` and parsing the resulting
  JSON. Prefill gives you a format hint, not a schema guarantee; use
  `tool_use` when the guarantee matters.
- **XML envelopes remain idiomatic for prose-shaped outputs.** For a
  grounded-QA feature returning `<answer>...</answer>` with
  `<citations>`, authoring an XML envelope in the system prompt and
  prefilling `<answer>` is still the Claude-native path. Reach for
  `tool_use` when the downstream consumer needs a JSON contract.

### Multi-tool outputs and `tool_choice`

- `tool_choice = {"type": "auto"}` lets the model decide to call a
  tool or to reply with prose. Idiomatic for agent features where
  calling may be optional.
- `tool_choice = {"type": "any"}` forces the model to call *some*
  tool but not a specific one.
- `tool_choice = {"type": "tool", "name": "..."}` forces a specific
  call — the structured-output idiom.

Chapter 04 revisits `tool_choice` for the tool-call-prompt surface.

## Gemini controlled generation (`response_schema`)

Google Gemini exposes [controlled generation via
`response_schema`](https://ai.google.dev/gemini-api/docs/structured-output)
for JSON outputs and a similar mechanism for enum outputs.

### The pattern

```python
from google import genai
from pydantic import BaseModel
from typing import Literal

class TriageResult(BaseModel):
    category: Literal["bug", "feature-request", "praise",
                      "support-question"]
    urgency: Literal["low", "medium", "high"]
    one_line_summary: str

client = genai.Client()
response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[{"role": "user", "parts": [{"text":
        "App froze and I lost my draft."}]}],
    config={
        "system_instruction": "You triage customer feedback...",
        "response_mime_type": "application/json",
        "response_schema": TriageResult,
    },
)
parsed = TriageResult.model_validate_json(response.text)
```

The `response_schema` accepts a Pydantic class or a JSON Schema dict
expressed in the [OpenAPI-subset
form](https://ai.google.dev/gemini-api/docs/structured-output#json)
Gemini supports. `response_mime_type` must be set to
`application/json` for JSON responses (or `text/x.enum` for the single-
enum-value flavour).

### What Gemini enforces

- **The output is valid JSON that conforms to the schema** in the
  common case on supported models. The supported schema subset
  (OpenAPI 3.0-flavoured) is published and versioned.
- **Enum output is available as a separate mode** — set
  `response_mime_type` to `text/x.enum` and `response_schema` to the
  enum values. Useful for pure classification features.
- **Not every schema feature of OpenAPI is supported.** Confirm against
  the current docs; nested arrays-of-objects, oneOf, and some format
  validators have evolved.

### Authoring consequence

- **Order the properties in the schema in the order you want them
  produced.** The Gemini guide explicitly recommends this because the
  decoder tends to produce fields in the schema order and the content
  of later fields can depend on earlier ones. OpenAI and Anthropic
  benefit from the same discipline but Gemini's docs are the loudest
  about it.
- **The system instruction is a separate field,** not a message role.
  The authoring content is the same as OpenAI's `developer` message;
  the payload shape differs.

## Open-weight equivalents: `outlines`, `xgrammar`, `lm-format-enforcer`

When the model is self-hosted or the provider doesn't offer strict
decoding, the enforcement moves to the inference runtime. Three
widely-used libraries:

- **[`outlines`](https://github.com/dottxt-ai/outlines)** — structured
  generation for Transformers, `llama.cpp`, `vllm`, and MLX. Accepts
  JSON Schema, Pydantic models, regex, and arbitrary context-free
  grammars.
- **[`xgrammar`](https://github.com/mlc-ai/xgrammar)** — a high-
  performance structured-generation backend focused on flexible,
  low-overhead grammar-constrained decoding. Integrates with `vllm`,
  `sglang`, `mlc-llm`.
- **[`lm-format-enforcer`](https://github.com/noamgat/lm-format-enforcer)**
  — Pydantic / JSON Schema enforcement for `vllm`, `transformers`,
  `llama.cpp`, and others.

The authoring surface for the Prompt Engineer does not change: supply
the schema (Pydantic model preferred for portability), author the
prompt text, author the error-recovery clause. What *does* change is
that the enforcement guarantee depends on the runtime being configured
correctly — a self-hosted deployment missing the grammar backend
produces unconstrained output with no visible failure.

Co-author the runtime configuration with the applied-AI-engineer or
inference-infra peer; verify the enforcement with a synthetic prompt
that intentionally tries to produce an invalid output and confirm the
runtime rejects it.

## The portability move

mod-104 introduced the portability discipline — a single prompt artifact
whose dialect specialisations are declared. Structured-output and tool-
use surfaces are where portability breaks hardest:

- **OpenAI Structured Outputs' strict schema ≠ Anthropic `tool_use` ≠
  Gemini `response_schema`.** The authored Pydantic model can be
  shared, but the registration shape (response_format vs. tools vs.
  config.response_schema) is per-provider.
- **`tool_choice` semantics differ.** OpenAI's `tool_choice: "required"`
  and `tool_choice = {"type": "function", "function": {"name": ...}}`
  have Anthropic analogues (`"any"`, `{"type": "tool", "name": ...}`)
  that are *similar* but differ on edge cases (model ability to
  decline, behaviour on unsupported schemas).
- **Prefill does not travel.** The Claude prefill idiom is not
  available on OpenAI or Gemini; a prompt authored around prefill
  needs re-authoring on the other providers.

The practical shape of a portable structured-output prompt artifact:

- One canonical Pydantic model (or a provider-agnostic Guardrails AI
  RAIL spec) stored once.
- One canonical system-prompt body with a format clause that points to
  the schema.
- A dialect block per provider: how the schema is registered, what
  `tool_choice` or `response_format` is set to, which role carries the
  system content (`system` vs. `developer` vs. `system_instruction`).
- A regression fixture set (mod-106 chapter 06) that runs on every
  provider the feature targets.

mod-105 chapter 05's shared prompt library is the right storage shape;
this module's artifact is the schema-side companion.

## A worked cross-provider example

The customer-support-triage feature authored once, three dialects:

```python
# ---- shared: the canonical schema ----
from pydantic import BaseModel, Field
from typing import Literal

class TriageResult(BaseModel):
    category: Literal["bug", "feature-request", "praise",
                      "support-question"]
    urgency: Literal["low", "medium", "high"]
    one_line_summary: str = Field(max_length=120,
        description="Single-sentence recap for ops.")

SYSTEM_BODY = (
    "You triage customer feedback for a mobile-app team.\n"
    "Pick the single best category for the primary intent of the\n"
    "message. For urgency: data loss, security, or app-unusable are\n"
    "high. Routine feedback is low. Return the schema the caller\n"
    "requested; do not add commentary."
)

# ---- OpenAI dialect ----
from openai import OpenAI
openai_client = OpenAI()
resp = openai_client.chat.completions.parse(
    model="gpt-5",
    messages=[
        {"role": "developer", "content": SYSTEM_BODY},
        {"role": "user", "content": user_message},
    ],
    response_format=TriageResult,
)
triage_openai: TriageResult = resp.choices[0].message.parsed

# ---- Anthropic dialect ----
import anthropic
anthropic_client = anthropic.Anthropic()
triage_tool = {
    "name": "record_triage",
    "description": "Record the triage result; call exactly once.",
    "input_schema": TriageResult.model_json_schema(),
}
resp = anthropic_client.messages.create(
    model="claude-opus-4-7",
    max_tokens=512,
    system=SYSTEM_BODY + "\n\nCall record_triage; do not reply in prose.",
    tools=[triage_tool],
    tool_choice={"type": "tool", "name": "record_triage"},
    messages=[{"role": "user", "content": user_message}],
)
tool_use = next(b for b in resp.content if b.type == "tool_use")
triage_anthropic = TriageResult.model_validate(tool_use.input)

# ---- Gemini dialect ----
from google import genai
gemini_client = genai.Client()
resp = gemini_client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[{"role": "user", "parts": [{"text": user_message}]}],
    config={
        "system_instruction": SYSTEM_BODY,
        "response_mime_type": "application/json",
        "response_schema": TriageResult,
    },
)
triage_gemini = TriageResult.model_validate_json(resp.text)
```

Three different registration shapes; one schema; one authored system
body (with a one-line dialect footer on Anthropic that names the tool).
The dialect footers are the portability cost; the schema is the shared
contract. mod-104 chapter 07's portability contract and mod-105
chapter 03's artifact format are where this gets filed.

## What this chapter did not cover

- **The eval surface.** Schema-conformance rate, enum-distribution
  drift, tool-call-correctness rate are mod-106 chapter 05 concerns.
  They cite this chapter but do not live here.
- **Guard composition with structured outputs.** mod-107 chapter 05
  covers Guardrails AI as a safety-side guard; chapter 02 of this
  module picked it up as an enforcement mechanism. The full map is
  the safety module's deliverable.
- **Agent-level orchestration.** Multi-tool, multi-turn, planner /
  executor split — chapter 06 of this module and mod-109 pick up the
  thread.

## Summary

- OpenAI Structured Outputs, Anthropic `tool_use`, and Gemini
  `response_schema` are the three provider-native strict-decoder
  surfaces; `outlines` / `xgrammar` / `lm-format-enforcer` cover
  self-hosted inference.
- Each enforces structure; none enforces meaning. Validators and
  eval (chapter 02, mod-106) cover the semantic tail.
- The authoring content (schema + system body + per-field prose
  description) is shared across providers; the registration shape
  differs. Portable artifacts store the schema once and declare the
  dialect deltas.
- Typical mistakes: missing `additionalProperties: false`, over-nested
  schemas, prompt text that fights the schema, forcing `tool_choice`
  on an unsupported schema shape.
- Primary references: the provider docs (OpenAI Structured Outputs,
  Anthropic tool use, Gemini controlled generation) and the open-
  weight libraries. Read them, cite them, re-read them on upgrades.
