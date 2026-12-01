# Portability, Dialect Delta, and the Boundary Contract

## Motivation

Chapters 02–06 taught you to author fluently in each provider's dialect. This chapter is where those skills become a *decision*: when you port a prompt from provider A to provider B, which of its working parts survive? Which require re-authoring? Which deltas are the model's capability — and no prompt will close them — and which are dialect idiom that a careful port will fix?

A product-side Prompt Engineer at this level answers those questions in numbers, not in prose. We author a tight eval set (mod-106 drills eval depth; here we use the lightweight version), run the prompt across providers, and record a four-column delta: *packaging*, *feature surface*, *behavioural*, *capability*. The output is a portability note that lives alongside the prompt in the versioning registry (mod-105).

This chapter also writes down the one-page **boundary contract with `context-engineer`** that exercise-06 practices negotiating. The contract is the artifact that makes the cross-provider work cross-functional — the moment you deliver *N* dialect variants of a prompt, the adjoining envelope code has to accept them cleanly.

## What is portable

Three layers from chapter 01 restated, with sharper claims:

- **Specification.** 100% portable. The mod-103 spec is provider-neutral.
- **Pattern composition.** ~90% portable. Zero/few/many-shot, CoT, decomposition, role, self-refine all have equivalents on every provider. What varies is how each is *packaged*.
- **Authoring idiom.** 0–60% portable depending on the move. Stable instruction content ports cleanly; XML-tag discipline survives OpenAI and Gemini imperfectly; prefill does not port at all; reasoning-model idioms vary meaningfully.

Call these the **packaging / feature surface / behavioural / capability** deltas:

1. **Packaging delta.** Role names, the system-field vs. developer-message vs. system-instruction naming, XML tags vs. Markdown headings, chat-template tokens, parts-list structure. Mechanical. Convert by re-rendering.
2. **Feature surface delta.** Structured Outputs vs. prefill-plus-schema, Google Search grounding vs. web_search tool vs. no built-in retrieval, `thinking` / `extended_thinking` / `reasoning_effort`, prompt-cache primitives. Decide whether each affects your prompt.
3. **Behavioural delta.** Same prompt, different output quality or distribution. Measured on an eval set.
4. **Capability delta.** The destination model cannot do a thing the source model can — multimodal, tool-use, long context. Prompt-unfixable.

A portability note names each of the four for a specific port.

## The lightweight portability eval

Full eval discipline is mod-106's module. The lightweight portability eval is what you run every time you port a prompt across providers, as a 30–60 minute exercise. Shape:

1. **Fix the eval set.** 30–50 inputs sampled from real traffic (or representative synthetic) with gold labels or rubric-grounded reference answers. Enough to detect ~5–10 percentage-point deltas, not enough to argue about statistical significance. Promptfoo, LangSmith, Braintrust, or a plain Python script are all fine runners.
2. **Fix the dialect renderings.** One prompt variant per provider you want to compare. These are the dialect variants you authored in chapters 02–06. Save each as a distinct file; they are distinct artifacts.
3. **Fix the metric.** Exact-match for classification; schema-conformance + field-level F1 for structured extraction; LLM-as-judge against a rubric for generation. Use the same metric across all providers.
4. **Fix the budget.** Model, temperature (usually 0 for eval), max tokens. Record these alongside the dialect rendering.
5. **Run each prompt on each provider.** Record `(accuracy_or_metric, p50_latency, p95_latency, input_tokens, output_tokens, cost_per_call, failure_classes_observed)` for each cell.
6. **Produce the delta table.** Cross-provider difference per metric, with a single line per delta explaining *what moved*: packaging, feature surface, behavioural, or capability.

Example — a triage prompt ported from Anthropic to OpenAI to Gemini, run on 50 items:

| Provider / Model | Metric (field-F1) | p50 latency | $/1k calls | Failure classes observed |
|---|---|---|---|---|
| Anthropic / claude-opus-4-7 | 0.91 | 820 ms | $5.20 | 2× sentiment drift on short praise |
| OpenAI / gpt-5 | 0.89 | 740 ms | $4.80 | 3× sentiment drift, 1× urgency miss on mixed-tone |
| Google / gemini-2.5-pro | 0.88 | 690 ms | $3.90 | 4× urgency miss on "mentions security" wording |

Plus a narrative:

> Packaging: ported XML tags to Markdown sections on OpenAI and Gemini; moved `system` text to `developer` role on OpenAI and `system_instruction` on Gemini; replaced Anthropic prefill (`{`) with `response_format=TriageResult` on OpenAI and `response_schema=TriageResult` on Gemini.
>
> Feature surface: dropped Anthropic prefill (equivalent behaviour obtained via Structured Outputs on OpenAI and `response_schema` on Gemini); kept the "describe signals" language on all three.
>
> Behavioural: Gemini missed urgency on messages containing "security" twice — rewording the signal to "mentions of data loss, security concerns, or app-unusable" closes one of the two. The second remaining miss is a short borderline case; not prompt-fixable from a brief inspection.
>
> Capability: no capability gap for this task. All three models support JSON schema enforcement and vision (which this feature does not use).

This narrative is what you put in the prompt-registry change note (mod-105). The table is the evidence.

## The portability rubric

A pocket rubric to carry when porting:

| Delta category | Where to look | Example |
|---|---|---|
| **Packaging** | Role name; system-field name; delimiter idiom; chat-template tokens; parts-list structure | `system` → `developer`; XML → Markdown headings; `messages` → `input`; `<\|start_header_id\|>` tokens for Llama. |
| **Feature surface** | Structured-output surface, built-in grounding tools, reasoning-model surface, prefill, prompt-cache primitives, stop sequences | Anthropic prefill + manual schema → OpenAI Structured Outputs → Gemini `response_schema`. |
| **Behavioural** | Same prompt, different model outputs; variance in classification labels; tone drift; refusal rates | Gemini under-triggers "high urgency" on security mentions; Claude over-explains before JSON without prefill. |
| **Capability** | Multimodal support, context window, tool-use quality, reasoning depth | OpenAI accepts audio, Anthropic does not; Gemini ingests PDFs natively, OpenAI goes via Responses file input. |

For each delta you spot, name which category it is in, write one line on how you handled it (or why you accepted it), and record the eval delta.

## When to ship one prompt vs. per-dialect variants

The practical question: do you maintain one "canonical" prompt and render it per-dialect at build time, or do you maintain *N* separate prompt artifacts?

- **One canonical + per-dialect renderer** when: the prompt is simple and the dialect differences are mechanical (role name, delimiter style). A small renderer in the versioning layer handles the packaging deltas.
- **Per-dialect variants** when: the prompt uses dialect-specific features (prefill on Claude, Structured Outputs on OpenAI with a different schema shape, Cohere `documents` input, `response_schema` with `propertyOrdering` on Gemini). Each variant is its own artifact; they share a specification but not a text.

In practice, most production prompts above 100 tokens end up as per-dialect variants. The rendering abstraction is appealing in theory but tends to leak — the moment you need to use prefill on Claude and a schema on OpenAI, the "canonical" prompt is a fiction. Author two prompts; version them against one spec; measure them against the same eval set.

The mod-105 versioning module drills this. For the purposes of mod-104: expect to ship *N* dialect variants, cross-referenced to one spec.

## The one-page boundary contract with `context-engineer`

In a cross-provider world, the handoff from this role to `context-engineer` is where things go wrong if the contract isn't written. The one-page contract below is the artifact exercise-06 asks you to negotiate and sign with the person playing the `context-engineer` role (real teammate or role-played by yourself or a colleague).

### The contract template

```
# Prompt / Envelope Boundary Contract — <feature name>

Owners:
  Prompt Engineer:    <name>
  Context Engineer:   <name>
  Applied / Platform: <name, if involved>

## 1. Specification (shared source of truth)
Link: <path to prompt spec, mod-103 artifact>

## 2. Provider variants
This feature ships against the following providers / models:
  - <provider A> / <model> — artifact: <path>
  - <provider B> / <model> — artifact: <path>
  - <provider C> / <model> — artifact: <path> (fallback)

Routing policy (owned by <applied-ai-engineer>): <one line>

## 3. What the Prompt Engineer hands across

For each provider variant above, the Prompt Engineer delivers:
  - system / developer / preamble text
  - message-array content (including few-shot exemplars)
  - XML tags / delimiter conventions for inserted context
  - prefill content (Anthropic-only)
  - stop sequences / stop tokens
  - tool descriptions (the English sentences) and parameter descriptions
  - response schema (semantic: fields, types, enums, nullability)
  - modality part arrangement (if multimodal)
  - expected shape of retrieved context ("documents arrive as <document index='N'>...")

Delivered as: <versioned artifact format — JSON / YAML / typed Python object>

## 4. What the Context Engineer owns

Envelope-side:
  - tool/function registration, dispatch, parsing, retry policy
  - retrieval pipeline (chunking, re-ranking, dedup)
  - memory storage and retrieval
  - prompt-cache keys, TTLs, invalidation
  - multi-provider routing wiring
  - rate-limit handling, fallback-on-error policy
  - modality pre-processing (image resize, audio diarisation)
  - observability / tracing of the envelope call stack

## 5. What crosses the boundary as data

Retrieved documents: shape agreed above (section 3). When shape changes,
Context Engineer notifies Prompt Engineer before merging.

Tool-call JSON: shape defined by the (shared) schema in /tools/<name>.json.
Schema versioning is Context Engineer's; semantic fields co-owned.

Observability data: Prompt Engineer sees per-prompt eval deltas and
failure-class counts; Context Engineer sees per-request envelope traces.
Both surfaces are Context Engineer-owned; Prompt Engineer consumes.

## 6. Change discipline

Prompt changes: Prompt Engineer versions the prompt artifact per mod-105;
runs the portability eval; appends a change note; opens PR for review.
Context Engineer reviews for envelope compatibility (cache prefix, tool
schema sync, context-shape assumptions).

Envelope changes: Context Engineer notifies Prompt Engineer when any of:
  - retrieved-document shape changes
  - tool schema changes
  - prompt-cache invalidation changes (TTL, keys)
  - provider routing changes
  - modality pre-processing changes

## 7. Dispute resolution

If a behaviour regression is observed, the on-call rotation is:
  <Prompt Engineer> owns the prompt-slice investigation.
  <Context Engineer> owns the envelope-slice investigation.
  The portability eval is the shared evidence surface.
```

Three disciplines around the contract:

- **Sign it once, revisit per major change.** It is not a living document; it is a contract. When the feature's shape changes materially, re-sign it.
- **Name the artifacts, not the concepts.** "The tool schema at `/tools/get_weather.json`" beats "the weather tool." The contract gets referenced in incident retros; specificity pays.
- **Keep one prompt artifact per provider variant, cross-referenced.** The specification is the shared artifact; the per-provider prompts are distinct. Both the Prompt Engineer and the Context Engineer have reasons to read each.

## The portability change note

Every time you port a prompt to a new provider, you write a short change note in the prompt registry. mod-105 drills the full change-note shape; here is the portability-specific skeleton:

```
## Portability change: <prompt-id> → <provider B>

Spec: <link>
Source variant: <prompt-id> on <provider A>
Destination variant: <prompt-id>-<provider B>

### Packaging changes
- <delta>
- <delta>

### Feature-surface changes
- <delta, e.g., "replaced prefill with Structured Outputs">
- <delta>

### Eval delta on the 50-item set
| Provider | Metric | p50 | $ / 1k | Failure classes |
|---|---|---|---|---|
| A | ... | ... | ... | ... |
| B | ... | ... | ... | ... |

### Behavioural notes
<One or two sentences per material behavioural difference.>

### Capability gaps (not prompt-fixable)
<List any capability gaps between A and B that the prompt cannot close.>

### Shipping decision
<Keep A as primary and add B as fallback / replace A with B / hold.>
```

The portability change note is often the artifact a senior reviewer cares about most. It is both prompt-engineering work *and* evidence that you can defend the change.

## When *not* to port

Not every prompt earns a port. Three signals it is the wrong move:

- **The source prompt relies on a capability the destination does not have.** Audio input on Anthropic is the classic example as of today. Porting is not a prompt-authoring move; it is an applied-AI decision.
- **The source prompt's cost dominates on the destination.** If Anthropic prefill + 3 exemplars costs $X and the OpenAI equivalent costs $5X at the same accuracy, the port is a loss. Record the cost comparison; do not force the port.
- **The source prompt is near end-of-life.** If the feature is deprecated within the quarter, re-authoring across providers is a waste. Flag it; defer.

## Common mistakes

- **Running the eval on one provider and asserting the result transfers.** It usually does not. The eval has to run on each provider you ship on.
- **Blaming the model when the dialect is wrong.** A Claude prompt dropped into OpenAI will often "underperform" because it is still speaking Claude. Re-author before concluding anything about the model.
- **Measuring only accuracy.** Latency, cost, and failure-class distribution are co-equal metrics. A 2-point accuracy win at 2× cost and 3× p95 latency is usually not a win.
- **No change note.** A portability change that is not written down cannot be read, reviewed, or reverted.
- **Treating the boundary contract as optional on small features.** Small features grow. The contract takes 20 minutes to write and prevents a class of incidents.
- **One canonical prompt with a per-dialect renderer *and* dialect-specific features.** Pick one. Either dialect features stay out of the canonical and go into per-dialect variants, or you accept the leaking abstraction and own the complexity.

## Scope-boundary reminder

- **Dialect variants, portability eval, portability change note, boundary-contract Prompt Engineer column** are ours.
- **Routing, cache wiring, observability infrastructure, tool-dispatch, retrieval pipeline** are `context-engineer` / `applied-ai-engineer`'s.
- **Model choice, cost budgets, latency SLOs** are co-owned with `applied-ai-engineer` and product.
- **Eval infrastructure depth** (regression testing, promotion gates, prompt-optimisation sweeps) is `ai-eval-engineer`'s; we use the lightweight portability eval here and hand depth over.

## Summary

- Portability is a measurable property, not an aspiration. Run the prompt across providers on a tight eval set; record a four-column delta (packaging / feature-surface / behavioural / capability).
- Expect to ship *N* dialect variants of a prompt cross-referenced to one specification. Canonical-plus-renderer works for simple prompts; per-dialect variants are more honest for prompts that use provider-specific features.
- The boundary contract with `context-engineer` is a one-page artifact that names what the Prompt Engineer hands across, what the Context Engineer owns, and how changes propagate. Sign it once; revisit per major change.
- The portability change note is the mod-105 artifact for every cross-provider port. Author it concisely; include the delta table and the shipping decision.
- Not every prompt earns a port. Capability gaps, cost blowups, and end-of-life features are signals to pass.
- This module ends with fluency in four or five dialects, a portability discipline that produces measurable deltas, and a contract with the person who owns the envelope. That is what the role looks like in a product organisation in 2026.
