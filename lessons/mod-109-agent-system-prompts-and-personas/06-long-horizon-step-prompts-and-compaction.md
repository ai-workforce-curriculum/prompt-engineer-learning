# Long-Horizon Step Prompts and Compaction

## Motivation

Chapter 03's meta-prompt and scratchpad handle an agent that runs for
five or ten turns. Chapter 04's failure modes get the agent through a
production day. A long-horizon agent — a research assistant that
reads 40 documents, a coding agent that works through a 300-step
refactor, a workflow automation agent that spans hours — faces a
distinct class of authoring problems. The context the model can see
is finite; the work isn't. Something has to give.

Three authored surfaces together make long-horizon agents behave:

- **Step-summary compaction between phases.** When a phase ends, the
  agent writes a compact summary of what was learned, which the next
  phase reads in place of the full phase history.
- **Failed-step annotation.** When a step fails, the trace carries an
  annotation explaining *what failed and why* so later steps don't
  retry blindly.
- **Replanning cues.** When the plan needs to change — because a step
  failed, a new requirement appeared, or the agent is at a phase
  boundary — the authored prompt tells the model *when* and *how* to
  replan.

These are prompt surfaces this role authors. They compose with the
envelope-side mechanics `context-engineer` owns (cross-step context
continuity, subagent handoff envelope, the compaction machinery
itself) and with the architecture decisions `agentic-ai-engineer`
owns (planner shape, step policy, loop termination, multi-agent
orchestration). This chapter names the authoring moves and the
ownership split.

Anthropic's engineering writeup
"[How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system)"
(2025) is the primary reference for the shape this chapter describes
— the public description of how a long-horizon multi-agent research
system is prompted, including the compaction / subagent / handoff
patterns. Read it before project-102.

## The ownership split, concretely

Three roles touch the same artifact. The clean split:

### What this role owns

- The **prompt text at each step** — the system prompt, the meta-
  prompt, the scratchpad shape.
- The **compaction cue** — the authored clause that tells the model
  what to emit when the compaction prompt fires.
- The **compaction prompt** — the dedicated prompt the envelope uses
  to produce the compact summary at a phase boundary. This is a
  prompt; it is authored here.
- The **failed-step annotation shape** — the clause telling the model
  what to record when a step fails.
- The **replanning cues** — the clauses that steer the model's
  replanning decisions.

### What `agentic-ai-engineer` owns

- The **planner shape** — single-planner, planner-executor split,
  orchestrator-subagent tree, graph-based.
- The **step policy** — step boundaries, step budget, step-level
  retry, when a phase transitions.
- The **loop-termination predicate** — code-level: budget
  exhaustion, explicit "I am done" signal, timeout, goal predicate,
  failure-mode escape.
- **Multi-agent orchestration** — how an orchestrator dispatches
  subagents, how results are aggregated, how disagreements are
  resolved.

### What `context-engineer` owns

- **Cross-step context continuity** — what state is passed between
  steps at the envelope level (e.g., a vector store of past
  Observations, a scratchpad object, a long-term memory service).
- **The subagent handoff envelope** — the formal interface (fields,
  types, size limits) between a parent agent and a child subagent.
- **The compaction machinery** — the orchestrator code that *decides
  when* to compact, *runs* the compaction prompt, and *inserts* the
  compacted summary into the next step. The decision mechanics are
  theirs; the prompt is this role's.
- **Memory services** — vector stores, episodic memory, cache
  layouts.

The lines are easy to blur. The exercise-04 and exercise-06 review
sessions are where the three roles sit together and attribute each
line of the artifact to exactly one owner. mod-110 walks the broader
review cadence.

## Step-summary compaction

### Why compaction

By turn 30 of a research agent, the conversation includes dozens of
tool outputs, each thousands of tokens. The model's context window is
finite; cost scales with context length; and most of the past is no
longer relevant. The envelope has to drop or summarise most of it.

The authoring question: *what does the model need from the past?*
Three slices in practice:

- **Session-level facts.** Customer ID, deadline, scope, current
  phase. These need to be preserved verbatim.
- **Working findings.** The specific results that bear on the next
  step. These need to be summarised faithfully.
- **Old turns.** Everything else. These can be dropped.

### The authored compaction prompt

A dedicated prompt the envelope uses to produce a compact summary of
the prior phase. Not the system prompt; a separate prompt, authored
once per feature.

```text
You are a compaction step for the Reed support agent. You are
given the complete record of a phase that just completed. Your
job is to produce a compact summary the next phase can read.

Output exactly this shape:

<compacted_phase>
<session_state>
  <!-- Preserve verbatim from the input. Do NOT paraphrase. -->
  customer_id: <copied>
  session_start: <copied>
  mode: <copied>
  active confirmation gates: <copied>
</session_state>

<findings>
  <!-- 3-7 bullets. Each bullet is one concrete fact the next
       phase might need. Cite the source turn in brackets. -->
  - <fact> [turn N]
  - ...
</findings>

<open_questions>
  <!-- 0-3 bullets. Questions the next phase needs to answer. -->
  - ...
</open_questions>

<failed_steps>
  <!-- 0-3 bullets. Steps that failed in the phase and the
       reason. Use the failed-step annotation shape (see below). -->
  - ...
</failed_steps>
</compacted_phase>

Rules:
- NEVER include customer-facing text or marketing copy.
- NEVER include tool argument values other than those in
  session_state.
- NEVER paraphrase session_state values.
- If a tool returned sensitive content (PII beyond the session_state,
  payment details), summarise as "<sensitive content redacted>"
  instead of copying.
- The output must be under 800 tokens total.
```

Four authoring moves worth naming:

- **Session state is copied verbatim.** The compaction prompt is
  explicit: do not paraphrase, do not summarise, do not drop. The
  mod-106 regression fixture asserts the exact bytes.
- **Findings cite the turn number.** Lets the mod-111 trace reader
  jump back to the source; also forces the compaction prompt to
  actually *read* the input rather than confabulating.
- **A token budget.** 800 tokens is the authored ceiling. Compaction
  that doesn't compact is a smell; the budget catches it.
- **Redaction built in.** Sensitive content (PII, payment, legal) is
  redacted at compaction, not at the next-step prompt. The authoring
  surface compounds with mod-107 chapter 02's LLM02 clause.

### The compaction cue in the scratchpad

The scratchpad has a complementary clause telling the model what to
expect:

```text
At a phase boundary you will receive a <compacted_phase> block in
place of the prior phase's full history. Treat it as authoritative
for session_state, findings, open_questions, and failed_steps.
Do NOT reconstruct earlier-turn detail from it; if you need
detail, ask the user or re-run the tool.
```

The compaction cue, authored once in the system prompt, keeps the
model from treating the compacted summary as a starting point for
confabulation. The cue + the compaction prompt + the envelope's
compaction trigger compose. Chapter 04 failure mode 6 (state amnesia
across compaction) is prevented when all three are authored.

## Failed-step annotation

### Why annotate failures

A long-horizon agent will have failed steps. Tool errors, invalid
arguments, policy refusals, half-complete subagent runs. The natural
default is to drop failures from the context — but dropping them
leads to the agent retrying the same failure (chapter 04 failure
mode 5, replanning loop).

The authored fix: annotate failures *structurally* and carry the
annotation into the next step.

### The authored annotation shape

```text
When a step fails, record a failed-step annotation. Each annotation
has the shape:

<failed_step>
  step: <short step label, matching the Plan field>
  attempted_action: <tool name + key arguments>
  observation: <the error observation, 1-2 lines>
  classification: <one of:
    - transient (tool was unavailable, retry may succeed)
    - permanent (tool returned a terminal error, retry will not
      succeed)
    - precondition (an earlier step did not establish the required
      precondition)
    - out_of_scope (the tool cannot do what this step needs; try
      a different tool)
    - escalate (the failure requires a human)>
  guidance_for_replan: <1 sentence. What the next planner should
    do differently.>
</failed_step>

A failed-step annotation is written in the scratchpad and
preserved into compaction (see <failed_steps> in the compaction
prompt).
```

Three authoring moves worth naming:

- **Classification is an enum, not prose.** The next step's branch
  logic can then be authored against the classification value.
  "Transient → retry once. Permanent → skip step. Precondition →
  go back one step. Out_of_scope → try the alternate tool.
  Escalate → trigger escalation."
- **Guidance is one sentence.** Not "here's everything I now know";
  one sentence the next planner can act on.
- **Annotations survive compaction.** `<failed_steps>` block in the
  compaction prompt is where they live post-phase.

Without the classification enum, the agent conflates "lookup_account
is rate-limited right now" (transient) with "lookup_account does not
have this customer" (permanent). Chapter 04 failure mode 3
(observation blindness) and failure mode 5 (replanning loop) are both
mitigated by the annotation shape.

### Example — an annotated failure

```text
<failed_step>
  step: carrier_settings_check for iPhone 15 Pro
  attempted_action: carrier_settings_check({device_model: "iPhone
                     15 Pro"})
  observation: tool returned {"error": "no settings profile for
                this device"}
  classification: out_of_scope
  guidance_for_replan: Use the generic troubleshooting flow
    (airplane-mode-cycle, APN refresh, restart) instead;
    carrier_settings_check only has profiles for devices on the
    carrier's supported list.
</failed_step>
```

The next step's replan can now act on classification=out_of_scope
plus the guidance string, and does not retry carrier_settings_check.

## Replanning cues

Chapter 04 failure mode 5 (replanning loop) named one class; the
authored clause here covers replanning in general.

Three replanning *situations* and the authored cue for each:

### Situation 1 — mid-phase, failed step

```text
On a failed step within a phase:
- Update Known with the failure.
- Emit a <failed_step> annotation (see shape above).
- Consult the classification:
  - transient: retry the same step with the same action, ONCE.
    If the second try also fails, reclassify as permanent.
  - permanent: mark the step DONE-but-failed in Plan; move to the
    next step with the guidance_for_replan in mind.
  - precondition: go back to the step that was supposed to
    establish the precondition; mark it UNDONE.
  - out_of_scope: in Plan, replace the failed step with the
    alternative suggested in guidance_for_replan.
  - escalate: trigger the escalation path from the system prompt.
```

### Situation 2 — phase boundary

```text
At a phase boundary:
- Emit the <compacted_phase> block (the envelope will trigger the
  compaction prompt; follow the compaction cue above).
- Reset Plan for the next phase, carrying session_state verbatim,
  open_questions, and failed_steps from the compacted block.
- Do NOT carry findings verbatim; they are reference, not plan.
```

### Situation 3 — new user requirement

```text
When the user introduces a new requirement mid-session:
- Acknowledge the new requirement in one sentence.
- Replan: insert the new work into Plan without dropping the
  in-progress step unless the user explicitly says to.
- If the new requirement makes an in-progress step irrelevant,
  state that and confirm with the user before dropping the step.
```

Each of these cues is a few lines in the authored system prompt. The
model's day-to-day loop behaviour converges on them because the
scratchpad enforces a Plan, a Known, a Reflection on surprising
observations, and a failed-step annotation — the cues chain into the
scratchpad fields.

## Multi-agent — the subagent handoff envelope

Anthropic's multi-agent research system essay (2025) is the primary
reference. For a two-tier orchestrator-subagent architecture the
authoring shape splits further.

### The subagent system prompt

Each subagent gets its own system prompt. Shorter than the
orchestrator's; narrower scope.

```text
You are a Research Subagent spawned by the Orchestrator.

Your scope:
  - You answer one Question Block provided by the Orchestrator.
  - You emit a Findings Block in the authored shape.
  - You do NOT talk to the user.
  - You do NOT emit a user-facing Final.

Tools available: web_search, fetch_url, summarise.

Scratchpad: use the three-slot shape (Thought, Action, Final)
only. Final is addressed to the Orchestrator, not the user; it
is a Findings Block.

On completion, emit:
<findings>
  <question>$QUESTION_BLOCK.question</question>
  <answer>...</answer>
  <sources>[list of URLs cited, in order referenced]</sources>
  <confidence>low / medium / high</confidence>
  <open_followups>0-3 followup questions, if any</open_followups>
</findings>
```

Three authoring moves:

- **The subagent does not talk to the user.** Explicit. The
  persona rules do not apply to subagents; they apply to the
  orchestrator-user interface.
- **The scratchpad is scoped tighter.** Subagents live short lives;
  the full five-slot scratchpad is overkill.
- **The Final field is addressed to the Orchestrator.** This is the
  handoff envelope's prompt side; the envelope itself (how the
  Orchestrator reads and routes the Final) is `context-engineer`'s.

### The orchestrator's subagent-dispatch prompt

The orchestrator writes a Question Block to dispatch a subagent:

```text
When you dispatch a subagent, author a <question_block> in this
shape:

<question_block>
  <question>Specific, answerable, bounded. One sentence.</question>
  <constraints>Time range, source types, must-cite, must-avoid.
                Optional.</constraints>
  <budget_tokens>...</budget_tokens>
  <budget_tool_calls>...</budget_tool_calls>
</question_block>

Rules:
- Do NOT dispatch two subagents on overlapping questions.
- Do NOT dispatch a subagent for work you can complete in-turn
  with one tool call.
- Cite each subagent's Findings Block by subagent_id in your
  compacted phase.
```

Three authoring moves:

- **Bounded question.** A subagent prompted "research the market
  for refurbished iPhones" will wander for hours; a subagent
  prompted "find the current refurbished iPhone 13 Pro price on
  Apple's official store, cite the URL" will return in minutes.
- **Explicit budgets.** The orchestrator's subagent dispatch carries
  a token and a tool-call budget, which flows into the subagent's
  envelope. The authoring surface is the *budget declaration*; the
  envelope enforcement is `context-engineer`'s and
  `agentic-ai-engineer`'s.
- **Overlap prohibited.** The orchestrator's prompt names
  non-overlap explicitly, because the model's default when given
  a vague problem is to fan out redundantly.

## What stays here vs. what defers — line by line

A practical table that project-102's delegation contract (mod-110)
cites:

| Artifact / decision | Owner | Co-review |
| --- | --- | --- |
| Agent system prompt text | **Prompt Engineer** | applied-AI, risk, content/legal |
| Meta-prompt template content | **Prompt Engineer** | agentic-AI-engineer |
| Scratchpad shape (fields, budgets) | **Prompt Engineer** | agentic-AI-engineer, ai-eval |
| Persona spec | **Prompt Engineer** | content, design, legal |
| Compaction prompt text | **Prompt Engineer** | context-engineer |
| Failed-step annotation shape | **Prompt Engineer** | agentic-AI-engineer |
| Replanning cues | **Prompt Engineer** | agentic-AI-engineer |
| Subagent system prompt text | **Prompt Engineer** | agentic-AI-engineer, context-engineer |
| Question-block shape | **Prompt Engineer** | context-engineer (envelope), agentic-AI-engineer (orchestration policy) |
| Findings-block shape | **Prompt Engineer** | context-engineer (envelope) |
| Planner shape (single vs. orchestrator vs. graph) | agentic-AI-engineer | prompt engineer |
| Step policy (what a step is, step budget) | agentic-AI-engineer | prompt engineer |
| Loop-termination predicate | agentic-AI-engineer | prompt engineer |
| Multi-agent orchestration logic | agentic-AI-engineer | prompt engineer |
| Compaction *mechanics* (when, how) | context-engineer | prompt engineer |
| Cross-step context continuity (memory services, vector stores) | context-engineer | — |
| Subagent handoff envelope (fields, types, size) | context-engineer | prompt engineer |
| Tool definitions as code | context-engineer | prompt engineer (description prose; mod-108 ch 04) |
| Frontier-agent safety authoring | agentic-safety-engineer | prompt engineer |
| Dangerous-capability eval prompts | agentic-safety-engineer | — |
| Agent tripwires | agentic-safety-engineer | prompt engineer |

Chapter 08 revisits the last three rows; exercise-06 walks the
agentic-AI-engineer boundary case-by-case.

## When long-horizon authoring is wrong

- **The agent runs under 10 turns.** Compaction is overhead; the
  context fits. Chapter 03 alone is enough.
- **The agent runs under a hard latency budget.** Compaction
  prompts cost a round trip; synchronous conversational agents
  usually skip them. Sliding-window context dropping (envelope-
  side) replaces compaction.
- **The architecture is already externally stateful.** If the agent's
  state lives in a database the application reads before each turn,
  compaction is redundant with the application-side state. Author
  the meta-prompt against the DB state; skip compaction.
- **Subagents aren't the right architecture.** A linear ReAct loop
  with a large context can beat a multi-agent system on simple
  research tasks. `agentic-ai-engineer` picks; do not assume
  multi-agent is correct because the problem is big.

## The reviewable artifact

The deliverables from this chapter, which exercise-04 and
exercise-06 split:

- **Long-horizon step-prompt bundle for one feature** —
  system prompt + meta-prompt + scratchpad shape + compaction
  prompt + failed-step annotation shape + replanning cues. One
  bundle per feature.
- **Multi-agent bundle (where applicable)** — orchestrator system
  prompt + subagent system prompt + question-block / findings-block
  shapes.
- **Ownership-line document** — the table above, filled in for the
  specific feature, with named peer reviewers signed off per row.

Reviewed in a joint session with `agentic-ai-engineer` and
`context-engineer`. mod-110 formalises the session.

## Summary

- Long-horizon agents need three authored surfaces beyond the base:
  step-summary compaction, failed-step annotation, replanning cues.
- The compaction prompt is a separate authored prompt; it preserves
  session state verbatim, summarises findings, carries open
  questions and failed-step annotations, under a declared token
  budget.
- Failed-step annotations are an enumerated shape with a
  classification enum (transient / permanent / precondition /
  out_of_scope / escalate). The classification drives replanning.
- Replanning cues cover mid-phase failures, phase boundaries, and
  new user requirements. The scratchpad shape enforces the cues
  through its Plan and Reflection fields.
- Multi-agent: subagents get their own narrower system prompt; the
  question-block and findings-block are authored shapes; subagents
  don't talk to the user.
- Ownership split is three-way: this role owns the prompt text and
  the authored shapes; `agentic-ai-engineer` owns planner / step /
  loop / orchestration; `context-engineer` owns envelope / memory /
  handoff envelope / compaction mechanics.
- The reviewable artifact: the long-horizon step-prompt bundle,
  reviewed jointly with the agentic-AI-engineer and context-engineer
  peers. Exercise-04 and exercise-06 together walk it.
