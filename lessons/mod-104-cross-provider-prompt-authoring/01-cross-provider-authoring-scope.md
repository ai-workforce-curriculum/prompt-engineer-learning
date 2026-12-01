# Cross-Provider Authoring: Why It Is This Role's Problem

## Motivation

A product-side Prompt Engineer in 2026 ships prompts that run against at least two providers and often against four or five. The team you sit in will have a primary provider — usually Anthropic, OpenAI, or Google — and a growing list of reasons to render the same prompt somewhere else: cost, latency, region, a regulated workload that needs an open-weight model behind the firewall, a vendor-diversity policy, an eval that wants to compare against a second model, or a feature that routes between a cheap default and a reasoning-model escalation.

The behaviour of a well-authored prompt is *mostly* portable across providers. The *authoring idiom* is not. The same specification renders as XML-tagged document blocks on Anthropic, as a developer-role instruction with a strict JSON schema on OpenAI, as a `system_instruction` on Gemini, and as a stream of header tokens on Llama. A Prompt Engineer who writes only against one provider's idioms will produce a prompt that silently underperforms on every other provider — and will not be able to say *why*.

This chapter does three things:

1. Names the primary authoring surface of each provider so later chapters can drill in.
2. Draws the line between what belongs to the prompt text (ours) and what belongs to the envelope — tool catalogue, retrieval, memory, caching layout (`context-engineer`).
3. Sets up the portability-vs-delta rubric chapter 07 will formalise.

## Core concept: the authoring surface is the provider's contract with you

Every managed provider ships a prompt-engineering guide written by the people who trained the model. Treat those guides the way a Go programmer treats `effective Go` — opinionated and primary. The six we return to across this module:

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) and the technique pages under it: [use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags), [prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response), [long-context prompting tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips).
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering), the [Responses API migration guide](https://platform.openai.com/docs/guides/responses-vs-chat-completions), the [Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs), the [reasoning-models guide](https://platform.openai.com/docs/guides/reasoning), and the [GPT-5 prompting guide (OpenAI Cookbook)](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide).
- [Google — Gemini API prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) and the [system instructions](https://ai.google.dev/gemini-api/docs/text-generation#system-instructions) and [multimodal prompting](https://ai.google.dev/gemini-api/docs/image-understanding) pages.
- [Meta — Llama 3 model card and prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/meta-llama-3/) (and [Llama 3.1 / 3.3 prompt format pages](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_1/)).
- [Mistral — Prompting capabilities](https://docs.mistral.ai/guides/prompting-capabilities/) and the [chat template reference](https://docs.mistral.ai/guides/tokenization/).
- [Cohere — Crafting effective prompts](https://docs.cohere.com/docs/crafting-effective-prompts) and the [Command R / Command A documentation](https://docs.cohere.com/docs/command-r).

Three disciplines fall out of this reading:

1. **Author in the provider's primitives, not against them.** If Anthropic recommends XML tags around retrieved documents, author with XML tags; do not retrofit Markdown with the hope that it'll "probably be fine." If OpenAI's current recommendation is the Responses API with a `developer` role, author with that role; do not keep shipping `system`-role prompts after the recommendation changed.
2. **Read the dialect reference once per model version.** Each major model release updates the prompting guide. Anthropic's extended-thinking guidance, OpenAI's reasoning-model guidance, and Gemini's system-instruction behaviour have all shifted across generations. Set a quarterly cadence for re-reading at least the primary provider; you will catch idiom changes before an incident does.
3. **Keep a dialect map.** For every prompt you ship, record which dialect it was authored in and which providers it has been tested against. This is a mod-105 (versioning) artifact; mod-104 teaches the fluency that fills it in.

## What is portable, what is dialect

For most prompts, the *content* is portable and the *packaging* is not. Treat these three layers as separate:

| Layer | Content | Dialect-dependent? |
|---|---|---|
| Specification (mod-103 artifact) | Task, user intent, input shape, output shape, failure modes, success criteria | No — specs are provider-agnostic. |
| Prompt-pattern composition (mod-102 vocabulary) | Zero/few/many-shot, CoT, decomposition, role, self-refine | Mostly no — the pattern names travel; the way each is *packaged* varies. |
| Authoring idiom (this module) | Message roles, XML tags vs. headings, prefill vs. assistant-stub, structured-output enforcement, instruction-template tokens | Yes — different per provider. |

The trap is assuming dialect differences are cosmetic. They are not. Three examples of where the delta is *behavioural*, not cosmetic:

- **Anthropic's XML tag discipline** changes attention and error rates on retrieved-document prompts. Dropping the `<document>` wrappers and replacing them with Markdown bullets is not a "style change"; it changes how reliably the model separates instructions from content, as discussed in the [use-XML-tags doc](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags).
- **OpenAI's Structured Outputs** guarantees schema conformance on supported models; the same prompt without `response_format: {type: "json_schema", ...}` falls back to best-effort JSON and will occasionally emit prose, per the [Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs).
- **Reasoning models (o-series, GPT-5-class)** are counter-prompted by most of the chain-of-thought and "think step by step" idioms we learned in mod-102. OpenAI's reasoning-model guidance and the GPT-5 prompting guide both call out that explicit CoT scaffolding is at best redundant and can degrade behaviour. That is a portability landmine, not a cosmetic difference.

The portability question we care about operationally is: *"If I port this prompt from provider A to provider B, which of its working parts survive, and which will I need to re-author?"* Chapter 07 formalises this into a measurable delta on a tight eval set.

## Scope boundary with `context-engineer`

The curriculum's ownership rule is that this role owns the *prompt text and authoring craft*, while `context-engineer` owns *everything else in the envelope*. In cross-provider work, that line is sharper than anywhere else because the dialect differences bleed into both sides. The one-sentence test from mod-102 chapter 01 still holds — "is the deliverable a string that goes into a `messages=` array, or is the deliverable code that produces the string?" — but in a cross-provider world you have to be able to name the border artifacts.

Below is the boundary contract this module builds toward (exercise-06 writes it down). Three columns: artifact, owner, and "what crosses the line."

| Artifact | Owner | What crosses the line |
|---|---|---|
| The prompt text (system message, user turn text, few-shot block, assistant prefill) | **Prompt Engineer** | Hand off the final text in a provider-tagged form — `{dialect: "anthropic", system: "...", messages: [...]}` or equivalent. |
| XML tag or heading structure *inside the prompt text* | **Prompt Engineer** | Part of the prompt text; crosses the line as part of the handoff. |
| Tool / function definitions (JSON schemas, descriptions) | `context-engineer` | Prompt Engineer provides the *text in the tool description* and the *spec of what the tool does*; schema authoring, versioning, and registration are `context-engineer`'s. |
| Retrieved documents, retrieval pipeline, chunking, re-ranking | `context-engineer` / `rag-engineer` | Prompt Engineer specifies the *expected shape* of retrieved context (e.g., "documents arrive as `<document index='N'>…</document>` blocks") and authors the instructions that operate on that shape. |
| Memory layout, long-term memory writer / reader prompts | `context-engineer` | Prompt Engineer owns the *memory-reader prompt* and the *writer prompt*; memory storage, retention, and schema are `context-engineer`'s. |
| Prompt caching layout, cache keys, cache invalidation | `context-engineer` | Prompt Engineer must author prompts such that the *stable prefix* is cache-friendly (static system + exemplars first, dynamic user input last); the caching infrastructure itself is `context-engineer`'s. |
| Choice of provider, routing between providers | `applied-ai-engineer` + `context-engineer` | Prompt Engineer delivers per-dialect variants; the runtime router is `applied-ai-engineer`'s. |
| Structured-output schema (JSON schema) | **Shared** | Prompt Engineer owns the *semantic schema* (fields, types, nullability, enums); `context-engineer` or `applied-ai-engineer` owns the *parsing, validation, retry policy* in the surrounding code. |
| Multimodal attachments (image, audio, PDF) ingestion, pre-processing | `context-engineer` / `applied-ai-engineer` | Prompt Engineer specifies the *prompt text that operates on the modality* and the *expected placement* in the message; ingestion / resizing / OCR is not ours. |

The pattern is: *we hand the prompt text and the specification across the border; we do not hand code*. In a cross-provider world, we hand *N* prompt-text variants and one specification. The portability discussion happens on top of that contract, not instead of it.

## The portability-vs-delta rubric (informal, formalised in chapter 07)

Carry this four-question pocket rubric when you port a prompt from provider A to provider B:

1. **What are the packaging changes?** Role names, system-prompt field, XML-tag conventions, delimiter conventions, instruction-template tokens. Re-render. These are mechanical.
2. **What are the feature-surface changes?** Structured Outputs on OpenAI vs. JSON-mode on Anthropic vs. response schema on Gemini; vision support; reasoning-model idioms; prompt caching. Decide whether each affects your prompt.
3. **What are the behavioural deltas on your eval set?** Run the ported prompt on a tight ~50-item golden set. Record the metric, the latency, and the cost on each provider.
4. **Which deltas are prompt-fixable and which are model-fixable?** Some deltas go away with a dialect-appropriate re-authoring pass; some are capability differences that no prompt will close. You must know which is which.

If you cannot answer those four questions for a prompt you shipped, you do not yet have cross-provider fluency on it.

## Where multimodal sits

Image + text, audio + text, and video + text prompts live at a *working* altitude for this role. You should be able to author a multimodal prompt for the two or three provider surfaces you work on, understand how each one packages the modality (image URL vs. base64 vs. inline-data vs. file reference), and write the text that operates on the modality. You should *not* be the person owning image-preprocessing pipelines, OCR fallbacks, or video-chunking strategies — those sit with `applied-ai-engineer` / `context-engineer` and (deeper) with the AI-Engineering family. Chapter 06 pins this altitude.

## Common mistakes

- **Treating "prompt engineering" as provider-neutral.** It is not. The specification is provider-neutral; the prompt text that lives in a `messages=` array is dialect-specific. Author both artifacts.
- **Copying a prompt across providers without re-reading the destination's prompt-engineering guide.** Idioms change across provider generations; what Anthropic recommended for Claude 2 is different from Claude 4; what OpenAI recommended for GPT-4 is different from GPT-5. Re-read, port, test.
- **Confusing JSON mode with Structured Outputs.** On OpenAI, `response_format: {type: "json_object"}` is "best-effort JSON"; `response_format: {type: "json_schema", strict: true}` is schema-conformance guaranteed. On Anthropic, the equivalent is prompt-authored (prefilling with `{` and specifying the schema in the system prompt) plus parsing; the behaviour envelope is different. Know the difference before you ship.
- **Shipping a prompt that assumes XML-tag parsing on a non-Anthropic provider.** OpenAI and Gemini accept XML in prompts and will usually behave sensibly, but the recommendation to use XML is Anthropic-specific. On Gemini and Llama, Markdown headings and delimiters are the idiom; on OpenAI, delimiters or clear sectioning are fine either way.
- **Overstepping into the envelope.** If you find yourself writing the tool-call parser, the retrieval query planner, or the cache-invalidation logic, step back — those are `context-engineer` / `applied-ai-engineer` artifacts. Hand them the prompt text and the spec.
- **Underselling the dialect skill.** "Cross-provider authoring" sometimes gets dismissed as rote conversion. It is not. Each provider has three or four features that materially affect behaviour; knowing when to reach for them is part of the role, not a formatting exercise.

## Summary

- A product-side Prompt Engineer at this level is fluent in at least two provider dialects and can read the primary docs for all six (Anthropic, OpenAI, Gemini, Llama, Mistral, Cohere).
- The specification is portable. The pattern composition is mostly portable. The authoring idiom is not.
- The role owns the prompt text (per-dialect) and the specification; the envelope — tool definitions, retrieval, memory, caching — is `context-engineer`'s. Chapter 07 writes the one-page boundary contract.
- Portability is a *measurable* property: run the same prompt across providers on a tight eval set, record the delta, name each delta as packaging / feature-surface / behavioural / capability.
- Multimodal authoring is in scope at a working altitude; deep multimodal engineering is out of scope.
- Re-read the destination provider's prompt-engineering guide every time you port — these documents are the primary contract with you as an author, and they change across model generations.
