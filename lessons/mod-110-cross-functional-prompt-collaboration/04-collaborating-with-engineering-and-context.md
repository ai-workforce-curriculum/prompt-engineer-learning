# Collaborating With Applied-AI, LLM Application Developer, and Context Engineer

## Motivation

A prompt is a string until an engineer puts it in front of a user.
Three engineering peers cover the path from the Prompt Engineer's
registry entry to the feature shipping in production:

- **[`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)**
  (peer, level 30, AI Engineering) — owns the feature build. The
  dispatcher that routes a user action to the prompt, the retry and
  fallback policy, the error-handling surface, the UI integration.
- **[`llm-application-developer`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)**
  (level 20, AI Engineering) — owns the day-to-day LLM application
  code. Framework glue, state handling, streaming, SDK upgrades.
  Operates inside the architecture the applied-AI engineer sets.
- **[`context-engineer`](https://github.com/ai-engineering-curriculum/context-engineer-learning)**
  (peer-up altitude, level 30, AI Engineering) — owns everything
  else in the envelope the prompt sits in: tool definitions as code,
  retrieval, memory, cache layout, context compression, context
  observability.

The Prompt Engineer owns the *prompt text itself*. The three peers
above own everything the text does not cover. The seam is small, but
every regression that matters at ship time crosses it.

This chapter is the pattern for walking that seam without surprise.

## The ownership line — a worked diagram

Take one request through a feature and label every layer by its
owner:

```
  user action
      │
      ▼
  [ UI layer ]                       ← applied-ai / app-developer
      │
      ▼
  [ dispatcher ]                     ← applied-ai
      │           │
      │           ▼
      │   [ retrieval pipeline ]     ← context-engineer / rag-engineer
      │           │
      ▼           ▼
  [ context envelope ]               ← context-engineer
      │   • tool catalogue
      │   • retrieved chunks
      │   • prior-turn summary
      │   • cache layout
      ▼
  [ prompt text ]                    ← PROMPT ENGINEER  ◀── you
      │   • system prompt
      │   • few-shot block
      │   • output contract
      │   • refusal clauses
      ▼
  [ provider API call ]              ← applied-ai / app-developer
      │
      ▼
  [ output guard + schema validate ] ← applied-ai (+ ai-risk-engineer co-review)
      │
      ▼
  [ fallback / retry / degrade ]     ← applied-ai
      │
      ▼
  [ UI render ]                      ← applied-ai / app-developer /
                                        content-design partner
```

The Prompt Engineer owns the *text* the provider receives. The
envelope *around* the text — tool definitions, retrieval, memory,
cache, compaction mechanics — belongs to `context-engineer`. The
*code* that calls the provider, retries, validates, and renders
belongs to `applied-ai-engineer` / `llm-application-developer`.

Section 8 of the prompt design doc ("Envelope and integration notes")
is where these ownerships meet on paper.

## The handoff the applied-AI engineer needs from you

The applied-AI engineer is the person who takes the registered
prompt and writes the SDK call around it. For that, they need five
things from the design doc:

- **The prompt module ID** (section 1). A stable identifier that
  resolves to a versioned prompt in the registry. Not a string
  literal in their code; a `prompts/support-handoff/summariser@v3`
  reference.
- **The input-variability map** (section 3). Every slot the prompt
  expects filled, its shape, its validation, and its missing-value
  semantics. The applied-AI engineer writes the input composition
  layer against this map.
- **The output contract** (section 5). The schema or format the
  prompt promises to emit, *and* the degradation behaviour when the
  model cannot satisfy the schema. The applied-AI engineer writes
  the output parser and fallback against this.
- **The provider parameters** (section 8). Temperature, top-p,
  max_tokens, stop sequences, caching configuration. The prompt was
  authored against these; the applied-AI engineer's call must use
  them.
- **The eval-gate reference** (section 6). The applied-AI engineer
  does not run the eval, but their CI pipeline must honour it —
  changes to the prompt flag the eval; changes that fail the gate
  do not ship.

The usable test: can the applied-AI engineer implement the feature
*without opening the prompt text*? If yes, the design doc is
sufficient. If no, section 5 or section 8 is under-specified.

## The handoff the applied-AI engineer sends back to you

Three things the applied-AI engineer surfaces that change the prompt
artifact:

- **A latency budget.** The prompt was authored assuming the model
  can take as long as it needs. The feature has a latency SLA (the
  UI needs first-token in 400ms, or the full response in 2s). The
  applied-AI engineer surfaces the SLA; the Prompt Engineer
  negotiates: streaming, a faster model, a shorter prompt, a
  smaller output schema. The provider-docs reference for streaming
  — [Anthropic streaming](https://docs.anthropic.com/en/api/messages-streaming),
  [OpenAI streaming](https://platform.openai.com/docs/api-reference/chat-streaming),
  [Gemini streaming](https://ai.google.dev/gemini-api/docs/text-generation#stream-responses).
- **A cost ceiling.** The prompt may be cheap per call at authoring
  altitude and catastrophic at feature volume. The applied-AI
  engineer brings the per-call token count × feature QPS
  calculation and asks the Prompt Engineer to shrink or shift. The
  prompt-caching references —
  [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching),
  [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching) —
  often absorb the pressure if the authored prompt has a cacheable
  prefix.
- **A production-trace-shaped failure.** The feature is in canary and
  mod-111's trace pipeline shows a failure mode the eval set did not
  catch. The applied-AI engineer attaches a replayable trace; the
  Prompt Engineer treats it as a regression fixture and iterates.
  This is the normal running cadence, not a crisis.

## The handoff the LLM application developer needs from you

The `llm-application-developer` is typically junior to the applied-AI
engineer and does more of the day-to-day framework and glue work.
For them, two anchors matter most:

- **A worked example of the prompt call in each provider surface.**
  Section 4 of the design doc has the prompt text in the provider's
  idiom. The paired example call — with the registry fetch, the
  input composition, the provider params, and the response parse —
  belongs in the shared prompt library. mod-104 taught the authoring
  idiom; mod-105 taught the registry access pattern. The application
  developer should not have to invent either.
- **A recipe for adding a new slot.** The input-variability map
  specifies the slots the prompt expects. When product asks for a
  new slot, the application developer's first move is usually to
  edit the prompt directly; stop that reflex at the design-doc
  boundary. The right move: update section 3 of the design doc,
  bump the prompt version, run the eval, and merge both the prompt
  and the application code together.

The usable test: an application developer new to the feature should
be able to extend the integration without touching the prompt text.
If that is not true, the prompt library's example is missing.

## The handoff the context engineer owns against you

`context-engineer`'s craft is different from the two above — it is
a peer-up altitude, meaning they operate at the *envelope*
engineering altitude rather than the feature altitude. The seam
between Prompt Engineer and context engineer is the smallest and
hardest to maintain precisely because the two roles both work *in
the same string the model sees*.

The ownership line, repeated for clarity (and matching the mod-101
chapter 03 ruling and the mod-109 chapter 06 artifact on agent
envelopes):

| Artifact | Owner |
|---|---|
| Prompt text — system, user template, few-shot, refusal clauses | Prompt Engineer |
| Tool definitions as code (JSON Schema, Pydantic, tool manifests) | `context-engineer` |
| Tool catalogue selection / pruning strategy | `context-engineer` |
| Tool-result formatting (how a tool output is wrapped before the model sees it) | `context-engineer` |
| Retrieval pipeline (chunking, embedding, rerank, dedup) | `context-engineer` / `rag-engineer` |
| Memory / prior-turn summary *mechanism* | `context-engineer` |
| The prompt text that *instructs the model to use* a tool or a retrieved chunk | Prompt Engineer |
| The prompt text of the compaction step | Prompt Engineer |
| The *mechanics* that trigger compaction (token thresholds, policy) | `context-engineer` |
| Cache layout (what is cacheable, cache key design) | `context-engineer` |
| Cacheability shape in the authored prompt (stable prefix, deterministic rendering) | Prompt Engineer co-authors with `context-engineer` |
| Context observability (envelope-level metrics) | `context-engineer` |

The practical rule: if changing the behaviour requires editing a
literal string the model will see, the Prompt Engineer owns it; if
it requires editing code, config, or data that produces the string,
`context-engineer` owns it. Both edits are often needed; both roles
sign section 8.

## The token-budget conversation

The specific place Prompt Engineer and context engineer must meet
every feature, every release. The context engineer brings the
budget; the Prompt Engineer authors against it.

The budget, for one feature, looks like:

```
total context window:     200,000 tokens
reserved for response:     -4,000
reserved for tool-call headroom:  -2,000
retrieval chunks (max):   -40,000
prior-turn summary:        -2,000
tool-result history:       -6,000
system prompt:               -400
few-shot block:            -2,000
authored user template:      -200
                           --------
headroom for user turn:   143,400 tokens
```

The context engineer owns the top of that table — the window, the
response budget, the retrieval and tool-history caps, the summary
mechanism. The Prompt Engineer owns the bottom — the system prompt,
the few-shot block, the authored user-template surface. The seam is
the two numbers in between: how many tokens of retrieval does the
feature need, and how many does the authored prompt budget for?

The negotiation moves:

- **Shrink the authored prefix.** The Prompt Engineer can rewrite
  a verbose system prompt to free tokens for retrieval. mod-102's
  decomposition vocabulary pays here — a prompt that uses a decision
  rubric in two bullets is cheaper than one that enumerates every
  branch.
- **Cache the prefix.** Both Anthropic and OpenAI support prompt
  caching with tiered cache behaviour (Anthropic's ephemeral vs.
  ephemeral-1h; OpenAI's input prefix cache). A design-doc section
  8 that commits to a cacheable prefix is a context-engineer
  concession.
- **Narrow the tool catalogue.** The context engineer can prune
  tools from the catalogue for this feature. Fewer tools in the
  catalogue → fewer tokens, and often higher tool-selection
  accuracy (mod-108, mod-109).
- **Compress retrieval.** The retrieval chunks can be reranked and
  truncated; the retrieval chunker can be re-shaped. That is the
  `rag-engineer` peer's work; `context-engineer` holds the
  interface. The Prompt Engineer's role is to specify the
  *structured expectations* the prompt has of the retrieved
  material (one chunk per entity, ≤N chunks, ordered by relevance).

Section 8 of the prompt design doc records the agreed budget split.
Later, mod-111 traces show whether the budget held; divergence is
a signal for both peers.

## The three joint failure modes to watch for

Every cross-prompt-and-envelope regression this track has catalogued
falls into one of these three shapes. Recognising the shape is
half the fix:

### 1. Envelope change without prompt review

The context engineer edits the tool catalogue, the retrieval
chunker, or the compaction policy without touching the prompt.
Behaviour shifts. The Prompt Engineer does not notice because the
prompt text did not change — but the *model's effective input* did.

Prevention: section 8 lists the envelope assumptions the prompt
depends on, and any change to those assumptions bumps the prompt
version and fires the eval gate.

### 2. Prompt change without envelope review

The Prompt Engineer edits the prompt (adds a tool-selection
sentence, changes the retrieved-chunk wrapping) without reviewing
whether the envelope delivers what the prompt now expects. For
example, the prompt starts saying "use the first retrieved chunk as
the primary source," but the envelope passes chunks unordered.

Prevention: section 8 is co-signed; a Prompt Engineer edit that
touches the authored seam (any instruction about tools, retrieval,
memory, or compaction) requires a `context-engineer` re-sign.

### 3. Application code assumes behaviour the prompt does not promise

The applied-AI engineer parses the model's output as if it is
guaranteed to be a certain shape, when the prompt's degradation
policy (section 5) says that shape is only guaranteed on the happy
path. On refusal or unknown input, the authored degradation clause
emits a different string; the parser blows up; the user sees an
error.

Prevention: section 5's degradation policy is co-reviewed with the
applied-AI engineer, and the failure-mode inventory (section 3) is
pointed at by the application's fallback paths.

## A worked handoff memo

The one-page memo the Prompt Engineer sends when handing the design
doc to the three engineering peers. Pasted here so you can steal
the shape:

```markdown
# Handoff — support-handoff summariser prompt v3 → feature integration

Hi applied-AI eng, app developer, and context eng,

The prompt design doc for the support-handoff summariser is in
review. Linking it here: [doc]. I'd like your sign-off on these
sections:

Applied-AI eng — §3 (input-variability map), §5 (output contract
and degradation), §8 (envelope and integration notes). Specifically:
- The output schema in §5 is the contract I need you to parse
  against. The degradation behaviour (every field "unknown" on
  partial input; scripted refusal on empty input) is the one the
  fallback path should handle. Please confirm the fallback renders
  gracefully.
- Params in §8: temperature 0.1, max_tokens 1024, stop
  ["</handoff>"]. If your SDK wrapper enforces different defaults,
  flag before sign-off.

App developer — §3 and the shared prompt library entry. Confirm
the fetch pattern against `prompts/support-handoff/summariser@v3`
works in your framework. The new slot in §3 (`thread_language`) is
optional — defaults to "en" if absent.

Context eng — §8 token budget. Current split:
- Retrieval: 0 (this feature does not retrieve).
- Tool catalogue: 0 (this feature does not call tools).
- Prior-turn summary: 0 (single-turn feature).
- System + few-shot: 400.
- User template + thread (truncated): 12,000.
- Response reservation: 1,024.
- Headroom: the rest.
If the thread_language slot pushes you to add a language-detect
pre-step, please note it in §8 so I can version-bump my prompt.

Review targets: sign-off this Thursday if possible; we're staging
the eval run for next Monday.

Thanks —
@prompt-engineer
```

The memo is short, routes each peer to their section, surfaces the
open question for each, and names the review date. The exercise in
this module (exercise 03) has you write one for a real feature.

## Where to defer up

Two places the Prompt Engineer defers engineering decisions up
instead of absorbing them:

- **Framework or SDK migration** (Anthropic SDK major version, a
  new OpenAI Responses API surface, LangGraph vs. plain SDK). This
  is `applied-ai-engineer`'s call, informed by the broader codebase.
  The Prompt Engineer provides the cross-provider portability test
  (mod-104) that confirms the migration preserves prompt behaviour.
- **Platform-scale context observability** (envelope-wide metrics
  across all features, platform-scale cache-hit dashboards). This
  is `context-engineer`'s craft at platform altitude. The Prompt
  Engineer's observability work (mod-111) is per-prompt; the
  envelope dashboard is not.

## Summary

- Three engineering peers sit between the authored prompt and the
  shipped feature: `applied-ai-engineer` (feature build),
  `llm-application-developer` (application code), and
  `context-engineer` (everything-else-in-the-envelope).
- Section 8 of the prompt design doc ("Envelope and integration
  notes") is the shared boundary artifact, co-signed by applied-AI
  and context engineering.
- The Prompt Engineer owns the text the provider receives; the
  envelope *around* that text is the context engineer's; the code
  that calls the provider and renders the response is the
  applied-AI / app-developer's.
- The token-budget conversation happens every feature. The context
  engineer brings the budget; the Prompt Engineer authors against
  it, negotiating by shrinking the prefix, caching, narrowing the
  tool catalogue, or compressing retrieval.
- Three joint failure modes: envelope change without prompt review,
  prompt change without envelope review, application code assuming
  behaviour the prompt does not promise. Each is prevented by a
  co-signed section 8 and a disciplined version bump.
- Framework migration and platform-scale envelope observability
  defer up; the Prompt Engineer provides inputs but does not own
  the decision.
