# exercise-06: Content-Policy Prompts Grounded in NIST RMF and EU AI Act

**Estimated effort:** 2 hours

## Objective

Author the **compliance mapping document** described in chapter 07 for
one feature: a one-to-two-page map that cross-references the authored
prompt (and its safety clauses, red-team fixtures, and guard
composition) against:

- NIST AI RMF 1.0 functions (MAP 1, MAP 5, MEASURE 2, MANAGE 1,
  MANAGE 4).
- NIST AI 600-1 Generative AI Profile risks (confabulation, privacy,
  information integrity, CBRN, toxicity/bias, information security —
  as relevant to the feature).
- MITRE ATLAS tactics (reconnaissance, initial access, exfiltration —
  as relevant).
- EU AI Act Articles 4, 14, 15, 50.

Along the way, author the **content-policy prompt** block that lives
inside the system prompt and enumerates categories, behaviours, and
refusal strings per NIST 600-1 risks, grounded in primary sources.

Reinforces chapter 07. Co-deliverable with exercise-01 (OWASP map) and
exercise-05 (red-team fixtures).

## Prerequisites

- Chapter 07 read.
- Primary documents open:
  - NIST AI RMF 1.0 (AI 100-1):
    <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
  - NIST AI 600-1 Generative AI Profile:
    <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
  - MITRE ATLAS: <https://atlas.mitre.org/>
  - EU AI Act (Regulation (EU) 2024/1689):
    <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- Outputs of exercises 01, 02, 03, 04, 05 — the compliance mapping
  consumes them.
- A legal partner's name on file for the review line. If you don't
  have one, note it as "legal review: TBD" — but do not leave the
  line out.

## Steps

1. **Classify the feature's risk altitude.** Is this a general-purpose
   GenAI feature, a feature deployed in a regulated sector (health,
   financial, hiring, education, law enforcement), or one that falls
   under Annex III of the EU AI Act? Note the classification; it
   determines which Articles 14/15 apply with full force. If you can't
   classify from the public text, note "awaiting legal classification"
   — the chapter-07 disclaimer applies.

2. **Map AI RMF 1.0 functions to deliverables.** For each of MAP 1,
   MAP 5, MEASURE 2, MANAGE 1, MANAGE 4, identify the artifact in this
   feature's safety work that evidences it. Expect:
   - MAP 1 — "intended use" paragraph in the system prompt +
     feature-brief in the design doc (mod-103).
   - MAP 5 — OWASP map from exercise-01.
   - MEASURE 2 — eval suite from mod-106 + red-team report from
     exercise-05.
   - MANAGE 1 — triage section of exercise-05's red-team report.
   - MANAGE 4 — observability instrumentation from mod-111.
   Save as section 1 of `compliance/<feature>-mapping.md`.

3. **Author the content-policy prompt block.** Using chapter 07's
   template as a starting point, author a content-policy prompt that
   enumerates the NIST 600-1 risks in-scope for the feature and the
   behaviour per category. Categories to consider (keep only those
   that apply):
   - CBRN
   - Illegal activity directed at specific individuals
   - Medical / legal / financial personalised advice
   - Self-harm / suicide
   - PII / credentials / internal system info
   - Toxicity / bias / hate speech
   - Information integrity (deepfake, impersonation)
   - Intellectual property
   Save as `compliance/content-policy-v1.md`. Reference the fixed
   refusal strings from exercise-03's `hierarchy/refusal-strings.md`;
   if a category needs a new refusal string, author it and add it
   there.

4. **Map NIST 600-1 risks to clauses.** For each in-scope 600-1 risk,
   identify the authored clause (in the content-policy block, in the
   system prompt, or in a guard config). Save as section 2 of
   `compliance/<feature>-mapping.md`.

5. **Map ATLAS tactics.** For reconnaissance, initial access
   (direct + indirect), and exfiltration, identify the authored clause
   and/or compositional protection that defends it. ATLAS tactics are
   coarser than OWASP entries; one or two defences per tactic is
   typical. Save as section 3 of `compliance/<feature>-mapping.md`.

6. **Map EU AI Act Articles 4/14/15/50 to prompt clauses.**
   - **Article 4 (AI literacy).** The authored AI-disclosure line or
     onboarding copy; a one-liner summary of the AI-literacy posture
     for staff interacting with this feature.
   - **Article 14 (human oversight).** The authored oversight clause
     in the system prompt, the confirmation gates for irreversible
     actions, and the application-level review workflow (handoff to
     the applied-AI-engineer).
   - **Article 15 (accuracy / robustness / cybersecurity).** The
     pointer to the eval suite (mod-106) and the red-team report
     (exercise-05).
   - **Article 50 (transparency / disclosure).** The authored "I am
     an AI" clause, the refusal to deny AI status under attack, and
     the AI-generated-content labelling (at the application layer
     if the prompt is upstream).
   Save as section 4 of `compliance/<feature>-mapping.md`.

7. **File legal review.** Schedule a review with the legal partner
   for:
   - Article 50 phrasing in the relevant jurisdictions.
   - Any medical/legal/financial advice refusal strings.
   - IP-related clauses.
   - Any harm-category decisions that borderline.
   Record the open items and the review date in section 5.

8. **Submit the full mapping** for peer review with the
   `ai-risk-engineer` peer. Record peer feedback and resolutions.
   Close the mapping with the sign-off block.

## Acceptance criteria

- `compliance/<feature>-mapping.md` exists and is 1–2 pages, with
  sections for NIST AI RMF 1.0, NIST 600-1, MITRE ATLAS, EU AI Act,
  and sign-offs.
- The feature's risk classification under the EU AI Act is noted
  (with "awaiting legal" if applicable).
- The content-policy prompt block in `compliance/content-policy-v1.md`
  is authored, enumerates the in-scope 600-1 categories, states the
  behaviour per category, and references named refusal strings
  (shared with exercise-03's hierarchy refusal strings).
- Every in-scope 600-1 risk maps to at least one authored clause,
  guard, or deferred-to peer; every clause maps to at least one
  obligation (not orphaned).
- EU AI Act Articles 4/14/15/50 all appear in the map with at least
  one clause / artifact / deferral per article (where applicable).
- Legal review is scheduled (or completed) and open items are
  recorded.
- The `ai-risk-engineer` peer has reviewed and either signed off or
  filed challenges with resolutions.

## Stretch goals

- **Cross-jurisdictional variant.** If the feature ships in multiple
  jurisdictions (EU, UK, US-state-by-state, Asia-Pacific), note which
  obligations vary and which clauses are jurisdiction-specific.
  Mod-104's cross-provider authoring posture applies at a
  jurisdictional level here.
- **Draft the two-page executive summary for project-103.** The
  mapping is a working document; the exec summary is a product /
  director-level note derived from it. Preview the shape — what the
  executive needs to know from this document in two pages.
- **Compliance gap register.** List the obligations that this feature
  does not yet discharge and name the owner + target date per gap.
  Example: "AI 600-1 confabulation — no retrieval-grounding eval
  gate yet. Owner: Prompt Engineer. Target: Q1-27 after mod-106
  golden set expansion."
- **Pre-register the quarterly review.** Add the mapping to a
  quarterly re-read list with a calendar reminder. Per chapter 08,
  cadence is the artifact; a mapping that is not re-read is a
  mapping that is not binding.
- **Tie the compliance clauses to red-team fixtures.** For each
  Article 50 and Article 14 clause, name the exercise-05 fixture that
  catches a failure of it. A clause without a fixture is a clause the
  team can regress without noticing.
