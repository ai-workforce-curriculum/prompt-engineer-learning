# mod-111-prompt-observability-and-incident-review: Prompt Observability and Incident Review

**Estimated effort:** 12 hours

A prompt that behaves in staging is not a prompt that has behaved
in production. This module authors the operational cadence that
turns the mod-105 registry entry, the mod-106 eval suite, the
mod-107 safety review, and the mod-110 signed design doc into a
production-ready control loop. The craft is specific: pin the
prompt slice of the trace, diff a good run against a bad run,
run the prompt slice of a post-incident retro, feed the finding
back into the eval suite as a permanent fixture, and rehearse
the whole workflow against public prompt incidents before the
pager ever fires.

This is the last of the technical arc modules. mod-112 then
carries the artifacts produced here into the career / portfolio
positioning conversation.

## Learning objectives

- Instrument the prompt pipeline with
  [LangSmith](https://docs.smith.langchain.com/),
  [Langfuse](https://langfuse.com/docs), or
  [Arize Phoenix](https://docs.arize.com/phoenix) following the
  [OpenTelemetry GenAI semantic conventions (gen_ai.*)](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
  — every call captures the pinned prompt version, provider,
  model, decoding config, and output.
- Design the trace shape so a production regression can be
  reproduced from the trace alone — pinned prompt revision,
  pinned provider / model / decoding config, full input, and
  output.
- Diff prompts between runs — a pinned good run vs. a pinned bad
  run — and pinpoint which prompt change (or non-change) drove
  the delta.
- Drive the prompt slice of post-incident reviews — which prompt
  revision shipped, what regression it caused, what regression
  fixture now exists in the eval suite (mod-106), what control
  change is proposed (model pin, system-prompt addition,
  guard-rail rule, canary guard, rollback trigger).
- Feed production signals back into the eval suite as fixtures —
  regressions become permanent eval tests; near-misses become
  watchlist items.
- Draw the ownership line vs.
  [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
  (peer, L30, AI Engineering) and
  [`llm-application-developer`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
  (L20, AI Engineering) — this role owns the prompt slice of
  observability and incidents; dashboards, alerts, cost
  tracking, SLOs, platform observability defer to those peers.
- Translate the [OECD.AI AI Incidents Monitor](https://oecd.ai/en/incidents)
  and public prompt-incident writeups into tabletop exercises
  on one feature.

## Chapters

1. [Why Prompt Observability Is This Role's Slice](01-why-prompt-observability-is-this-roles-slice.md)
   — the broad surface of LLM observability; what the Prompt
   Engineer owns and what defers out; the five pins a trace
   must carry.
2. [The OpenTelemetry GenAI Semantic Conventions](02-opentelemetry-genai-semantic-conventions.md)
   — the `gen_ai.*` attribute and event vocabulary; attribute
   groups; content capture as opt-in; OpenInference as a
   sibling convention; a minimal worked example.
3. [Instrumenting the Pipeline With LangSmith, Langfuse, and Arize Phoenix](03-instrumenting-with-langsmith-langfuse-phoenix.md)
   — vendor comparison; the one-call smoke test; what stays out
   of this role's scope.
4. [Designing the Trace Shape for Exact Reproducibility](04-trace-shape-for-exact-reproducibility.md)
   — the five pins (revision, model, decoding, input, output,
   correlation); the reproducer test; the content-capture
   ladder; the pin checklist.
5. [Prompt Diff — A Pinned Good Run vs. a Pinned Bad Run](05-prompt-diff-good-run-vs-bad-run.md)
   — endpoint selection; the seven-step diff procedure;
   rendered-input diff tactics; the non-change problem; a
   worked example.
6. [The Post-Incident Review — Prompt Slice](06-post-incident-review-prompt-slice.md)
   — the five artifacts this role delivers; blameless posture;
   the retro cadence; handing off when the prompt is not the
   cause.
7. [Feeding Production Signals Back Into the Eval Suite](07-feeding-production-signals-into-eval-suite.md)
   — the three-tier ratchet (fixture / watchlist / triage);
   the classification workflow; the compounding loop with
   mod-106.
8. [Ownership Line With `ai-eval-engineer` and `llm-application-developer`](08-ownership-line-with-eval-and-app-developer.md)
   — the artifact ↔ owner table; three predictable frictions;
   three recurring rituals; shared fragments and agents.
9. [Tabletop Exercises From Public Prompt Incidents](09-tabletop-exercises-from-public-incidents.md)
   — the OECD.AI Incidents Monitor and the curated starter
   list; the 90-minute drill format; the quarterly cadence.

## Exercises

- [exercise-01](exercises/exercise-01-instrument-one-app-with-otel-genai-conventions.md)
  — instrument one app with OTel GenAI conventions against one
  of LangSmith / Langfuse / Phoenix (2h).
- [exercise-02](exercises/exercise-02-trace-shape-for-exact-reproducibility.md)
  — author a reproducer script and run the chapter-04 pin audit
  against your real feature's traces (2h).
- [exercise-03](exercises/exercise-03-prompt-diff-workflow-good-vs-bad-run.md)
  — pick a pinned pair, run the diff ritual, and produce the
  1–2 page investigation document (2h).
- [exercise-04](exercises/exercise-04-post-incident-review-prompt-slice-walkthrough.md)
  — author all five retro artifacts end-to-end for one
  incident (2h).
- [exercise-05](exercises/exercise-05-tabletop-on-public-prompt-incident.md)
  — run a 90-minute tabletop drill on your feature using one
  public prompt incident; commit the drill record (2h).

## Labs and quizzes

The `labs/` and `quizzes/` directories are scaffolded for future
long-form hands-on and knowledge-check content. Current coverage
lives in the chapters and exercises above.

## Resources

See [resources.md](resources.md) for the curated external
references cited across this module.
