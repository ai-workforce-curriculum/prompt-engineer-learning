# Designing the Trace Shape for Exact Reproducibility

## Motivation

The acceptance criterion for this chapter is a single sentence:

> From one trace, with no other artifact, this role must be able
> to **re-run the same call against the same model with the same
> inputs** and observe the same (or equivalent) output.

That is the bar for a *reproducible* trace. Chapters 01 and 02
named the field vocabulary. This chapter names the *contract* —
what the trace must carry so a Prompt Engineer four weeks later,
one laptop away, can replay a production regression without
asking anyone a question.

A trace that falls short of that bar has a very specific failure
mode in a post-incident retro: the conversation stalls on "we
don't know what was in there." Chapter 06 opens and closes on
that failure mode; this chapter prevents it.

## Core concept: the five reproducibility pins

A reproducible trace carries five pins. Each one is non-optional;
a trace missing any of them is operationally broken for the
incident-review workflow.

### Pin 1 — the prompt revision

The *exact* prompt-registry revision the call shipped. Not the
human-readable name, not the module ID alone — the immutable
revision.

- `app.prompt.module_id = "support-handoff/summariser"`
- `app.prompt.revision   = "v3.1.0"` (or `sha256:…`)
- `app.prompt.registry_url = "https://.../v3.1.0"`

If the prompt is **composed** (shared system fragment + feature
fragment + persona fragment), every fragment revision is pinned:

- `app.prompt.fragment_revisions = {
    "system/base": "v2.0.0",
    "feature/handoff": "v3.1.0",
    "persona/support": "v1.3.0"
  }`

A "prompt was v3.1.0" record that doesn't name the fragment it
was composed with cannot be reproduced if the shared fragment
later rotates. mod-105's composition discipline is what this pin
depends on.

### Pin 2 — the provider / model / decoding configuration

- `gen_ai.system` — provider.
- `gen_ai.request.model` — model ID the request asked for.
- `gen_ai.response.model` — model ID the provider *actually
  served*. These diverge; capture both.
- Every decoding parameter the provider accepted:
  `temperature`, `top_p`, `top_k`, `max_tokens`,
  `frequency_penalty`, `presence_penalty`, `stop_sequences`,
  `seed`, and the response-format / tool-choice setting if used.
- Provider-side identifiers that scope the call: API version,
  region, deployment alias (if the provider uses one — Azure
  OpenAI deployment names, Vertex region, Bedrock profile).

The *actually served* model matters because provider aliases can
silently route — "latest" today is not "latest" tomorrow.
Recording both the requested and served model lets diff-time
analysis distinguish "we asked for X" from "provider sent us
something we didn't expect."

### Pin 3 — the fully rendered input

The message list as the SDK sent it. Every system turn, user
turn, prior assistant turn, tool definition, and tool result —
after template rendering, after context-engineer compaction,
after any middleware hook.

- `gen_ai.system.message` — system prompt content.
- `gen_ai.user.message` — user turns.
- `gen_ai.assistant.message` — prior assistant turns.
- `gen_ai.tool.message` — tool results.
- Plus the tool-definition list, if the call sends tools.
- Plus the response-format / JSON schema, if constrained.

The pre-render — the template with `{{variable}}` holes — is a
useful authoring artifact but it is not the thing the model saw.
The post-render is the thing the model saw. Reproducibility
requires the post-render.

### Pin 4 — the full output

- `gen_ai.choice` (per choice) — content, finish reason, tool
  calls.
- `gen_ai.response.id` — provider-side identifier.
- `gen_ai.response.finish_reasons`.
- Usage counts: `gen_ai.usage.input_tokens`,
  `gen_ai.usage.output_tokens`.

If the call was streamed, record the reconstituted whole as the
canonical output and the stream events as a secondary record if
retention allows. A regression that is only visible in streaming
behaviour (latency between tokens, intermediate-state exposure)
needs the stream.

### Pin 5 — the correlation IDs

- OTel trace ID and span ID (standard).
- `app.prompt.design_doc_url` — the mod-110 design doc.
- `app.prompt.eval_run_id` — the mod-106 eval run that *gated*
  the shipped revision.
- `app.request.feature_id` — the product feature slug (joins to
  the PM / product telemetry).
- `app.request.tenant_id`, `app.request.user_id` — subject to
  privacy policy; frequently hashed. These are what group an
  incident to a user cohort.

Correlation IDs are what let a trace *fan out* to the other
systems the retrospective will cite. Without them, the trace is
reproducible in isolation but un-citable in the retro.

## The reproducer test

To know whether a trace is reproducible, run the test. It is a
two-step script the Prompt Engineer owns at the integration
boundary with `applied-ai-engineer`:

1. **Extract** the trace. Pull the five pins out of the trace
   store into a local file (JSON or YAML).
2. **Replay**. Feed the file into a short script that reads every
   pin and re-issues the provider call: same provider, same
   model, same decoding, same message list, same tools.
3. **Compare** the replay output to the trace's recorded output.
   - For deterministic providers / settings (temperature 0, seed
     pinned), expect byte-equal or close.
   - For non-deterministic settings, expect equivalence under the
     eval judge rubric from mod-106.

If the replay does not produce an equivalent output, one of the
five pins is wrong or missing. Common failures:

- The provider model silently rotated. The `response.model` pin
  shows a different value than the replay sees. This is a
  provider-side regression, not a trace bug.
- The pre-rendered template was captured but the post-rendered
  message was not; replay uses the template and the model never
  saw the variable substitutions.
- A middleware (safety filter, prompt-injection classifier) was
  applied at request time but not captured in the trace. The
  replay sends the un-filtered content and hits a different
  behaviour.
- A tool definition list was omitted from capture.

Each of these is a chapter-02 pin gap. Fix the instrumentation;
rerun the smoke test.

## The content-capture envelope

The reproducibility contract depends on content capture, but
content capture is not free. The chapter-02 three-setting ladder
(full / hash-only / none) lands in production like this:

| Environment / sensitivity | Default | Notes |
|---|---|---|
| Developer laptops, dev clusters | Full | Fast iteration; synthetic data. |
| Staging, pre-prod | Full | Real-shape inputs, synthetic PII. Mod-106 goldens live here. |
| Production, low-sensitivity features (internal tools, non-user-facing) | Full | Full capture, retention per policy. |
| Production, user-facing features with PII in the prompt | Hash-only by default, full capture for flagged calls (low-confidence judge, user thumbs-down, guardrail trips) | The "flagged calls" bucket is the one incident review will reach for. |
| Production, regulated data (health, financial, children's data) | Content capture gated on explicit per-request authorisation | The feature design doc (mod-110 §10) authored this. Legal signs the capture policy. |

The last two rows are the compromise that preserves the
reproducer test for the calls that *matter*. You cannot capture
every call at full fidelity in a regulated-data feature. But you
can capture every call that trips a guard, scores badly, or gets
a thumbs-down — and *those* are exactly the calls that become
retrospectives and regression fixtures.

Chapter 06 relies on this bucket being present. If the
flagged-call capture is not on, the retro's "we don't have the
input" failure mode comes back.

## What the trace does NOT need to carry

Scope discipline. The trace is not a feature spec, a design doc,
or a runbook. Things that stay *out* of the trace:

- **The authoring history of the prompt.** Why v3.1.0 exists, who
  signed what, what it changed from v3.0.0. That lives in the
  registry (mod-105) and the design doc (mod-110). The trace
  *links* to them; it does not inline them.
- **The incident narrative.** Once an incident is attached to a
  trace, the narrative lives in the retro document (chapter 06).
  The trace carries the ID; the ID resolves to the write-up.
- **Judge-side eval rationale** at trace emission time. If the
  trace is run through an eval judge later, the judgment attaches
  as a secondary record (Phoenix supports this natively); it is
  not a `gen_ai.*` pin.
- **Model internals.** Logits, attention weights, embeddings.
  Unavailable to the trace in hosted providers and out of scope
  at this role's altitude anyway.

Keeping the trace lean is what makes it maintainable. Inline
everything and the retention cost spirals; link out and the trace
stays cheap.

## The pin checklist (quick reference)

A one-page checklist the Prompt Engineer brings to the
integration review:

- [ ] `app.prompt.module_id` and `app.prompt.revision` pinned to
      the mod-105 registry.
- [ ] `app.prompt.fragment_revisions` pinned if composition is
      used.
- [ ] `app.prompt.registry_url` resolves to the frozen entry.
- [ ] `app.prompt.design_doc_url` resolves to the signed design doc.
- [ ] `gen_ai.system`, `gen_ai.request.model`,
      `gen_ai.response.model` all present.
- [ ] Full decoding config attributes present.
- [ ] Provider API version / region / deployment alias recorded.
- [ ] Every `gen_ai.<role>.message` event present with content
      (or hash + length under the policy).
- [ ] Tool-definition list captured if tools are used.
- [ ] `gen_ai.choice` event present with content and finish reason.
- [ ] `gen_ai.response.id` present.
- [ ] `gen_ai.usage.*` counters present.
- [ ] OTel trace / span IDs present.
- [ ] Feature / tenant correlation IDs present per privacy policy.
- [ ] `app.prompt.eval_run_id` pinned to the gating eval run.
- [ ] Flagged-call capture policy exists for features that run
      hash-only by default.

Every box ticked → the trace passes the reproducer test. Boxes
unchecked → fix before launch. This checklist is also the input
to exercise 02.

## Summary

- A reproducible trace carries five pins — prompt revision,
  provider / model / decoding, rendered input, full output,
  correlation IDs.
- The reproducer test is extract + replay + compare; failures are
  always a pin gap.
- Content capture is opt-in and policy-bound. Preserve
  flagged-call capture so incident review retains replay even
  when default is hash-only.
- The trace stays lean by linking out to the registry and the
  design doc rather than inlining them.
- The pin checklist is the artifact you bring to the integration
  review and to every subsequent instrumentation change.
