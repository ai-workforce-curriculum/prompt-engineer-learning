# exercise-01: Instrument One App With OTel GenAI Conventions

**Estimated effort:** 2 hours

## Objective

Instrument one running LLM application with the
[OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
and one of LangSmith, Langfuse, or Arize Phoenix. Confirm by eye
that every chapter-02 attribute and event lands in the chosen UI
on a real call. The exercise builds the muscle of reading a trace
in the vocabulary chapter 02 pins — the acceptance ritual every
subsequent exercise, lab, and retro depends on.

## Prerequisites

- Finished chapters 01–03 of this module.
- One running LLM application. Acceptable shortlist:
  - The project-101 or project-102 feature you have shipped (or
    scaffolded) in this track — ideal, because it already has a
    design doc and a mod-105 registry entry.
  - A small side-project chatbot or summariser the Prompt
    Engineer owns the prompt text for.
  - A fresh, five-file script authored against the Anthropic or
    OpenAI SDK against any provider. Even a one-call CLI is
    fine; the point is to instrument *something*.
- A provider API key (Anthropic, OpenAI, or Google) with budget
  for a dozen calls at most.
- One chosen observability platform:
  - **Langfuse** — easiest OTel-first path; self-host via Docker
    Compose or sign up for the hosted trial.
  - **Arize Phoenix** — easiest local path; `pip install
    arize-phoenix` and run the UI locally.
  - **LangSmith** — easiest if the app is already LangChain-based.

## Materials

- The attribute namespaces list from chapter 02 §"Pipeline
  identity," §"Model and decoding configuration," §"Usage and
  response identifiers," §"Prompt-engineer-owned extensions."
- The event namespaces list from chapter 02 §"Span events — the
  message content."
- Your prompt-registry entry (mod-105) for the shipped revision;
  if you are instrumenting a side project without a registry,
  stub one with a static revision string (`v1.0.0`).
- A code sandbox you can commit to (`work/exercise-01/` is the
  convention).

## Steps

### Part A — set up the observability backend (30 minutes)

1. **Stand up the platform.** Install and run the tool locally
   or create a hosted project.
2. **Create a project or dataset** named after your feature
   (`support-handoff-summariser-ex01`, etc.).
3. **Fetch the exporter config** (OTLP endpoint + auth header
   for Langfuse; API key for LangSmith; local gRPC port for
   Phoenix).
4. **Smoke-test the connection** with the platform's hello-world
   SDK example — confirm you can see *any* span in the UI
   before you start wiring your own.

### Part B — instrument the app (60 minutes)

1. **Install dependencies.** OpenTelemetry SDK (`opentelemetry-sdk`,
   `opentelemetry-exporter-otlp` for Langfuse-style OTLP; the
   platform-specific SDK for Phoenix / LangSmith).
2. **Configure the tracer provider.** Set the resource
   attributes:
   - `service.name` = your feature name.
   - `service.version` = the app version.
   - `deployment.environment` = `exercise-01`.
3. **Wrap the LLM call in a span** named per chapter 02 (e.g.
   `gen_ai.chat`). Attach:
   - `gen_ai.system` (provider).
   - `gen_ai.operation.name` (`chat`).
   - `gen_ai.request.model` (the model ID you sent).
   - `gen_ai.response.model` (the model the provider served —
     for Anthropic, this is on the response; for OpenAI,
     `response.model`).
   - Every decoding parameter you set.
   - `gen_ai.response.id`, `gen_ai.response.finish_reasons`.
   - `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`.
   - `app.prompt.module_id`, `app.prompt.revision`,
     `app.prompt.registry_url`, `app.prompt.design_doc_url`.
4. **Emit span events** for each message turn:
   `gen_ai.system.message`, `gen_ai.user.message`,
   `gen_ai.assistant.message` (for prior turns if any),
   `gen_ai.choice` (for the response). Attach content.
5. **Run one real call.** Use one input from your feature's
   golden set (mod-106) or a representative sample.

### Part C — confirm in the UI (30 minutes)

1. **Open the trace in the chosen platform UI.**
2. **Walk the chapter-02 attribute list by eye.** For each pin,
   confirm it is visible, has the expected value, and is labelled
   under the expected key. Where a mapping is missing (your SDK
   emitted it but the platform rendered under a different name),
   note the mapping for later reference.
3. **Walk the event list.** Confirm the system, user, and choice
   events are present with content. If content is blank, you
   either forgot to attach it or hit the platform's default
   redaction — fix the former; configure the latter.
4. **Confirm the `app.prompt.*` extensions.** The platform may
   render them under "metadata" or "tags." Make sure every URL
   resolves when clicked.
5. **Export the trace.** Save the exported JSON (or the trace-ID
   URL for hosted platforms) to `work/exercise-01/traces/`.

## Acceptance criteria

- The trace in the chosen platform UI shows, for one real call,
  every attribute on the chapter-02 pin checklist in chapter 04:
  pipeline identity, model pins, decoding, usage, response ID /
  finish reasons, prompt module ID and revision, registry URL,
  design-doc URL.
- Span events for the system, user, and choice messages are
  present with content (unless your default policy is hash-only,
  in which case the hash + length are present and that is
  documented).
- The exported trace file is committed to `work/exercise-01/traces/`.
- A short `README.md` in `work/exercise-01/` names the platform
  chosen, the model used, and any attribute name that *mapped*
  (your emitted key → the platform's displayed key) so a peer
  can reproduce your setup.

## Stretch goals

- **Second-platform port.** Re-run the same instrumentation
  against a second platform (Phoenix if you started with
  Langfuse, etc.). The exercise of making one OTel SDK emission
  land correctly in two UIs is the portability test chapter 02
  anchored.
- **Pin a spec version.** Note the OTel GenAI spec version your
  attribute keys target (check the spec page's version banner).
  Add a comment in the app code indicating the pin. If the spec
  moves, treat the upgrade as a migration.
- **Content-capture ladder.** Implement the three settings
  from chapter 04 (full / hash-only / none) as a config switch.
  Run once per setting; capture one trace per mode. Document
  the operator experience of flipping the switch.
- **Fail the chapter-04 reproducer test.** Deliberately *omit*
  one pin (the decoding config, for example). Attempt to replay
  the call from the trace alone and observe what breaks.
  Document what the failure looks like — this is the lived
  experience of a bad trace that every future retro will
  recognise.
- **Attach a mod-106 eval run ID.** If you have a Promptfoo /
  Braintrust / LangSmith eval that gated the shipped revision,
  add `app.prompt.eval_run_id` to the span pointing at that run.
  Confirm the link resolves in the platform UI.
