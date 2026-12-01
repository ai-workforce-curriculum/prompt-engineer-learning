# Prerequisites — Prompt Engineer track

**Role level:** 30 (product-side prompt-authoring specialist — AI Workforce family)
**Track:** `prompt-engineer-learning`

This is a product-side specialist track that assumes a solid foundation in AI-assisted everyday work, working literacy of the surrounding LLM application, and daily-use software-engineering fluency. Fundamentals from any of these are **not** re-taught here — the modules step directly onto the prompt-authoring surface: pattern vocabulary, prompt specifications, cross-provider authoring, versioning and lifecycle, prompt-centric evaluation, prompt safety, structured outputs and tool-call prompts, agent system prompts, cross-functional collaboration, observability, and career positioning.

## Assumed lower-level curriculum

Complete or be practically fluent in the equivalent of these lower-level tracks before starting:

- **[`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) — level 15** (AI Workforce family) — AI-assisted everyday-work practice: daily co-pilot use, assistant workflows, verification habits, honest uncertainty communication. This Prompt Engineer role consumes that practice; the daily-user vocabulary is not re-taught.
- **[`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) — level 20** (AI Engineering family) — working knowledge of the surrounding LLM application that hosts prompts: framework choice (LangChain / LlamaIndex / native SDKs), SDK patterns, state persistence, deployment surface. The Prompt Engineer consumes that application; the engineering IC craft is not re-taught.
- **[`ai-assisted-software-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) — level 20** (AI Engineering family) — IC-scope AI-assisted engineering craft (Cursor / Claude Code / Copilot) used to test prompts, prototype eval harnesses, and author prompt-as-code modules. The IC engineering craft defers down.
- **[`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) — level 20** (AI Workforce family) — when prompts drive analyst workflows (dashboards, notebook agents, SQL generation), the IC analyst craft is owned there. Prompt engineers commission and review that craft; they do not re-teach it.

## Assumed working knowledge

Even without holding the equivalent role formally, you should be practically fluent in:

- **Daily-use software-engineering literacy** — Git, Python, HTTP APIs, JSON Schema, Pydantic / typed data, a sane IDE. Not re-taught here; this is the engineering bar a level-30 specialist track assumes.
- **The daily-user AI-assistant workflow** — Claude / ChatGPT / Gemini at a daily-user level; an AI-assisted coding environment (Cursor / Claude Code / Copilot); an AI-assisted research tool (Perplexity / Gemini Deep Research / NotebookLM) at the practitioner level.
- **Foundational LLM intuition** — distinguishing a foundation model from a fine-tune, an LLM from a classifier, a retrieval system from a trained model; familiar with Anthropic / OpenAI / Google / Meta / Mistral as model vendors; comfortable reading a model card.
- **OWASP Top 10 for LLM Applications and NIST AI RMF at the vocabulary level** — mod-107 specialises both for prompt-level hardening; the vocabulary itself is not re-taught.
- **Evaluation vocabulary** — golden sets, LLM-as-judge, A/B testing, regression suites at the reading level; mod-106 specialises for prompt-centric eval.
- **Product-team collaboration** — reading a PRD, a design mock, a user-research summary; working the engineering back-and-forth with PM / design / engineering at a practitioner level. mod-110 specialises for the prompt-artifact collaboration surface.

## Not assumed, taught here

You do **not** need prior experience with:

- The Prompt Engineer role, the ladder position, or the scope-boundary contract vs. `context-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `ai-risk-engineer`, and `ai-augmented-product-manager`. mod-101 covers them.
- The controlled vocabulary of prompting techniques (Schulhoff et al.'s Prompt Report taxonomy) at fluent authoring altitude. mod-102 covers it.
- Translating a product-feature brief into a written prompt specification. mod-103 covers it.
- Cross-provider authoring against Anthropic, OpenAI, Google Gemini, and open-weight idioms with measured behavioural delta. mod-104 covers it.
- Prompt versioning, prompt-library management, review workflow, canary / rollback on a prompt-ops platform. mod-105 covers it.
- Prompt-centric evaluation — goldens, pairwise side-by-side, LLM-as-judge rubrics, regression suites, eval-gated change workflows. mod-106 covers it.
- Prompt-safety authoring — prompt injection and indirect injection corpora, jailbreak taxonomies, instruction-hierarchy defence, output guards, content-policy prompts grounded in NIST AI RMF + EU AI Act. mod-107 covers it.
- Structured-output and tool-call prompt authoring (JSON Schema, OpenAI Structured Outputs, Anthropic tool_use, MCP-sourced tools) at prompt-authoring altitude. mod-108 covers it.
- Agent system-prompt and persona authoring — role, allowed / disallowed behaviours, escalation clauses, reflection scratchpad, long-horizon step prompts. mod-109 covers it.
- The 'prompt design doc' template and the cross-functional review loop with product, design / content, applied-AI engineering, eval, risk, and legal peers. mod-110 covers it.
- Prompt observability with OpenTelemetry GenAI semantic conventions, prompt diffing across runs, and the prompt slice of post-incident reviews. mod-111 covers it.
- The public hiring market for the role in 2026 — title cohort, employer segments, signalling portfolio, lateral paths, and the interview-loop shape. mod-112 covers it.

## Recommended reading before starting

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) and the [Anthropic prompt-engineering interactive tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — work through at least the first few chapters.
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) and the [OpenAI Cookbook](https://cookbook.openai.com/) — skim the prompt-engineering sections.
- [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) — once, for provider-literacy breadth.
- [Schulhoff et al. — The Prompt Report (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608) — the controlled vocabulary mod-102 maps to; read the taxonomy section.
- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/) — a 60-minute survey read for the open-source prompt-engineering canon.
- [Andrej Karpathy — State of GPT (Microsoft Build 2023)](https://www.youtube.com/watch?v=bZQun8Y4L2A) — once, for the 'prompting as programming an LLM brain' framing.
- [Simon Willison — prompt injection corpus](https://simonwillison.net/tags/prompt-injection/) — read the running index of indirect prompt injection cases; mod-107 uses this as the threat-model backbone.
- [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — once, for vocabulary mod-107 specialises.
- [Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) — read before mod-106 so the eval-driven posture is calibrated.
- [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) and the [GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) — once, for governance vocabulary mod-107 and mod-110 translate.

## Not required, useful to have

- **Prior IC experience** on an AI Engineering ladder (`applied-ai-engineer`, `llm-application-developer`, `ai-eval-engineer`, `agentic-ai-developer`) or a prior stint shipping an AI-powered product feature.
- **Prior writing / content / UX experience** — authorial judgment transfers directly to the prompt-authoring craft, especially persona and voice work in mod-109 and the design-partner collaboration in mod-110.
- **Prior linguistics / editing / technical-writing background** — the Schulhoff et al. taxonomy maps cleanly onto register / register-switch / discourse-shape judgments writers already carry.
- **Prior AI-governance exposure** — reading NIST AI RMF, EU AI Act, or OWASP LLM Top 10 before mod-107 shortens the translation step.
- **Prior exposure to a prompt-ops platform** — PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Portkey, Vellum, Braintrust, Mirascope at the 'created a prompt, ran an eval' level before mod-105.

## Not in scope for this track (linked out)

- **Deep context-envelope engineering** — tool definitions as code, retrieval pipelines, memory tiers, cache layout, context compression, context observability — owned by [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) (peer-up altitude, level 30, AI Engineering). This track writes the prompt text that lives inside the envelope; the envelope defers to that peer.
- **The surrounding LLM application** — framework, SDK, UI, auth, deployment — owned by [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (level 20, AI Engineering).
- **Product-feature build** — RAG, agents, fine-tune, serving stack — owned by [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning), [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) (peers, level 30).
- **Eval-infrastructure depth** — LLM-as-judge calibration against humans at statistical scale, online eval, eval-gated CI/CD platform engineering, drift tracking — owned by [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30).
- **Red-team programme ownership** — attacker classes, harm quantification, threat registers, red-team ops — owned by [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25). This track authors the prompt-authoring-surface defence slice.
- **Product management ownership of AI features** — owned by [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 30, AI Workforce). This track is the prompt-artifact partner.
- **Client-facing advisory work** — owned by [`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (peer, level 30, AI Workforce).
- **People-manager scope** — owned by [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 40, AI Workforce).
- **Platform-scale ML/AI security** — model extraction, platform-level exfiltration, MLSecOps — owned by [`security-learning`](https://github.com/ai-infra-curriculum/security-learning) / [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) (level 35).
- **Frontier-agent safety** — dangerous-capability evaluations, agent tripwires, long-horizon jailbreak surfaces — owned by [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) (level 40, AI Governance).
- **Governance architecture, control-library design, programme leadership** — owned by [`senior-ai-governance-architect-learning`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50) and [`head-of-ai-governance-learning`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60).
- **Legal opinion** — routed to legal / compliance partners. The Prompt Engineer may author user-facing disclosure strings and content-policy prompts under legal guidance; legal opinion itself is not in scope.
- **Procurement / finance** — vendor contracting, SOW billing mechanics — routed to procurement and finance.
- **SOC / DFIR** — SOC-side incident response is out of scope; the Prompt Engineer feeds signal to the client's / company's SecOps team.
- **Applied research on frontier training-time behaviour** — routed to `senior-ml-engineer` / `principal-ml-engineer` / lab research.
