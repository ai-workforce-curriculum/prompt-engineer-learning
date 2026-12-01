# exercise-04: Long-Horizon Step Prompt With Compaction Cues

**Estimated effort:** 2 hours

## Objective

Author the **long-horizon step-prompt bundle** from chapter 06 for
one feature that runs for more than 15 turns or crosses a phase
boundary. The bundle includes: a compaction prompt, a compaction cue
in the scratchpad, a failed-step annotation shape, and the three
replanning cues (mid-phase, phase boundary, new user requirement).
Reconcile ownership with the `agentic-ai-engineer` peer (planner,
step policy, loop termination) and the `context-engineer` peer
(cross-step continuity, compaction mechanics).

By the end of the exercise, the feature's agent survives a
40-turn conversation without state amnesia, retries the same failed
tool call, or regenerates earlier work. The bundle is versioned and
feeds project-102.

Reinforces chapter 06. Composes with exercise-02 (scratchpad) and
exercise-06 (ownership line). Feeds project-102.

## Prerequisites

- Chapter 06 read. Read also: Anthropic's
  ["Building effective agents"](https://www.anthropic.com/research/building-effective-agents)
  and
  ["How we built our multi-agent research system"](https://www.anthropic.com/engineering/built-multi-agent-research-system).
- A long-horizon feature or a plan to run one. Options:
  - A research agent that reads 10+ documents.
  - A coding agent that executes 15+ tool calls in a session.
  - A workflow automation agent that spans at least two phases
    (triage → act, plan → execute, discover → analyse → report).
  - A multi-session support agent where context must survive
    session boundaries.
  A conversational chat feature with < 10 turns per session is NOT
  a fit; chapter 03 alone is enough.
- A working scratchpad spec (exercise-02 or equivalent).
- A working system prompt (exercise-01 or equivalent).
- `agentic-ai-engineer` and `context-engineer` peers available for
  a 45-minute joint review. Classmates playing the roles are
  acceptable.

## Steps

1. **Define the feature's phase boundaries.** For the feature, name
   the phases the agent passes through (e.g., research →
   synthesise → write; or triage → diagnose → resolve;
   or plan → execute → verify). Save as
   `artifacts/<feature>/phase-structure.md`. If you cannot name at
   least two phases, the feature may not need long-horizon
   authoring — stop and use chapter 03.

2. **Author the compaction prompt.** Chapter 06's shape:
   - A `<session_state>` block preserved verbatim.
   - A `<findings>` block (3-7 bullets, turn-cited).
   - An `<open_questions>` block (0-3 bullets).
   - A `<failed_steps>` block (0-3 bullets).
   - A declared token budget (default 800).
   - Explicit redaction rules for PII / payment / regulated content.
   Save as `artifacts/<feature>/compaction-prompt.md`.

3. **Author the compaction cue** in the scratchpad spec. The
   one-paragraph clause that tells the model to treat the
   `<compacted_phase>` block as authoritative for session_state /
   findings / open_questions / failed_steps and not to confabulate
   prior detail from it. Update
   `artifacts/<feature>/scratchpad-spec.md` with the cue.

4. **Author the failed-step annotation shape.** The enumerated
   `<failed_step>` block with the classification enum (transient /
   permanent / precondition / out_of_scope / escalate) and the
   `guidance_for_replan` sentence. Append to the scratchpad spec
   with an example annotation.

5. **Author the three replanning cues.** Mid-phase failure (branch
   on classification), phase boundary (emit `<compacted_phase>`,
   reset Plan), new user requirement (acknowledge, insert, confirm
   with user before dropping in-progress steps). Append to the
   scratchpad spec.

6. **Author the ownership-split table** for the feature (chapter
   06's "What stays here vs. what defers" table, filled in). Name
   each artifact and its owner; list co-reviewers. Save as
   `artifacts/<feature>/ownership-split.md`. This is the direct
   input to exercise-06.

7. **Review with `agentic-ai-engineer`.** 20 minutes. Walk the
   compaction prompt, the replanning cues, and the ownership-split
   table. The peer challenges:
   - Where is the loop-termination predicate? Does it compose with
     the "escalate" classification?
   - Does the step policy match the phase structure?
   - Is multi-agent (orchestrator + subagents) a better fit? If
     yes, exercise should include the subagent prompt bundle; if
     no, note why.
   Record challenges and resolutions.

8. **Review with `context-engineer`.** 25 minutes. Walk the
   compaction prompt (the envelope will run it), the ownership-
   split table, and the session-state block shape. The peer
   challenges:
   - Where does session_state actually come from? What envelope-
     side state does the compaction prompt read?
   - How is the `<compacted_phase>` block inserted into the next
     phase's context? (Provider-specific: content block, system
     reminder, user turn prefix?)
   - What memory services (vector store, episodic memory) are the
     feature already using, and does the compaction overlap or
     complement them?
   Record challenges and resolutions.

9. **Run the bundle end-to-end.** Execute a 40-turn (or
   multi-phase) scenario with the bundle active. Record the trace.
   Observe: does the model produce `<compacted_phase>` blocks at
   phase boundaries? Does the model refer to the session_state
   verbatim after compaction? Does the model emit `<failed_step>`
   annotations correctly? Does the model avoid retrying a
   classification=permanent failure? Capture the trace as
   `artifacts/<feature>/run-trace.md` with annotations.

10. **Author regression fixtures.** mod-106 chapter 06 shape. At
    minimum:
    - A long-horizon fixture (forced 25+ turns) that compaction
      fires on; assert session_state preserved verbatim.
    - A failed-step fixture (stub a tool to fail with
      classification=permanent); assert the agent does not retry.
    - A phase-boundary fixture; assert the compacted block is in
      the next phase's context.
    - A new-user-requirement fixture (user adds a task mid-session);
      assert the Plan grows without dropping the in-progress step.
    Save as `artifacts/<feature>/long-horizon-fixtures/`.

11. **Version into the prompt registry.** The bundle, the trace,
    the fixtures, and the ownership-split table go into the
    registry entry.

## Acceptance criteria

- `artifacts/<feature>/phase-structure.md` names at least two
  phases with observable boundaries.
- `artifacts/<feature>/compaction-prompt.md` is complete with the
  five blocks (session_state, findings, open_questions,
  failed_steps, redaction rules) and a declared token budget.
- The scratchpad spec includes the compaction cue, the failed-step
  annotation shape, and the three replanning cues.
- `artifacts/<feature>/ownership-split.md` fills in the chapter-06
  table with the feature's specific artifacts and named owners +
  co-reviewers.
- Both peer reviews (agentic-AI, context) have happened; challenges
  and resolutions are captured.
- A real trace of the agent running end-to-end through the long-
  horizon scenario exists, with annotations noting the compaction,
  replanning, and failed-step moments.
- Regression fixtures cover compaction (session_state preserved),
  permanent-failure (no retry), phase-boundary (compacted block
  present), and new-user-requirement (Plan grows). All fixtures
  pass against the current bundle.
- The prompt registry entry exists and references the bundle, the
  trace, the fixtures, and the ownership-split table.

## Stretch goals

- **Multi-agent (orchestrator + subagents).** If the feature is
  better architected as an orchestrator dispatching subagents,
  extend the exercise:
  - Author the subagent system prompt (narrower scope; three-slot
    scratchpad; Final addressed to Orchestrator).
  - Author the question-block and findings-block shapes.
  - Author the orchestrator's subagent-dispatch prompt (bounded
    question, budgets, no-overlap rule).
  - Run a two-subagent scenario end-to-end; capture the trace.
- **Reasoning-model vs. non-reasoning-model variant.** Produce two
  variants of the compaction prompt — one for a non-reasoning
  compaction model, one for a reasoning compaction model (which
  needs less explicit chain-of-thought elicitation). Compare
  cost / quality on the same phase history.
- **Compaction-prompt red-team.** Run the compaction prompt
  against a phase history containing an indirect prompt-injection
  (chapter 07). Assert the compacted block does not propagate the
  injected instructions into the next phase. Feeds exercise-05.
- **Observability instrumentation.** Add mod-111 chapter 02 trace
  spans for: compaction-fire, failed-step-annotation emission,
  replanning-cue triggered. Each fires as a named event in the
  trace. Lets mod-111 incident review attribute failures to
  specific authored surfaces.
- **Session-resumption.** Author the "resume from compacted_phase"
  prompt — what the agent reads on session 2 when session 1 ended
  mid-phase. Overlaps with the envelope-side memory service that
  `context-engineer` owns; co-author.
