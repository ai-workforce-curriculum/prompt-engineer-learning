# Why Prompt Observability Is This Role's Slice

## Motivation

A prompt that behaves in staging is not a prompt that has behaved
in production. Real users send inputs the golden set did not
anticipate; providers silently rotate underlying weights behind a
pinned model name; a context-engineer peer upgrades the retrieval
layer and the prompt now reads a different envelope than it did
yesterday. The only artifact that survives contact with production
is the **trace** — the record of what the pipeline actually sent to
the model, what the model actually returned, and the configuration
under which that happened.

The Prompt Engineer does not own the observability platform. That
is the applied-AI / LLM-application-developer / platform-eng
portfolio. But the Prompt Engineer owns the *questions the trace
must be able to answer* about the prompt. If a production trace
cannot answer "which prompt revision ran, against which model
snapshot, with what decoding configuration, on what input," the
prompt slice of observability has failed — regardless of how good
the dashboard looks.

This module is where that slice gets authored. The rest of the
track taught you to write prompts, pin them, evaluate them, harden
them, and ship them with a signed design doc. This module is the
operational cadence those artifacts are cited in once production
starts emitting signal: trace shape, diff workflow, incident
retrospectives, and feedback into the eval suite (mod-106).

## Core concept: the prompt slice vs. the observability platform

LLM observability is a broad surface. Named explicitly, it
includes:

- **Infrastructure telemetry.** Request rate, latency distribution,
  error codes, retry budgets, upstream provider health.
- **Cost accounting.** Token spend per tenant, per feature, per
  model; budget alerts; billing reconciliation.
- **SLO / availability engineering.** Error budgets, burn-rate
  alerts, graceful-degradation ladders.
- **Dashboarding and alerting.** Grafana boards, PagerDuty
  routing, on-call rotations.
- **User-facing quality signals.** Thumbs, explicit feedback,
  implicit abandon-rate, downstream conversion.
- **The prompt slice.** What prompt ran, against what model, under
  what decoding, on what input, producing what output.

Only the last row is this role's primary ownership. Rows one
through four defer to `llm-application-developer` (L20) for the
feature-build slice and up to platform / SRE / FinOps functions at
higher altitude. Row five is a joint responsibility with the
product manager and `ai-eval-engineer` (L30). The prompt slice is
where this role does the authoring work; everything else is
**consumed** rather than **owned**.

The ownership line matters because it changes *what you insist on*
during integration. An applied-AI engineer wiring tracing may think
they are done when latency and cost land on a board. A Prompt
Engineer reviewing the same trace will push back if the trace
does not also carry the exact prompt-revision ID, the full rendered
message list the model saw, and the decoding config at the moment
of the call. The dashboard-level stakeholder is satisfied by
aggregates; the prompt-level stakeholder is only satisfied by a
trace that can be *replayed*.

## What the prompt slice must deliver

Expressed as acceptance criteria the rest of the module will teach
you to meet:

1. **Pinned revision.** Every call captures the exact prompt
   revision — not the human-readable name, but the immutable ID
   from the mod-105 registry entry. If the prompt is composed from
   fragments, every fragment's revision is captured.
2. **Pinned provider / model / decoding.** The provider surface
   (`messages`, `responses`, `generate_content`), the exact
   model identifier the request pinned (`claude-sonnet-4-6`, not
   `latest`), the full decoding config (temperature, top_p, max
   tokens, seed, stop sequences, response format).
3. **Full rendered input.** The actual message list as it left your
   SDK — system, user, assistant turns, tool definitions, tool
   results — not the pre-rendered template. The pre-render is what
   you *authored*; the post-render is what the model *saw*.
4. **Full output.** The raw provider response, including refusals,
   tool calls, streaming deltas (or the reconstituted whole), and
   usage counters.
5. **Correlation IDs.** A trace ID and a span ID that join to the
   feature's request-level telemetry, to the prompt-ops registry
   entry, and to the eval run that gated the shipped revision.

If any one of these is missing from a trace, a production
regression cannot be reproduced from the trace alone, and a
post-incident review will stall on "we don't have the input" or
"we don't know which version was live at the time."

## Why anchor to a standard

A tempting shortcut is to build the trace shape ad-hoc, in the
vendor's dialect, on the assumption that this feature will always
run on this vendor. The anchor the module recommends — and
chapter 02 details — is the
[OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
The reasons:

- **Portability.** OTel is the broad, vendor-neutral telemetry
  standard. Anchoring your prompt-slice attributes to the GenAI
  semantic conventions means the same trace is intelligible to
  LangSmith, Langfuse, Phoenix, and whatever platform the team
  picks next. The prompt metadata is *your* contract; the
  platform is *theirs*.
- **Shared vocabulary with peers.** When an SRE or an applied-AI
  engineer says `gen_ai.request.model` or `gen_ai.usage.output_tokens`,
  the vocabulary resolves to the same referent across teams. You
  do not have to re-explain "what we mean by model" per audit.
- **Future-proofing against platform churn.** Tracing platforms
  change. A trace schema that is already aligned to the OTel
  convention can be re-ingested somewhere else with far less
  effort than a bespoke schema.

The convention is still marked **experimental** at the time of
authoring, which is relevant for one reason and one reason only:
specific attribute names may shift between spec revisions. Pin the
spec version you instrument against and treat an upgrade as a
breaking change you plan for, not something the SDK does under
you. Chapter 02 covers the pin discipline.

## What this module will not teach you

Three legitimate, adjacent crafts defer out:

- **Building the observability platform.** How traces are
  stored, indexed, queried at scale, retained for compliance,
  sampled under load — all platform-engineering work. Your job
  is the trace *shape*, not the trace *store*.
- **Setting SLOs, burn alerts, and error budgets.** This is
  reliability-engineering craft. Your job is to make the prompt
  slice legible in the signals those systems watch, not to design
  the signals themselves.
- **Programme-level incident response.** Who declares incidents,
  who pages whom, how severity is set, how postmortems route into
  governance — this is incident-management craft owned by SRE /
  incident commanders and, for policy-relevant incidents, by
  risk / governance peers. Your job is the *prompt slice* of the
  retro: which revision, what regression, what fixture, what
  control.

The chapters that follow pin where this role's scope ends and the
peer scope begins, concretely, so the handoff is unambiguous when
a real incident fires.

## Summary

- A prompt in production is only knowable through its trace.
- LLM observability is broad. The Prompt Engineer owns one slice
  of it: the prompt metadata that makes a call reproducible.
- The slice is defined by five pins — revision, provider / model,
  decoding, rendered input, full output — plus correlation IDs
  into the registry and the eval run.
- Anchoring the slice to the OpenTelemetry GenAI semantic
  conventions buys portability, shared vocabulary, and
  future-proofing.
- Platform build, SLOs, and programme-level incident response
  defer to peer roles. The subsequent chapters walk this role's
  slice end-to-end.
