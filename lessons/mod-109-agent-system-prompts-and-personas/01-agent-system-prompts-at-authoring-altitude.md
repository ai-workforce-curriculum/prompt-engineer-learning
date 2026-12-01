# Agent System Prompts at Authoring Altitude

## Motivation

Up through mod-108 the authoring surface was essentially *one turn at a
time*. The feature received a user input, the model emitted an answer
(prose, structured output, or a tool call), and the application closed
the loop. Even when tools were in play, the prompt engineer's artifact
was the clauses that governed *this* call: the tool description, the
error-recovery clause, the confirmation gate.

An agent breaks that frame. "Agent" in this module means a feature
where the model:

- runs more than one turn under the same system prompt,
- calls more than one tool across a session (or no tools, but keeps a
  long persona),
- carries state — explicit (scratchpad, memory) or implicit (chat
  history) — across turns,
- makes bounded autonomous decisions on the user's behalf.

Everything the authoring discipline learned in mod-101 through mod-108
still applies. But the artifact set grows. The system prompt now has
to survive hundreds of turns; a **meta-prompt** steers the agent
between turns; a **scratchpad** shape tells the agent how to write
down its reasoning; a **persona** has to be coherent across voice,
refusal, and escalation; a **long-horizon step prompt** compacts past
work for the next step; and the whole thing has to hold under
**adversarial tool output** that the agent itself fetched.

This module is the product-side authoring discipline for that
artifact set. It is *not* a course on agent architecture — that is
`agentic-ai-engineer`. It is *not* a course on frontier-agent safety —
that is `agentic-safety-engineer`. It is the prompt text the agent
runs on, authored to the same product-artifact rigour the earlier
modules established.

## What makes an agent prompt different from a chat prompt

A prompt in mod-102–108 is read once per user turn, by one model, for
one output. An agent prompt is read:

- **On every step of a potentially long loop.** The same system prompt
  runs through turn 1, turn 2, ..., turn N. Clauses that read fine on
  turn 1 can degrade the model at turn 40 ("you MUST always summarise"
  lands differently when the conversation is already a summary of a
  summary).
- **In the presence of a reasoning scratchpad.** The model is writing
  into the conversation. The scratchpad shape is *authored* (chapter 03)
  and it is part of the prompt even though the model emits it, because
  the shape is specified in the prompt the model reads.
- **Under tool output that may be attacker-controlled.** Every tool
  call brings external text back into the context. The authored prompt
  has to declare how that text is treated — "reference" versus
  "instruction" — and the model has to behave that way under pressure
  (chapter 07).
- **With state carried between phases.** Long-horizon features (research,
  coding, workflow automation) run for minutes to hours. The
  authored prompt has to specify what the agent writes down at each
  phase boundary so the next phase can keep going (chapter 06).
- **Under a persona the user remembers.** A chat feature with a persona
  needs the voice, refusal style, apology shape, and escalation
  handoff language to line up across every turn and across every
  content-policy edge case (chapter 05).

Four authoring consequences:

1. **The system prompt is compressed, not comprehensive.** Clauses that
   fire once per session — a legal disclosure, a brand voice reminder —
   compete for the same context budget as the tool-use policy and the
   persona rules. An agent prompt is a terse specification that assumes
   the model will consult it on every turn.
2. **Precedence is *declared* and *structured*.** mod-107 chapter 04
   introduced instruction hierarchy for chat prompts; this module
   (chapter 07) extends it: tool outputs are the common injection
   vector in agent features, and the prompt authors must defend them
   on every turn, not once at the start of a session.
3. **Failure modes appear as *loop pathologies*, not as individual-turn
   bugs.** The agent "loops forever" or "declares completion too
   early" or "replans on the same error three times." The fix is
   usually in the scratchpad shape (chapter 04), not in a single
   authored sentence.
4. **The ownership boundary is wider.** The same artifact is co-owned
   with `agentic-ai-engineer` (the planner shape and loop-termination
   policy), `context-engineer` (cross-step continuity and the subagent
   handoff envelope), and `agentic-safety-engineer` (frontier-agent
   safety and tripwires). Chapters 06 and 08 walk the boundary case
   by case.

## The five authoring surfaces this module names

Every agent feature has, at minimum, five pieces of authored prompt
content. One chapter per surface, with chapter 02 covering the first.

1. **The agent system prompt.** The role framing, allowed /
   disallowed behaviours, tone, decision-authority, escalation,
   refusal handling, and safety clauses that govern the agent across
   every turn. Chapter 02.
2. **The meta-prompt.** The prompt text injected between turns that
   reminds the agent of the open plan, the next step, the budget, the
   invariants the system prompt alone cannot keep salient at turn 40.
   Chapter 03.
3. **The ReAct-style scratchpad shape.** The structured format the
   model writes into — `thought`, `action`, `observation` at the
   minimum, often extended with `plan`, `reflection`, `known`,
   `next`. Chapter 03 defines; chapter 04 iterates.
4. **The persona spec.** Voice, register, refusal style, apology
   shape, escalation handoff language. Signed off by content, design,
   and legal peers. Chapter 05.
5. **The long-horizon step prompt.** The compaction clause, failed-
   step annotation, and replanning cues that make the agent survive
   phase transitions without losing state. Chapter 06.

Each of these is a reviewable artifact in its own right. Project-102
assembles them into a coherent stack for one multi-turn feature.

## The three primary sources

Every chapter in the module cites one or more of:

- **Anthropic's system-prompt and agent documentation.**
  [System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
  frames where authored policy lives and how long it should be.
  Anthropic's agent essays —
  ["Building effective agents"](https://www.anthropic.com/research/building-effective-agents)
  and
  ["How we built our multi-agent research system"](https://www.anthropic.com/engineering/built-multi-agent-research-system)
  — are the public writeups the authoring moves in this module descend
  from. Claude Code's publicly-visible system prompt is a worked
  example of the compressed-but-comprehensive shape.
- **The OpenAI Model Spec.** The
  [Model Spec](https://model-spec.openai.com/) is the published,
  versioned specification for how OpenAI's models resolve conflicts
  across instruction channels — system, developer, user, tool. Every
  agent that runs on an OpenAI model inherits the spec's defaults; the
  authored prompt is *delta against* those defaults, not a restatement.
- **Claude's Constitution and Constitutional AI.**
  [Claude's Constitution](https://www.anthropic.com/news/claudes-constitution)
  and the
  [Constitutional AI paper (Bai et al., 2022)](https://arxiv.org/abs/2212.08073)
  are Anthropic's principles-first framing. The authoring takeaway
  mirrors the Model Spec's: the model has a trained prior; the
  authored prompt should align with it, not fight it.

Supplementary primary sources used once each:

- **Yao et al., "ReAct: Synergizing Reasoning and Acting in Language
  Models"** (arXiv:2210.03629) — the canonical
  thought-action-observation loop that every scratchpad shape in this
  module descends from.
- **Shinn et al., "Reflexion"** (arXiv:2303.11366) — the systematic
  treatment of agent self-reflection; relevant for chapter 04's
  replanning-loop failure mode.
- **Wallace et al., "The Instruction Hierarchy"** (arXiv:2404.13208) —
  the OpenAI paper that introduced the trained hierarchy explicitly;
  chapter 07 depends on it.

Secondary readings are grouped per chapter in `resources.md`.

## The role boundary, named three ways

The scope note in the README names three peer roles. They show up in
every chapter; a reviewable summary here so the rest of the module can
cite it.

### `agentic-ai-engineer` (peer, level 30, AI Engineering)

Owns the *agent architecture*:

- The planner shape (single-agent ReAct loop, planner-executor split,
  orchestrator-subagent tree, graph-based workflow).
- The step policy (how a step is defined, what counts as a "step",
  what the step budget is, what the step-level retry policy is).
- The loop-termination predicate (goal predicate, budget exhaustion,
  explicit "I am done" signal, timeout, failure-mode escape).
- Multi-agent orchestration (how an orchestrator dispatches subagents,
  how results are aggregated, how disagreements are resolved).

The Prompt Engineer *writes the prompt text that runs at each slot in
that architecture*. The architecture itself is the peer's artifact.
Co-review is the norm: the architecture decision implies prompt-text
work, and vice versa.

### `context-engineer` (peer-up altitude, level 30, AI Engineering)

Owns the *envelope*:

- Cross-step context continuity — what memory survives a step
  transition, what is dropped, what is compacted into a summary at
  the envelope level (as distinct from the compaction *cue* in the
  authored prompt).
- The subagent handoff envelope — what shape the parent passes to a
  subagent and vice versa; the formal interface.
- Tool definitions as code, tool selection / pruning per turn, tool-
  result formatting, MCP server / client plumbing. Same boundary as
  mod-108.

The Prompt Engineer *authors the prose a compaction step emits, the
subagent-task-description content, and the tool-use policy clauses*.
The envelope mechanics are the peer's artifact.

### `agentic-safety-engineer` (defer up, level 40, AI Governance)

Owns the *frontier and high-stakes* slice:

- Frontier-agent system-prompt safety at labs and labs-adjacent
  companies — agents with higher capability tiers where the safety
  review is a release-gate, not a feature-level chore.
- Dangerous-capability evaluation prompts — the authoring surface for
  evals that probe CBRN, cyber, autonomy, and persuasion capabilities.
- Agent tripwires — the detection clauses that fire when the agent
  trips into a restricted region of its capability space, and the
  behavioural guardrail that fires with them.

Everything under this boundary is this role's; everything above it
defers up. Chapter 08 names the handoff shape and the signals that
indicate a feature has crossed the boundary.

## What a reliable agent prompt looks like, at a glance

A reliable agent-prompt bundle has eight moving parts. Chapter 02
through chapter 07 cover them one surface at a time; the list here is
so the module coheres.

1. **Role framing with hard scope.** "You are X; you are not Y; your
   audience is Z." Chapter 02.
2. **An enumerated allowed / disallowed list.** Not a prose
   description — a list a reviewer can grep. Chapter 02.
3. **Tone and voice, with examples.** One paragraph of "how we sound"
   plus two or three example-pairs of "say this, not that." Chapter 02
   and chapter 05.
4. **A decision-authority clause.** What the agent can decide alone,
   what it must confirm, what it must escalate. Chapter 02.
5. **A declared instruction hierarchy.** System > developer > user >
   tool-result, with named handling for retrieval and tool outputs.
   Chapter 07.
6. **A declared scratchpad shape.** The fields the model writes into
   each step, the formatting conventions, and the compaction cue
   between phases. Chapters 03, 04, 06.
7. **A refusal and escalation set.** Named refusal shapes (scope,
   injection, content-policy, capability) and a named escalation
   path. Chapters 02 and 05.
8. **A regression fixture set.** Named per-clause; built from every
   production incident. mod-106 chapter 06 and mod-111 chapter 04.

Any agent feature that ships without one of the eight on a surface it
needs has a known failure mode. Project-102's 30+-scenario eval
attributes every win and loss to one of the eight.

## When this authoring effort is worth it

An agent prompt is more expensive to author, review, version, and
maintain than a chat prompt. Reach for the agent authoring discipline
when:

- **The feature runs more than one turn under one system prompt.** A
  single-turn structured-output prompt does not need a meta-prompt or
  a scratchpad.
- **The agent calls tools that write state.** Tool-call authoring from
  mod-108 is the starting point; this module adds the long-horizon
  invariants (chapter 06) and the tool-output-as-attacker clause
  (chapter 07).
- **The feature carries a persona across sessions.** A one-shot
  classifier does not need persona authoring; a voice assistant or a
  support agent does (chapter 05).
- **The feature runs long enough that the model will forget part of
  the plan.** Research, coding, multi-step workflow automation —
  compaction cues (chapter 06) are the authoring load-bearing
  surface.
- **The feature's tool output is attacker-reachable.** Browsing,
  email reading, document ingestion, MCP-connected tools — chapter 07
  is non-optional.

When none of the above apply, mod-108's single-turn authoring is the
correct altitude. "Agent" in product discourse is often an aspirational
label for a feature that is one tool call plus a system prompt —
that's a chat feature with a persona, not an agent for this module's
purposes.

## What this module is *not*

Explicit boundary so later chapters can refer back:

- **Agent architecture at depth.** Defers to `agentic-ai-engineer`.
  This module names the architectural choice in each chapter (planner,
  executor, reflection, orchestrator) but does not pick between them —
  the architecture decision is peer-owned; the authored prompt text
  per architecture slot is this role's.
- **Cross-step memory, retrieval, and the subagent-handoff
  envelope.** Defers to `context-engineer`. This module authors the
  prose a compaction step emits and the subagent-task description the
  orchestrator hands down; the envelope mechanics are peer-owned.
- **Frontier-agent safety authoring.** Defers to
  `agentic-safety-engineer`. This module authors feature-level
  safety clauses, product-safety refusals, escalation paths; the
  frontier-tier capability-eval prompts and agent tripwires are the
  level-40 peer's artifact. Chapter 08.
- **Eval infrastructure for agents.** Defers to `ai-eval-engineer`
  and mod-106. This module names the hooks the authored prompt
  exposes to eval (per-step success, scratchpad-shape adherence,
  compaction quality); the harness is the eval peer's.
- **Incident response for agents.** Defers to mod-111 and the oncall
  / risk peers. This module ships regression fixtures that gate
  prompt changes; the operational incident flow is downstream.

## Summary

- Agents extend the authoring surface from one turn to many:
  system prompt, meta-prompt, scratchpad, persona, long-horizon step
  prompt. One chapter per surface.
- Primary sources: Anthropic system-prompt and agent docs, OpenAI
  Model Spec, Claude's Constitution. Supplementary: ReAct (Yao et
  al.), Reflexion (Shinn et al.), Instruction Hierarchy (Wallace et
  al.).
- The role boundary is three-way: `agentic-ai-engineer` owns agent
  architecture; `context-engineer` owns the envelope and cross-step
  continuity; `agentic-safety-engineer` owns frontier-agent safety.
  This role owns the prompt text at every slot.
- A reliable agent prompt bundle has eight moving parts: role
  framing, allowed/disallowed list, tone/voice, decision-authority,
  declared hierarchy, scratchpad shape, refusal/escalation set,
  regression fixture set. Project-102 integrates them.
- Reach for the agent authoring discipline when the feature runs
  multi-turn, writes state, carries a persona, needs compaction, or
  touches attacker-reachable tool output. Otherwise mod-108 is the
  right altitude.
