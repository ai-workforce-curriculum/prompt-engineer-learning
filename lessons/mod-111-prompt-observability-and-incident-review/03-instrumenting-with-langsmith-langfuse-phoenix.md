# Instrumenting the Pipeline With LangSmith, Langfuse, and Arize Phoenix

## Motivation

Chapter 02 pinned the *shape* of what a prompt span must carry.
This chapter is where the shape lands on a running tool. Three
observability platforms dominate the current prompt-ops surface:

- **[LangSmith](https://docs.smith.langchain.com/)** (LangChain,
  hosted) — tightly integrated with LangChain / LangGraph, broad
  evaluator tooling, side-by-side thread comparison.
- **[Langfuse](https://langfuse.com/docs)** (open-source, hosted
  or self-hosted) — OTLP-first, framework-agnostic, strong prompt
  management + playground.
- **[Arize Phoenix](https://docs.arize.com/phoenix)** (open-source,
  Arize) — OTel/OpenInference-native, emphasises
  trace-driven evaluation and local-first exploration.

Any of the three can carry the spec from chapter 02; the choice
at this role's altitude is a joint decision with `applied-ai-engineer`
/ `llm-application-developer` and SRE / platform peers. This
chapter walks what *the prompt slice* needs each tool to carry,
not how to run the control plane for any of them (that is the
peer craft).

## Core concept: the instrumentation is a thin layer over OTel

The tools look different in their UIs. At the wire-protocol layer
they converge: each accepts OTLP / OpenInference-shaped data and
each has an SDK that emits that shape. The Prompt Engineer's job
is to insist that **the SDK you adopt emits the chapter-02 schema**
— every `gen_ai.*` attribute pinned, every `app.prompt.*` extension
attached — regardless of the brand on the UI.

In practice the SDK work is usually done by the `applied-ai-engineer`
or `llm-application-developer`. You co-author the trace spec, run
a one-call integration test that confirms the pins land in the
chosen UI, and sign off as the prompt stakeholder. You do *not*
need to own the SDK code. You do need to be able to read a trace
in the chosen tool and say "this span has everything I need to
reproduce the call" — or push back until it does.

## LangSmith — thread-shape, side-by-side, evaluator tie-in

LangSmith is LangChain's hosted tracing product. For projects
authored inside the LangChain / LangGraph stack, the SDK
instrumentation is largely automatic — a decorator on the LLM
call or a tracer attached to the chain, and traces appear in the
UI with model, decoding, input, output already pinned.

Reference docs to read before authoring:

- [LangSmith — Observability](https://docs.smith.langchain.com/observability)
- [LangSmith — Evaluation](https://docs.smith.langchain.com/evaluation)

What the Prompt Engineer insists on:

- The **prompt revision** attached to each span. LangSmith has a
  built-in prompts feature; pinning the LangSmith prompt object
  to the registry revision from mod-105 is the integration point.
  If the team is not using the LangSmith prompt feature, attach
  `app.prompt.revision` and `app.prompt.registry_url` as span
  metadata directly.
- **Thread grouping.** When a feature is multi-turn (an agent, a
  conversation), the per-call spans group into a thread view. The
  prompt slice needs every per-turn span to carry the revision
  pins independently — a revision bump mid-thread is a legitimate
  production state and must be visible per-turn.
- **Evaluator wiring.** LangSmith's evaluators can run against
  traced calls directly. This is the integration point with the
  mod-106 eval suite — the eval the gate ran pre-ship can be
  re-attached to a production trace for the same input to tell
  you whether the production call would have passed the gate.

<!-- needs-research: confirm LangSmith's current OTLP ingest
     support (whether it accepts non-LangChain OTel SDK clients
     speaking gen_ai.* attributes natively, and if so which
     endpoint). -->

## Langfuse — OTLP-first, framework-agnostic, prompt-management

Langfuse accepts OpenTelemetry ingest (OTLP) natively, which makes
it the lowest-friction fit if your pipeline is already OTel-first.
It is also open-source and self-hostable, which matters for teams
whose privacy / compliance peer has blocked sending message
content to a third-party host.

Reference docs to read before authoring:

- [Langfuse — Tracing](https://langfuse.com/docs/tracing)
- [Langfuse — Prompt Management](https://langfuse.com/docs/prompts/get-started)
- [Langfuse — OpenTelemetry integration](https://langfuse.com/docs/opentelemetry/get-started)

What the Prompt Engineer insists on:

- **OTLP mapping.** Langfuse maps `gen_ai.*` attributes into its
  own generation / observation schema. The chapter-02 pins land
  as first-class fields in the UI; the `app.prompt.*` extensions
  land as metadata. Confirm during the integration test.
- **Registry ↔ prompt-management link.** If the team uses
  Langfuse's prompt management as the mod-105 registry, the
  revision pin is automatic — the Langfuse prompt object carries
  its own revision. If the registry lives elsewhere (Humanloop,
  Braintrust, Promptfoo, in-house), pin
  `app.prompt.registry_url` so the trace points *out* to the
  system-of-record.
- **Playground round-trip.** Langfuse's playground can replay a
  traced call against a candidate prompt variant. That round-trip
  is the diff workflow chapter 05 will use. Confirm the
  playground actually replays the captured input verbatim; if the
  content capture in chapter 02 was hash-only, replay is not
  possible and the diff must happen in the eval harness instead.

## Arize Phoenix — OTel/OpenInference-native, local-first

Phoenix is OSS from Arize and emits
[OpenInference](https://github.com/Arize-ai/openinference)
attributes, which are a sibling of the OTel GenAI conventions
(chapter 02). It runs locally by default — a developer-laptop UI
for exploring traces — and scales up to hosted deployments via
Arize's platform.

Reference docs:

- [Arize Phoenix — documentation](https://docs.arize.com/phoenix)
- [OpenInference — spec](https://github.com/Arize-ai/openinference)

What the Prompt Engineer insists on:

- **Attribute alignment.** Phoenix will render OpenInference
  attributes natively and OTel GenAI attributes through the
  compatibility layer. Confirm the span attributes you expect are
  visible. If a chapter-02 pin is being dropped, it is almost
  always an SDK mapping gap — fix it at the emission layer, not
  by downgrading the spec.
- **Local-first exploration.** Phoenix's strength is letting a
  single developer run traces against a local store and iterate
  on the prompt. That is a Prompt Engineer workflow — a quick
  diff between "my laptop run" and "the production trace."
- **Evaluation attachment.** Phoenix supports attaching eval
  judgments to traces (via `arize-phoenix-evals` and the OpenInference
  evaluation conventions). This is the Phoenix-native version of
  the mod-106 regression-fixture tie-in.

<!-- needs-research: confirm the current OpenInference ↔ OTel
     GenAI attribute mapping (including the event-name and
     tool-call attribute mappings) against the live Phoenix /
     OpenInference docs. -->

## Choosing between them

A one-paragraph heuristic at this role's altitude:

- If the feature is built on **LangChain / LangGraph** and the
  team already uses LangSmith for evals, use **LangSmith**. The
  tie-in is cheapest.
- If the pipeline is **framework-agnostic** and the team has
  **compliance pressure to self-host** or already owns OTel
  infrastructure, use **Langfuse**. OTLP ingest means the OTel
  SDK work in chapter 02 is the integration work; no second SDK.
- If the team practises **trace-driven eval** or wants a
  **local-first** developer experience, pick **Phoenix**. The
  OpenInference conventions and `arize-phoenix-evals` make the
  eval ↔ trace link short.

The decision does not belong to the Prompt Engineer alone. It is a
joint call with the `applied-ai-engineer` / `llm-application-developer`,
the `ai-eval-engineer`, and whichever team owns platform
observability. The Prompt Engineer's veto is simple: **any tool
is fine as long as it carries chapter 02's schema**. If none of
the above do for a given feature, the integration has to be
revisited before launch.

## A one-call integration test (the smoke test the PE runs)

Regardless of which tool is picked, run this smoke test before
signing off:

1. Pick one real production-shape input (or a pinned fixture from
   mod-106's golden set).
2. Call the model through the full production SDK path. Do not
   bypass the context-engineering layer; the point is to exercise
   the path a real request takes.
3. Open the trace in the chosen UI. Confirm by eye:
   - Pipeline identity (`gen_ai.system`, `gen_ai.operation.name`).
   - Model pins (`gen_ai.request.model`, `gen_ai.response.model`).
   - Full decoding config.
   - Usage counts.
   - Response ID and finish reasons.
   - Prompt revision pin (`app.prompt.revision`).
   - Registry link (`app.prompt.registry_url`) resolves.
   - Design-doc link (`app.prompt.design_doc_url`) resolves.
   - Full rendered message events (if content capture is on at
     this environment).
   - Trace ID joins to the feature's request-level telemetry.
4. Export the trace (or a shareable link). Hand the link to the
   `ai-eval-engineer` peer with the question *"can you replay
   this through the eval harness as a fixture?"* If the answer is
   no, the trace shape is incomplete and chapter 02 pins are
   missing.

A trace that fails the smoke test will fail incident
reproduction. The smoke test is cheap; the incident is expensive.

## What stays out of this role's scope

- **Sampling policy.** How much traffic is traced, when head-based
  vs. tail-based sampling is used, whether trace storage retains
  content at prod volume. This is platform-engineering craft.
  Your veto: sampling must *never* drop content capture for calls
  flagged by low-confidence judge scores or explicit user
  thumbs-down.
- **Retention / privacy / legal workflow.** How long content
  payloads are retained, under what redaction policy, with what
  access control. This is risk / legal / privacy peer craft. Your
  veto: a flagged incident must be replayable *at the moment of
  investigation*; if retention expires before the replay, the
  slice is broken.
- **Cost of tracing.** The tracing platform itself has a cost
  curve. The prompt slice's full-content pins increase payload
  size; a platform-engineering decision to reduce payload may
  collide with reproducibility. Negotiate explicitly.

Each of these is a conversation where this role advocates for
reproducibility and *defers to* the peer on implementation.

## Summary

- LangSmith, Langfuse, and Phoenix are the three dominant
  prompt-ops tracing tools; each can carry the chapter-02 schema.
- The Prompt Engineer co-authors the trace spec, runs the
  one-call smoke test, and signs off as the prompt stakeholder.
  The SDK integration is `applied-ai-engineer` / `llm-application-developer`
  craft.
- Choose LangSmith for LangChain-native stacks, Langfuse for
  OTel-first / self-host, Phoenix for OpenInference / local-first
  / trace-driven eval.
- The one-call smoke test is the acceptance ritual. A trace that
  fails the smoke test will fail incident reproduction later.
- Sampling, retention, and tracing cost defer to platform /
  privacy peers. The prompt slice's veto is reproducibility.
