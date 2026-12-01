# exercise-02: Scratchpad Shape Iteration Against Failure Modes

**Estimated effort:** 2 hours

## Objective

Starting from a working ReAct-style scratchpad shape (three-slot or
five-slot), **diagnose at least three of the seven failure modes
named in chapter 04 against real traces** and land the authored fix
on the scratchpad specification. Produce the scratchpad-spec change
log + regression fixtures that gate each change, and version into
the mod-105 registry.

By the end of the exercise, the feature's scratchpad spec has moved
through at least three real iterations attributable to specific
failure modes, each with a captured trace, a diagnosed cause, a
versioned spec change, and a regression fixture.

Reinforces chapters 03 and 04. Feeds exercise-04 (long-horizon
compaction composes with the scratchpad shape) and project-102.

## Prerequisites

- Chapters 03 and 04 read.
- A working agent feature with an authored scratchpad and real or
  realistic traces. Options:
  - The agent from exercise-01 — if you've run it enough to have
    real traces, use them.
  - A reference agent (one of Anthropic's public multi-agent
    examples, a LangGraph tutorial agent, or similar) you've run
    end-to-end.
  - A pre-recorded trace set from project-102 (if you're doing them
    together, shared artifact).
- At least 10 full-conversation traces to read, preferably mixed
  (some successful, some failed, some with tool errors, some long).
- The `agentic-ai-engineer` peer available for a 30-minute joint
  trace-reading session, or a classmate playing the role.
- A test harness that can run the agent against regression fixtures
  (mod-106 chapter 06; Promptfoo / Braintrust / Langsmith / your
  chosen platform).

## Steps

1. **Read traces end-to-end before iterating.** For each of your
   10+ traces, read the full conversation. Note which scratchpad
   fields are present on each turn, where the agent emitted Final,
   whether the user's intent was served, whether any tool call
   failed, and whether the Plan changed turn-to-turn. Record
   observations as `artifacts/<feature>/trace-notes.md`. Do not
   change the scratchpad until this reading pass is complete.

2. **Attribute failures to modes.** For each trace that failed (or
   nearly failed), match the symptom to one of the seven modes from
   chapter 04:
   - Over-planning
   - Under-planning
   - Observation blindness
   - False completion
   - Replanning loop
   - State amnesia across compaction
   - Scratchpad leak
   If a failure doesn't match any mode, it belongs on a different
   authoring surface — note where (tool description, system-prompt
   clause, persona, envelope-side loop termination). Chapter 04's
   "When the fix does not belong in the scratchpad" paragraph is
   the authority.

3. **Pick three failure modes to iterate on.** Prefer modes with at
   least one trace witness. If more than three modes have
   witnesses, prefer the ones with the highest frequency or the
   highest severity.

4. **Author the scratchpad-spec change for each mode.** Apply the
   chapter-04 fix pattern: name the mode, cite the trace, write the
   specific authored change to the scratchpad specification, update
   the spec file. Save as
   `artifacts/<feature>/scratchpad-spec.md`. Each change is a new
   version in the registry.

5. **Author a regression fixture per change.** Each fixture is a
   small (one-to-two-turn) scenario that would have surfaced the
   failure, now executable against the test harness. Save as
   `artifacts/<feature>/fixtures/<version>-<name>.md`. The fixture
   is the proof the fix held.

6. **Run the fixtures.** Run the agent (now using the updated
   scratchpad spec) against the regression fixtures. All three
   should pass. If one doesn't, iterate on the spec change
   (often an authored clause is missing a detail — the fix usually
   lands in the exact wording of a field or an example).

7. **Write the scratchpad-spec change log.** One entry per change.
   Use the shape from chapter 04's "The reviewable artifact"
   section. Save as `artifacts/<feature>/scratchpad-change-log.md`.

8. **Review with `agentic-ai-engineer`.** 30 minutes. Walk the
   three traces, the diagnosed modes, the spec changes, and the
   fixture outcomes. Capture challenges and resolutions in the
   change log.

9. **Canary plan.** Author a short canary plan for the three
   changes per mod-105's rollout mechanism. Note metrics the
   mod-111 observability pipeline watches (per-mode failure rate,
   token cost per turn, loop-termination rate).

10. **Version into the prompt registry.** The spec change, the
    fixtures, and the change log go into the registry entry. The
    entry references exercise-01's registry entry if shared.

## Acceptance criteria

- `artifacts/<feature>/trace-notes.md` covers at least 10 traces
  with per-turn observations (fields present, Plan deltas, errors,
  final-turn disposition).
- At least three failure modes from chapter 04 are attributed to
  specific traces, with the trace ID cited in the attribution.
- `artifacts/<feature>/scratchpad-spec.md` reflects the three
  authored changes, versioned.
- Three regression fixtures exist, each small (<5 turns), each
  gated on a specific mode, each passing against the updated spec.
- The scratchpad-spec change log is complete: one entry per
  change, each with failure mode cited, trace reference, authored
  change, fixtures, canary plan.
- Peer review with `agentic-ai-engineer` happened; challenges and
  resolutions are captured.
- At least one failure mode you observed in your traces is NOT a
  scratchpad-mode (goes elsewhere) and is flagged with the
  intended authoring surface.
- The registry entry exists with the mod-105 change-review template
  and references this exercise's artifacts.

## Stretch goals

- **Cover all seven failure modes.** Even if you don't have a trace
  witness for every mode, author the scratchpad spec with
  defensive clauses against all seven and author synthetic
  regression fixtures for the modes you don't have witnesses for.
  Not a pure production move (over-authoring is overhead); a
  learning move that forces you to name every clause.
- **Reasoning-model variant.** Author two versions of the scratchpad
  spec: one for a non-reasoning model (with full Thought field),
  one for a reasoning model (Thought dropped; Plan / Known / Action
  / Final only). Run the same regression fixtures against both;
  confirm the reasoning-model variant doesn't regress on
  observation blindness or false completion.
- **Token-budget measurement.** Measure the token cost per turn
  before and after the three changes. Report the delta. If the
  changes cost more than they save (unlikely but possible on short-
  agent features), defend the choice in the review.
- **Observability-ready fixtures.** Integrate the regression
  fixtures into the mod-111 trace pipeline. Each fixture emits a
  trace; each trace is readable with the same tooling as production.
  Composes with mod-111 chapter 02.
- **Deprecation diff.** If the feature has an older scratchpad
  spec, produce a side-by-side diff showing the three changes and
  the trace evidence motivating each. Format: before / after in
  columns with the trace link in the middle. Suitable for a
  retrospective or a blog post.
