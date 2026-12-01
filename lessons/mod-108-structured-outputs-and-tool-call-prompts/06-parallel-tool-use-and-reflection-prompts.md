# Parallel Tool Use and Reflection Prompts

## Motivation

Chapters 04 and 05 covered single-tool-call-per-turn behaviour. Most
real features eventually need more: the model fans out across multiple
tools in parallel, or runs several steps of planning-and-acting over
more than one turn, with each step depending on the last. Two
authoring patterns define this surface at this role's altitude:

- **Parallel tool use** — in one turn, the model emits multiple tool
  calls intended to run concurrently. OpenAI and Anthropic both
  support this as a first-class feature on current models; the
  authoring question is *when* the prompt invites fan-out vs. keeping
  calls sequential.
- **Reflection prompts** — the "what did I just do, what will I do
  next" pattern that runs between tool calls (or between turns of a
  multi-turn agent feature). The scaffold gives the model an explicit
  place to re-plan after each piece of new information arrives.

Both are prompt-authored. The envelope that *orchestrates* parallel
dispatch, collects results, and composes the next turn is
`context-engineer`'s / `applied-ai-engineer`'s work. The prompt that
tells the model when to fan out, when to pause and reflect, and what
to put in the reflection is this role's.

Depth on agent-system-prompt architecture goes to mod-109. This
chapter is the authoring surface a Prompt Engineer owns on the two
patterns, independent of the larger agent persona.

## Parallel tool use

Both [OpenAI](https://platform.openai.com/docs/guides/function-calling#configuring-parallel-function-calling)
and [Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/tool-use#parallel-tool-use)
document parallel tool use. Current models default to issuing parallel
calls when the model judges them independent. The authoring question
is twofold: when do you *want* parallel calls, and how do you *tell
the model* about it in the prompt?

### When fan-out helps

- **Independent reads across multiple sources.** "Summarise these
  three documents." The model can call `read_document` three times in
  parallel; wall-clock latency stays at the slowest single call rather
  than the sum of all three.
- **Independent lookups across users / records.** "Compare the
  billing state of accounts A, B, C." Three parallel `lookup_account`
  calls.
- **Multi-modal probes.** "Does this image contain any of these three
  logos?" Three parallel `classify_logo` calls on different hypotheses.

### When fan-out hurts

- **Write tools.** Parallel writes are a correctness hazard; order
  matters, and two concurrent writes to the same resource can race.
  Author sequential, with confirmation gates (chapter 04).
- **Sequential dependencies.** Call A's result is an input to call B.
  Issuing them in parallel wastes one call and makes error recovery
  harder.
- **Rate-limited tools.** Fanning out to the same endpoint can trip
  rate limits that a sequential approach wouldn't. The envelope can
  enforce; the prompt should also discourage.
- **High-cost or long-latency tools.** Fan-out multiplies cost
  linearly in the fan-out size. If the tools are expensive, the model
  should reason about whether all the calls are necessary first.

### Authoring moves

The authored prompt carries a short parallel-tool-use policy clause
when the feature's tools call for one.

```
## Parallel tool use

- Issue tool calls in parallel when they are independent reads across
  separate resources: multiple document reads, multiple account
  lookups, multiple non-overlapping searches.
- Issue tool calls sequentially when one call's result is needed for
  the next call's arguments, or when a call writes state. Writes are
  never issued in parallel; they are always confirmed and sequential.
- When in doubt, prefer sequential; the envelope's latency budget is
  not the first concern.
```

Two authoring disciplines around the clause:

- **Author to the capability of the target model.** Older models
  don't emit parallel calls; newer ones default to it. If your
  prompt artifact targets multiple models (mod-104 portability
  contract), test the parallel-vs-sequential behaviour per model and
  document the delta.
- **The envelope caps concurrency.** The `context-engineer` peer
  usually caps at a concrete number (e.g., "at most 5 tool calls
  dispatched per turn"); the prompt doesn't need to restate the cap
  but should know it exists.

### Example — parallel reads for a multi-document summary

A summariser whose job is to produce a brief covering several source
documents:

```
## Role
You produce a weekly brief for the product team by summarising
customer-support transcripts.

## Tools
- read_transcript(transcript_id): returns the full text of one
  transcript. Read-only; cheap.
- search_transcripts(query): returns up to 10 transcript_ids.

## Tool-use policy
- Use search_transcripts once to find the transcripts for the given
  period.
- Then call read_transcript in parallel for all transcript_ids in
  the search result.
- Summarise from the full set of reads. Do not partially summarise
  from search snippets alone.
```

The explicit "in parallel" phrasing is cheap and nudges newer models
to fan out cleanly; it is also a readable record for a human
reviewer of what the feature intends.

### Error recovery under parallel

When a parallel batch comes back with mixed results — three succeeded,
one failed — the authored prompt needs an explicit clause:

```
## Parallel error recovery

When you issue multiple tool calls in parallel and some of them fail:
- Summarise from the successful results and declare the partial
  coverage to the user ("Based on 3 of the 4 requested transcripts,
  …; the fourth (ID X) could not be retrieved.").
- Do NOT silently drop the failed call.
- Do NOT retry an unknown subset; the envelope has already retried
  according to its policy.
```

This is the chapter-04 error-recovery clause specialised for the
fan-out case.

## Reflection prompts

A reflection prompt is an authored scaffold that gives the model an
explicit place to state what just happened and what it plans to do
next, between actions. It is the oldest trick in agent prompting — the
ReAct paper ([Yao, Zhao, Yu et al. 2022, arXiv:2210.03629](https://arxiv.org/abs/2210.03629))
is the canonical formulation of "thought → action → observation" as
a loop — and it survives because it directly addresses the two
failure modes most common in multi-turn tool features:

- **The model forgets why it did what it just did.** After a long
  chain of tool calls, the reasoning that justified call N can slip
  out of attention by call N+3.
- **The model confabulates the next step.** Without an explicit
  "what will I do next, and why," the model picks the next action
  from local context in ways that look reasonable but diverge from
  the goal.

### The scaffold

The authored scaffold has three slots per iteration:

1. **What I just did.** A one- or two-sentence recap of the most
   recent tool call, its arguments, and its result (or its error).
2. **What I know now.** A short restatement of the current state of
   the task — what information has been gathered, what is still
   unknown, what has been ruled out.
3. **What I will do next.** The next planned action — tool call,
   final answer, clarifying question to the user, or stop — and the
   one-sentence reason.

The slots can be authored as JSON (structured output; chapter 02), as
XML tags, or as plain prose with headings. On Anthropic, XML tags are
idiomatic:

```
<reflection>
  <just_did>Called lookup_account(cust_abc123def456); got a free-tier
  account with 2 open tickets.</just_did>
  <know_now>User is on free tier; existing open tickets suggest they
  may be a repeat support contact. Still unknown: whether the
  current issue is related to the open tickets.</know_now>
  <will_do>Call search_tickets(cust_abc123def456) to check for
  related existing tickets before responding to the user.</will_do>
</reflection>
```

On OpenAI with Structured Outputs:

```python
class Reflection(BaseModel):
    just_did: str = Field(description="One or two sentences on the "
                                      "most recent tool call and "
                                      "its result or error.")
    know_now: str = Field(description="Current state of the task: "
                                      "known, unknown, ruled out.")
    will_do: str = Field(description="Next planned action and the "
                                     "one-sentence reason.")
```

Where the reflection fires varies by feature:

- **Between every tool call** — maximum fidelity, maximum latency and
  token cost. Use for high-stakes features or during development.
- **Before any write.** The reflection runs immediately before a
  side-effecting call; the model states what it is about to do and
  why. Composes cleanly with the chapter 04 confirmation gate.
- **On error.** The reflection runs when a tool call fails; the
  model states what happened and what the recovery plan is.
- **At the end of a turn.** A single reflection summarising the turn
  — what was done, what was promised, what remains. Useful for
  resumability on longer tasks.

### When reflection helps

- **Multi-turn features with more than two tool calls per turn.** The
  state gets complex enough that the explicit scaffold outperforms
  implicit tracking.
- **Features where correctness is more important than latency.**
  High-stakes write actions, audit-shaped flows, legal / financial
  contexts.
- **Debugging / development.** Even a feature that ships without a
  reflection scaffold often benefits from one during development —
  the reflection prose is where you catch the model's plan diverging
  before the diverged action fires.
- **Features whose outputs enter a policy exhibit.** The reflection
  is itself an audit trail; chapter 07's policy-exhibit framing
  covers this.

### When reflection hurts

- **One-shot features.** A single tool call in a single turn does not
  need a reflection; the scaffold is overhead.
- **Latency-sensitive features.** A reflection step adds model tokens
  and often an extra round trip. Interactive chat features may
  prefer a terser scaffold or no scaffold.
- **Reasoning models that think internally.** OpenAI's o-series and
  GPT-5-class models and Claude's extended-thinking mode do a form of
  reflection inside the model (mod-104 chapter 03's reasoning-model
  idioms). Adding an external reflection scaffold on top can be
  redundant or counter-productive; measure with mod-106 before
  assuming it helps.

The decision is empirical. Author both variants, run them through
mod-106 chapter 03's pairwise side-by-side on representative inputs,
and pick the one that wins on your success criteria. Do not ship a
reflection scaffold by default on a reasoning model without having
measured.

### The authoring surface

Four things the Prompt Engineer owns around reflection:

1. **The scaffold shape.** Three slots is a common choice; some
   features benefit from a fourth ("what I would do differently") or
   from a longer "what I know now" with sub-structure.
2. **The trigger policy.** Which events fire a reflection — every
   call, writes only, errors only, end-of-turn only.
3. **The content expectations per slot.** A one-sentence note in the
   `description` field (if Structured Outputs) or in the prompt
   (if XML / prose) that tells the model what belongs in each slot.
   "Be concrete; name the tool and the key argument." "Don't
   re-plan from scratch; update the plan incrementally."
4. **Who reads the reflection.** If it is model-internal only, the
   envelope strips it from the user-facing output. If it is part of
   the audit trail, the envelope preserves it. The prompt author
   needs to know which — the "mention this in user-facing output"
   clause depends on it. Default is model-internal; make it explicit.

### Example — reflection fires before every write

A more complete prompt for a support agent that fans out reads in
parallel and reflects before the single write:

```
## Operating loop

For each user turn:
1. Read the user's request and the system-supplied customer_id.
2. Gather the information you need. You may issue multiple read tool
   calls in parallel when they are independent.
3. Before any tool call that writes state (e.g., issue_refund,
   send_email), produce a <reflection> block with these slots:
   - <just_did>: the read tool calls you just made and what they
     returned.
   - <know_now>: your current understanding of the user's situation
     and the specific action you believe is called for.
   - <will_do>: the exact tool call you are about to make, the
     arguments, and the one-sentence reason.
4. After the reflection, propose the action to the user in prose and
   ask for explicit confirmation (one of the authored phrases).
5. On the user's confirmation, issue the write tool call.
6. Summarise the outcome to the user.

The <reflection> block is for audit purposes and is stored by the
system. It is NOT shown to the user; do not refer to it in the
user-visible response.
```

Three authoring pieces compose here: the parallel-reads clause (step
2), the reflection scaffold (step 3), the confirmation gate (step 4).
Each pulls its weight; dropping any one introduces a known failure
mode.

## The what-did-you-just-do, what-will-you-do-next pattern in practice

Pulling the chapter together — the scaffold as a ready-to-adapt prompt
fragment:

```
After each action you take (tool call, user clarifying question, or
plan revision), produce exactly this JSON block before your next
action. It is read by the envelope for audit and is not shown to the
user.

{
  "just_did": "<one sentence; name the action and its result or error>",
  "know_now": "<one or two sentences; what you know, what you don't,
               what you have ruled out>",
  "will_do": "<one sentence; the next action and the reason>"
}

Discipline:
- just_did: factual recap only. Do not restate reasoning that
  predated the action.
- know_now: concrete. "I have confirmed X" beats "I think X might
  be the case."
- will_do: one thing, one reason. If the next action is to stop or
  ask the user, say so.
```

Deployable against a Pydantic model on OpenAI, an XML envelope on
Anthropic, or a `response_schema` on Gemini; the content is portable.

## Common failure modes

- **Fan-out on writes.** The model issues two writes in parallel and
  one of them is a duplicate. Authored prompt should forbid parallel
  writes; envelope should refuse to dispatch them even if the model
  tries.
- **Fan-out without an error-recovery clause.** Parallel reads mix
  success and failure; the model summarises only successes and
  silently drops the rest. Author the "declare partial coverage"
  clause.
- **Reflection scaffold that leaks into user output.** The model
  interprets the reflection as part of its visible response. Spell
  out "not shown to the user" and separate the surfaces with XML
  tags or a dedicated structured-output field.
- **Reflection that is prose for prose's sake.** A two-paragraph
  "I think I should probably maybe …" reflection consumes tokens
  without adding reliability. Enforce terse slots in the description
  prose.
- **Reflection on every call when every-call is overkill.** Latency
  balloons; model costs balloon. Author the trigger policy
  (writes-only, errors-only, end-of-turn) explicitly.
- **Reflection on a reasoning model, unmeasured.** The model's
  internal reasoning already does some reflection. External scaffold
  can degrade. Measure before shipping.
- **Loose scaffold with no schema.** Prose reflections drift over
  time; two features end up with different shapes. Pick a shape and
  pin it — with Structured Outputs where available.
- **Reflection stored but never read.** If the envelope collects
  reflections and nobody reviews them, the audit value is zero and
  the token cost is real. Pair with mod-111 (observability) — a
  review cadence makes the overhead pay.

## A reviewable artifact

The deliverable from this chapter, which exercise-05 operationalises,
is a **multi-turn authoring pack** for one feature:

- Parallel-tool-use policy clause (prose + regression fixtures).
- Reflection scaffold (schema + trigger policy + per-slot content
  description).
- Error-recovery clause specialised for fan-out (declare partial
  coverage, never-silent-drop).
- The eval harness check (mod-106 chapter 05) that measures parallel-
  call count distribution, reflection-slot-fill rate, and per-slot
  content quality.

Reviewed jointly with `context-engineer` (envelope caps on concurrency,
reflection storage), `applied-ai-engineer` (retry policy, latency
budget), and `ai-eval-engineer` (the eval hooks). mod-109 is the next
module out — it takes the authoring pack into agent persona territory.

## Summary

- Parallel tool use: author the when (independent reads), author the
  when-not (writes, sequential dependencies, rate-limited tools),
  author the error-recovery for mixed outcomes.
- Reflection prompts: three-slot scaffold (just_did, know_now,
  will_do) runs at authored triggers (every call / writes-only /
  errors-only / end-of-turn).
- The authoring surface is the scaffold shape, the trigger policy,
  the content expectations per slot, and the read-visibility clause.
- Reflection on reasoning models is empirical; measure before
  shipping.
- Common failure modes: writes in parallel, no partial-coverage
  clause, reflection leaking into user output, prose for prose's
  sake, unmeasured scaffold on a reasoning model.
- Deliverable: a multi-turn authoring pack per feature, reviewed with
  `context-engineer`, `applied-ai-engineer`, and `ai-eval-engineer`.
  Exercise-05 walks it.
