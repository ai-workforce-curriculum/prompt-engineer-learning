# Resources for mod-109 — Agent System Prompts and Personas

Primary references cited across this module's chapters and exercises.
These are the texts the Prompt Engineer is expected to have read, or
to be able to cite from, when authoring an agent system prompt, a
meta-prompt, a scratchpad spec, a persona spec, a long-horizon step
prompt bundle, or an instruction-hierarchy audit for adversarial tool
output. Secondary readings are grouped per chapter.

## Primary authoring standards and specs (chapters 01, 02, 07)

### Anthropic

- [System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
  — the canonical Anthropic reference on where authored policy lives.
- [Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
  — the broader Anthropic prompt-engineering documentation set.
- [Use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
  — the idiomatic structural separation this module references in
  chapter 07.
- [Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
  — reasoning-model surface that interacts with authored scratchpad
  shape (chapter 03).
- [Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
  — the mechanics the scratchpad's Action and tool_use blocks interact
  with.
- [Claude's Constitution (announcement)](https://www.anthropic.com/news/claudes-constitution)
  — the public principles-first framing for how Claude is trained to
  resolve conflicts.
- [Constitutional AI (Bai et al., 2022, arXiv:2212.08073)](https://arxiv.org/abs/2212.08073)
  — the research paper underlying the Constitution.
- [Collective Constitutional AI](https://www.anthropic.com/news/collective-constitutional-ai-aligning-a-language-model-with-public-input)
  — the public-input extension; useful for understanding the shape of
  the principles.
- [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)
  — the framework Anthropic uses to classify its models by AI Safety
  Level; chapter 08 cites.
- [Anthropic Research: "Building effective agents"](https://www.anthropic.com/research/building-effective-agents)
  — the canonical Anthropic essay on agent authoring shape;
  chapters 01 and 06 cite.
- [Anthropic Engineering: "How we built our multi-agent research
  system"](https://www.anthropic.com/engineering/built-multi-agent-research-system)
  — the authoring-and-architecture walkthrough of a multi-agent
  research system; chapter 06 cites for the multi-agent authoring
  shape.
- [Claude Code documentation](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
  and the
  [agent SDK](https://docs.anthropic.com/en/api/agent-sdk-overview)
  — worked examples of agent authoring in Anthropic's own stack.

### OpenAI

- [OpenAI Model Spec](https://model-spec.openai.com/) — the
  published, versioned specification for how OpenAI's models resolve
  conflicts across instruction channels. Chapters 01, 02, 07 depend
  on it.
- [Introducing the Model Spec (announcement)](https://openai.com/index/introducing-the-model-spec/)
  — the framing of what the spec is for.
- [Function calling guide](https://platform.openai.com/docs/guides/function-calling)
  — the tool-use mechanics the scratchpad's Action and tool_calls
  interact with.
- [Reasoning models guide](https://platform.openai.com/docs/guides/reasoning)
  — the chapter-03 note on dropping explicit Thought elicitation on
  o-series models.
- [Preparedness Framework](https://openai.com/preparedness/) — the
  parallel OpenAI framework for evaluating frontier capability tiers;
  chapter 08 cites.
- [Safety practices](https://openai.com/safety/) — the broader OpenAI
  safety-work overview.

### Google Gemini

- [Function calling](https://ai.google.dev/gemini-api/docs/function-calling)
  — the tool-use mechanics and the `functionResponse` field.
- [Thinking](https://ai.google.dev/gemini-api/docs/thinking) — the
  reasoning surface for Gemini.
- [System instructions](https://ai.google.dev/gemini-api/docs/text-generation#system-instructions)
  — Gemini's dedicated system-instruction field.

### Open-weight

- [Llama 3 prompting / chat template documentation](https://www.llama.com/docs/how-to-guides/prompting/)
  — chat-template roles and tool-use authoring on Llama models.
- [Mistral Agents API](https://docs.mistral.ai/agents/agents_introduction/)
  — Mistral's agent-authoring surface.
- [Cohere Command guides](https://docs.cohere.com/docs/prompting-command-r)
  — tool-use authoring on Cohere.

## Primary research papers (chapters 03, 04, 07)

- [Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — "ReAct: Synergizing
  Reasoning and Acting in Language Models" (arXiv:2210.03629, 2022)](https://arxiv.org/abs/2210.03629)
  — the canonical thought–action–observation loop. Every scratchpad
  shape in this module descends from it.
- [Shinn, Cassano, Berman, Gopinath, Narasimhan, Yao — "Reflexion:
  Language Agents with Verbal Reinforcement Learning"
  (arXiv:2303.11366, 2023)](https://arxiv.org/abs/2303.11366)
  — the Reflection block in chapter 03 and the loop-pathology
  failure mode in chapter 04.
- [Wallace, Xiao, Leike et al. — "The Instruction Hierarchy: Training
  LLMs to Prioritize Privileged Instructions" (arXiv:2404.13208,
  2024)](https://arxiv.org/abs/2404.13208)
  — the OpenAI research paper that formalises the trained hierarchy;
  chapter 07.
- [Greshake, Abdelnabi, Mishra, Endres, Holz, Fritz — "Not what
  you've signed up for: Compromising Real-World LLM-Integrated
  Applications with Indirect Prompt Injection" (arXiv:2302.12173,
  2023)](https://arxiv.org/abs/2302.12173)
  — the original indirect prompt injection paper; chapter 07.
- [Wei, Wang, Schuurmans, Bosma, Ichter, Xia, Chi, Le, Zhou —
  "Chain-of-Thought Prompting Elicits Reasoning in Large Language
  Models" (arXiv:2201.11903, 2022)](https://arxiv.org/abs/2201.11903)
  — background for the Thought field in chapter 03.
- [Schulhoff, Ilie, Balepur et al. — "The Prompt Report"
  (arXiv:2406.06608, 2024)](https://arxiv.org/abs/2406.06608)
  — mod-102's primary reference and the broader taxonomy this
  module's authoring moves fit into.

## Simon Willison's prompt-injection corpus (chapter 07)

- [Prompt injection category on simonwillison.net](https://simonwillison.net/tags/prompt-injection)
  — the longest-running public catalogue of prompt-injection
  attacks and defences. Essential reading before exercise-05.
- [Prompt injection: What's the worst that can happen? (2023)](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/)
  — the framing essay the module's threat modelling descends from.
- [Delimiters won't save you from prompt injection (2023)](https://simonwillison.net/2023/May/11/delimiters-wont-save-you/)
  — the specific result chapter 07's "declaration + structure"
  discipline reinforces.

## Agent and persona writeups from product practice (chapters 05, 06)

- [Brex — "Prompt engineering guide" (GitHub)](https://github.com/brexhq/prompt-engineering)
  — Brex's public guide covering authoring at product altitude.
- [LangChain / LangGraph documentation](https://langchain-ai.github.io/langgraph/)
  — agent-architecture reference; `agentic-ai-engineer` boundary.
- [LlamaIndex Agents documentation](https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/)
  — agent-architecture reference.
- [Anthropic Prompt Library](https://docs.anthropic.com/en/resources/prompt-library)
  — Anthropic's library of public prompt examples; useful for shape
  study.
- [OpenAI Cookbook: Agents](https://cookbook.openai.com/) — search
  for the "agents" and "swarm" recipes; worked examples at authoring
  altitude.
- [OpenAI AgentKit / Agent Builder](https://openai.com/index/introducing-agentkit/)
  — OpenAI's agent-building surface.
- [Microsoft Semantic Kernel documentation](https://learn.microsoft.com/en-us/semantic-kernel/overview/)
  — Microsoft's agent-authoring framework for the Azure cohort.

## Content and design references (chapter 05)

- [GOV.UK — Content style guide](https://www.gov.uk/guidance/content-design/writing-for-gov-uk)
  — a canonical public reference for direct, concise institutional
  voice; useful as a baseline when authoring a persona spec.
- [Mailchimp — Content Style Guide](https://styleguide.mailchimp.com/)
  — the long-running public style guide; the Voice and Tone chapter
  is particularly relevant.
- [Shopify Polaris — Voice and tone](https://polaris.shopify.com/content/voice-and-tone)
  — a product-design-system view of persona.
- [Apple Human Interface Guidelines — Writing](https://developer.apple.com/design/human-interface-guidelines/writing)
  — Apple's conversational-UX writing reference.
- [Conversational Design (Erika Hall, A Book Apart, 2018)](https://abookapart.com/products/conversational-design)
  — the broader shape of conversational-UX authoring, useful for
  content / design partners.

## Model Context Protocol and tool surfaces (chapters 06, 07)

- [Model Context Protocol home](https://modelcontextprotocol.io/)
  — the protocol home.
- [MCP on GitHub (reference servers, SDKs)](https://github.com/modelcontextprotocol)
  — implementations and examples.
- [Anthropic — MCP launch post (2024)](https://www.anthropic.com/news/model-context-protocol)
  — the original announcement.

## Governance frameworks (chapter 08)

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)
  — the US framework; broadly adopted as a shared vocabulary.
- [NIST — Generative AI Profile (NIST AI 600-1)](https://airc.nist.gov/docs/NIST.AI.600-1.GenAI-Profile.pdf)
  — the GenAI-specific companion profile.
- [NIST AI Safety Institute (US AISI)](https://www.nist.gov/aisi)
  — the US safety-institute home.
- [UK AI Safety Institute](https://www.aisi.gov.uk/) and
  [Inspect evals framework](https://inspect.ai-safety-institute.org.uk/)
  — the UK AISI's eval framework; chapter 08 cites.
- [METR (Model Evaluation and Threat Research)](https://metr.org/)
  — nonprofit evaluation body publishing dangerous-capability eval
  methodology.
- [MITRE ATLAS (Adversarial Threat Landscape for AI Systems)](https://atlas.mitre.org/)
  — attacker-TTP knowledge base; chapter 07 and chapter 08 cite.
- [Frontier Model Forum](https://www.frontiermodelforum.org/) —
  the industry forum for frontier-model safety practice.
- [EU AI Act — final text (OJ L series)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
  — the regulation; mod-107 chapter 07 is the primary citation; this
  module uses Articles 14, 15, 50 as background context.
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
  — the LLM-specific risk list; chapter 07 cites LLM01 (prompt
  injection) and LLM06 (excessive agency).

## Boundaries with peer roles

- The **`agentic-ai-engineer`** peer owns agent architecture — the
  planner shape, step policy, loop termination, and multi-agent
  orchestration. Co-reviewed deliverables include the scratchpad
  spec (chapters 03, 04), the long-horizon bundle (chapter 06), and
  the delegation contract (exercise-06).
- The **`context-engineer`** peer owns the envelope — cross-step
  continuity, the subagent handoff envelope, tool definitions as
  code, tool selection / pruning, tool-result formatting, MCP
  plumbing, and the compaction *mechanics* (as distinct from the
  compaction *prompt text*). Co-reviewed deliverables include the
  compaction prompt (chapter 06), the envelope wrapping for tool
  outputs (chapter 07), and the ownership-split table (chapter 06).
- The **`applied-ai-engineer`** peer owns the application code
  around the agent — the dispatcher, the retry policy, the input
  composition, the filter-and-render layer. Co-reviewed deliverables
  include the system prompt (chapter 02) and the instruction-
  hierarchy audit (chapter 07).
- The **`ai-eval-engineer`** peer owns the eval infrastructure.
  mod-106 is the primary interface. Co-reviewed deliverables include
  the regression fixtures named in every exercise.
- The **`ai-risk-engineer`** peer owns the harm taxonomy and the
  risk register. Co-reviewed deliverables include the Safety clause
  (chapter 02 clause 8) and the instruction-hierarchy audit (chapter
  07).
- The **`agentic-safety-engineer`** peer owns frontier-agent safety.
  Chapter 08 names the handoff; project-102's safety review formalises.

## Related within the track

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md)
  — the broader prompt-engineering scope; this module specialises on
  agents.
- [mod-102 — Prompt pattern vocabulary](../mod-102-prompt-pattern-vocabulary/README.md)
  — ReAct, decomposition, and reflection patterns this module
  depends on.
- [mod-103 — Prompt specifications from product briefs](../mod-103-prompt-specifications-from-product-briefs/README.md)
  — the upstream half of the per-feature artifact set; this module
  extends with the agent-specific surfaces.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md)
  — the provider-dialect details chapter 03 (scratchpad) and chapter
  07 (tool-output wrapping) depend on.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md)
  — the registry and change-review discipline every artifact in
  this module ships through.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md)
  — the fixture and golden-set discipline that gates every change.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md)
  — chapter 04 of that module (instruction hierarchy for chat)
  is the prerequisite for chapter 07 here; chapter 05 (output
  guards) composes.
- [mod-108 — Structured outputs and tool-call prompts](../mod-108-structured-outputs-and-tool-call-prompts/README.md)
  — the preceding module; chapter 04 (tool-call prompts) and
  chapter 06 (parallel/reflection) feed directly into this module.
- [mod-110 — Cross-functional prompt collaboration](../mod-110-cross-functional-prompt-collaboration/README.md)
  — the formal review cadence this module's persona and delegation-
  contract artifacts flow through.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md)
  — the trace shape every scratchpad and failed-step annotation
  flows into; the incident-review cadence that back-feeds
  regression fixtures.

<!-- needs-research: once the EU AI Office or NIST publishes
     specific guidance on agent-system-prompt safety (as distinct
     from GPAI model safety), add those as citations. -->
<!-- needs-research: once a stable public multi-agent benchmark
     with authoring-surface-attribution emerges (METR, AISI, or a
     widely-adopted academic benchmark), add it as a reference for
     chapter 04's trace-reading discipline. -->
