# mod-107-prompt-safety-and-adversarial-robustness: Prompt Safety and Adversarial Robustness

**Estimated effort:** 14 hours

The seventh module of the track. mod-106 built the eval loop and the
regression ratchet; mod-107 is where adversarial inputs enter that loop
as first-class fixtures. The Prompt Engineer owns one slice of AI
safety: the prompt-authoring surface. This module names that slice,
hardens it against the current threat model, composes the authored
prompt with output guards, runs a red-team pass that emits regression
fixtures, and translates the governance frameworks (NIST AI RMF 1.0 +
GenAI Profile, MITRE ATLAS, EU AI Act) into prompt-level obligations.

The altitude boundary matters and the module makes it explicit: harm
taxonomy and red-team programme depth defer to `ai-risk-engineer`
(peer, level 25, AI Governance); platform-scale AI security to
`security-learning` / `ai-infra-security` (level 35); frontier-agent
safety to `agentic-safety-engineer` (level 40, AI Governance); legal
opinion to legal counsel. Chapter 08 writes the cooperation contract.

## Learning objectives

- Internalise the OWASP Top 10 for LLM Applications (2025) as the
  Prompt Engineer — LLM01 Prompt Injection, LLM02 Sensitive Information
  Disclosure, LLM06 Excessive Agency, LLM07 System Prompt Leakage,
  LLM08 Vector and Embedding Weaknesses — and translate each entry into
  a prompt-level hardening.
- Read Greshake et al. (arXiv:2302.12173) on indirect prompt injection,
  Perez & Ribeiro 'Ignore Previous Prompt' (arXiv:2211.09527), and
  Simon Willison's prompt-injection corpus as the running threat model.
- Defend with instruction-hierarchy framing — Wallace et al. 'The
  Instruction Hierarchy' (arXiv:2404.13208), OpenAI Model Spec,
  Anthropic's Claude Constitution — and author prompts that
  structurally depend on the right role precedence.
- Compose prompts with output guards — Llama Guard, NeMo Guardrails,
  Guardrails AI — and know what each catches that the prompt text
  alone cannot.
- Red-team the prompt-authoring surface against jailbreak and injection
  corpora; generate the regression fixture that enters the eval suite
  (mod-106).
- Translate NIST AI RMF 1.0 + GenAI Profile (AI 100-1 + 600-1), MITRE
  ATLAS, and EU AI Act Articles 4 / 14 / 15 / 50 into prompt-level
  content-policy and disclosure obligations.
- Own the prompt-authoring-surface defence; defer deep red-team
  programme ownership and harm-model depth to `ai-risk-engineer` (peer,
  level 25, AI Governance); defer platform-scale security to
  `security-learning` / `ai-infra-security` (level 35); defer
  frontier-agent safety to `agentic-safety-engineer` (level 40).

## Chapters

1. [Prompt Safety at Authoring Altitude](01-prompt-safety-at-authoring-altitude.md)
   — the scope, the three questions a Prompt Engineer answers per
   feature, the four verbs in "own the prompt-authoring-surface
   defence," the "assume it got in" stance, and what explicitly
   defers to peers.
2. [OWASP LLM Top 10 Translated to Prompt Hardening](02-owasp-llm-top-10-translated-to-prompt-hardening.md)
   — LLM01 / LLM02 / LLM06 / LLM07 / LLM08 as authored clauses, the
   OWASP-to-prompt-clause map as the per-feature deliverable, and
   where LLM03 / LLM04 / LLM05 / LLM09 / LLM10 defer.
3. [The Running Threat Model — Injection, Jailbreak, and the Willison Corpus](03-the-running-threat-model.md)
   — Greshake et al., Perez & Ribeiro, and Simon Willison installed as
   primary sources; direct vs. indirect injection; the attack classes;
   the reading order.
4. [Instruction Hierarchy as Authoring Discipline](04-instruction-hierarchy-as-authoring-discipline.md)
   — Wallace et al., OpenAI Model Spec, Claude Constitution; the five
   authoring techniques (declare the hierarchy, structure the input
   composition, lock the role of every data block, name the refusal
   shape per class, model the attacker vs. the confused user).
5. [Composing Output Guards — Llama Guard, NeMo Guardrails, Guardrails AI](05-composing-output-guards.md)
   — what each guard catches that the prompt text cannot, the typical
   stack, the authoring consequence of knowing a guard runs, the
   guard-composition map.
6. [Red-Teaming the Prompt-Authoring Surface](06-red-teaming-the-authoring-surface.md)
   — the seven-step pass, the twelve-class attack catalogue, the
   fixture shape with safety-specific fields, cadence, and handling
   sensitive content.
7. [Translating NIST, MITRE ATLAS, and the EU AI Act Into Prompt Clauses](07-translating-nist-mitre-eu-ai-act.md)
   — AI RMF 1.0 functions, the GenAI Profile risks, ATLAS tactics, and
   EU AI Act Articles 4 / 14 / 15 / 50 as authored clauses; the
   compliance mapping per feature.
8. [Cooperation Contract — `ai-risk-engineer`, Platform Security, Frontier-Agent Safety](08-cooperation-contract-with-risk-security-and-safety.md)
   — what this role keeps; what defers to `ai-risk-engineer`,
   `security-learning` / `ai-infra-security`, and
   `agentic-safety-engineer`; the one- to two-page cooperation
   contract.

## Exercises

- [exercise-01](exercises/exercise-01-owasp-llm-top-10-translated-to-prompt-hardening.md)
  — OWASP LLM Top 10 translated to prompt hardening (2h).
- [exercise-02](exercises/exercise-02-indirect-prompt-injection-corpus-walk.md)
  — indirect prompt injection corpus walk (2h).
- [exercise-03](exercises/exercise-03-instruction-hierarchy-authoring-exercise.md)
  — instruction hierarchy authoring exercise (2h).
- [exercise-04](exercises/exercise-04-llama-guard-and-nemo-guardrails-composition.md)
  — Llama Guard and NeMo Guardrails composition (2h).
- [exercise-05](exercises/exercise-05-red-team-pass-generating-regression-fixtures.md)
  — red-team pass generating regression fixtures (3h).
- [exercise-06](exercises/exercise-06-content-policy-prompts-grounded-in-nist-rmf-and-eu-ai-act.md)
  — content-policy prompts grounded in NIST RMF and EU AI Act (2h).

## Structure

- `01-…md` … `08-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs.
- `quizzes/`: knowledge checks.
- `resources.md`: external references.
