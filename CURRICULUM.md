# Prompt Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 30 (product-side prompt-authoring specialist — AI Workforce family)
**Family:** AI Workforce
**Status:** planned — modules and projects below are the planned scope authored from [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json). Lessons and projects will be drafted by subsequent autonomous content cycles.

## Overview

This track teaches the *product-side craft of prompt engineering* end-to-end for a hands-on specialist at level 30: authoring, versioning, evaluating, red-teaming, documenting, and owning the prompts and agent behaviours that ship inside user-facing AI features at product companies. The Prompt Engineer stands *alongside the model* per the AI Workforce stance — directing the model, verifying output, redesigning workflow around it — and ships prompts as first-class product artifacts with the same change-management rigour as application code.

The flow of the curriculum is: position the role on the level ladder → fluency in the prompt-pattern vocabulary → translate product briefs into prompt specifications → author prompts across providers (Anthropic, OpenAI, Google Gemini, open-weight) → version prompts and operate a prompt registry → evaluate prompts with goldens / side-by-side / regressions → harden the prompt-authoring surface against injection and jailbreak → author structured-output and tool-call prompts → author agent system prompts and personas → collaborate cross-functionally with product / design / applied-AI engineering / eval / risk / legal → instrument the prompt pipeline and own the prompt slice of incident review → position for the public hiring market.

It is a **product-side prompt-authoring specialist track at level 30**, positioned in the **AI Workforce family**. The differentiator against [`context-engineer`](https://github.com/ai-engineering-curriculum/context-engineer-learning) (peer-up altitude, level 30, AI Engineering family) is that this role owns the *prompt text and the authoring craft* while that peer owns *everything-else-in-the-envelope* — tool definitions as code, retrieval, memory, cache layout, context compression, context observability. The differentiator against [`llm-application-developer`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (level 20, AI Engineering) is application code vs. prompt artifact. The differentiator against [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) (peer, level 30, AI Engineering) is feature-build ownership vs. prompt-artifact ownership. The differentiator against [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30, AI Engineering) is prompt-centric eval at product-feature altitude vs. eval-infrastructure depth. The differentiator against [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 30, AI Workforce) is the prompt artifact vs. the product decision. The differentiator against [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25, AI Governance) is prompt-authoring-surface defence vs. the full red-team programme.

Total planned commitment: **156 hours across 12 modules** + **90 hours across 3 projects** = **246 hours**.

## Ownership rule

Following the project-wide ownership rule, this curriculum:

- **Owns** the product-side craft of prompt authoring, prompt lifecycle, prompt-centric evaluation, prompt-safety authoring, agent system-prompt authoring, and the cross-functional work the prompt artifact moves through — role position and scope boundary, prompt-pattern vocabulary, prompt specifications from product briefs, cross-provider prompt authoring, prompt versioning and libraries, prompt-centric evaluation, prompt safety and adversarial robustness, structured outputs and tool-call prompts, agent system prompts and personas, cross-functional collaboration, prompt observability and incident review, and career ladder positioning.
- **Defers down** to [`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) (level 15, AI Workforce) for AI-assisted everyday-work practice; to [`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20, AI Workforce) for IC analyst craft; to [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (level 20, AI Engineering) for the surrounding application code; to [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning) (level 10) and [`ai-assisted-software-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) (level 20) for engineering-craft prerequisites.
- **Defers sideways** to [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) (peer-up altitude, level 30, AI Engineering) for everything-else-in-the-envelope; to [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) (peer, level 30, AI Engineering) for product-feature build; to [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30, AI Engineering) for eval-infrastructure depth; to [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) (peer, level 30, AI Engineering) for retrieval pipeline depth; to [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) (peer, level 30, AI Engineering) for agent architecture; to [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) (peer, level 30, ML Engineering) for post-training as alternative to richer prompting; to [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25, AI Governance) for red-team programme ownership; to [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 30, AI Workforce) for product ownership; to [`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (peer, level 30, AI Workforce) for client-facing advisory.
- **Defers up** to [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 40, AI Workforce) for people-manager scope; to [`security-learning`](https://github.com/ai-infra-curriculum/security-learning) / [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) (level 35) for platform-scale AI security; to [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) (level 40, AI Governance) for frontier-agent safety depth; to [`senior-ai-governance-architect-learning`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50) and [`head-of-ai-governance-learning`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60) for governance architecture and programme leadership.
- **Out of scope** to legal counsel (this role may author user-facing disclosure strings and content-policy prompts; legal opinion belongs to legal partners), SOC / DFIR, procurement / finance, and applied research on frontier training-time behaviour (lab / `senior-ml-engineer` / `principal-ml-engineer`).

See [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) for the requirements-to-coverage map and the cited public references the catalog is grounded in.

## Module Plan

| Module | Title | Hours | Status |
|---|---|---|---|
| mod-101-role-ladder-and-scope-boundary | Prompt Engineer — Role, Ladder, and Scope Boundary | 12 | planned |
| mod-102-prompt-pattern-vocabulary | Prompt Pattern Vocabulary at Authoring Altitude | 14 | planned |
| mod-103-prompt-specifications-from-product-briefs | Prompt Specifications from Product Briefs | 12 | planned |
| mod-104-cross-provider-prompt-authoring | Cross-Provider Prompt Authoring | 14 | planned |
| mod-105-prompt-versioning-and-lifecycle | Prompt Versioning, Libraries, and Lifecycle | 14 | planned |
| mod-106-prompt-centric-evaluation | Prompt-Centric Evaluation — Goldens, Side-by-Side, Regressions | 14 | planned |
| mod-107-prompt-safety-and-adversarial-robustness | Prompt Safety and Adversarial Robustness | 14 | planned |
| mod-108-structured-outputs-and-tool-call-prompts | Structured Outputs and Tool-Call Prompts | 12 | planned |
| mod-109-agent-system-prompts-and-personas | Agent System Prompts and Personas | 14 | planned |
| mod-110-cross-functional-prompt-collaboration | Cross-Functional Prompt Collaboration | 12 | planned |
| mod-111-prompt-observability-and-incident-review | Prompt Observability and Incident Review | 12 | planned |
| mod-112-career-ladder-and-portfolio-positioning | Career Ladder and Portfolio Positioning | 12 | planned |

## Project Plan

| Project | Title | Hours | Status |
|---|---|---|---|
| project-101-prompt-for-one-product-feature | Author, Version, and Evaluate One Shipped-Shape Prompt | 25 | planned |
| project-102-agent-system-prompt-stack | Agent System-Prompt Stack for a Multi-Turn Feature | 30 | planned |
| project-103-prompt-engineering-package-for-one-production-feature | End-to-End Prompt-Engineering Package for One Production-Shape Feature | 35 | planned |

## Module summaries

### mod-101 — Prompt Engineer: Role, Ladder, and Scope Boundary
Define the Prompt Engineer as the product-side specialist owning prompt text, prompt lifecycle, and the prompt-authoring craft at an AI-powered product company. Position the role on the AI Workforce ladder (above `ai-workflow-specialist` at level 15; peer to `ai-augmented-product-manager` and `ai-augmented-consultant` at level 30; below `ai-augmented-team-manager` at level 40). Draw the ownership line vs. the AI Engineering family — `context-engineer` (peer-up altitude), `llm-application-developer`, `applied-ai-engineer`, `ai-eval-engineer`, `rag-engineer`, `agentic-ai-engineer`, `fine-tuning-engineer` — and vs. Governance (`ai-risk-engineer`, `agentic-safety-engineer`). Bootstrap the cross-provider authoring toolchain and a prompt registry of choice.

### mod-102 — Prompt Pattern Vocabulary at Authoring Altitude
Read Schulhoff et al. 'The Prompt Report' as the controlled vocabulary for prompting techniques. Author zero / few / many-shot prompts; reasoning-eliciting prompts (CoT, zero-shot CoT, self-consistency, ToT); decomposition prompts (least-to-most, decomposed prompting, chaining); tool-shaped prompts (ReAct scratchpad, self-ask). Translate every pattern into a decision rubric — which task-shapes it fits, which failure modes it exposes, which fallbacks apply.

### mod-103 — Prompt Specifications from Product Briefs
Translate a product-feature brief into a written prompt specification — task statement, user-intent frame, input-variability map, expected outputs, structured-output schema, failure-mode inventory, success criteria measurable by eval. Apply Reynolds & McDonell 'Prompt Programming' and Mishra et al. 'Reframing Instructional Prompts' as methodology. Negotiate the spec with product, design, and engineering peers; lock the success-criteria contract before writing any prompt text.

### mod-104 — Cross-Provider Prompt Authoring
Author prompts against Anthropic (Claude message format, XML tags, prefill, system prompts), OpenAI (Chat Completions / Responses, structured outputs, reasoning models), Google Gemini (prompting strategies, multimodal), and open-weight (Llama / Mistral / Cohere). Know when a prompt is portable and when the authoring idiom drives a behavioural delta. Keep the prompt text decoupled from the surrounding envelope — depth defers to `context-engineer`.

### mod-105 — Prompt Versioning, Libraries, and Lifecycle
Treat prompts as first-class product artifacts. Stand up a prompt registry on one platform (PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Portkey, Vellum, Braintrust, Mirascope) and run authoring → review → staging → rollout. Gate every change on an eval delta. Canary new prompts; monitor; roll back safely. Author the prompt-change review template.

### mod-106 — Prompt-Centric Evaluation — Goldens, Side-by-Side, Regressions
Author golden-set evaluations and pairwise side-by-side evaluations with LLM-as-judge rubrics; understand the calibration failure modes. Run sweeps with Promptfoo / Braintrust / Humanloop / LangSmith. Build regression fixtures from every production incident. Draw the ownership line with `ai-eval-engineer` — this role owns prompt-centric eval at product-feature altitude; infrastructure defers to that peer. Publish a Hamel-Husain-style 'your AI product needs evals' write-up for the feature.

### mod-107 — Prompt Safety and Adversarial Robustness
Internalise OWASP LLM Top 10, Greshake et al. indirect prompt injection, Perez & Ribeiro 'Ignore Previous Prompt', and Simon Willison's prompt-injection corpus. Defend with instruction-hierarchy framing (Wallace et al., OpenAI Model Spec, Claude's Constitution) and output guards (Llama Guard, NeMo Guardrails, Guardrails AI). Red-team the prompt-authoring surface and emit regression fixtures. Translate NIST AI RMF + GenAI Profile, MITRE ATLAS, and EU AI Act Articles 4 / 14 / 15 / 50 into prompt-level obligations. Deep programme depth defers to `ai-risk-engineer`; platform-scale security to `security-learning`; frontier-agent safety to `agentic-safety-engineer`.

### mod-108 — Structured Outputs and Tool-Call Prompts
Author prompts that reliably produce structured outputs (JSON Schema, OpenAI Structured Outputs, Anthropic tool_use, Pydantic). Choose between schema-constrained decoding, Guardrails AI validation, and retry-on-invalid. Author tool-call prompts (including MCP-sourced catalogues) at prompt-authoring altitude — envelope depth (tool definitions as code, selection / pruning, result formatting) defers to `context-engineer`.

### mod-109 — Agent System Prompts and Personas
Author agent system prompts and personas — role, allowed / disallowed behaviours, tone, escalation clauses, refusal handling, safety clauses — grounded in Anthropic's system-prompt docs, the OpenAI Model Spec, and Claude's public Constitution. Author the meta-prompt and the ReAct scratchpad shape. Compose long-horizon step prompts with compaction cues. Draw the ownership line vs. `agentic-ai-engineer` (agent architecture) and `agentic-safety-engineer` (frontier-agent safety).

### mod-110 — Cross-Functional Prompt Collaboration
Author the 'prompt design doc' template and run one through peer review with product (`ai-augmented-product-manager`), applied-AI engineering (`applied-ai-engineer`, `llm-application-developer`), context engineering (`context-engineer`), eval (`ai-eval-engineer`), risk (`ai-risk-engineer`), and legal / content peers. Study public industry prompt-engineering practice (Brex, Anthropic prompt library, OpenAI Cookbook, Linear / Shopify-shape product-team writeups).

### mod-111 — Prompt Observability and Incident Review
Instrument the prompt pipeline with LangSmith / Langfuse / Arize Phoenix following OpenTelemetry GenAI semantic conventions. Design a trace shape sufficient to reproduce a production regression from the trace alone. Diff prompts between good and bad runs. Drive the prompt slice of post-incident reviews and feed regressions back into the eval suite. Broader observability ownership defers to `ai-eval-engineer` and `llm-application-developer`.

### mod-112 — Career Ladder and Portfolio Positioning
Position the Prompt Engineer on the public 2026 hiring market — title cohort fragmentation, employer segments (frontier labs, AI-native product companies, applied-AI teams, prompt-ops vendors), signalling portfolio, lateral paths (into AI PM, applied-AI, context engineering, eval, governance, fine-tuning, enablement-lead). Prepare for the interview loop. Reconcile pay bands against live-posting evidence from the next research cycle.

## Project summaries

### project-101 — Author, Version, and Evaluate One Shipped-Shape Prompt (25h)
Pick one concrete LLM-powered product feature. Deliver the full product-side prompt artifact — prompt design doc, prompt spec, cross-provider variants (Anthropic + OpenAI + Google), a 20+ -case golden set with pairwise side-by-side evaluations in Promptfoo / Braintrust / LangSmith, and a prompt registry entry with semantic version, change note, review approval, and a canary / rollback plan. Ship a short write-up documenting every authoring decision and the eval delta against a plain-concatenated baseline. Integrates modules 101, 102, 103, 104, 105, 106, 108, 110.

### project-102 — Agent System-Prompt Stack for a Multi-Turn Feature (30h)
Pick one multi-turn agent feature. Engineer the prompt slice — agent system prompt with explicit clauses, per-step prompts (planner / actor / reflection / replanning) with ReAct scratchpad, tool-call prompts against an MCP catalog (envelope boundary with `context-engineer` documented), a 30+ -scenario evaluation attributing wins / losses to specific prompt slices, a red-team pass against OWASP LLM01 / LLM06 / LLM07 with every finding attached as a regression fixture, OTel GenAI instrumentation, and a mock post-incident review. Document the delegation contract with `context-engineer`, `agentic-ai-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, and `ai-risk-engineer`. Integrates modules 102, 104, 106, 107, 108, 109, 110, 111.

### project-103 — End-to-End Prompt-Engineering Package for One Production-Shape Feature (35h)
Pick one production-shape AI feature and compose the full product-side prompt-engineering package: prompt design doc with peer signatures; prompt spec, cross-provider variants, semantic-versioned registry entries with rollout plan; prompt-centric eval suite with goldens + pairwise + regressions (eval-gated change workflow, published Hamel-Husain-style write-up); prompt-safety pass with OWASP LLM Top 10 translation, Simon Willison injection corpus run, instruction-hierarchy defence, Llama Guard / NeMo Guardrails / Guardrails AI composition, content-policy prompts grounded in NIST AI RMF + EU AI Act Articles 14 / 15 / 50; agent system-prompt + persona stack where agentic; structured-output / tool-call layer with context-envelope delegation; OTel GenAI instrumentation with reproducible-replay plan and post-incident review that back-feeds a regression fixture; two-page executive summary for a PM / director audience; delegation contract naming `context-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `rag-engineer`, `agentic-ai-engineer`, `fine-tuning-engineer`, `ai-risk-engineer`, `ai-augmented-product-manager`, `security-learning`, `agentic-safety-engineer`, and `senior-ai-governance-architect` for the follow-ups this role cannot close alone. Integrates every module.
