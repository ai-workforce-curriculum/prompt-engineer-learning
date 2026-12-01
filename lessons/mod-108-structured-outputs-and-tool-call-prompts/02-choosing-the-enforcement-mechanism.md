# Choosing the Enforcement Mechanism — Constrained Decoding vs. Validator vs. Retry

## Motivation

The prompt text can *ask* for JSON that matches a schema. It can supply
the schema in prose, give an example, label every field, and the trained
model will comply almost all the time. The gap between "almost all the
time" and "every time a downstream parser calls `json.loads`" is where
this chapter lives.

There are four enforcement mechanisms a Prompt Engineer composes with:

1. **The authored prompt text itself** — the schema spec in prose, the
   example, the role framing, the prefill. Produces a conformant output
   *most of the time*.
2. **Schema-constrained decoding** — the provider's decoder is
   constrained at generation time to only emit tokens that keep the
   output valid against a supplied schema. OpenAI Structured Outputs,
   Gemini `response_schema`, Anthropic `tool_use` (strict argument
   shape), open-weight `outlines` / `xgrammar` / `lm-format-enforcer`.
   Produces a conformant output *every time the mechanism is active*.
3. **Post-hoc validation** — the model emits the output as usual, then
   a validator (Pydantic, Guardrails AI with a RAIL spec or Hub
   validator, custom code) parses and checks it. Invalid outputs are
   either rejected, repaired programmatically, or sent back to the
   model.
4. **Retry-on-invalid** — the application re-prompts the model with the
   original input, the previous output, and an authored repair prompt
   that names the validation failure. The authoring surface is the
   repair prompt.

They compose. The decision that matters per feature is *which
mechanism is pulling the weight*, which is secondary (defence-in-depth),
and which is absent on purpose. This chapter is the decision memo.

## What each mechanism catches

Start with what each is actually capable of, before comparing cost.

### Authored prompt text

- **Catches shape drift in the *common case*.** A well-authored prompt
  with a clear schema spec, a worked example, and a prefill or format
  statement produces conformant output the great majority of the time
  on trained production models.
- **Does not catch rare failures.** Edge inputs (very long, very
  short, adversarial, multilingual, model-confusing) will produce
  outputs that look conformant but drop a field, swap a key, or emit
  prose where JSON belongs.
- **Does not provide a programmatic guarantee.** `json.loads` can fail;
  a downstream consumer that depends on parsing has to handle it.

The prompt-text layer is where authoring lives. Every subsequent layer
assumes the prompt is doing its job; a bad prompt with a good decoder
produces schema-conformant nonsense.

### Schema-constrained decoding

- **Catches structural failures by construction.** The decoder only
  emits token sequences that keep the output valid against the schema.
  Required fields are produced; disallowed tokens are not. If the
  schema says `urgency: Literal["low","medium","high"]`, the decoder
  will emit one of those three strings — it cannot emit `"HIGH"` or
  `"urgent"`.
- **Does not catch semantic failures.** The schema enforces shape, not
  meaning. A `category` enum constrained to `{"bug","feature","praise"}`
  prevents a spelling error but does not catch the model classifying a
  feature request as a bug.
- **Has a model-support envelope.** Each provider publishes which
  models support strict schema enforcement, which JSON Schema features
  are supported, and what the fallback behaviour is on unsupported
  schemas. The [OpenAI Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs)
  enumerates the subset; Anthropic `tool_use` enforces the tool's
  `input_schema` for arguments; Gemini supports `response_schema` with
  a published subset of OpenAPI schema features.
- **Has a latency and tokens cost that is usually small.** The
  constraint is applied during decoding; there is no extra round trip.
  On some models and schemas there is a measurable (but typically
  small) latency delta vs. unconstrained decoding.

The mechanism's job description is *structural guarantee*. If the
feature depends on `json.loads` never failing, this layer is the one
that gives the guarantee.

### Post-hoc validation

- **Catches structural failures that the decoder let through** (or
  that were never under a strict decoder — the model emits, then the
  validator checks).
- **Catches semantic failures when a validator is authored for them.**
  Pydantic's `@field_validator` runs arbitrary code. A Guardrails AI
  validator can check that an emitted URL resolves, that a sentiment
  score is in `[-1.0, 1.0]`, that a cited document ID exists in the
  retrieved set, that an email address is well-formed, that a value
  reads like a US phone number, that a block of text contains no PII.
- **Catches outputs that were semantically wrong in ways the schema
  couldn't express.** The schema says `sentiment: float`; a validator
  says `-1.0 <= sentiment <= 1.0`. The schema says `citation_ids:
  list[str]`; a validator says `every id in citation_ids was also in
  the retrieval input`.
- **Does not generate repair itself.** It emits pass/fail (and
  optionally a `fix` function). The repair, if any, is either
  programmatic (Guardrails `on_fail="fix"`) or a retry (next layer).

Guardrails AI is the most widely adopted validator framework in the
Prompt Engineer's toolkit; `pydantic` is the standard way to write a
model-aware schema. Both compose with the Instructor library and with
provider-native Structured Outputs.

### Retry-on-invalid

- **Catches failures by re-prompting.** The validator says what went
  wrong; the retry prompt tells the model to fix it.
- **Pays its cost in latency and tokens.** Every retry is a full
  model call. Retry budgets matter.
- **Can loop pathologically if authored badly.** A repair prompt that
  doesn't surface the specific failure can produce the same invalid
  output again; the loop terminates on the retry budget, not on
  convergence.

The authoring surface for retry-on-invalid is *the repair prompt*. It
is prompt-shaped content, versioned with the rest of the prompt.

## The authoring decision — the four-step walk

Per feature, run this sequence. Write the choice down; chapter 07's
reviewable artifact includes it.

### Step 1 — Is the schema structural or semantic?

A structural requirement is one the schema can state. "The output is a
JSON object with keys `category`, `urgency`, `summary`. `category` is
one of these four strings. `urgency` is one of these three strings."
JSON Schema can express it.

A semantic requirement is one the schema cannot state. "The
`citation_ids` field must reference IDs from the retrieval block that
accompanied this call." "The `tool_calls` field must not call
`send_email` unless the user's message explicitly asked for one." "The
`sentiment` float, when the message contains the word `love`, must be
positive."

**If the requirements are structural, the choice is *which* strict
decoder.** If they are semantic, the choice is *which validator or
retry* backs the strict decoder up.

Most production features have both. The schema is structural; the
validator catches the semantic edges.

### Step 2 — Is there a supported strict-decoder path?

For the target provider and model, check the published support matrix:

- OpenAI — [Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
  for `response_format` and strict tool schemas. The guide lists the
  supported JSON Schema subset and the current model list.
- Anthropic — [tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
  as the structured-output surface. The model can be forced to call a
  specific tool via `tool_choice`, and the tool's `input_schema`
  constrains the argument shape.
- Google — [Gemini controlled generation / `response_schema`](https://ai.google.dev/gemini-api/docs/structured-output)
  with the OpenAPI-subset schema spec.
- Open-weight — [`outlines`](https://github.com/dottxt-ai/outlines),
  [`xgrammar`](https://github.com/mlc-ai/xgrammar),
  [`lm-format-enforcer`](https://github.com/noamgat/lm-format-enforcer),
  and `llama.cpp` grammar support. These attach to the inference
  runtime, not to the provider API.

If a strict path is supported and the schema is representable in the
supported subset, prefer it. The mechanism catches what prompt text
alone cannot, at approximately-no incremental runtime cost.

If a strict path is *not* supported on your target model — a legacy
model, a model with a schema the provider doesn't support, a self-hosted
model without the right grammar backend — the structural guarantee moves
to the validator layer. Prompt text gets you close; the validator
catches the tail.

### Step 3 — What semantic requirements does the feature actually have?

List them. Common classes:

- **Range / enum validity beyond what the schema expresses.** Already
  covered above.
- **Cross-field invariants.** "If `category` is `bug`, then `urgency`
  must be at least `medium`." Pydantic `@model_validator(mode='after')`
  expresses this.
- **Grounding invariants.** "`citation_ids` references IDs present in
  this request's retrieval block." Needs access to the retrieval
  input; typically a custom Guardrails AI validator that closes over
  the input.
- **Content invariants.** "`summary` contains no PII." Guardrails AI
  Hub has validators for common cases ([PII](https://hub.guardrailsai.com/validator/guardrails/detect_pii)).
- **Tool-call safety invariants.** "The `tool_calls` field does not
  include `send_refund` unless the user turn contains an explicit
  `confirm` phrase." Co-authored with the LLM06 clause from mod-107
  chapter 02.
- **Downstream-consumer invariants.** "`amount_usd` is rounded to two
  decimal places." "`event_timestamp` is ISO-8601 with a Z suffix."
  Easy to enforce; easy to forget until the downstream warehouse job
  fails.

For each semantic requirement, decide whether it is a *validator* (run
on every output) or an *eval case* (a mod-106 fixture run at change
time). The rule of thumb: if a violation reaches users, it must be a
validator. If the cost is lower than that and the behaviour is already
reliable, an eval case is sufficient.

### Step 4 — Pick the retry policy

Three parameters:

- **Retry budget.** Zero (hard-fail on invalid), one (single repair
  pass), two, N. More than two is unusual. Budget is a cost /
  reliability trade-off the product owner weighs in on.
- **Repair prompt.** A prompt that includes the original input, the
  original output, the specific validation failure message, and an
  authored instruction to produce a corrected output following the
  schema. Author it; version it with the rest of the prompt. Example:

  ```
  Your previous response failed validation:
  <error>{validation_error}</error>

  Produce a corrected response that satisfies the schema below.
  Preserve the content choices you already made; only fix the
  validation failure. Do not apologise or add commentary — emit the
  JSON only.

  <schema>{json_schema}</schema>
  ```

- **Fallback behaviour when the budget is exhausted.** A canned
  response that downstream code can distinguish from a successful
  one; a routed-to-human flow; a visible error. The fallback is not
  "silently return the last invalid output."

Retry is the layer that composes with every other layer. Even features
on strict decoders use it, because semantic validators can still fail.

## Composing the mechanisms

Four scenarios that cover most production features.

### Scenario A — Chat Completions / Responses with Structured Outputs, no tools

```
authored prompt (schema spec + example)
  → OpenAI Structured Outputs (strict)                     [structural guarantee]
  → Pydantic validator (same model used as response_format) [structural recheck]
  → feature-specific semantic validators                    [grounding, PII, ranges]
    → on fail: retry once with repair prompt                [tail coverage]
      → on second fail: fallback response                   [bounded degradation]
```

The strict decoder is doing most of the work; validators cover the
semantic tail. Retry budget is one. Fallback is authored.

### Scenario B — Anthropic Claude with a single-shot `tool_use` surface

Claude uses `tool_use` as its idiomatic structured-output path: force
the model to call a specific tool, and the tool's `input_schema`
constrains the arguments.

```
authored system prompt (role + tool-use clause) + user turn
  → tool_choice = {"type": "tool", "name": "classify_feedback"}
  → model emits tool_use with arguments matching input_schema
  → Pydantic validator on the arguments                     [structural recheck + semantics]
    → on fail: retry once with repair prompt
      → on second fail: fallback
```

The structural guarantee comes from `tool_use`; the authoring surface
is the tool `description` + the system prompt's tool-use policy.

### Scenario C — Guardrails AI as the primary enforcement

Used when the provider's strict decoder is not available (older model,
unsupported schema feature) or when semantic validation dominates the
reliability story.

```
authored prompt (schema spec + example + prefill)
  → raw model call
  → Guardrails AI validation (RAIL spec or Pydantic + Hub validators)
    - on_fail="refrain" for critical content
    - on_fail="fix" for programmatically-repairable issues
    - on_fail="reask" with an authored repair prompt
  → retry budget enforced by Guardrails
  → on exhaustion: Guardrails returns the failure; application handles
```

Guardrails AI coordinates all three downstream mechanisms; the prompt
author supplies the RAIL spec / Pydantic model and the reask prompt
template.

### Scenario D — Open-weight model with `outlines` or `xgrammar`

```
authored prompt
  → inference runtime with outlines / xgrammar attached
  → model emits output constrained by the supplied grammar (JSON
    Schema, regex, or custom CFG)
  → Pydantic validator for semantics
    → on fail: retry (budget 1)
```

Equivalent structural guarantee to scenario A, implemented at the
runtime layer. The authoring is the same; the enforcement lives in the
inference stack.

## When *not* to use strict decoding

Three cases where "just ask for JSON" is the right call.

- **Exploratory iteration.** Early authoring on what the output should
  even be. Strict schemas lock the shape; you don't want it locked
  until the shape is stable. Author in prose, graduate to schema when
  you'd stop re-shaping.
- **Features where the primary output is a prose answer.** Wrapping
  a paragraph in `{"answer": "..."}` has no downstream consumer that
  benefits. If the parser is "render as markdown," skip the schema.
- **Features where the schema's expressive power is insufficient.**
  Some reasoning-model workflows benefit from free-form intermediate
  reasoning; forcing the final output into a very restrictive schema
  can degrade accuracy on tasks where the model needs to "think out
  loud" before shaping. Measure with mod-106; don't assume.

The tell for each: *who, downstream of the prompt, benefits from the
field-by-field access the schema provides?* If the honest answer is
"nobody yet," the schema is premature.

## Common failure modes

A short checklist of patterns to watch for. mod-106 chapter 06's
regression ratchet catches these as they happen; naming them here lets
you author against them.

- **Schema-conformant nonsense.** The decoder produces valid JSON that
  has all required fields; the fields contain content that is wrong.
  The schema does not help; semantic validators and mod-106 eval do.
- **Over-nested schemas on Structured Outputs.** Some provider subsets
  limit nesting depth or require all properties as `required`. Check
  the published subset before authoring a deeply nested schema; it
  will reject at registration time, not at inference.
- **`additionalProperties` not set.** OpenAI Structured Outputs
  requires `additionalProperties: false` on object schemas. Leaving it
  off is the single most common schema-registration error.
- **Repair prompt that re-fetches the input.** A repair prompt that
  says "here's the original input" and then asks the model to produce
  a new output from scratch is often more expensive and no more
  reliable than running the original prompt again. Prefer "here is
  the previous output, here is the specific failure, fix it" over
  "redo from scratch".
- **Infinite-loop retry.** Validator keeps failing with the same
  message; the model keeps producing the same output; the budget is
  "large" and the application's latency balloons. Set a budget of one
  or two; validate convergence in mod-106 eval.
- **Unmatched validator and decoder taxonomies.** The decoder enforces
  `urgency: Literal["low","medium","high"]`; a downstream validator
  says `urgency in {"LOW","MEDIUM","HIGH"}`. The validator fails on
  every valid output. Both layers should consume the same Pydantic
  model.

## A reviewable artifact

The deliverable from this chapter, which exercise-01 operationalises, is
a **structured-output enforcement memo** for one feature. One page.
Content:

- The downstream consumers of the output (application code, analytics,
  policy exhibit) and what each uses.
- The schema (Pydantic model) or the tool `input_schema`.
- The structural enforcement mechanism (strict decoder or validator) and
  why.
- The semantic validators (list with a one-line purpose each) and why
  each is on-every-output vs. eval-only.
- The retry policy (budget, repair prompt, fallback behaviour).
- The composition order (which mechanism runs first, which runs second,
  which is defence-in-depth).
- Open items: schema features not supported by the provider,
  invariants not yet validated, fallback behaviours not yet authored.

Reviewed with `context-engineer` (the peer who owns the registered
schema file and the dispatcher) and with `applied-ai-engineer` (who
owns the downstream parser). One page is enough; longer memos are a
tell that you're authoring the schema itself in the memo instead of
pointing at the file.

## Summary

- Four enforcement mechanisms compose: authored prompt text, schema-
  constrained decoding, post-hoc validation, retry-on-invalid.
- Structural guarantees come from strict decoding when available and
  from validators when it isn't. Semantic guarantees come from
  validators; eval covers the rest.
- The authoring decision per feature is which mechanism is pulling the
  weight, which is defence-in-depth, and which is absent on purpose.
  Write it down.
- Common failure modes: schema-conformant nonsense, missing
  `additionalProperties`, repair prompts that redo-from-scratch,
  infinite-loop retry, taxonomy mismatch between layers.
- Deliverable: a one-page enforcement memo per feature, reviewed with
  `context-engineer` and `applied-ai-engineer`. Exercise-01 walks it.
