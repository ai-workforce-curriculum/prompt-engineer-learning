# Resources for mod-110 — Cross-Functional Prompt Collaboration

Primary and secondary references cited across this module's
chapters and exercises. The reading-ledger exercise (exercise-05)
asks you to annotate most of these; this file is the
module-level bibliography the ledger descends from.

## Prompt-as-document references (chapters 01, 02, 09)

- [Brex — Prompt engineering guide (GitHub)](https://github.com/brexhq/prompt-engineering)
  — the public internal guide treated as the reference shape for
  a prompt-doc template. Chapters 01, 02, 09.
- [Anthropic — Prompt Library](https://docs.anthropic.com/en/resources/prompt-library)
  — consistent role / task / example / output framing across
  entries. Chapters 02, 09.
- [OpenAI Cookbook](https://cookbook.openai.com/) — executable
  recipes with per-recipe single author. Chapters 02, 09.
- [Anthropic — Research: "Building effective agents"](https://www.anthropic.com/research/building-effective-agents)
  — authored design-level trade-offs. Chapter 09.
- [Anthropic Engineering — "How we built our multi-agent research
  system"](https://www.anthropic.com/engineering/built-multi-agent-research-system)
  — cross-functional conversation made visible. Chapter 09.

## Primary provider prompt-engineering docs

### Anthropic

- [Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).
- [Interactive prompt-engineering tutorial (GitHub)](https://github.com/anthropics/prompt-eng-interactive-tutorial).
- [System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts).
- [Use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags).
- [Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use).
- [Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
  — section 8 token-budget discipline.
- [Messages streaming](https://docs.anthropic.com/en/api/messages-streaming).

### OpenAI

- [Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering).
- [Function calling](https://platform.openai.com/docs/guides/function-calling).
- [Structured outputs](https://platform.openai.com/docs/guides/structured-outputs).
- [Prompt caching](https://platform.openai.com/docs/guides/prompt-caching).
- [Streaming](https://platform.openai.com/docs/api-reference/chat-streaming).
- [Model Spec](https://model-spec.openai.com/) and
  [the announcement](https://openai.com/index/introducing-the-model-spec/)
  — the published cross-channel instruction-resolution reference.
  Chapters 06, 09.
- [Preparedness Framework](https://openai.com/preparedness/) and
  [Safety practices](https://openai.com/safety/) — frontier-tier
  reference. Chapters 06, 09; mod-109 chapter 08 companion.

### Google

- [Gemini — Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies).
- [Gemini — Prompting with media](https://ai.google.dev/gemini-api/docs/prompting-with-media).
- [Gemini — Function calling](https://ai.google.dev/gemini-api/docs/function-calling).
- [Gemini — Thinking](https://ai.google.dev/gemini-api/docs/thinking).
- [Gemini — Streaming](https://ai.google.dev/gemini-api/docs/text-generation#stream-responses).

### Open-weight

- [Cohere — Crafting effective prompts](https://docs.cohere.com/docs/crafting-effective-prompts).
- [Mistral — Prompting capabilities](https://docs.mistral.ai/guides/prompting_capabilities/).
- [Meta Llama — Prompting guide](https://www.llama.com/docs/how-to-guides/prompting/).

### Provider principles

- [Anthropic — Claude's Constitution (announcement)](https://www.anthropic.com/news/claudes-constitution)
  with the research grounding in
  [Bai et al. — Constitutional AI (arXiv:2212.08073)](https://arxiv.org/abs/2212.08073)
  and the extension in
  [Collective Constitutional AI](https://www.anthropic.com/news/collective-constitutional-ai-aligning-a-language-model-with-public-input).
  Chapters 06, 07, 09.
- [Anthropic — Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)
  — frontier-tier escalation reference. Chapters 06, 09.

## Open-source prompt-engineering canon

- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/).
- [Learn Prompting](https://learnprompting.org/).
- [Lilian Weng — Prompt Engineering](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/).
- [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608)
  — mod-102's primary reference; shared vocabulary.
- [Karpathy — State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A)
  — mod-101's framing of prompting as programming.

## Research papers referenced for collaboration craft

- [Wallace et al. — "The Instruction Hierarchy" (arXiv:2404.13208)](https://arxiv.org/abs/2404.13208)
  — section 7 instruction-hierarchy discipline.
- [Greshake et al. — Indirect prompt injection (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173)
  — chapter 06, exercise 04.
- [Perez & Ribeiro — "Ignore Previous Prompt" (arXiv:2211.09527)](https://arxiv.org/abs/2211.09527)
  — chapter 06, exercise 04.
- [Shankar et al. — "Who Validates the Validators?" (arXiv:2404.12272)](https://arxiv.org/abs/2404.12272)
  — chapter 05, judge-rubric calibration.

## Practitioner writing on eval-driven iteration

- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/)
  — chapter 05 required reading.
- [Eugene Yan — Task-Specific LLM-Evals](https://eugeneyan.com/writing/evals/).
- [Eugene Yan — Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/).
- [Shreya Shankar — Operationalizing ML (arXiv:2209.09125)](https://arxiv.org/abs/2209.09125).
- [Chip Huyen — AI Engineering (O'Reilly, 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
  — chapters 04, 05, 08 background.

## Prompt-ops platform documentation

- [Promptfoo](https://www.promptfoo.dev/docs/intro/) — exercise
  01 and 04 default.
- [PromptLayer](https://docs.promptlayer.com/).
- [Humanloop](https://humanloop.com/docs).
- [Latitude](https://docs.latitude.so/).
- [Langfuse — Prompts](https://langfuse.com/docs/prompts/get-started).
- [LangSmith — Evaluations](https://docs.smith.langchain.com/evaluation).
- [Braintrust](https://www.braintrust.dev/docs).
- [Portkey](https://docs.portkey.ai/).
- [Mirascope](https://mirascope.com/).
- [DSPy](https://dspy.ai/) — programmatic prompt authoring.

## Observability (companion to mod-111)

- [OpenTelemetry — Semantic conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
- [Arize Phoenix](https://docs.arize.com/phoenix).
- [Langfuse — Tracing](https://langfuse.com/docs/tracing).
- [LangSmith — Tracing](https://docs.smith.langchain.com/observability).

## Prompt security and safety

- [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)
  — chapter 06 threat-model vocabulary.
- [OWASP GenAI Red Teaming guide](https://genai.owasp.org/resource/genai-red-teaming-guide/)
  — chapter 06 programme shape.
- [Simon Willison — Prompt injection corpus](https://simonwillison.net/tags/prompt-injection)
  — exercise 04 source material.
- [Simon Willison — "Prompt injection: What's the worst that can
  happen?"](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/).
- [Simon Willison — "Delimiters won't save you from prompt
  injection"](https://simonwillison.net/2023/May/11/delimiters-wont-save-you/).
- [Meta — Llama Guard](https://ai.meta.com/research/publications/llama-guard-llm-based-input-output-safeguard-for-human-ai-conversations/).
- [NVIDIA NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/).
- [Guardrails AI](https://www.guardrailsai.com/docs).
- [MITRE ATLAS](https://atlas.mitre.org/)
  — attacker-TTP knowledge base; chapter 06.

## Governance anchors

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)
  — shared vocabulary. Chapter 06.
- [NIST Generative AI Profile (AI 600-1)](https://airc.nist.gov/docs/NIST.AI.600-1.GenAI-Profile.pdf)
  — GenAI-specific companion. Chapter 06.
- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
  — Article 50 (disclosure), Article 9 (risk management), and
  Articles 14 / 15 as background. Chapter 07.
- [MIT AI Risk Repository](https://airisk.mit.edu/) — cross-
  harm taxonomy reference.
- [OECD.AI — AI Incidents Monitor](https://oecd.ai/en/incidents).
- [UK AI Safety Institute](https://www.aisi.gov.uk/) and
  [Inspect evals framework](https://inspect.ai-safety-institute.org.uk/).
- [US AI Safety Institute](https://www.nist.gov/aisi).
- [METR](https://metr.org/).
- [Frontier Model Forum](https://www.frontiermodelforum.org/).

## Content and design references

- [Shopify Polaris — Voice and tone](https://polaris.shopify.com/content/voice-and-tone)
  — chapter 07 persona baseline.
- [Mailchimp — Content Style Guide](https://styleguide.mailchimp.com/).
- [Apple Human Interface Guidelines — Writing](https://developer.apple.com/design/human-interface-guidelines/writing).
- [GOV.UK — Content style guide](https://www.gov.uk/guidance/content-design/writing-for-gov-uk).
- [Conversational Design (Erika Hall, A Book Apart, 2018)](https://abookapart.com/products/conversational-design).

## Public product-company practice

- [Linear — How we use AI](https://linear.app/blog/how-we-use-ai-to-help-you-do-more)
  — chapter 09; a short public example of product-side AI
  practice disclosure.

<!-- needs-research: live-posting evidence (deferred this cycle)
     will surface additional named product-team writeups
     (Shopify, Klaviyo, Intercom, Notion, Figma, Grammarly, and
     others listed in the JOB_REQUIREMENTS fan-out). Add those as
     citations once sampled. -->

## Model Context Protocol (envelope boundary with `context-engineer`)

- [Model Context Protocol home](https://modelcontextprotocol.io/).
- [MCP on GitHub (reference servers, SDKs)](https://github.com/modelcontextprotocol).
- [Anthropic — MCP launch post](https://www.anthropic.com/news/model-context-protocol).

## Boundaries with peer roles in this track

- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning)
  (peer, L30, AI Workforce) — chapter 03.
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
  (peer, L30, AI Engineering) — chapter 04.
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
  (L20, AI Engineering) — chapter 04.
- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning)
  (peer-up altitude, L30, AI Engineering) — chapter 04; section
  8 co-sign.
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
  (peer, L30, AI Engineering) — chapter 05; section 6 co-sign.
- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
  (peer, L25, AI Governance) — chapter 06; section 7 co-sign.
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning)
  (L40, AI Governance) — frontier-tier escalation companion;
  mod-109 chapter 08 is the primary interface.
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning),
  [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning),
  [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning)
  — peer tracks referenced from the ownership rule.

## Related within the track

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md)
  — the broader scope the design doc implements at feature
  altitude.
- [mod-103 — Prompt specifications from product briefs](../mod-103-prompt-specifications-from-product-briefs/README.md)
  — section 3 content.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md)
  — section 4 content.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md)
  — section 1 and section 11 content; registry link.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md)
  — section 6 content.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md)
  — section 7 content.
- [mod-108 — Structured outputs and tool-call prompts](../mod-108-structured-outputs-and-tool-call-prompts/README.md)
  — section 5 content.
- [mod-109 — Agent system prompts and personas](../mod-109-agent-system-prompts-and-personas/README.md)
  — section 9 content.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md)
  — the operational cadence the signed design doc is cited in.
- [mod-112 — Career ladder and portfolio positioning](../mod-112-career-ladder-and-portfolio-positioning/README.md)
  — the design doc as portfolio artifact.
