# The OpenTelemetry GenAI Semantic Conventions

## Motivation

Chapter 01 named the five pins the prompt slice of a trace must
carry. This chapter is where those pins get their *field names*.
The authoring question is not "what should I record" — chapter 01
answered that — but "what should I *call* what I record, so the
rest of the industry reads it the same way I wrote it."

The answer the module recommends is the
[OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
This is a vendor-neutral spec published under the OpenTelemetry
project (CNCF-hosted) that defines attribute names, event shapes,
and metric names for generative-AI calls. Every observability
vendor the module cites — LangSmith, Langfuse, Phoenix — speaks
this spec to some degree. Anchoring your instrumentation to it is
the lowest-cost way to buy portability.

## Core concept: a GenAI call is an OTel span with named attributes

The GenAI convention treats one provider API call (`messages.create`,
`responses.create`, `generate_content`) as **one OpenTelemetry
span**. The span's attributes carry the metadata about the call;
the span's events carry the message turns. In the terminology this
role should learn:

- A **span** is one unit of traced work with a start, an end, a
  duration, and a set of attributes.
- An **attribute** is a typed key / value on the span. The GenAI
  convention names the keys in the `gen_ai.*` namespace.
- An **event** is a timestamped record attached to a span. GenAI
  uses events to represent per-message content (the system
  prompt, the user turn, the model's reply, tool-call deltas).

Anchor documents to read before authoring:

- [OpenTelemetry — Semantic Conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry — Trace Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/general/trace/)
- [OpenTelemetry — General Attributes](https://opentelemetry.io/docs/specs/semconv/general/attributes/)

The GenAI section is currently marked **experimental** in the OTel
spec. That status is not a reason to avoid adopting — it is a
reason to **pin a version** of the spec in your tracer-provider
configuration so the names your code emits do not shift under you
on an SDK upgrade. Treat a spec version bump as a migration that
needs a bounded rollout, the same way you treat a model-ID bump
(mod-105).

## The attribute namespaces — what the span carries

Group the attributes by role in the call. The names below follow
the GenAI semantic convention. Verify against the live spec when
you implement — a few names have been renamed as the spec matured.
Chapter 03 shows how each vendor exposes them.

### Pipeline identity

- `gen_ai.system` — the provider / LLM system (e.g. `anthropic`,
  `openai`, `google.vertex`). This is the system-of-record the
  call hit, not your product.
- `gen_ai.operation.name` — the operation (e.g. `chat`,
  `text_completion`, `embeddings`). Lets you slice traces by the
  shape of work.

### Model and decoding configuration

- `gen_ai.request.model` — the model ID the request *asked for*
  (e.g. `claude-sonnet-4-6`). Mod-104's cross-provider model pinning
  feeds this.
- `gen_ai.response.model` — the model ID the provider *actually
  served*. Divergences (e.g. provider alias routing) show up here.
  Record both; compare on diff.
- `gen_ai.request.temperature`
- `gen_ai.request.top_p`
- `gen_ai.request.top_k`
- `gen_ai.request.max_tokens`
- `gen_ai.request.frequency_penalty` / `gen_ai.request.presence_penalty`
- `gen_ai.request.stop_sequences`
- `gen_ai.request.seed` — where the provider supports it.

Together these pins are the decoding configuration mod-104 asked
you to make explicit. In production, if either the request model
or any decoding parameter is missing from the trace, the call is
not reproducible.

### Usage and response identifiers

- `gen_ai.response.id` — the provider-side response ID. This is
  the handle you give the provider's support team when debugging.
- `gen_ai.response.finish_reasons` — array of per-choice stop
  reasons (`stop`, `length`, `tool_calls`, `content_filter`, …).
- `gen_ai.usage.input_tokens` — prompt tokens charged.
- `gen_ai.usage.output_tokens` — completion tokens charged.

The usage pins are the ones the FinOps / cost dashboards will read;
you record them for completeness, but they are not the *authoring*
pin.

### Prompt-engineer-owned extensions

The spec deliberately does not name an attribute for "prompt
revision in your registry" — that is product-specific. The
convention is to add your own attribute under a namespace you
control. Examples used across this module:

- `app.prompt.module_id` — the mod-105 module ID
  (`support-handoff/summariser`).
- `app.prompt.revision` — the immutable revision hash or semver
  tag (`v3.1.0` or `sha256:…`).
- `app.prompt.registry_url` — a URL that resolves to the frozen
  registry entry.
- `app.prompt.design_doc_url` — a URL to the signed prompt
  design doc from mod-110.
- `app.prompt.fragment_revisions` — map of fragment → revision if
  the prompt is composed.

Keep these in a single `app.prompt.*` (or `prompt.*`) subnamespace.
That way an observability query that filters on `gen_ai.*` picks
up the standard pins and a query on `app.prompt.*` picks up the
registry pins, and the two never collide.

## Span events — the message content

The message content (the exact system / user / assistant / tool
turns the model saw, and the model's reply) is recorded as span
events, not span attributes. The GenAI convention names events in
the pattern `gen_ai.<role>.message` plus a `gen_ai.choice` event
for the response.

Typical event names:

- `gen_ai.system.message` — the system prompt turn.
- `gen_ai.user.message` — a user turn.
- `gen_ai.assistant.message` — a prior assistant turn.
- `gen_ai.tool.message` — a tool-result turn.
- `gen_ai.choice` — the model's output (one event per choice if
  the provider returns multiple).

Each event carries the content under a `content` attribute. For
tool-calling, the convention names a structure for tool-call
arguments and results. Reference the live spec for the exact
schema — it has shifted as tool semantics converged across
providers.

<!-- needs-research: confirm the current event-attribute keys for
     tool-call arguments and content types against the live OTel
     GenAI spec; the spec is experimental and keys have moved. -->

## The content-capture decision

Recording the full message content is the step that makes a trace
*reproducible*. It is also the step that attracts the most
scrutiny from legal, privacy, and security peers — message content
can carry PII, regulated categories, credentials pasted by users,
and model outputs that may themselves be sensitive.

The GenAI convention handles this by making content capture
**opt-in**. You decide — per environment, per feature, per
sensitivity tier — whether to attach content to the span events at
all. The decision has three settings in practice:

1. **Full capture.** Dev, staging, and production for the limited
   subset of features where the PE / risk / legal sign-off
   authorises it.
2. **Hash / length-only capture.** The event is attached with a
   content hash and a token count, but not the content itself.
   This preserves correlation (you can confirm the same content
   was seen) without replay capability.
3. **No content.** Attributes only. Tracing is still useful for
   latency, cost, and identity pins, but incident reproduction is
   not possible from the trace alone.

Chapter 04's trace-shape work pins which setting to use at which
altitude. The prompt slice *advocates* for capture at the altitude
where reproducibility is the acceptance criterion; the risk /
legal peer owns the authorisation.

## OpenInference — a related convention you will see

Arize's [OpenInference](https://github.com/Arize-ai/openinference)
is a parallel semantic-convention spec for LLM telemetry,
developed alongside the OTel GenAI work. Phoenix (chapter 03's
third tool) emits OpenInference attributes. OpenInference and the
OTel GenAI convention overlap heavily and converge over time; in
practice an instrumented app often emits both. Prefer the OTel
spec as the anchor and treat OpenInference as the compatibility
layer for Phoenix-native tools.

<!-- needs-research: confirm the current state of OpenInference ↔
     OTel GenAI attribute alignment (bidirectional mapping of
     common attributes, divergent cases) against the live
     OpenInference spec. -->

## A minimal worked example

An instrumented chat call looks, conceptually, like this (names
abbreviated for readability; verify the live spec for exact keys):

```
span gen_ai.chat
  attributes:
    gen_ai.system                  = "anthropic"
    gen_ai.operation.name          = "chat"
    gen_ai.request.model           = "claude-sonnet-4-6"
    gen_ai.response.model          = "claude-sonnet-4-6-20260115"
    gen_ai.request.temperature     = 0.2
    gen_ai.request.max_tokens      = 1024
    gen_ai.request.top_p           = 1
    gen_ai.response.id             = "msg_01A…"
    gen_ai.response.finish_reasons = ["stop"]
    gen_ai.usage.input_tokens      = 1842
    gen_ai.usage.output_tokens     = 317
    app.prompt.module_id           = "support-handoff/summariser"
    app.prompt.revision            = "v3.1.0"
    app.prompt.registry_url        = "https://prompts.corp/.../v3.1.0"
    app.prompt.design_doc_url      = "https://docs.corp/.../design"
  events:
    gen_ai.system.message    { content: "You are the support-…" }
    gen_ai.user.message      { content: "[customer, 09:12] …" }
    gen_ai.choice            { content: "{\"problem\": \"…\"}" }
```

That span alone answers every question chapter 01's five pins
required — revision, provider / model, decoding, rendered input,
output — and joins to the registry entry, the design doc, and the
cost-dashboard rollup through its correlation IDs.

## Summary

- The OpenTelemetry GenAI semantic conventions name the attribute
  and event schema a Prompt Engineer anchors instrumentation to.
- One provider call = one OTel span, with `gen_ai.*` attributes
  for metadata and `gen_ai.<role>.message` / `gen_ai.choice`
  events for content.
- Attribute groups: pipeline identity, model and decoding config,
  usage and response identifiers, plus product-specific
  `app.prompt.*` extensions for registry and design-doc pointers.
- The spec is experimental. Pin a version. Treat upgrades as
  migrations.
- Content capture is opt-in. Decide per environment and per
  sensitivity tier with the risk / legal peer; prefer full
  capture where reproducibility is the acceptance criterion.
- OpenInference (Arize) is a parallel convention; it converges
  with OTel GenAI and is what Phoenix speaks natively.
