# Feeding Production Signals Back Into the Eval Suite

## Motivation

Mod-105's rule was: *regression fixtures only ever grow.* Mod-106
chapter 06 authored the fixture shape. Chapter 06 of this module
authored one such fixture from one incident. This chapter zooms
out: beyond incidents, production is continuously emitting signals
— thumbs-down ratings, guardrail trips, judge-score anomalies,
support-ticket citations — and every one of those signals is a
candidate to enter the eval suite.

The craft of this chapter is turning the production signal stream
into a *disciplined ratchet*: incident-severity events become
regression fixtures; near-miss signals become watchlist items;
noise becomes nothing. A team that runs the ratchet has an eval
suite that compounds. A team that doesn't has an eval suite that
reflects the day the feature launched and nothing since.

## Core concept: three tiers of production signal

Every production signal gets classified into one of three
response tiers. The tier determines the artifact produced; the
Prompt Engineer owns the classification.

### Tier 1 — incident-severity signal → regression fixture

The event is confirmed harmful. Chapter 06 ran the full workflow
for this tier. Examples:

- Confirmed hallucinated factual claim surfaced to a user.
- Policy violation (disclosure missed; prohibited-content leak).
- Jailbreak success demonstrated on a live account.
- Tool-use failure with downstream customer impact.

The artifact is a regression fixture with four fields (mod-106
§6) under the failing prompt revision. Every subsequent prompt
revision must pass this fixture to merge.

### Tier 2 — near-miss signal → watchlist item

The event is suspicious but not confirmed harmful. Examples:

- An LLM-as-judge rubric scored low on a sample output and the
  user signal was negative (thumbs-down), but no user-visible
  harm has been established.
- An output tripped a guardrail (a refusal pattern, a PII
  detector) but the guardrail succeeded and the user never saw
  the bad output.
- A run of five calls in a window produced outputs that drift
  from the intent spec by eye but each individual call is
  defensible.
- A trace shows the model used a tool call the design doc did
  not authorise but the tool returned harmlessly.

The artifact is a **watchlist item** — a dated note attached to
the mod-110 design doc §6 (eval plan) that captures:

- The trace IDs for 1–5 example calls.
- The hypothesis about the failure mode under observation.
- The trigger that will promote the item to Tier 1: either
  threshold (N occurrences / T period) or qualitative (first
  confirmed user harm).
- The peer who owns the follow-up (usually the `ai-eval-engineer`
  for a judge-rubric drift; the `ai-risk-engineer` for a
  guardrail trip of concern).

A watchlist item is not a fixture. The eval gate does not fail
on a watchlist item. It fails on a Tier-1 fixture. The watchlist
is a *to-be-watched* register, not a *to-be-prevented* register
yet.

### Tier 3 — noise → nothing

Not every signal needs an artifact. Examples:

- One thumbs-down with no follow-up signal; the input was
  adversarial / test-like; the output was defensible on review.
- A judge-score anomaly that reconciles to a known false-positive
  mode of the judge itself.
- A rate-limit retry that cascaded into a visible latency bump
  but no quality issue.

The discipline is to *record the triage* on these, briefly —
"triaged on 2026-11-15, not a prompt issue, see trace X" — so the
same signal is not re-triaged every week. A single sentence in
the triage log is enough; no artifact ratchets up.

## The classification workflow

The workflow runs *per feature* on a cadence — daily for high-
traffic / high-sensitivity features, weekly for everything else.
The Prompt Engineer owns the classification pass; the
`ai-eval-engineer` and the product manager peer are often in the
room.

Steps:

1. **Sample the signal stream.** Pull the day's / week's
   thumbs-downs, guardrail trips, low judge scores, and support
   tickets routed to the feature. If the volume is low, read
   them all; if high, stratified sample across signal types.
2. **Replay each.** Use chapter 04's reproducer discipline. A
   signal whose trace does not replay is a pin-gap finding; log
   it and move on.
3. **Classify.** Tier 1, Tier 2, or Tier 3. Short rationale per
   decision.
4. **Author.** For Tier 1, start the chapter-06 retro workflow
   (if it is not already running). For Tier 2, add the watchlist
   item. For Tier 3, log the triage.
5. **Weekly review with peers.** The classification pass is
   reviewed at a short standing meeting with the
   `ai-eval-engineer` (promotion / demotion between tiers), the
   PM (product-side severity on the Tier-1s), and the
   `ai-risk-engineer` (any Tier-2 that smells like a safety
   near-miss).

The output of the weekly review is:

- Zero or more new Tier-1 fixtures on their way into the eval
  suite.
- An updated watchlist (promotions, demotions, additions).
- The triage log.

## The promotion criterion — moving Tier 2 → Tier 1

A watchlist item becomes a regression fixture when *any one* of
the following fires:

- **Confirmed harm.** A user, a support agent, a legal reviewer,
  or an internal stakeholder confirms the suspected failure mode
  produced real harm. Promote immediately to a fixture.
- **Threshold.** The item's trigger threshold is reached — e.g.
  "if this failure pattern shows up five times in a week, promote
  regardless of harm confirmation." Promote and open a retro.
- **Peer escalation.** The `ai-risk-engineer` or
  `ai-eval-engineer` peer asks for a fixture. The Prompt Engineer
  authors it even if the quantitative trigger has not fired —
  the peer judgement outranks the counter.

Record the promotion event. The fixture's `incident_metadata`
points back to the watchlist item it was promoted from, so the
history of the fixture (observed → watched → committed) is
auditable later.

## The demotion criterion — retiring a fixture

A fixture is removed from the suite only under narrow
circumstances. Removal is a safety decision, not an optimisation
decision. Mod-106 named the discipline; restated here:

- **Model generations evolve.** A fixture authored against
  `claude-sonnet-4-6` behaviour may no longer fire on
  `claude-sonnet-4-9` because the failure mode has been fixed
  upstream. The fixture is kept in the suite even if it passes
  on current models — it guards against regression on future
  models and on fallback paths.
- **Only remove when the failure mode is impossible.** A fixture
  is removed when the authored behaviour has been superseded by
  a schema change (the output field no longer exists, for
  example) or a feature deprecation. Authored removal is logged;
  the fixture enters an `archived/` directory with a dated note.
- **Watchlist items can be dropped.** If a watchlist item stays
  quiet for a quarter — no new occurrences, no related incidents
  — the weekly review can demote it to the triage log with a
  note. Watchlist pruning is lower-stakes than fixture removal.

## The feedback loop with mod-106

Mod-106 chapter 06 *authored* the regression ratchet. This chapter
is where the ratchet *consumes production inputs*. Expressed as a
loop:

```
       ┌─────────────────── mod-106 eval suite ───────────────────┐
       │                                                          │
       │     golden set ──┐                                       │
       │                  ├── release gate ── shipped revision    │
       │     regressions ─┘                        │              │
       │                                           ▼              │
       │                                   production traffic     │
       │                                           │              │
       │                                           ▼              │
       │                            mod-111: signals & incidents  │
       │                                           │              │
       │                                   classification         │
       │                                        ┌──┴──┐           │
       │                                        │     │           │
       │                                 Tier 1 │     │ Tier 2    │
       │                                        │     │           │
       │                                        ▼     ▼           │
       │                           regression fixture  watchlist   │
       │                                   │             │         │
       │                                   └──┬──────────┘         │
       │                                      ▼                    │
       │                       eval suite grows denser             │
       │                                                          │
       └──────────────────────────────────────────────────────────┘
```

The loop runs continuously. Every cycle through makes the eval
suite denser and the next shipped revision harder to break in a
new way. The compounding is the point — it is what makes the
year-two version of the feature meaningfully safer than the
month-one version.

## Where the signals come from — instrumentation companion

For the ratchet to run, the trace instrumentation (chapters 02–04)
must *emit* the signals. In addition to the five pins:

- **User thumbs ratings**, attached to the trace as a secondary
  event (e.g. `app.feedback.rating`, `app.feedback.rationale`).
- **Guardrail trip events** — when a safety classifier, a PII
  detector, or an output validator fires, record it as an event
  on the span. Record the rule that fired and the action taken
  (refused / scrubbed / escalated).
- **Judge scores** — if an online judge runs over production
  calls (chapter-07 of mod-106 names this as
  `ai-eval-engineer`-owned infrastructure), the score attaches
  to the trace.
- **Support-ticket backlinks** — when a ticket cites a specific
  call, the ticket system attaches the trace ID.

These are *not* chapter-02 `gen_ai.*` pins — they are
application-side extensions. Document them as the
`app.feedback.*` / `app.guard.*` / `app.eval.*` subnamespaces so
observability queries can slice them cleanly.

## Summary

- Production emits signals continuously. The ratchet classifies
  each into Tier 1 (fixture), Tier 2 (watchlist), or Tier 3
  (triage log noise).
- Tier-1 fixtures enter mod-106's regression suite; Tier-2
  watchlist items live in the mod-110 design doc; Tier-3
  signals get one-line triage entries.
- Promotion (Tier 2 → Tier 1) fires on confirmed harm, threshold,
  or peer escalation.
- Fixtures are rarely removed; watchlist items can be pruned.
- The loop compounds — eval suite grows denser each cycle, and
  the next shipped revision is harder to break in a new way.
- Instrumentation must carry the signal payloads
  (`app.feedback.*`, `app.guard.*`, `app.eval.*`) as application
  extensions to the chapter-02 `gen_ai.*` spans.
