# exercise-03: Integration Handoff With Applied-AI and Context Engineer

**Estimated effort:** 2 hours

## Objective

Produce the handoff packet the Prompt Engineer sends to the
engineering peers — `applied-ai-engineer`, `llm-application-
developer`, and `context-engineer` — when a prompt is ready to
integrate into a feature. The packet is three artifacts: a handoff
memo, a co-authored token-budget worksheet, and section 8 of the
prompt design doc updated with the agreed envelope assumptions.

The exercise exists to make
[chapter 04](../04-collaborating-with-engineering-and-context.md)
concrete. The "I handed them the prompt and they'll figure out the
integration" habit is what produces the integration-surprise
failure mode chapter 01 named. The handoff packet is the
preventative.

## Prerequisites

- Finished chapter 04 of this module.
- Finished exercise-02 or equivalent — the restated-intent memo
  and feasibility read exist, so you have the PM-signed scope to
  hand the engineering peers.
- A draft prompt in the provider idiom of your choice (mod-104).
  If you have no prompt yet, use the exercise 01 output.

## Materials

- The draft prompt (system / developer / user / few-shot).
- The output contract from mod-108.
- Token counts for the above (any provider tokenizer — tiktoken,
  Anthropic's token counting API, Gemini's counter, or a close
  approximation).
- A target provider model and its context window (e.g.
  `claude-sonnet-4-6` at 200K, `gpt-5` at the current window,
  `gemini-2.5-pro` at the relevant window).

## Steps

### Part A — the handoff memo (30 minutes)

Write at `work/exercise-03/<feature>/handoff-memo.md`. Use the
worked memo in chapter 04 ("A worked handoff memo") as the shape.
Required content:

- **Opening.** One sentence naming the feature, the prompt module
  ID (even if fabricated — `prompts/<feature>/<role>@v1`), and
  the link to the prompt design doc.
- **Per-peer asks, grouped.** Separate paragraphs for applied-AI,
  app-developer, and context engineering. Each paragraph names
  the sections of the design doc that peer signs and the specific
  thing you need confirmed. No boilerplate — if a peer has
  nothing to review (e.g. no tool use, so the tool-catalogue line
  does not apply), say "N/A" explicitly rather than listing
  everything.
- **Open-question list.** Per peer, one or two questions you
  cannot resolve alone (e.g. "what is the latency SLA for this
  feature in the UI?", "is retrieval on or off at launch?",
  "which caching tier does the applied-AI layer use?").
- **Review target.** A named date by which you need sign-off, and
  a named next step (eval sweep, staging, canary).

The memo should fit on one page. If longer, you are over-asking
one peer or under-scoping the feature.

### Part B — the token-budget worksheet (45 minutes)

The worksheet is the document that forces you and the context
engineer onto the same numeric page. Write at
`work/exercise-03/<feature>/token-budget.md`.

Required sections:

1. **Target configuration.** Provider, model, context window
   (absolute), response reservation (how much you're reserving
   for the model's output), and the feature's latency / cost
   constraints from the applied-AI engineer.

2. **Budget split — current proposal.** A table with rows for:
   - System prompt (tokens — count the current draft).
   - Few-shot block (tokens — count current examples).
   - Authored user template (tokens — count as rendered).
   - Retrieval chunks (if any — the cap you propose, and the
     per-chunk size).
   - Tool catalogue (if any — count the serialised catalogue).
   - Prior-turn summary (if any — the cap).
   - Tool-result history (if any — the cap).
   - Response reservation.
   - **Headroom for the user turn** — the remainder.

   Each row has three columns: *your current ask*, *what the
   context engineer might push back with*, *agreed value after
   negotiation*. The third column is the deliverable; you will
   fill it in Part C after the negotiation.

3. **Variants considered.** At least two alternative budget
   splits — "minimal retrieval," "maximal retrieval," "cache-
   optimised prefix," whatever is relevant for the feature.
   One paragraph per variant on the trade-off.

4. **Caching posture.** Which prefix is cacheable? Reference
   provider docs — [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching),
   [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching) —
   and state the cacheable boundary of your authored prompt. The
   boundary matters because anything *before* it is cheap on
   repeat; anything *after* is paid every time.

5. **Open negotiation items.** Where you expect to concede, where
   you expect to push, where you expect the applied-AI engineer
   to constrain you (latency, cost).

### Part C — simulate the negotiation and finalise section 8
(30 minutes)

Role-play the context engineer and the applied-AI engineer (or
rope in real peers if you can). The negotiation has three usual
moves:

- Shrink the authored prefix.
- Cache the prefix.
- Narrow the tool catalogue or compress retrieval.

Walk the moves. Agree a split. Fill the "agreed value" column of
the worksheet.

Then write the final section 8 of the design doc at
`work/exercise-03/<feature>/design-doc-section-8.md`. Required
shape (matches chapter 02):

```markdown
## 8. Envelope and integration notes

### Token budget
[Agreed split per worksheet. Absolute numbers.]

### Provider parameters
[temperature, top_p, max_tokens, stop sequences, caching
configuration.]

### Tool catalogue
[If applicable: link to the catalogue reference and name any MCP-
sourced tools in use.]

### Fallback path
[What the application does on refusal, off-schema response, or
time-out. Named at the application level; co-authored with
applied-AI.]

### Signed by
- @appliedai-eng [date]
- @ctx-eng [date]
```

The section must be *co-signed* in your exercise — if you role-
played, two signatures; if you ran a real negotiation, the real
names.

### Part D — note the joint failure modes (15 minutes)

Append a short note to `work/exercise-03/<feature>/joint-failure-
notes.md` with the three joint failure modes from chapter 04
mapped to this specific feature:

- **Envelope change without prompt review.** Name the concrete
  change that would catch you: "if the retrieval cap raises from
  5 chunks to 10, the authored prompt text needs re-authoring
  because the prompt currently says 'the first retrieved chunk
  is the primary source'."
- **Prompt change without envelope review.** Name the concrete
  change: "if the prompt starts saying 'use the second most
  relevant chunk' the retrieval layer must preserve the ordering
  contract, which it currently does not."
- **Application code assumes behaviour the prompt does not
  promise.** Name the concrete assumption: "the UI assumes the
  model always emits a 'next_step' field; the prompt's
  degradation policy emits 'unknown' instead, and the UI must
  render the 'unknown' case gracefully."

Each mapping is a candidate regression fixture; mod-106's
pipeline is the next home for them.

## Acceptance criteria

- All four files exist and are populated.
- The handoff memo fits on one page and routes each peer to
  specific design-doc sections.
- The token-budget worksheet has absolute numbers in every row
  (not "TBD") and at least two alternative splits considered.
- Section 8 of the design doc is co-signed (role-played or real).
- The joint-failure notes identify concrete regressions specific
  to the feature, not abstract possibilities.

## Stretch goals

- **Real-peer handoff.** If you have an applied-AI engineer or
  context engineer colleague, send them the handoff memo and
  budget worksheet. Ask them to run the negotiation in 20
  minutes. The real-peer answers will differ from your role-play
  in instructive ways.
- **Cross-provider budget comparison.** If your feature is cross-
  provider (mod-104 authoring), build parallel token budgets per
  provider. The caching behaviour and context-window size
  differences will change the agreed split. The comparison is
  informative.
- **Streaming / first-token-latency negotiation.** If the feature
  has a UI latency target, add a sub-section to the worksheet on
  streaming — which parts of the response arrive first, how the
  UI consumes partials, and whether the authored output contract
  is streaming-friendly (structured output in a single JSON blob
  is *not* streaming-friendly; prose-then-structured is).
- **Cost model.** Add a per-call cost estimate (tokens × provider
  rate) and a per-feature cost estimate at a plausible QPS. This
  is the conversation the applied-AI engineer runs with the PM,
  but the Prompt Engineer owns the input.
- **Observability shape.** Pre-cursor to mod-111: specify the
  trace shape the handoff expects (what fields the applied-AI
  engineer's OTel instrumentation should record for this prompt).
  The handoff is cleaner if the observability shape is agreed at
  integration time, not after the first incident.
