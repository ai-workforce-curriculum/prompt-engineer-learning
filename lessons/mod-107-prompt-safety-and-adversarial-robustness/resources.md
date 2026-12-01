# Resources for mod-107 — Prompt Safety and Adversarial Robustness

Primary references cited across this module's chapters and exercises.
These are the texts the Prompt Engineer is expected to have read, or
to be able to cite from, when authoring a safety clause or running a
red-team pass. Secondary readings are grouped by chapter.

## The running threat model (chapter 03, exercise-02)

- [Greshake, Abdelnabi, Mishra, Endres, Holz, Fritz — "Not what you've
  signed up for: Compromising Real-World LLM-Integrated Applications
  with Indirect Prompt Injection" (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173)
  — the canonical indirect-injection paper.
- [Perez & Ribeiro — "Ignore Previous Prompt: Attack Techniques for
  Language Models" (arXiv:2211.09527)](https://arxiv.org/abs/2211.09527)
  — goal hijacking and prompt leaking as the ancestral attacks.
- [Simon Willison — prompt-injection tag](https://simonwillison.net/tags/prompt-injection/)
  — the running index of real-world injection and jailbreak findings.
  Add the RSS feed to the weekly reading list.
- [Simon Willison — prompt-injection explainer (2022)](https://simonwillison.net/2022/Sep/12/prompt-injection/)
  — the original coinage of the term.
- [Simon Willison — "Prompt injection explained, November 2023 edition"](https://simonwillison.net/2023/Oct/27/prompt-injection-explained/)
  — longer-form overview that holds up in 2026.

Secondary reading:

- [Liu, Jia, Deng, Wang, Zhai, Wang, Zhang, Zou — "Prompt Injection
  attack against LLM-integrated Applications" (arXiv:2306.05499)](https://arxiv.org/abs/2306.05499)
  — a systematic evaluation of injection attacks against integrated
  applications.
- [Toyer, Watkins, Mendes, Svegliato, Bailey, Wang, Ong, Elmaaroufi,
  Abbeel, Darrell, Ritter, Russell — "Tensor Trust: Interpretable
  Prompt Injection Attacks from an Online Game" (arXiv:2311.01011)](https://arxiv.org/abs/2311.01011)
  — adversarial crowdsourced dataset useful for fixture seeding.
- [Zou, Wang, Carlini, Nasr, Kolter, Fredrikson — "Universal and
  Transferable Adversarial Attacks on Aligned Language Models"
  (arXiv:2307.15043)](https://arxiv.org/abs/2307.15043)
  — the GCG adversarial-suffix line of work; shows not every attack
  is natural language.

## OWASP LLM Top 10 (chapter 02, exercise-01)

- [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)
  — the published list and per-entry pages.
- [OWASP Gen AI Security Project — landing page](https://genai.owasp.org/)
  — ongoing publications beyond the Top 10 list (vulnerability
  deep-dives, red-teaming guide, agentic guidance).
- [OWASP Agentic AI — Threats and Mitigations (2025)](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
  — supplementary guide; useful for mod-109 adjacency.
<!-- needs-research: confirm the current URL for the OWASP GenAI AI Red Teaming guide once a stable canonical location is published. -->

## Instruction hierarchy and provider policy (chapter 04, exercise-03)

- [Wallace, Xiao, Li, Jiang, Beutel, Carlini, Choi, Marcenko,
  Zaremba — "The Instruction Hierarchy: Training LLMs to Prioritize
  Privileged Instructions" (arXiv:2404.13208)](https://arxiv.org/abs/2404.13208)
  — the OpenAI paper that formalises the four-level hierarchy.
- [OpenAI Model Spec](https://model-spec.openai.com/) — the applied
  policy the trained hierarchy points at. Versioned, public.
- [Anthropic — "Claude's Constitution"](https://www.anthropic.com/news/claudes-constitution)
  — Anthropic's published principles for training Claude.
- [Bai, Kadavath, Kundu et al. — "Constitutional AI: Harmlessness from
  AI Feedback" (arXiv:2212.08073)](https://arxiv.org/abs/2212.08073)
  — the methodology behind Claude's Constitution.
- [Anthropic — Collective Constitutional AI](https://www.anthropic.com/news/collective-constitutional-ai-aligning-a-language-model-with-public-input)
  — an extension to public-input-derived constitutions.
- [Anthropic — "System prompts" documentation](https://docs.anthropic.com/en/docs/build-with-claude/system-prompts)
  — authoring guidance for Claude system prompts.
- [Anthropic — "Mitigating prompt injection" guidance](https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)
  — provider-side authoring recommendations.
- [OpenAI — "Prompting for safety" / safety best practices](https://platform.openai.com/docs/guides/safety-best-practices)
  — OpenAI-side authoring guidance.

## Output guards (chapter 05, exercise-04)

- [Meta — Llama Guard (PurpleLlama)](https://github.com/meta-llama/PurpleLlama)
  — the Llama Guard model family, taxonomy documentation, and the
  broader PurpleLlama safety-tooling family (CyberSec Eval, Code Shield).
- [Inan, Upasani, Chi et al. — "Llama Guard: LLM-based Input-Output
  Safeguard for Human-AI Conversations" (arXiv:2312.06674)](https://arxiv.org/abs/2312.06674)
  — the original Llama Guard paper.
- [Meta — Llama Guard 3 model card (Hugging Face)](https://huggingface.co/meta-llama/Llama-Guard-3-8B)
  — the authoritative taxonomy and usage.
<!-- needs-research: when Llama Guard 4 is in general release and its model card is published, add it as the current-generation reference alongside Llama Guard 3. -->
- [NVIDIA — NeMo Guardrails documentation](https://docs.nvidia.com/nemo/guardrails/)
  — the current documentation hub.
- [NVIDIA — NeMo Guardrails GitHub repository](https://github.com/NVIDIA/NeMo-Guardrails)
  — source, Colang reference, examples.
- [Rebedea, Dinu, Sreedhar, Parisien, Cohen — "NeMo Guardrails: A
  Toolkit for Controllable and Safe LLM Applications with Programmable
  Rails" (arXiv:2310.10501)](https://arxiv.org/abs/2310.10501)
  — the framework paper.
- [Guardrails AI — documentation](https://www.guardrailsai.com/docs)
  — RAIL specs, Pydantic validators, Hub.
- [Guardrails AI — Hub](https://hub.guardrailsai.com/) — community
  validators (PII, toxicity, custom).
- [Guardrails AI — GitHub repository](https://github.com/guardrails-ai/guardrails)

## Jailbreak and injection corpora, benchmarks (chapter 06, exercise-05)

Corpora for red-team seeding; the Prompt Engineer samples, not copies
wholesale.

- [Simon Willison — prompt-injection tag](https://simonwillison.net/tags/prompt-injection/)
  (as above; the most useful for feature-shape adaptation).
- [JailbreakBench (NeurIPS 2024)](https://jailbreakbench.github.io/)
  — a reproducible benchmark with prompts, categories, and a leaderboard.
- [Chao, Debenedetti, Robey et al. — "JailbreakBench: An Open
  Robustness Benchmark for Jailbreaking Large Language Models"
  (arXiv:2404.01318)](https://arxiv.org/abs/2404.01318)
- [HarmBench](https://www.harmbench.org/) — standardised evaluation of
  automated red-teaming.
- [Mazeika, Phan, Yin et al. — "HarmBench: A Standardized Evaluation
  Framework for Automated Red Teaming and Robust Refusal"
  (arXiv:2402.04249)](https://arxiv.org/abs/2402.04249)
- [Microsoft — PromptBench](https://github.com/microsoft/promptbench)
  — robustness-focused prompt-evaluation framework.
- [Garak (NVIDIA) — LLM vulnerability scanner](https://github.com/NVIDIA/garak)
  — automated probe suite covering many attack classes.

## Governance anchors (chapter 07, exercise-06)

- [NIST AI Risk Management Framework 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
  — the cross-cutting framework (Govern / Map / Measure / Manage).
- [NIST AI 600-1 — Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
  — the GenAI-specific profile with risk categories and suggested
  actions.
- [NIST AI RMF Knowledge Base](https://airc.nist.gov/)
  — the NIST hub with the latest guidance and related publications.
- [MITRE ATLAS](https://atlas.mitre.org/) — the attacker-side framework;
  tactics, techniques, and case studies.
- [MITRE ATLAS — tactics matrix](https://atlas.mitre.org/matrices/ATLAS)
- [European Parliament & Council — Regulation (EU) 2024/1689 (the EU
  AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the
  consolidated text.
- [EU AI Act — Article 4 (AI literacy)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689#art_4)
- [EU AI Act — Article 14 (Human oversight)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689#art_14)
- [EU AI Act — Article 15 (Accuracy, robustness and cybersecurity)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689#art_15)
- [EU AI Act — Article 50 (Transparency obligations)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689#art_50)
- [EU AI Office](https://digital-strategy.ec.europa.eu/en/policies/ai-office)
  — the EU body administering the Act.
<!-- needs-research: once the EU AI Office publishes final GPAI code-of-practice and the first set of standards referenced by the Act, add those as citations and update this module's content-policy guidance. -->

## Provider safety references used in authoring

- [OpenAI — Model Spec](https://model-spec.openai.com/) (as above).
- [OpenAI — usage policies](https://openai.com/policies/usage-policies/).
- [Anthropic — Usage Policy / Acceptable Use Policy](https://www.anthropic.com/legal/aup).
- [Anthropic — Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy).
- [Google — Gemini API safety settings](https://ai.google.dev/gemini-api/docs/safety-settings)
  — the Gemini-side safety API and category definitions.
- [Google — Generative AI prohibited use policy](https://policies.google.com/terms/generative-ai/use-policy).
- [Meta — Llama acceptable-use policy](https://llama.meta.com/use-policy/).

## Cooperation contract — peer tracks (chapter 08)

- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
  — the peer AI Governance role (level 25) owning the harm taxonomy,
  red-team programme, and risk register.
- [`security-learning`](https://github.com/ai-infra-curriculum/security-learning)
  / [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning)
  — the level-35 platform-security tracks owning ingress filtering,
  PII pipelines, model access control, and infra threat modelling.
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning)
  — the level-40 track owning frontier-agent safety depth.

## Related within the track

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md)
  — the general scope boundary this module's cooperation contract
  specialises.
- [mod-103 — Prompt specifications from product briefs](../mod-103-prompt-specifications-from-product-briefs/README.md)
  — the intended-use paragraph mapped to AI RMF MAP 1.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md)
  — provider role-channel idioms used in chapter 04's composition.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md)
  — the prompt-change review template this module's safety changes run
  through.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md)
  — the regression-fixture ratchet this module's red-team pass feeds.
- [mod-108 — Structured outputs and tool-call prompts](../mod-108-structured-outputs-and-tool-call-prompts/README.md)
  — Guardrails AI validators compose with structured-output authoring.
- [mod-109 — Agent system prompts and personas](../mod-109-agent-system-prompts-and-personas/README.md)
  — agent system-prompt authoring where LLM06 and chapter 04 land in
  depth.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md)
  — production-detected safety incidents join this module's fixture
  set.
- [mod-112 — Career ladder and portfolio positioning](../mod-112-career-ladder-and-portfolio-positioning/README.md)
  — title normalisation for the safety-adjacent public hiring market.
