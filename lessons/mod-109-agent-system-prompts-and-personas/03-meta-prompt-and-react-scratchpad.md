# The Meta-Prompt and the ReAct Scratchpad

## Motivation

The system prompt (chapter 02) sits at the top of the conversation and
runs on every turn. For a short chat that's enough. For an agent that
spans ten, twenty, or two hundred tool calls, two problems appear:

- **The system prompt's attention weight decays.** By turn 40 the
  freshly-fetched tool output is right next to the model; the system
  prompt is ten thousand tokens back. Providers' trained hierarchy
  helps, but authoring has to help too.
- **The model has no *working surface*.** Without a scratchpad the
  model's reasoning lives only in its hidden activations across the
  turn; the next turn can't see it, and a human reviewer reading the
  trace can't see it. The agent "forgets" its plan because the plan
  was never written down.

The two authoring moves this chapter names address those two problems.

- The **meta-prompt** is the prompt text injected *between* turns to
  keep the system prompt's invariants salient and to steer the agent
  into the next step. It is not the system prompt — the system prompt
  is the standing authority — it is the per-turn nudge.
- The **ReAct-style scratchpad** is the structured format the model
  writes into each turn. The field set is authored; the compose
  (`thought → action → observation`) is the ReAct pattern (Yao et al.,
  2022, [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)); the
  variants and provider-specific wrinkles are where authoring taste
  lands.

Both surfaces are *prompt text* — authored, versioned, reviewed. The
scratchpad in particular is sometimes mistaken for an engineering
artifact; it isn't. The shape is specified in the prompt the model
reads; the authoring consequences are the rest of this chapter and
all of chapter 04.

## The meta-prompt

The system prompt is the standing authority. The meta-prompt is the
per-turn reminder. In every mature agent framework the meta-prompt
shows up as one or more of:

- A **pre-turn system reminder** injected as a system message at the
  top of each turn (Claude Code and many LangGraph-style harnesses do
  this).
- A **step header** prepended to the user turn describing the open
  plan and the next step.
- A **tool-call prelude** that reminds the model what the tool is and
  what the agent is trying to achieve before the call.

All three are prompt text. All three belong to this role. All three
compose with the architecture `agentic-ai-engineer` chose — the
architecture decides *where* the meta-prompt fires; the prompt
engineer decides *what it says*.

### What a meta-prompt says

Four things, with some overlap across variants:

1. **The open plan.** Three or four lines summarising the plan that
   the agent is currently executing. "You are on step 3 of 5:
   diagnose the carrier settings."
2. **The invariants that must hold.** "The user is `cust_a1b2…`; the
   refund budget for this session is $25; no plan changes without
   explicit confirmation."
3. **The next step.** "Call `carrier_settings_check` with the device
   model from the account. If it fails, go to step 4."
4. **The scratchpad recap.** A one-line reminder of the scratchpad
   shape the agent should emit this turn (chapter 04 iterates).

A worked example, as a step header injected before the user's turn-3
input:

```text
<meta_prompt>
Plan status:
- Step 1 (lookup_account): DONE. Customer is on the $45 plan.
- Step 2 (diagnose "no signal"): IN PROGRESS. Last action:
  airplane-mode-cycle completed; user confirms still no signal.
- Step 3 (carrier_settings_check): TO DO. Call with device_model
  from the account.

Invariants:
- customer_id: cust_a1b2c3d4e5f6
- Refund budget this session: $0 (customer is not asking for one).
- Confirmation gate active on change_plan, issue_refund,
  schedule_visit.

Next step: call carrier_settings_check(device_model="iPhone 15 Pro").
On failure, go to step 4 (propose a device replacement, confirm,
then call schedule_visit).

Write your reasoning in the authored scratchpad shape (thought,
action, observation).
</meta_prompt>
```

Three authoring moves worth naming:

- **Plan status is a short list, not prose.** The model's downstream
  turn depends on parsing the plan; a list is parsed better than
  prose.
- **Invariants carry the session-level facts the system prompt
  doesn't.** `customer_id`, remaining budget, active gates, mode
  (training / production). These change per session; the system
  prompt can't carry them.
- **Next step is one sentence with a conditional branch.** "Call X. On
  failure, go to Y." The conditional is what keeps the agent from
  looping (chapter 04's replanning-loop failure mode).

### When the meta-prompt fires

Four typical patterns, picked by architecture:

- **Every turn.** The orchestrator injects a fresh meta-prompt before
  every user / tool turn. Highest control, highest token cost. Common
  in long-horizon research agents.
- **Phase boundary.** The meta-prompt fires only when the agent
  transitions between planned phases. Chapter 06 is where this lives.
- **After observation errors.** The meta-prompt fires when the
  previous tool call returned an error or empty result, to re-orient
  the agent before it replans.
- **Never (continuous context).** No separate meta-prompt; the system
  prompt + rolling conversation alone. Only appropriate on short
  agents (< 5 turns) or on reasoning models that carry their own
  planning.

The architecture decision (where the meta-prompt fires) is
`agentic-ai-engineer`'s. The content (what the meta-prompt says) is
this role's. The cadence and content are typically co-authored.

### The meta-prompt vs. the system prompt — what goes where

| Goes in the system prompt | Goes in the meta-prompt |
| --- | --- |
| Role framing (chapter 02 clause 1) | Current plan status |
| Allowed / disallowed behaviours | Session-level invariants (customer_id, budgets) |
| Tone, voice, persona | The specific next step |
| Decision authority tiers | The branch condition from last turn |
| Escalation triggers | A terse scratchpad-shape recap |
| Safety clauses | A reminder of any mode flag (training vs. production) |

A clause that drifts across the boundary ("every turn we remind the
model it is Reed") is a smell — either delete it from the meta-prompt
(it's covered by the system prompt) or delete it from the system
prompt (if it only applies some turns). The clean authoring division
keeps both prompts reviewable.

## The ReAct scratchpad

The scratchpad is where the model writes its reasoning in a structured
form. ReAct (Yao et al., 2022) formalised the three-field shape:

- **Thought** — the model's internal reasoning about what to do next.
- **Action** — the tool call the model wants to make (or `final` if
  it has an answer).
- **Observation** — the result of the action (populated by the
  application after the tool runs).

The agent writes `Thought` and `Action`; the envelope writes
`Observation`; the loop repeats. Two reasons to author this explicitly
rather than let the model freestyle:

- **Observability.** Each field is a slot a trace viewer can render
  independently and that a regression fixture can assert against.
  mod-111 depends on this.
- **Iteration.** Observed failure modes (chapter 04) attach to specific
  fields: the model skips Thought, confabulates Observation, writes
  Action in the wrong shape. The authoring fix lands on the field
  spec.

### The three-slot shape

The minimal viable scratchpad. Plenty of production agents live here.

```text
## How to reason

Each turn, emit exactly one block in this format:

Thought: <your reasoning about what to do next, 1-3 sentences>
Action: <the tool name to call, and the JSON arguments>  — OR —
Action: final  (when you have an answer for the user)
Final: <the user-facing answer, only if Action is `final`>

After you emit Action (not `final`), stop. The system will run the
tool and return the result as an Observation. Then you will reason
again.

Never emit two Actions in one block. Never invent an Observation —
the system supplies it.
```

Authoring notes:

- **Exactly one block per turn.** The model is told to stop after
  Action. Without this the model will try to run the Observation
  itself ("Observation: the tool returned ...") — hallucinated tool
  output, which is the single most-common agent failure mode. The
  authored prompt names this explicitly.
- **`final` as a sentinel Action.** Rather than a separate `Answer`
  field, Final is produced only when Action is the sentinel. This
  keeps the parser single-state.
- **"Never invent an Observation."** Chapter 04's hallucinated-
  observation failure mode is the one this clause addresses.

### The five-slot shape

For longer-horizon agents where plan continuity matters, the three-
slot shape expands into five. Each slot has a bounded length budget.

```text
## How to reason

Each turn, emit exactly one block in this format:

Plan: <1-5 numbered steps, current status marked. Update this each
        turn if the plan changes; otherwise copy the previous Plan
        verbatim.>
Known: <1-5 bullets. What you know for sure from prior Observations
        that matters for the next step.>
Thought: <1-3 sentences. Your reasoning about what to do next.>
Action: <tool name + JSON arguments>  — OR —  Action: final
Final: <user-facing answer; only if Action is `final`>

Stop after Action. The system supplies the Observation. Then you
will emit the next block.

Never invent an Observation. Never skip Plan or Known on turns
where the plan has visibly changed.
```

Authoring notes:

- **Plan carries the agent's long-horizon state.** It is the authored
  compaction vehicle (chapter 06). Numbering + status marks make the
  trace viewer and regression fixtures trivial.
- **Known is the model's "working memory."** It compresses the prior
  Observations into facts the agent needs for the next step. Without
  Known, long agents regress ("the customer's account is
  `cust_a1b2…`" has to be re-derived from scrolling through the
  trace).
- **"Copy the previous Plan verbatim if it hasn't changed."** Two
  authoring wins: the trace always has a current Plan without
  requiring envelope-side state; and the model is explicitly allowed
  to *not replan* on normal turns (chapter 04's over-planning
  failure).

### Reflection as a separate block

Shinn et al. ("Reflexion", 2023,
[arXiv:2303.11366](https://arxiv.org/abs/2303.11366)) adds an explicit
reflection step after an Observation that was an error or a surprise.
Authoring it as a conditional block:

```text
After an Observation, if the Observation was an error, was empty, or
contradicts your prior Known, emit a Reflection block before your
next Plan/Known/Thought/Action block:

Reflection: <1-2 sentences. What this Observation tells you about
             the plan. Which step needs to change, if any.>

Do NOT emit a Reflection on every turn — only when the last
Observation disagrees with prior expectations.
```

Common failure mode: the model emits Reflection on every turn and
inflates token cost. The clause's "only when" rider is the authored
fix. Chapter 04 has the full failure-mode catalogue.

## Provider conventions

The scratchpad shape is the same across providers; the surrounding
mechanics differ.

### Anthropic (Claude)

- The authored shape above lives in the system prompt and the model
  emits it as part of the assistant turn.
- Tool calls use the `tool_use` content block; `Action` in the
  scratchpad is a *prose description* of the call, and the actual
  tool call is emitted as a `tool_use` content block alongside. Some
  teams omit the prose Action entirely when `tool_use` is in play
  and keep only Thought + the structured `tool_use` block.
- Claude's
  [extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
  provides hidden reasoning tokens the model can use *in addition*
  to the authored scratchpad. On a reasoning-model deployment, the
  authored Thought field can be shortened or omitted — the hidden
  thinking carries that load.
- XML-tag delimited blocks (`<thought>...`, `<plan>...`) compose well
  with the authored shape and with Anthropic's provider conventions.

### OpenAI (GPT-4/5 non-reasoning, o-series reasoning)

- On non-reasoning models, the authored scratchpad is the model's only
  reasoning surface; it is load-bearing.
- On reasoning models (o-series), the model emits hidden reasoning
  tokens. The
  [reasoning guide](https://platform.openai.com/docs/guides/reasoning)
  instructs that *explicit chain-of-thought elicitation in the prompt
  is counterproductive* for reasoning models — the model is already
  doing it. For o-series agents, the authored scratchpad shrinks to
  Plan + Action + Final (drop Thought; let the hidden reasoning carry
  it).
- Function calls use the `tool_calls` field; same Anthropic story on
  the prose Action.

### Google Gemini

- Function calling and "thinking" support are both present; the shape
  above translates. The
  [Gemini thinking guide](https://ai.google.dev/gemini-api/docs/thinking)
  is the primary reference.

### Open-weight models

- No hidden-thinking surface by default (some fine-tunes expose one).
  The authored scratchpad is load-bearing and often has to be more
  explicit than on frontier models — the five-slot shape with
  explicit length budgets is the safer default.
- Grammar-constrained decoding (`outlines`, `xgrammar`,
  `lm-format-enforcer`) can enforce the scratchpad shape at
  generation time. Useful on smaller models where the authored shape
  drifts under pressure.

The portability authoring move from mod-104 chapter 07 applies: keep
the semantic shape (Plan / Known / Thought / Action / Final) stable
across providers; adjust the formatting and the Thought-field length
per provider. The regression fixtures from mod-106 cover each.

## The reasoning-model implication

A specific authoring move for 2025-and-later agents on reasoning
models — OpenAI o-series, Claude with extended thinking, Gemini with
"thinking," open-weight reasoning fine-tunes (DeepSeek-R1-style):

- **Do not write a Thought field in the scratchpad.** The model is
  already thinking; the authored Thought duplicates it and the
  provider docs warn against it.
- **Keep Plan, Known, Action, Final.** The model needs the Plan and
  the Known for the loop to close; those are compacted state, not
  reasoning.
- **Shorten Reflection.** When the reflection is itself a reasoning
  step the model will do for free, the authored clause reduces to "if
  the Observation was an error, your next Plan should reflect it."

Authoring against reasoning models is a scope trim, not a rewrite.
The compaction and loop-termination clauses stay. The thought
elicitation goes.

## When to not author a scratchpad at all

Scratchpad authoring is overhead. There are features where it is
wrong:

- **Single-call tool use.** If the agent calls one tool and emits a
  user-facing response, there is no loop and no reasoning across
  turns. mod-108's tool-call prompt is the right altitude.
- **User-facing chat under strict latency.** A customer-facing voice
  agent at 200 ms TTFB can't afford to generate four scratchpad
  fields per turn. Use the hidden reasoning surface (Claude extended
  thinking, o-series reasoning) and skip the authored scratchpad.
- **The envelope already carries plan state.** If a planner agent
  (orchestrator) already carries structured plan state outside the
  model's tokens, the scratchpad in the subagent duplicates it. The
  subagent can run on a three-slot (Thought / Action / Final) shape;
  the five-slot shape belongs to the orchestrator.

When the scratchpad is wrong is a decision that gets made in the
feature's agent-architecture review with `agentic-ai-engineer`;
chapter 06 formalises.

## The reviewable artifact

The deliverables from this chapter are:

- A **meta-prompt template** for one agent feature. Three to ten
  slots (plan status, invariants, next step, scratchpad recap),
  rendered from envelope state. Kept in the same repo as the system
  prompt, versioned together.
- A **scratchpad specification** for one agent feature. The field
  set (three-slot or five-slot), the per-field length budget, the
  "copy the previous Plan if unchanged" clause, the hallucinated-
  observation prohibition.

Both artifacts are reviewed with `agentic-ai-engineer` (who owns the
loop and the planner) and `context-engineer` (who owns the envelope-
side state the meta-prompt reads from). The regression fixture set
(mod-106 chapter 06) covers scratchpad-shape adherence and
observation-hallucination refusal. Exercise-02 is where the shape
iterates against observed failures.

## Summary

- Meta-prompt = per-turn prompt text that keeps the system prompt's
  invariants salient and steers the agent into the next step.
  Content lives here; cadence and position live in the architecture.
- Scratchpad = the structured format the model writes into. Minimal
  three-slot shape (Thought, Action, Observation); five-slot variant
  (Plan, Known, Thought, Action, Final) for long-horizon features;
  Reflection as a conditional block after surprising Observations.
- Reasoning models eat the Thought field; keep Plan + Known + Action
  + Final.
- The shape is *authored prompt text*, not engineering mechanics —
  every field is a reviewable slot, a trace slot, and a regression-
  fixture slot.
- The reviewable artifact: meta-prompt template + scratchpad spec,
  reviewed with `agentic-ai-engineer` and `context-engineer`.
  Exercise-02 iterates the spec against real failure modes; chapter
  04 catalogues them.
