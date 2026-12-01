# mod-104-cross-provider-prompt-authoring: Cross-Provider Prompt Authoring

**Estimated effort:** 14 hours

The fourth module of the track. mod-102 gave the role its controlled vocabulary; mod-103 turned product briefs into prompt specifications. mod-104 is where the spec meets the provider. A specification is portable; the *authoring idiom* that renders a prompt against Anthropic Claude, OpenAI GPT, Google Gemini, Llama, Mistral, or Cohere is not. This module teaches you how to write fluently in each dialect, where to expect a behavioural delta when you port a prompt, and where to draw the line with `context-engineer`, who owns everything-else-in-the-envelope.

Every provider ships its own prompt-engineering guidance under the authority of the people who trained the model. We treat those docs as primary sources: [Anthropic's Claude prompt-engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview), [OpenAI's prompt-engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) (and the newer [GPT-5 prompting guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide)), [Google's Gemini prompt-design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies), the [Llama 3 model card and prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/meta-llama-3/), [Mistral's prompting capabilities](https://docs.mistral.ai/guides/prompting-capabilities/), and [Cohere's prompt engineering docs](https://docs.cohere.com/docs/crafting-effective-prompts). A Prompt Engineer at this level has read all six, can author directly against each, and can defend the delta when a prompt behaves differently across providers.

## Learning objectives

- Author prompts against Anthropic (Claude message format, XML tags, prefilling the assistant turn, system prompts, long-context primacy per Anthropic's long-context-tips doc) at fluent authoring altitude.
- Author prompts against OpenAI (Chat Completions / Responses API; developer / system / user / tool roles; Structured Outputs; reasoning-model idioms like o3 / GPT-5-class) at fluent authoring altitude.
- Author prompts against Google Gemini (prompting-strategies guide, Gemini-flavoured few-shot, Gemini multimodal prompting) and against open-weight models (Llama family instruction formats, Mistral prompting capabilities, Cohere prompt-crafting docs).
- Know when a prompt is portable and when the authoring idiom drives a behavioural delta — run the same prompt across providers and measure the delta on a tight eval set.
- Keep the prompt text decoupled from the surrounding envelope — tool definitions, retrieval context, memory, caching layout belong to `context-engineer` (peer-up altitude, level 30, AI Engineering); this role authors the prompt that lives inside the envelope.
- Author multimodal prompts (image + text, audio + text where the provider supports it) at a working altitude; defer deep multimodal-engineering to the AI Engineering family.

## Chapters

1. [Cross-Provider Authoring: Why It Is This Role's Problem](01-cross-provider-authoring-scope.md) — what is portable, what isn't, and the line between the prompt text (ours) and the envelope (`context-engineer`).
2. [The Anthropic Dialect](02-anthropic-dialect.md) — Claude messages, system prompt, XML tags, prefilling the assistant turn, and long-context primacy.
3. [The OpenAI Dialect](03-openai-dialect.md) — Chat Completions and Responses; the developer / system / user / assistant / tool role stack; Structured Outputs; reasoning-model idioms (o-series and GPT-5-class).
4. [The Google Gemini Dialect](04-gemini-dialect.md) — Gemini system instruction, the Gemini prompting-strategies guide, Gemini-flavoured few-shot, and Gemini-native multimodal parts.
5. [Open-Weight Dialects — Llama, Mistral, Cohere](05-open-weight-dialects.md) — Llama 3 header-token template, Mistral `[INST]` idioms, Cohere preamble / Command idioms, and the tokenizer-template discipline that comes with open-weight serving.
6. [Multimodal Prompting at Working Altitude](06-multimodal-authoring.md) — image + text and audio + text prompts, and the altitude line with deep multimodal engineering.
7. [Portability, Dialect Delta, and the Boundary Contract](07-portability-and-boundary-contract.md) — which parts of a prompt travel, which don't, how to measure the delta across providers on a tight eval set, and the one-page boundary contract with `context-engineer`.

## Exercises

- [exercise-01](exercises/exercise-01-anthropic-dialect-with-xml-tags-and-prefill.md) — Author an Anthropic prompt with XML-tagged document inputs and an assistant-turn prefill (2h).
- [exercise-02](exercises/exercise-02-openai-dialect-with-structured-outputs-and-reasoning-models.md) — Author OpenAI prompts with Structured Outputs on Chat Completions and a reasoning-model variant (2h).
- [exercise-03](exercises/exercise-03-gemini-dialect-and-multimodal-prompt.md) — Author a Gemini prompt using `system_instruction` and a multimodal image+text turn (2h).
- [exercise-04](exercises/exercise-04-open-weight-llama-mistral-dialect.md) — Author a Llama 3 instruction-template prompt and a Mistral `[INST]` prompt from the same spec (2h).
- [exercise-05](exercises/exercise-05-cross-provider-portability-and-delta-measurement.md) — Port one prompt across four providers and measure the delta on a tight eval set (3h).
- [exercise-06](exercises/exercise-06-boundary-contract-with-context-engineer.md) — Negotiate and write the one-page boundary contract with the person playing `context-engineer` (1h).

## Resources

See [resources.md](resources.md) for the full external-reference list.
