# Resources for mod-104 — Cross-Provider Prompt Authoring

Primary references cited across this module's chapters and exercises. Every item below is either a provider-authoritative doc (prompt-engineering guide, API reference, prompt-format reference) or a widely-used practitioner-maintained resource.

## Anthropic (chapter 02)

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic — Use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
- [Anthropic — Prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
- [Anthropic — Long context prompting tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips)
- [Anthropic — System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Let Claude think (chain-of-thought)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)
- [Anthropic — Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [Anthropic — Vision (image inputs)](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [Anthropic — PDF support](https://docs.anthropic.com/en/docs/build-with-claude/pdf-support)
- [Anthropic — Messages API reference](https://docs.anthropic.com/en/api/messages)
- [Anthropic — Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Anthropic — Prompt library](https://docs.anthropic.com/en/resources/prompt-library)
- [Anthropic Cookbook (GitHub)](https://github.com/anthropics/anthropic-cookbook)

## OpenAI (chapter 03)

- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI — Responses API vs. Chat Completions](https://platform.openai.com/docs/guides/responses-vs-chat-completions)
- [OpenAI — Structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI — Reasoning models](https://platform.openai.com/docs/guides/reasoning)
- [OpenAI — Function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI — Vision (image inputs)](https://platform.openai.com/docs/guides/vision)
- [OpenAI — Audio inputs](https://platform.openai.com/docs/guides/audio)
- [OpenAI — Model spec](https://model-spec.openai.com/)
- [OpenAI — Chat Completions API reference](https://platform.openai.com/docs/api-reference/chat)
- [OpenAI — Responses API reference](https://platform.openai.com/docs/api-reference/responses)
- [OpenAI — Models](https://platform.openai.com/docs/models)
- [OpenAI Cookbook — GPT-5 prompting guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide)
- [OpenAI Cookbook](https://cookbook.openai.com/)

## Google Gemini (chapter 04)

- [Google — Gemini API prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Google — Gemini text generation and system instructions](https://ai.google.dev/gemini-api/docs/text-generation)
- [Google — Gemini structured output](https://ai.google.dev/gemini-api/docs/structured-output)
- [Google — Gemini image understanding](https://ai.google.dev/gemini-api/docs/image-understanding)
- [Google — Gemini audio understanding](https://ai.google.dev/gemini-api/docs/audio)
- [Google — Gemini document (PDF) understanding](https://ai.google.dev/gemini-api/docs/document-processing)
- [Google — Gemini function calling](https://ai.google.dev/gemini-api/docs/function-calling)
- [Google — Gemini context caching](https://ai.google.dev/gemini-api/docs/caching)
- [Google — Gemini `generateContent` API reference](https://ai.google.dev/api/generate-content)
- [Google — Grounding with Google Search](https://ai.google.dev/gemini-api/docs/grounding)
- [Google — Gemini models](https://ai.google.dev/gemini-api/docs/models/gemini)

## Open-weight dialects (chapter 05)

### Meta Llama

- [Meta — Llama 3 model card and prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/meta-llama-3/)
- [Meta — Llama 3.1 prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_1/)
- [Meta — Llama 3.2 vision prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_2-vision/)
- [Meta — Llama 3.3 model card](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_3/)

### Mistral

- [Mistral — Prompting capabilities](https://docs.mistral.ai/guides/prompting-capabilities/)
- [Mistral — Tokenization and chat templates](https://docs.mistral.ai/guides/tokenization/)
- [Mistral — Function calling](https://docs.mistral.ai/capabilities/function_calling/)
- [Mistral — Models overview](https://docs.mistral.ai/getting-started/models/)

### Cohere

- [Cohere — Crafting effective prompts](https://docs.cohere.com/docs/crafting-effective-prompts)
- [Cohere — Preambles](https://docs.cohere.com/docs/preambles)
- [Cohere — Command R documentation](https://docs.cohere.com/docs/command-r)
- [Cohere — Chat API reference (with `documents` input)](https://docs.cohere.com/reference/chat)
- [Cohere — Tool use (function calling)](https://docs.cohere.com/docs/tool-use)

### Chat-template tooling

- [Hugging Face — Chat templates](https://huggingface.co/docs/transformers/main/en/chat_templating)
- [Hugging Face — `tokenizer.apply_chat_template` API](https://huggingface.co/docs/transformers/main/en/main_classes/tokenizer#transformers.PreTrainedTokenizerBase.apply_chat_template)
- [vLLM — Chat template support](https://docs.vllm.ai/en/latest/features/chat_templates.html)
- [Ollama — Modelfile reference (templates)](https://github.com/ollama/ollama/blob/main/docs/modelfile.md)

## Multimodal authoring (chapter 06)

- [Anthropic — Vision](https://docs.anthropic.com/en/docs/build-with-claude/vision) (duplicated from above; referenced for multimodal)
- [OpenAI — Vision](https://platform.openai.com/docs/guides/vision) (duplicated)
- [OpenAI — Audio](https://platform.openai.com/docs/guides/audio) (duplicated)
- [Google — Gemini multimodal — image](https://ai.google.dev/gemini-api/docs/image-understanding) (duplicated)
- [Google — Gemini multimodal — audio](https://ai.google.dev/gemini-api/docs/audio) (duplicated)
- [Google — Gemini multimodal — video](https://ai.google.dev/gemini-api/docs/video-understanding)
- [Meta — Llama 3.2 vision prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_2-vision/) (duplicated)
- [Mistral — Pixtral (multimodal) model card](https://docs.mistral.ai/getting-started/models/models_overview/#pixtral) <!-- needs-research: confirm the current canonical URL for the Pixtral model card at the time of ship -->

## Portability measurement and eval tooling (chapter 07, exercise 05)

- [Promptfoo — Getting started](https://www.promptfoo.dev/docs/intro/)
- [Promptfoo — Comparing models and providers](https://www.promptfoo.dev/docs/configuration/providers/)
- [LangSmith — Evaluations](https://docs.smith.langchain.com/evaluation)
- [Braintrust — Evaluating LLM outputs](https://www.braintrust.dev/docs/guides/evals)
- [OpenAI Evals (GitHub)](https://github.com/openai/evals)
- [Anthropic — Evaluation guide](https://docs.anthropic.com/en/docs/build-with-claude/evaluation-tool)

## Practitioner canon (cross-referenced throughout)

- [Lilian Weng — "Prompt Engineering" (2023)](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Learn Prompting](https://learnprompting.org/)
- [Brex — Prompt engineering guide](https://github.com/brexhq/prompt-engineering)
- [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608, 2024)](https://arxiv.org/abs/2406.06608) — the controlled vocabulary from mod-102 that this module cross-references.

## Scope-boundary peer tracks (referenced for handoffs)

- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) — envelope assembly, tool schemas, retrieval, memory, caches. The primary counterpart for exercise 06.
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) — application code, chain orchestration, provider routing.
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) — retrieval pipelines, multimodal retrieval.
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) — eval infrastructure depth.
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) — agent architectures that layer on top of the prompts authored here.
- [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) — the escalation lane when prompting (including many-shot ICL) stops paying off.
