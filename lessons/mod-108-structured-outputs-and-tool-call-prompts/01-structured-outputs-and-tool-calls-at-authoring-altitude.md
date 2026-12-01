# Structured Outputs and Tool-Call Prompts at Authoring Altitude

## Motivation

By mod-108, the authoring surface has learned to produce prose that reads
the way product wants it to read. Everything after that runs into one
wall: the system on the other side of the prompt is not a human reader.
It is application code that is going to try to parse the model's output,
dispatch on a field, index it in a warehouse, render it in a UI, and —
when the model asks — call a function and return a result. The prose
that reads cleanly to a product manager and the output that a downstream
service can rely on are not the same artifact. This module is the
authoring discipline for the second one.

Two surfaces define the territory:

- **Structured outputs** — the output has a declared *shape*. A JSON
  object with a fixed key set, a Pydantic model, an XML envelope with
  named tags, a CSV row with a fixed column order. Downstream code reads
  the output by key, not by regex.
- **Tool calls** — the output asks the application to *do something*
  before the model continues. The model emits a tool name and a bag of
  arguments; the application dispatches, returns a result; the model
  continues. The argument shape is a structured output; the orchestration
  of the result is a context-engineering concern. The *asking* is ours.

mod-104 touched both of these at the provider-dialect level: OpenAI
Structured Outputs, Anthropic's prefill + XML idioms, Gemini's
`response_schema`, the `tool`/`function` role. This module goes deeper on
the authoring decisions that keep those surfaces reliable under real
production pressure and names where the role boundary sits with
`context-engineer`.

## The three questions this module answers per feature

Before shipping any feature that depends on a structured output or a
tool call, the Prompt Engineer should be able to answer:

1. **What does the downstream consumer actually need?** The product
   feature is parsing the output somewhere. The schema is not a
   decoration; it is the interface contract with the application code
   (and with the analytics job, and with the policy exhibit, and with
   the on-call engineer reading the log). Chapter 07 is where this gets
   drilled. mod-103's product-brief translation is the upstream half —
   this module is downstream of the brief and upstream of the parser.

2. **Which enforcement mechanism is pulling the weight?** The schema
   itself can be enforced in four places: schema-constrained decoding at
   the provider (OpenAI Structured Outputs, Gemini `response_schema`,
   open-weight grammar backends like `outlines` and `xgrammar`),
   post-hoc validation (Pydantic / Guardrails AI), retry-on-invalid with
   an authored repair prompt, and the authored prompt text itself.
   Chapter 02 defends the choice; chapter 03 covers the provider-native
   surfaces.

3. **What does the model do when it doesn't know an answer?** For a
   structured output, this is the "sentinel" or "unknown" slot in the
   schema. For a tool call, this is the error-recovery clause: tool
   not available, tool returned an error, tool returned an empty result,
   tool returned ambiguous content. Chapters 04 through 06 live here.

The answers are feature-specific and reviewable. The deliverable from
the module is the per-feature artifact set named in chapter 07: the
schema, the enforcement-choice memo, the tool-use policy clauses, and
the parallel/reflection prompt scaffold where the feature calls for it.

## The scope boundary with `context-engineer`

This module sits next to the `context-engineer` role in the AI-infra
curriculum — level 30, peer, owning tool definitions as code, retrieval,
tool selection and pruning, tool-result formatting, and the MCP server /
client engineering surface. The learning objectives name the boundary
explicitly; it is worth restating here because every subsequent chapter
assumes it.

- **The Prompt Engineer owns the *asking*.** The sentence in the system
  prompt that tells the model *when* to call `send_refund` and *why*;
  the `description` field on each tool and each parameter; the policy
  clause that governs confirmation gates; the authored reflection
  prompt that runs between tool calls; the refusal clause when the
  model is asked to use a tool it shouldn't. All of this is prompt
  text, authored and versioned with the rest of the prompt artifact.
- **The `context-engineer` owns the *doing*.** The tool definitions as
  code (the JSON Schema for each tool's parameters, registered with the
  provider's tools endpoint), the tool-selection strategy at runtime
  (which subset of the catalogue is shown to the model on this turn),
  the tool-result formatting back into the next prompt turn, the
  retrieval pipeline, the MCP server and client plumbing, and the
  envelope-level orchestration of parallel calls and retries.

Two lines on a shared diagram:

```
          +-------------- authored prompt text --------------+
          |                                                  |
          |  system prompt / developer message / user turn   |
          |  (role, format, signals, policy, tool-use rules) |
          |                                                  |
          +------- Prompt Engineer owns this surface --------+
                               |
                               v
          +----------- tools & envelope mechanics -----------+
          |                                                  |
          |  tool schemas as code, selection/pruning,        |
          |  dispatch, result formatting, MCP plumbing       |
          |                                                  |
          +---------- context-engineer owns this -----------+
```

A clean boundary case: the tool `description` string that the model
reads is *prompt content* and belongs to this role; the `parameters`
JSON Schema is *envelope code* and belongs to the peer. We co-author the
*semantic shape* (what fields exist, what the enums are, what
"description": "ISO-8601 datetime in UTC" should say); the peer owns
where it is registered, how it is versioned in code, and how it is
dispatched.

Chapter 04 operationalises this; mod-109 takes it into agent-system-
prompt territory where the asking-vs-doing split becomes harder to
negotiate per turn.

## What a reliable structured-output or tool-call prompt looks like

A reliable prompt in this module's scope has six moving parts. Every
chapter in the module revisits one or more.

1. **A declared shape.** JSON Schema (OpenAI Structured Outputs, Gemini
   `response_schema`), Pydantic model (Guardrails AI, Instructor), tool
   `parameters` JSON Schema, XML envelope specified in the prompt. The
   declared shape is the contract; everything else in the prompt
   services that contract.
2. **A declared enforcement mechanism.** Schema-constrained decoding
   (chapter 02), post-hoc validation with repair (chapter 02), retry-on-
   invalid with an authored repair prompt (chapter 02), or a mix.
   Whichever mechanism is pulling the weight, the prompt is authored
   *as if* that mechanism is running.
3. **A sentinel-and-unknown story.** The schema has a shape for "I don't
   know" — a nullable field, an enum variant like `unknown`, a tool-call
   escape where the model declines to call a tool when the input doesn't
   match a precondition. Chapter 07 defends this.
4. **A tool-use policy clause.** When tools are in scope, the prompt
   enumerates them, states when each is called, states the confirmation
   gates, and states the refusal behaviour when asked to use something
   outside the enumerated set. mod-107 chapter 02's LLM06 clause is the
   safety-side projection of this; chapter 04 is the authoring-side.
5. **An error-recovery clause.** When a tool returns an error, an empty
   result, a malformed result, or a timeout, the prompt tells the model
   what to do. "Try a different tool", "retry once with a corrected
   argument", "ask the user", "fail visibly" — each is a different
   authored choice. Chapter 04 formalises.
6. **Reflection scaffolding for multi-turn features.** For agent
   features that run more than one tool call per user turn, the prompt
   authors a "what did I just do, what will I do next" step between
   calls. Chapter 06 is where this lives.

Any prompt that is missing one of the six on a feature that needs it
has a known failure mode. mod-106 chapter 06's regression fixtures turn
each missing piece into a visible test.

## When the schema earns its keep — and when it doesn't

A recurring chapter 07 question, surfaced here so the rest of the
module can refer back: **a schema is overhead.** Authoring it, keeping
it in sync with downstream consumers, debugging it when the model
produces a technically-conformant-but-semantically-wrong output, and
paying the latency / token cost of whichever enforcement mechanism
you pick — all overhead. The schema has to be paying for itself.

It is paying for itself when:

- **Downstream code dispatches on fields.** A router that routes on
  `category: "bug"` cannot afford prose; it needs the field.
- **Analytics aggregates the output.** A dashboard counting how often
  the model emits `urgency: "high"` needs a fixed key set and a fixed
  value vocabulary.
- **The output enters a policy exhibit.** An auditor reading a
  disclosure record needs field names that match the policy document.
- **The output is a tool call.** Function calling is a structured
  output by construction; there is no free-form lane.
- **Human reviewers compare outputs.** Fixed shape lets side-by-side
  review happen without reinterpreting prose each time.

It is overhead-without-payoff when:

- **The output is user-facing prose** that will be rendered as-is. A
  chat reply does not need a `response_text` field wrapping the one
  thing that matters.
- **The feature is exploratory.** Early iteration on what the model
  should say is faster in prose than in JSON; add the schema when the
  product shape stabilises.
- **One of the fields is "and some free text" that carries most of the
  value.** This is a tell that the schema is ceremony around a prose
  answer, not structure.

The first authoring decision per feature, before any of the chapters
that follow, is this one: *is the schema paying for itself here?* If
not, mod-102 and mod-104's prose-authoring guidance is the right level
of detail. If yes, the rest of this module.

## What this module covers, in order

The chapters compose into one authoring loop:

- **Chapter 02** — The decision memo: schema-constrained decoding vs.
  post-hoc validation (Pydantic, Guardrails AI) vs. retry-on-invalid.
  What each mechanism catches, what it costs, when you reach for which.
- **Chapter 03** — Provider-native structured output surfaces: OpenAI
  Structured Outputs (strict JSON Schema, `response_format`),
  Anthropic `tool_use` as the structured-output path, Gemini
  `response_schema`, open-weight equivalents.
- **Chapter 04** — Tool-call prompts and error recovery: the asking
  slice (descriptions, tool-use policy, confirmation gates, retries),
  the boundary with `context-engineer`'s doing slice.
- **Chapter 05** — MCP-sourced tool catalogues: prompt framing for a
  dynamically-surfaced MCP tool list; the authoring-altitude view of
  MCP, with the server/client depth deferred to `context-engineer`.
- **Chapter 06** — Parallel tool use and reflection prompts: when the
  model should fan out, when it should stop, and the
  what-did-I-just-do / what-will-I-do-next scaffold for multi-turn
  agent features.
- **Chapter 07** — Defending the schema to downstream consumers:
  application code, analytics, policy exhibits. When free-form is
  cheaper and when the schema earns its keep.

## What this module is *not*

Explicit boundary, so later chapters can cite it:

- **Tool definitions as code, tool selection / pruning, tool-result
  formatting.** Defers to `context-engineer`. The semantic shape of a
  tool's description is co-authored; the registered schema file and
  the dispatcher live in the envelope repo.
- **MCP server / client engineering.** Defers to `context-engineer`.
  This module covers the prompt that meets an MCP-exposed catalogue;
  how the catalogue is served or consumed is peer territory.
- **Retrieval pipelines and index design.** Defers to `rag-engineer`
  and `context-engineer`. This module covers the prompt that reads a
  retrieval block, not the pipeline that produces it. mod-104 chapter
  02's long-context-primacy guidance and mod-107 chapter 02's LLM08
  clause are the upstream and safety-side authoring moves.
- **Agent planner / executor / reflection architecture at depth.**
  Defers to mod-109. This module covers the prompt-level scaffold
  (chapter 06); the larger agent system prompt and persona belong to
  the next module.
- **Full output-guard composition.** Defers to mod-107 chapter 05.
  Guardrails AI shows up here as one enforcement mechanism (chapter
  02) and as a validator layer (chapter 03 and chapter 07), but the
  full guard-composition map is the safety module's deliverable.
- **Eval of structured outputs at scale.** Defers to `ai-eval-engineer`
  and mod-106 chapters 04 and 05. This module names the eval hooks
  (schema-conformance rate, tool-call correctness rate, retry rate);
  the harness lives in the eval module.

## Summary

- Two authoring surfaces: structured outputs (a declared output shape)
  and tool calls (asking the application to do something before
  continuing).
- Three questions per feature: what the downstream consumer needs,
  which enforcement mechanism is pulling the weight, and what the
  model does when it doesn't know an answer.
- The role boundary with `context-engineer`: this role owns the asking
  (descriptions, policy, reflection prompt text); the peer owns the
  doing (schemas as code, selection, dispatch, result formatting, MCP
  plumbing).
- A reliable prompt in this module has six moving parts: declared
  shape, declared enforcement mechanism, sentinel-and-unknown story,
  tool-use policy clause, error-recovery clause, reflection scaffolding
  where multi-turn.
- The schema is overhead. It has to be paying for itself. Chapter 07
  revisits this as a reviewable argument.
