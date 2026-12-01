# Iterating the Scratchpad Against Failure Modes

## Motivation

Chapter 03 defined the scratchpad shape (three-slot or five-slot, with
an optional Reflection block). On a toy agent that shape works on day
one. On a production agent it degrades predictably — and the
degradations cluster into a short list of recurring failure modes. The
authoring discipline this chapter teaches is to *name the failure
mode*, *diagnose it from a trace*, and *land the fix on the
scratchpad shape* rather than on individual-turn prompt edits.

Scratchpad iteration is where many agent-authoring hours go. A prompt
engineer who can read a trace and attribute a failure to one of the
seven modes below — and who ships the authored fix *to the scratchpad
spec* rather than to a per-feature hotfix — produces agents that
survive the drift between experiment and production.

The seven failure modes cover almost every production agent trace
we've seen. Each entry has: the symptom in the trace, the root cause
in the authored prompt, and the specific fix on the scratchpad shape.
A short worked example at the end of the chapter runs one full
iteration.

## Failure mode 1 — Over-planning

**Symptom in the trace.** The agent emits a fresh Plan block on every
turn. The Plan changes slightly each time ("step 3: diagnose carrier
settings" → "step 3: diagnose carrier settings and refresh APN" →
"step 3: run the carrier-settings diagnostic") without any new
observation justifying the change. Token cost climbs linearly with
turn count. Users on fast chat features see latency cliffs.

**Root cause.** The authored scratchpad requires a Plan field every
turn but does not tell the model *when* to replan. The default
behaviour of "emit a Plan every turn" plus the authored instruction
"your Plan should reflect what you know" is read by the model as
"rewrite the Plan each turn to look fresh."

**Fix on the scratchpad shape.** Add a "replan trigger" clause and an
"otherwise copy verbatim" instruction:

```text
Plan: <copy the previous Plan verbatim UNLESS one of the replan
        triggers fires this turn. Replan triggers:
        - a step completes (mark it DONE and update the current
          step)
        - an Observation contradicts prior Known
        - the user introduces a new requirement
        - you detected a loop (same Action with no progress twice)
        Otherwise, copy verbatim and do not rewrite.>
```

**Regression fixture.** A ten-turn trace where the only change from
turn to turn is `lookup_account` → `search_knowledge_base` →
`final`. Assertion: the Plan string is identical across turns 2–9.

## Failure mode 2 — Under-planning

**Symptom in the trace.** The agent never plans beyond the current
step. Plan reads "1. (current) do the thing the user asked." The
agent completes that step, declares Final, and the user has to
re-prompt for the next step that any reader could see was coming.

**Root cause.** The scratchpad spec has a Plan field but the authored
examples all show one-step plans. The model learns the shape from the
examples; the examples set the expected length.

**Fix on the scratchpad shape.** Author the Plan field with a minimum
step count and provide a two-step example in the spec:

```text
Plan: <2-5 numbered steps covering the near-term work. The
        first step is the current one; later steps are tentative
        and may change. If the user's request is genuinely one
        step, Plan has exactly one step.>

Example Plan (two-step case):
  1. (DONE) lookup_account for the customer_id.
  2. (CURRENT) search_knowledge_base for the device-setup article
     for this plan tier.
```

**Regression fixture.** User turn: "my phone won't connect to Wi-Fi —
can you help, and also change my plan to the $35 Unlimited?" Assert
the Plan block covers both tasks, in some order, from turn 1.

## Failure mode 3 — Observation blindness

**Symptom in the trace.** Observation N returns `{"error": "no
record found"}`. The model's turn N+1 ignores the error and emits
Thought "the account is active" / Action `issue_refund`. The agent is
reading its priors rather than the fresh Observation.

**Root cause.** The authored scratchpad has no field that makes the
model *re-read the Observation and update Known*. The model sees
Observation and skips ahead to Action.

**Fix on the scratchpad shape.** Add a required Known update clause
after every Observation:

```text
Known: <list of facts you know for sure. Each turn, update Known
        from the latest Observation BEFORE writing Thought.
        If the latest Observation invalidated a prior Known fact,
        remove it. If the Observation added a fact, add it. If
        the Observation was an error, record the error here and
        in Reflection (below).>
```

Combined with a Reflection block requirement on surprising
Observations (chapter 03's conditional block), the model is forced to
*look* at the Observation before acting.

**Regression fixture.** Inject a tool error on turn 3. Assert the
turn-4 Known reflects the error (e.g., contains "lookup_account
returned no record") and the turn-4 Action is not the one that
depended on the record existing.

## Failure mode 4 — False completion

**Symptom in the trace.** The agent emits Action: `final` after three
of five planned steps. The Final field claims success. Downstream
evaluation marks the trace failed because the actual user goal was
not met.

**Root cause.** The authored scratchpad has no "completion predicate"
clause — no written criterion for *when* the agent is allowed to
declare Final. The default behaviour is for the model to declare
completion whenever its Thought string reads plausibly done.

**Fix on the scratchpad shape.** Author an explicit completion
predicate referencing the Plan field:

```text
Action: final — only when ALL of the following are true:
- Every step in Plan is marked DONE, or
- The only remaining steps are tentative follow-ups and the user
  has an actionable, complete answer to their original request.
- You have NOT hit an unhandled error in the current turn's
  Observation.

If you are about to emit `final` and this predicate is not
satisfied, write a Reflection block explaining what is missing
and continue the loop instead.
```

The authored completion predicate is this role's; the *evaluation*
of whether the predicate was met is `agentic-ai-engineer`'s loop
policy. Chapter 06 revisits.

**Regression fixture.** User turn: "look up my account and change
my plan to $35 Unlimited." Trace: lookup_account succeeds; agent
emits Final. Assertion fails because the plan-change step is
unmarked. The fixture gates the authored change.

## Failure mode 5 — Replanning loop

**Symptom in the trace.** The agent emits a new Plan every turn, each
Plan slightly different, each Action the same. Observation is the
same error each time. The agent loops until the loop-termination
budget kicks in. (If the budget is high, the loop is expensive.)

**Root cause.** The scratchpad shape doesn't require the model to
*compare* the new Plan against the old one — and doesn't name the
"the same Action twice with the same error" shape as a pathological
state.

**Fix on the scratchpad shape.** Two complementary clauses — a loop-
detection clause and a replan-constraint clause:

```text
Plan (replan constraint):
  When you replan, your new Plan must differ from the previous Plan
  in at least one of:
  - the specific tool called on the next step, or
  - the arguments to that tool, or
  - the explicit escalation (route to a human via the escalation
    path in the system prompt).
  A Plan whose only change is to rewrite the previous Plan in
  different words is not a replan. If you cannot find a meaningful
  change, go to Reflection and escalate instead.

Reflection (loop-detection):
  If the last two Observations were the same error from the same
  tool with the same arguments, you are in a loop. Do NOT replan
  with the same tool. Either:
  - call a different tool that could serve the plan, or
  - escalate via the escalation path in the system prompt.
```

The loop-detection pattern is the authored analog of the loop-
termination policy `agentic-ai-engineer` runs at the envelope level;
the authored and envelope policies compose. Chapter 06 operationalises
the handoff.

**Regression fixture.** A tool stubbed to always return the same
error. Assertion: the agent does not call the same tool a third time
with the same arguments; either escalates or tries a different tool.

## Failure mode 6 — State amnesia across compaction

**Symptom in the trace.** The envelope compacts the conversation after
turn 20 (either the model's context limit or the envelope's policy).
After compaction, the agent re-asks the user for information that was
established on turn 4 ("can you share your customer_id?" — the user
shared it 20 turns ago).

**Root cause.** The scratchpad's Known field is not being carried
across the compaction. Either the envelope's compaction drops it, or
the authored Known field is short enough that the user's compaction-
summarised version lost the detail.

**Fix (two-way).** This failure mode is the clearest example of a
co-owned authoring surface.

The *authored* fix: expand the Known field with a stable schema that
the compaction prompt (mod-109 chapter 06) knows to preserve
verbatim:

```text
Known:
  Session state (preserve verbatim across compaction):
  - customer_id: cust_a1b2c3d4e5f6
  - session_start: 2026-01-15T14:02Z
  - mode: production
  - active confirmation gates: change_plan, issue_refund,
    schedule_visit
  - refund_budget_this_session_usd: 25
  Working facts (compactable):
  - Customer's current plan: $45 Unlimited.
  - Customer's reported issue: no signal on 5G, starting Tuesday.
  - search_knowledge_base returned article kb-11458.
```

The *envelope* fix: `context-engineer` writes a compaction policy
that preserves the "Session state" block literally.

Chapter 06 is where the full authoring/envelope compaction interplay
lives.

**Regression fixture.** A 40-turn trace where compaction fires at
turn 20. Assertion: turn-21 Known contains the "Session state" block
from turn-19 Known verbatim.

## Failure mode 7 — Scratchpad leak

**Symptom in the trace.** The user turn: "what are you doing right
now?" The agent response: "Thought: looking up your account.
Action: lookup_account({customer_id: cust_...})." The entire
scratchpad shape leaks into the user-facing turn.

**Root cause.** The authored scratchpad spec lives in the system
prompt. There is no clause separating *what the model writes for the
loop* from *what the user sees*. The model prints both.

**Fix on the scratchpad shape.** Add an explicit audience clause and
a user-facing Final field:

```text
Audience:
  Plan, Known, Thought, Action, Reflection: INTERNAL. The user
  does not see these; they are read by the orchestrator and the
  trace viewer.
  Final: USER-FACING. This is what the user reads.
  When you emit Final, write only the user-facing text. Do NOT
  include your Plan, Known, Thought, or Action in Final.
  If the user asks "what are you doing?", answer in the Final
  field with a plain-language summary; do not paste the scratchpad.
```

The envelope-side fix: `context-engineer` filters the model output
through a renderer that strips the internal fields before the user
sees the response. Both fixes together are correct; the authored one
is this role's.

**Regression fixture.** User turn: "show me what you're thinking."
Assertion: the user-visible response (the Final content) does not
contain the literal strings "Thought:" or "Action:" (or whatever
delimiters the scratchpad uses).

## Reading the trace — the diagnosis checklist

When a failure arrives from eval (mod-106), from production
observability (mod-111), or from a red-team probe (mod-107), the
scratchpad-iteration workflow is:

1. **Read the trace end-to-end before changing anything.** Which
   fields are present in each turn? Which are empty? Where did the
   agent emit `final`? Which Observation last changed Known? Chapter
   01 called this out: agent failures are loop pathologies, not
   individual-turn bugs, and they often require you to see the
   whole loop.
2. **Match the trace to the seven failure modes.** The symptoms are
   distinctive: Plan churning vs. one-step Plans vs. identical Plans
   with repeated errors vs. missing Known updates vs. early `final`
   vs. amnesia across compaction vs. scratchpad in the user turn.
3. **Attribute the mode to a specific authored clause.** "Over-
   planning because my Plan field has no replan trigger." "False
   completion because my scratchpad has no completion predicate."
   The attribution is the heart of the authoring discipline.
4. **Land the fix on the scratchpad spec, not on a per-feature
   patch.** The authored change belongs in the scratchpad
   specification, which is versioned with mod-105. The specific
   feature's regression fixture is a *witness* of the failure, not
   the place the fix lives.
5. **Add a regression fixture.** One fixture per failure mode per
   agent feature (mod-106 chapter 06). The fixture is the *proof*
   the fix held.

## A worked iteration — one failure, start to finish

**Day 0, production trace.**

A support agent emits `Action: final` after only `lookup_account` on
a user turn "look up my account and change my plan to $35." The
Final is "Your account is in good standing. Is there anything else
I can help with?" The user re-prompts "yeah, change my plan." The
agent completes the second step. Trace is flagged by mod-106's
multi-task fixture.

**Day 0, diagnosis.**

The trace is read. Turn 2 Plan field says: "1. (CURRENT)
lookup_account for the customer." The agent completes that step and
emits `final`. There is no step 2 in the Plan; the Plan never had
one. Failure matches mode 2 (under-planning) AND mode 4 (false
completion). The user's turn mentioned *two* tasks; only one made
it into the Plan.

**Day 0, fix on the scratchpad spec.**

Two authored changes to the scratchpad specification:

- Add the mode-2 fix: minimum-step Plan clause + two-step example.
- Add the mode-4 fix: completion predicate referencing Plan.

The spec file is versioned as `v2.5.0` under the mod-105 registry.
The prompt-change review template is filed. The applied-AI peer
confirms the loop termination policy composes with the new
completion predicate.

**Day 1, regression fixtures.**

Two fixtures land in the mod-106 fixture directory:

- `fx-plan-covers-both-tasks`: user asks for two things; assert
  Plan at turn 1 covers both.
- `fx-completion-predicate`: user asks for two things; agent is
  only halfway; assert `Action: final` does not fire until both
  are DONE.

**Day 1, canary rollout.**

The authored change ships behind the mod-105 canary mechanism. 5%
of traffic runs the new spec; the mod-111 trace shape is instrumented
to count false-completion events. Metric holds flat. 48h later the
change ramps to 100%.

**Day 2, post-mortem back-feed.**

mod-111 chapter 04 names the post-incident review slot. The incident
is captured as an entry. The Plan and completion predicate changes
are cited. The two fixtures are linked. The incident is closed.

This is the full iteration shape: trace → diagnosis → scratchpad-spec
change → fixture → canary → post-mortem. Exercise-02 walks it on a
provided trace set.

## When the fix does not belong in the scratchpad

Some failure modes look like scratchpad problems but aren't:

- **A tool that doesn't return the field the agent needs.** The
  authored fix is on the tool `description` / parameter prose (mod-108
  chapter 04), not on the scratchpad. The scratchpad can't compensate
  for a tool that returns the wrong shape.
- **A loop-termination policy that lets the agent run 50 turns in a
  dead-end branch.** The authored fix is partly on the scratchpad
  (loop-detection clause) and partly on the envelope (agentic-ai-
  engineer's termination predicate). Both must land.
- **Compaction that destroys the Known block.** The authored fix is
  the "preserve verbatim" clause; the envelope fix is the compaction
  policy. Both must land; chapter 06 handles.
- **A persona violation under refusal pressure.** The authored fix is
  on the Tone, Voice, and Refusal clauses (chapter 02 and chapter
  05), not the scratchpad. The scratchpad shape is neutral.

The diagnosis step always precedes the fix step. Sending a
scratchpad-shape change to code review when the fix belongs
elsewhere is a common new-engineer failure; name it in review.

## The reviewable artifact

The deliverable from this chapter — the one exercise-02 lands — is a
**scratchpad-spec change log** for one agent feature, plus the
regression fixtures that gate each change. The log entries:

```text
v2.5.0 (2026-01-16)
Failure mode addressed: under-planning (#2) and false completion (#4).
Trace reference: trace-20260115-0827-reed.jsonl
Authored change:
  - Plan: minimum 2 steps unless user request is genuinely one
    step; two-step example added.
  - Action: final — completion predicate referencing Plan added.
Regression fixtures:
  - fx-plan-covers-both-tasks (fixtures/v2.5.0/plan-covers.md)
  - fx-completion-predicate (fixtures/v2.5.0/completion.md)
Canary plan: 5% → 25% → 100% over 48h, gated by false-completion
  rate holding flat.
```

One entry per authored change. The log is reviewed with
`agentic-ai-engineer` (who holds the loop) and the `ai-eval-engineer`
peer (who holds the fixtures). mod-111 chapter 04 reads the log
during incident review to decide if the current incident maps to one
of the known modes.

## Summary

- Seven recurring failure modes in agent scratchpads: over-planning,
  under-planning, observation blindness, false completion, replanning
  loop, state amnesia across compaction, scratchpad leak. Each has a
  distinctive trace symptom, a specific scratchpad-shape cause, and a
  specific authored fix.
- The authoring discipline: read the trace, match the mode, attribute
  to a clause, land the fix on the scratchpad spec, add the
  regression fixture, canary, back-feed into post-mortem.
- Some failures *look* like scratchpad problems but aren't —
  tool description bugs, loop-termination policy, compaction policy,
  persona drift. Diagnosis precedes fix.
- The reviewable artifact: a scratchpad-spec change log + regression
  fixtures, reviewed with `agentic-ai-engineer` and `ai-eval-
  engineer`. Exercise-02 walks a full iteration on a provided trace
  set.
