# Resources for mod-101 — Prompt Engineer: Role, Ladder, and Scope Boundary

Primary references cited across this module's chapters and exercises.

## Provider prompt-engineering docs

Required reading for the role definition (chapter 01) and the toolchain (chapter 06).

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic — Prompt engineering interactive tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Anthropic — System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Models overview](https://docs.anthropic.com/en/docs/about-claude/models)
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [OpenAI — Models](https://platform.openai.com/docs/models)
- [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Google — Gemini models](https://ai.google.dev/gemini-api/docs/models/gemini)

## Open-source prompt-engineering canon

Required reading for chapter 01 (role baseline vocabulary) and chapter 05 (stance).

- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Learn Prompting](https://learnprompting.org/)
- [Lilian Weng — Prompt Engineering](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
- [Brex — Prompt engineering guide](https://github.com/brexhq/prompt-engineering)

## The "prompting as programming" framing (chapter 05)

- [Andrej Karpathy — "State of GPT", Microsoft Build 2023 (video)](https://www.youtube.com/watch?v=bZQun8Y4L2A)
- [Reynolds & McDonell — "Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350, 2021)](https://arxiv.org/abs/2102.07350)

Background that complements both:

- [Mishra et al. — "Reframing Instructional Prompts to GPTk's Language" (arXiv:2109.07830)](https://arxiv.org/abs/2109.07830) — picked up again in mod-103.
- [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608) — the taxonomy mod-102 maps to.

## Cross-provider authoring toolchain (chapter 06)

Managed-provider SDKs:

- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python)
- [OpenAI Python SDK](https://github.com/openai/openai-python)
- [Google — Gen AI SDK (`google-genai`)](https://ai.google.dev/gemini-api/docs/quickstart)

Open-weight runtimes (pick one):

- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggerganov/llama.cpp)
- [vLLM](https://docs.vllm.ai/)

Prompt-centric evaluation runner:

- [Promptfoo — getting started](https://www.promptfoo.dev/docs/intro/)

Prompt registries (pick one):

- [PromptLayer](https://docs.promptlayer.com/)
- [Humanloop](https://humanloop.com/docs)
- [Latitude](https://docs.latitude.so/)
- [Langfuse — prompt management](https://langfuse.com/docs/prompts/get-started)
- [LangSmith](https://docs.smith.langchain.com/)

## Ladder and scope boundary — sibling tracks referenced

AI Workforce family (chapter 02):

- [`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) — L15
- [`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) — L20
- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) — peer L30
- [`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) — peer L30
- [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) — L40

AI Engineering family (chapter 03):

- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) — L20
- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) — peer-up altitude L30
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) — peer L30
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) — peer L30
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) — peer L30
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) — peer L30
- [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) — peer L30 (ML Engineering family)

AI Governance family (chapter 04):

- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) — peer L25
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) — L40

## Governance anchors referenced at the prompt-text level (chapter 04)

- [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
- [NIST GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile)
- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — in particular Articles 4, 14, 15, 50
- [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html)
- [Anthropic — Claude's Constitution](https://www.anthropic.com/news/claudes-constitution)
- [Simon Willison — prompt injection corpus](https://simonwillison.net/tags/prompt-injection/)
- [Greshake et al. — indirect prompt injection (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173)
- [Perez & Ribeiro — "Ignore Previous Prompt" (arXiv:2211.09527)](https://arxiv.org/abs/2211.09527)
- [Wallace et al. — The Instruction Hierarchy (arXiv:2404.13208)](https://arxiv.org/abs/2404.13208)

## Practitioner writing that motivates the prompt-as-artifact stance

- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) — read before mod-106.
- [Eugene Yan — "Patterns for Building LLM-based Systems"](https://eugeneyan.com/writing/llm-patterns/)
- [Eugene Yan — "Task-specific LLM Evals"](https://eugeneyan.com/writing/evals/)
- [Chip Huyen — AI Engineering (O'Reilly, 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
- [Linear — "How we use AI"](https://linear.app/blog/how-we-use-ai-to-help-you-do-more)
