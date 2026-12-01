# mod-109-agent-system-prompts-and-personas: Agent System Prompts and Personas

**Estimated effort:** 14 hours

The ninth module of the track. mod-108 handled structured outputs and
single-turn tool-call prompts; mod-109 extends the authoring surface
into *agents* — features where the model runs more than one turn, calls
more than one tool, carries a persona across the session, and makes
bounded autonomous decisions on the user's behalf. The authoring
surface grows: there is now a system prompt that has to survive
hundreds of turns, a meta-prompt that steers the agent between turns, a
scratchpad shape the model writes into, a persona a content / design /
legal cohort has to sign off on, and a long-horizon step prompt that
compacts past work for the next step.

The ownership map is more crowded than any prior module. This role
owns the *prompt text* for every one of the surfaces above. The
`agentic-ai-engineer` peer (level 30, AI Engineering) owns the
planner shape, step policy, loop termination, and multi-agent
orchestration. The `context-engineer` peer (level 30, AI Engineering)
owns cross-step context continuity, the subagent handoff envelope,
and the mechanics of tool definitions and MCP plumbing. The
`agentic-safety-engineer` peer (level 40, AI Governance) owns
frontier-agent safety: dangerous-capability evaluation prompts, agent
tripwires, and the authoring surface where the stakes make the Prompt
Engineer defer up.

Three primary sources frame the authoring discipline:

- **Anthropic's system-prompt and agent documentation.**
  [System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts),
  [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
  as a worked system-prompt case,
  [Anthropic's "Building effective agents"](https://www.anthropic.com/research/building-effective-agents)
  and ["How we built our multi-agent research system"](https://www.anthropic.com/engineering/built-multi-agent-research-system)
  essays.
- **[OpenAI Model Spec](https://model-spec.openai.com/)** — the published
  precedence and behaviour spec for OpenAI's models; applies to every
  agent that runs on an OpenAI model and to the authoring shape of
  agents that need an analogous spec.
- **[Claude's Constitution](https://www.anthropic.com/news/claudes-constitution)**
  and the [Constitutional AI paper (Bai et al., 2022)](https://arxiv.org/abs/2212.08073)
  — Anthropic's principles-first framing for how the model is trained
  to resolve conflicts.

## Learning objectives

- Author agent system prompts — role framing, allowed / disallowed
  behaviours, tone and voice, decision-authority clauses, escalation
  clauses, refusal handling, safety clauses — grounded in Anthropic's
  system-prompt docs, the OpenAI Model Spec, and Claude's public
  Constitution.
- Author the **meta-prompt** (the prompt that steers the agent across
  turns) and the **ReAct-style reasoning scratchpad** shape the agent
  writes into; iterate the scratchpad against observed failure modes.
- Author **personas** for conversational agents — voice, register,
  refusal style, apology style, escalation handoff language — in
  collaboration with content, design, and legal peers (mod-110).
- Author **long-horizon agent prompts** — step-summary compaction
  between phases, failed-step annotation, replanning cues — knowing
  the slice this role owns (the prompt text at each step) vs. the
  slice `agentic-ai-engineer` owns (planner shape, step policy, loop
  termination, multi-agent orchestration) vs. the slice
  `context-engineer` owns (cross-step context continuity, subagent
  handoff envelope).
- Internalise **instruction-hierarchy for agents** specifically — how
  system > developer > user > tool-result precedence affects agent
  behaviour under adversarial tool output.
- Draw the ownership line vs. `agentic-safety-engineer` (level 40,
  AI Governance) — frontier-agent system-prompt safety, dangerous-
  capability evaluation prompts, agent tripwires defer up.

## Chapters

1. [Agent System Prompts at Authoring Altitude](01-agent-system-prompts-at-authoring-altitude.md)
   — what makes an agent prompt different from a chat prompt, the five
   authoring surfaces this module names, the three primary sources,
   and the role boundary with `agentic-ai-engineer`,
   `context-engineer`, and `agentic-safety-engineer`.
2. [The Explicit Clauses of an Agent System Prompt](02-explicit-clauses-of-an-agent-system-prompt.md)
   — the seven authored clauses: role framing, allowed behaviours,
   disallowed behaviours, tone and voice, decision-authority,
   escalation, refusal handling, safety. One section per clause with a
   worked example and the common failure mode.
3. [The Meta-Prompt and the ReAct Scratchpad](03-meta-prompt-and-react-scratchpad.md)
   — the meta-prompt (the prompt text that steers the agent *between*
   turns), the ReAct-style scratchpad (the shape the agent writes into
   during a turn), the three-slot and five-slot variants, provider
   conventions and reasoning-model implications.
4. [Iterating the Scratchpad Against Failure Modes](04-iterating-the-scratchpad-against-failure-modes.md)
   — the seven recurring failure modes (over-planning, under-planning,
   observation blindness, false completion, replanning loop, state
   amnesia, scratchpad leak), diagnosis from traces, and the authored
   fix that lands on the scratchpad shape.
5. [Persona Authoring for Conversational Agents](05-persona-authoring-for-conversational-agents.md)
   — voice, register, refusal style, apology style, escalation
   handoff language; how content, design, and legal peers plug into
   the authoring cycle; the one-page persona spec and the review
   cadence.
6. [Long-Horizon Step Prompts and Compaction](06-long-horizon-step-prompts-and-compaction.md)
   — step-summary compaction between phases, failed-step annotation,
   replanning cues, and the ownership split for each: Prompt Engineer
   owns the authored prompt text at each step;
   `agentic-ai-engineer` owns the planner shape, step policy, loop
   termination, multi-agent orchestration; `context-engineer` owns
   cross-step context continuity and subagent handoff envelope.
7. [Instruction Hierarchy Under Adversarial Tool Output](07-instruction-hierarchy-under-adversarial-tool-output.md)
   — system > developer > user > tool-result precedence applied to
   agents: what the authored prompt has to declare, how to structure
   tool-result composition so the model's trained hierarchy holds, and
   the attacks the authored prompt has to anticipate when the tool
   output is attacker-controlled.
8. [The Ownership Boundary With `agentic-safety-engineer`](08-ownership-boundary-with-agentic-safety-engineer.md)
   — what stays here (feature-level agent authoring, product-safety
   clauses, escalation prompts), what defers up (frontier-agent
   system-prompt safety, dangerous-capability eval prompts, agent
   tripwires), and the handoff shape between the two roles.

## Exercises

- [exercise-01](exercises/exercise-01-agent-system-prompt-authoring-with-explicit-clauses.md)
  — agent system prompt authoring with explicit clauses (3h).
- [exercise-02](exercises/exercise-02-scratchpad-shape-iteration-against-failure-modes.md)
  — scratchpad shape iteration against failure modes (2h).
- [exercise-03](exercises/exercise-03-persona-authoring-with-content-and-design.md)
  — persona authoring with content and design (2h).
- [exercise-04](exercises/exercise-04-long-horizon-step-prompt-with-compaction-cues.md)
  — long-horizon step prompt with compaction cues (2h).
- [exercise-05](exercises/exercise-05-instruction-hierarchy-for-adversarial-tool-output.md)
  — instruction hierarchy for adversarial tool output (2h).
- [exercise-06](exercises/exercise-06-ownership-line-with-agentic-ai-engineer.md)
  — ownership line with `agentic-ai-engineer` (1h).

## Structure

- `01-…md` … `08-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs.
- `quizzes/`: knowledge checks.
- `resources.md`: external references.
