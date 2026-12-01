# Resources for mod-111 — Prompt Observability and Incident Review

Primary and secondary references cited across this module's
chapters and exercises. All external links are to live resources
at the time of authoring; the module expects these to be the
starting point for a reading ledger the Prompt Engineer keeps
updated.

## The standard — OpenTelemetry GenAI semantic conventions (chapters 02, 04)

- [OpenTelemetry — Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
  — authoritative spec for the `gen_ai.*` attribute namespace and
  span-event names. Marked experimental; pin a version.
- [OpenTelemetry — General trace semantic conventions](https://opentelemetry.io/docs/specs/semconv/general/trace/)
  — the spec the GenAI section extends.
- [OpenTelemetry — General attributes](https://opentelemetry.io/docs/specs/semconv/general/attributes/)
  — resource attributes (`service.name`, `deployment.environment`)
  the exercise-01 configuration uses.
- [OpenTelemetry — Specification](https://opentelemetry.io/docs/specs/otel/)
  — the base spec (trace, metrics, logs).
- [OpenInference semantic conventions (Arize)](https://github.com/Arize-ai/openinference)
  — the parallel LLM telemetry convention Phoenix speaks
  natively; chapter 02 §"OpenInference — a related convention."

<!-- needs-research: once the OTel GenAI spec moves from
     experimental to stable, replace the version-pin guidance in
     chapter 02 with a specific stable-version anchor. -->

## Observability platforms (chapter 03, exercises 01–03)

### LangSmith

- [LangSmith — Documentation home](https://docs.smith.langchain.com/)
- [LangSmith — Observability](https://docs.smith.langchain.com/observability)
- [LangSmith — Evaluation](https://docs.smith.langchain.com/evaluation)
- [LangSmith — Tracing concepts](https://docs.smith.langchain.com/observability/concepts)

### Langfuse

- [Langfuse — Documentation home](https://langfuse.com/docs)
- [Langfuse — Tracing](https://langfuse.com/docs/tracing)
- [Langfuse — Prompt management](https://langfuse.com/docs/prompts/get-started)
- [Langfuse — OpenTelemetry integration](https://langfuse.com/docs/opentelemetry/get-started)
- [Langfuse — GitHub repository](https://github.com/langfuse/langfuse)

### Arize Phoenix

- [Arize Phoenix — Documentation home](https://docs.arize.com/phoenix)
- [Arize Phoenix — GitHub repository](https://github.com/Arize-ai/phoenix)
- [Arize Phoenix — Tracing](https://docs.arize.com/phoenix/tracing/llm-traces)
- [Arize Phoenix — Evaluation (arize-phoenix-evals)](https://docs.arize.com/phoenix/evaluation/concepts-evals/llm-as-a-judge)

<!-- needs-research: confirm the current URLs for Phoenix
     "tracing/llm-traces" and the Phoenix evaluation concepts
     page; Phoenix docs have reorganised more than once and the
     canonical URLs may have moved. -->

## Post-incident retrospective references (chapter 06)

- [Google SRE Book — "Postmortem Culture: Learning from Failure"](https://sre.google/sre-book/postmortem-culture/)
  — the canonical blameless-retro reference the chapter adopts.
- [Google SRE Workbook — "Postmortem Culture"](https://sre.google/workbook/postmortem-culture/)
  — the companion chapter in the SRE Workbook.
- [PagerDuty — Post-mortem process](https://response.pagerduty.com/after/post_mortem_process/)
  — operational template; the chapter's timing baseline.
- [John Allspaw — "Blameless PostMortems and a Just Culture"](https://www.etsy.com/codeascraft/blameless-postmortems/)
  — foundational practitioner essay on blameless retros from
  Etsy's engineering blog.

<!-- needs-research: add incident.io's writing on post-incident
     and Lorin Hochstein's retro essays once canonical URLs
     verified. -->

## Public prompt incidents — tabletop source material (chapter 09, exercise 05)

- [OECD.AI — AI Incidents Monitor](https://oecd.ai/en/incidents)
  — the canonical registry of AI incidents; the "corpus to draw
  drills from" chapter 09 names.
- [Moffatt v. Air Canada, 2024 BCCRT 149](https://canlii.ca/t/k2spq)
  — primary ruling for the Air Canada chatbot refund-policy
  incident.
- [Guardian — "Air Canada ordered to pay customer who was misled by airline's chatbot"](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit)
  — accessible secondary coverage.
- [Guardian — "DPD AI chatbot swears, calls itself 'useless' and criticises delivery firm"](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm)
  — primary reporting for the DPD chatbot incident.
- [Business Insider — "A Chevrolet dealer added ChatGPT to its website. Then someone used it to trick the bot into offering a $58,195 SUV for $1"](https://www.businessinsider.com/chevy-chatbot-chatgpt-dealership-cheap-deal-car-2023-12)
  — primary reporting for the Chevrolet of Watsonville "sell for
  $1" incident.
- [The Markup — "NYC's AI Chatbot Is Lying About City Laws and Regulations"](https://themarkup.org/news/2024/03/29/nycs-ai-chatbot-is-lying-about-city-laws-and-regulations)
  — primary reporting for the NYC MyCity chatbot incident.
- [Simon Willison — "prompt injection" tag](https://simonwillison.net/tags/prompt-injection/)
  — running catalogue of real prompt-injection discoveries.
- [MITRE ATLAS](https://atlas.mitre.org/)
  — attacker-TTP knowledge base; parallel reference to
  MITRE ATT&CK for AI systems.

<!-- needs-research: add additional named public incidents as
     they are URL-citable from the OECD.AI monitor and primary
     sources. Candidates to confirm: Samsung internal-code paste
     into ChatGPT (2023), Microsoft Bing "Sydney" launch
     behaviour (Feb 2023), various agent-escape write-ups. -->

## Eval harness and prompt-ops platforms (chapter 07 companion)

The platforms this module's trace output is fed back into for the
regression ratchet. mod-106's `resources.md` is the primary
bibliography; the entries here are the ones whose observability
integrations matter directly.

- [Promptfoo — documentation](https://www.promptfoo.dev/docs/intro/)
- [Promptfoo — GitHub Action](https://github.com/promptfoo/promptfoo-action)
- [Braintrust — documentation](https://www.braintrust.dev/docs)
- [Humanloop — documentation](https://humanloop.com/docs)

## Boundaries with peer roles (chapter 08)

- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
  (peer, L30, AI Engineering) — the eval-platform peer. Chapter
  08 boundary.
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
  (L20, AI Engineering) — the SDK / app peer. Chapter 08
  boundary.
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
  (peer, L30, AI Engineering) — the feature-build peer.
- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning)
  (peer-up altitude, L30, AI Engineering) — context / retrieval
  boundary when the retro points upstream.
- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
  (peer, L25, AI Governance) — guardrail-rule authorisation and
  risk-register escalation.
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning)
  (L40, AI Governance) — frontier-tier escalation for
  agent-shaped incidents.

## Governance anchors

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)
  — shared vocabulary for control framing in the retro.
- [NIST Generative AI Profile (AI 600-1)](https://airc.nist.gov/docs/NIST.AI.600-1.GenAI-Profile.pdf)
  — GenAI-specific control companion.
- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
  — Article 50 (user-facing disclosure) relevant to the
  Air Canada-shaped incident class.
- [MIT AI Risk Repository](https://airisk.mit.edu/)
  — cross-harm taxonomy reference used alongside OECD.AI.

## Related within the track

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md)
  — the broader ownership scope chapter 08 operationalises.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md)
  — the model-ID pinning discipline pin 2 depends on.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md)
  — the registry the `app.prompt.revision` pin resolves to.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md)
  — chapter 07's regression ratchet feeds mod-106 §6; the
  cooperation contract with `ai-eval-engineer` (mod-106 §7)
  interlocks with chapter 08.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md)
  — the injection-corpus discipline that feeds the drills in
  chapter 09.
- [mod-108 — Structured outputs and tool-call prompts](../mod-108-structured-outputs-and-tool-call-prompts/README.md)
  — the output-contract discipline a bad-trace pin-4 diff lands
  against.
- [mod-109 — Agent system prompts and personas](../mod-109-agent-system-prompts-and-personas/README.md)
  — agent-trajectory eval boundary on multi-turn traces.
- [mod-110 — Cross-functional prompt collaboration](../mod-110-cross-functional-prompt-collaboration/README.md)
  — the design doc that each retro cites and updates (§11 change
  log).
- [mod-112 — Career ladder and portfolio positioning](../mod-112-career-ladder-and-portfolio-positioning/README.md)
  — the drill log, retro records, and fixtures as compounding
  portfolio artifacts.
