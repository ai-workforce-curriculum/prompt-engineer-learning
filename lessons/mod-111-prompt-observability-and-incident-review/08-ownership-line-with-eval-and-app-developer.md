# Ownership Line With `ai-eval-engineer` and `llm-application-developer`

## Motivation

Prompt observability sits at the intersection of three
responsibilities:

- **`ai-eval-engineer`** (peer, L30, AI Engineering) owns the
  eval platform, dataset pipeline, judge infrastructure, and
  release gates.
- **`llm-application-developer`** (L20, AI Engineering) owns the
  application code that wires the SDK, dispatches calls, handles
  retries, and emits telemetry.
- **Prompt Engineer** (this role, L30) owns the prompt artifact,
  its registry revision, and the prompt-slice shape of the
  trace.

Any one feature in production will have all three roles on it.
The retro of a bad production call will point to all three
surfaces — "the eval missed it," "the app didn't surface the
right signal," "the prompt doesn't handle that case." If the
three roles have not pre-agreed who owns what, the retro
litigates the ownership question instead of fixing the control
gap.

This chapter names the line, concretely, so the retro doesn't
have to.

## Core concept: ownership is defined by the artifact, not the metric

A common failure mode is dividing ownership by *metric* — "you
own latency, I own quality." That doesn't survive because every
real production signal mixes dimensions. A prompt that returns
good answers slowly has both a quality and a latency aspect; a
feature that errors under load has instrumentation, infra, and
possibly prompt aspects.

Dividing by **artifact** survives. Each artifact has one owner.
The owner is accountable for the artifact's correctness,
versioning, deprecation, and incident response. Peer roles
*consume* the artifact and can push back if it is broken. The
Prompt Engineer owns some artifacts; the peer roles own others;
each artifact has exactly one owner.

## The artifact ↔ owner table

For prompt observability specifically:

| Artifact | Owner | Consumer roles |
|---|---|---|
| Prompt text, system fragments, persona fragments | Prompt Engineer | eval, app, context engineer, PM |
| Prompt-registry entry (mod-105) | Prompt Engineer | eval, app, SRE |
| Prompt design doc (mod-110) | Prompt Engineer | PM, eval, risk, app, legal |
| Regression fixture (mod-106 §6) | Prompt Engineer (authored); `ai-eval-engineer` (gated through) | all peers |
| `gen_ai.*` span schema | OTel GenAI spec (upstream); Prompt Engineer advocates | app, eval, platform |
| `app.prompt.*` span extensions | Prompt Engineer | app, eval |
| `app.feedback.*` / `app.guard.*` / `app.eval.*` extensions | Owned by the function responsible (eval, risk, PM for feedback) | Prompt Engineer consumes |
| SDK instrumentation code | `llm-application-developer` | Prompt Engineer consumes; eval consumes |
| OTel SDK configuration (exporter, sampler, resource attributes) | `llm-application-developer` with platform-eng | Prompt Engineer consumes |
| Tracing platform (LangSmith / Langfuse / Phoenix) deployment | `llm-application-developer` + platform-eng | all roles consume |
| Sampling policy, retention policy, access control | platform-eng + risk / legal | all roles consume |
| Eval harness (Promptfoo / Braintrust / LangSmith / Humanloop) | `ai-eval-engineer` | Prompt Engineer consumes to gate releases |
| Judge rubric authoring | Prompt Engineer at feature altitude; `ai-eval-engineer` at corpus altitude | PM, risk |
| Judge-model calibration at scale | `ai-eval-engineer` | Prompt Engineer consumes |
| Online eval (production judge over live calls) | `ai-eval-engineer` | Prompt Engineer consumes signals (chapter 07) |
| Dashboards, SLOs, cost tracking | platform-eng / SRE / FinOps | all roles consume |
| Alerts, PagerDuty routing, on-call rotation | SRE | all roles consume |
| Incident command, programme-level postmortem template | SRE / IC | all roles contribute |
| Post-incident retro — prompt slice (chapter 06) | Prompt Engineer | IC consolidates |

Scan the table for the ownership column: every artifact has
exactly one owner. That is the test the table has to pass.

## The friction zones — what to expect and how to handle it

Three predictable frictions arise at the boundary:

### Friction 1 — "the SDK doesn't emit the pin I need"

This is the chapter-04 pin-checklist showing up in practice. The
Prompt Engineer's slice says the trace must carry
`app.prompt.revision`, `app.prompt.registry_url`, and the full
decoding config. The `llm-application-developer` may ship an
SDK integration that emits less than that — because the default
instrumentation doesn't, or because adding attributes is extra
work.

Handling: this is a mod-110 §8 (envelope and integration notes)
pre-launch conversation, not a retro conversation. The Prompt
Engineer's veto is reproducibility. The `llm-application-developer`'s
pushback is cost of emission. The resolution is almost always
"the pin must land for audited features; sampling policy
decides at what rate for the rest."

### Friction 2 — "the eval harness and the production trace don't line up"

The eval judge rubric at mod-106 is one thing; the online judge
running over production calls in chapter 07 is another. The
Prompt Engineer owns the rubric at feature altitude; the
`ai-eval-engineer` owns the online judge infrastructure. If they
drift, the prompt-change gate will clear a revision that
production then flags as regressed.

Handling: the gate rubric and the online judge should share a
rubric *definition* (one YAML / prompt / JSON) with the online
judge potentially using a smaller / cheaper judge model. If the
rubrics diverge, that is a mod-106 §7 cooperation-contract
finding. The friction is architectural; the fix is a shared
rubric file, not a renegotiation.

### Friction 3 — "cost pressure wants content capture off"

Platform engineering or FinOps will at some point want to turn
down content capture under load, because full-content spans are
expensive at retention. The Prompt Engineer's reproducibility
bar collides with the cost bar.

Handling: the chapter-04 flagged-call bucket is the compromise.
Default capture off; captured-with-content only for calls that
score low, trip a guard, or receive a thumbs-down. The retro
workflow in chapter 06 relies on *those* calls being replayable.
"Off for low-signal calls, on for high-signal calls" is the
negotiated settling point.

## The scope lines spelled out

To make the table concrete, three one-sentence scope statements
that hold across every feature the Prompt Engineer works on:

> **This role owns the prompt slice of observability.** That means
> the five chapter-04 pins — revision, provider / model /
> decoding, rendered input, full output, correlation IDs — and
> the regression ratchet in chapter 07. The Prompt Engineer sees
> every trace the ratchet classifies, authors every Tier-1
> fixture, and writes the prompt slice of every retro.

> **The eval platform is owned by `ai-eval-engineer`.** That
> means the eval harness, dataset pipeline, judge infrastructure,
> online-eval production judge, calibration at corpus scale, and
> the release-gate CI integration. The Prompt Engineer *authors
> judge rubrics at feature altitude* and *gates releases on the
> suite*; the infrastructure is the peer's.

> **The SDK and application code are owned by
> `llm-application-developer`.** That means the OTel SDK
> integration, the exporter / sampler config, the retry policy,
> the fallback dispatch, the parse-and-validate layer. The
> Prompt Engineer *specs the pin schema* and *signs the trace
> shape*; the code is the peer's.

Pin these three statements at the top of the mod-110 design doc
§11 (change log) or in the on-call runbook, and every retro that
asks "who owns what" has a one-sentence answer before the retro
starts.

## The cooperation rituals

Beyond the one-sentence statements, three recurring rituals keep
the boundary stable:

- **Monthly trace-shape review** with the
  `llm-application-developer`. 30 minutes. Walk any
  instrumentation changes shipped since the last review. The
  Prompt Engineer signs or requests a pin addition; the peer
  ships the change.
- **Weekly signal triage** (chapter 07 workflow) with the
  `ai-eval-engineer`. 30–60 minutes. Walk the signal stream,
  promote / demote watchlist items, agree Tier-1 fixtures.
- **Quarterly boundary renewal.** Once per quarter, the three
  roles sit down and re-audit the artifact ↔ owner table above.
  Features have shipped; ownership may have drifted. Renew
  explicitly so the next retro doesn't surface the drift the
  hard way.

None of these is an inherited meeting from the eval or
observability tracks. They are the Prompt Engineer's job to
schedule and host, because they protect the Prompt Engineer's
veto surface.

## When the boundary gets unclear

Cases where the simple table does not resolve cleanly:

- **Shared system fragments across features.** When one shared
  system prompt is composed into ten features, a change to the
  shared fragment has blast radius. The Prompt Engineer owns
  each fragment's revision; the peer roles for each feature are
  consumers. The right pattern: shared fragments have their own
  mod-105 registry entry, their own design doc, and their own
  retro surface. Each feature's design doc lists the shared
  fragment as a dependency.
- **Agent trajectories** (mod-109). A multi-turn agent trace has
  dozens of model calls and tool calls per user request. Each
  call is a span with chapter-04 pins. The *trajectory* is a
  higher-level concept; who owns trajectory-level eval is a
  mod-109 §10 conversation and, at scale, is the
  `agentic-safety-engineer` interface. The prompt slice at each
  call stays the same.
- **Retrieval drift.** When the cause is upstream of the prompt
  (the retrieval layer returned different documents), the
  observability slice is split: the prompt slice (chapter 04)
  stays this role's; the retrieval slice belongs to the
  `context-engineer` and `rag-engineer` peers. The chapter-06
  hand-off pattern applies.

In each of these cases the rule holds — one owner per artifact —
but the artifact boundary needs explicit authoring, not
inheritance.

## Summary

- Ownership is defined by artifact, not by metric. Every artifact
  in prompt observability has exactly one owner.
- The Prompt Engineer owns: prompt text, registry entry, design
  doc, regression fixtures, the `app.prompt.*` trace extensions,
  the prompt slice of retros, and the judge rubric at feature
  altitude.
- `ai-eval-engineer` owns the eval platform, infrastructure, and
  online-eval judge; `llm-application-developer` owns the SDK,
  the OTel wiring, and the tracing platform deployment.
- Three predictable frictions — SDK pin gaps, rubric drift
  between gate and online judge, cost pressure on content
  capture — have authored resolutions.
- Three recurring rituals — monthly trace review, weekly signal
  triage, quarterly boundary renewal — keep the line clean.
- Shared fragments, agents, and retrieval cases need explicit
  artifact-boundary authoring rather than inheritance.
