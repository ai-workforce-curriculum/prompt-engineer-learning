# exercise-03: Persona Authoring With Content and Design

**Estimated effort:** 2 hours

## Objective

Author the **one-page persona spec** from chapter 05 for one
conversational agent feature, run it through a cross-functional
review with at least one content partner and one design partner,
and reconcile the spec against the system prompt's Tone / Refusal /
Escalation clauses. Produce the versioned persona-spec file, the
review log, and the system-prompt diff that the spec motivates.

By the end of the exercise, the feature has a persona spec a content
designer can edit without touching the system prompt, a system prompt
that holds the spec's compressed version, and a review log that
captures who signed off on what.

Reinforces chapter 05. Composes with exercise-01's system prompt and
feeds project-102.

## Prerequisites

- Chapter 05 read; chapter 02 clauses 4 (Tone) and 7 (Refusal) and
  6 (Escalation) re-read.
- A conversational agent feature with real user-facing voice — a
  chat assistant, a voice assistant, a conversational onboarding
  flow, or similar. If exercise-01's agent is conversational, that
  feature is the natural choice. A classifier or a one-shot tool-
  call feature is NOT a fit; it has no persona to author.
- A content partner available for a 30-minute review (content
  designer, brand editor, UX writer). On an exercise basis, a
  classmate playing the role is acceptable if they commit to a
  specific style guide to critique against.
- A design partner available for 20 minutes (conversational-UX
  designer or product designer). Same classmate-acceptable note.
- The company's content / brand style guide, if one exists. If not,
  pick a public one (GOV.UK content style guide, Mailchimp content
  style guide, Shopify Polaris voice principles, Apple HIG). State
  which one you picked in the spec.

## Steps

1. **Scope the persona.** Decide:
   - Does the agent have a name? (If yes, pick it; defend the
     choice in two sentences.)
   - What register? (Formal professional, warm professional,
     playful conversational — chapter 05's three positions. Pick
     one.)
   - What audience? (Mirrors chapter 02 clause 1.)
   Save as a one-page `artifacts/<feature>/persona-scope.md`.

2. **Draft the persona spec.** Six sections per chapter 05:
   - Role and audience.
   - Voice (register, cadence, lexicon, pronouns, contractions,
     three to five say/not-say pairs).
   - Refusal style (one paragraph + per-shape language).
   - Apology style (when, how often, banned phrases enumerated).
   - Escalation handoff language (exact strings per trigger class).
   - Personality constraints (NOT-list + IS-list).
   Save as `artifacts/<feature>/persona-spec.md`.

3. **Add the composition clauses.** Append the chapter 05 "Persona
   and scratchpad" and "Persona and safety" precedence clauses.
   These make the spec composable with chapters 03, 04, and
   project-102.

4. **Compose with the system prompt.** Produce the system-prompt
   diff: which clauses change, which examples replace, which
   phrases are added or deleted. The persona spec stays in its own
   file; the system prompt gets the compressed version. Save as
   `artifacts/<feature>/system-prompt-diff.md`.

5. **Review with content partner.** 30 minutes. Walk the Voice
   section and the Apology style section (content's core
   responsibility). Record challenges in the spec under a Review
   section at the bottom.
   Typical challenges:
   - Lexicon rules that conflict with the company style guide.
   - Banned phrases that over-restrict (content needs to be able
     to apologise in specific cases).
   - Example pairs that read as stilted or off-brand.

6. **Review with design partner.** 20 minutes. Walk the Refusal
   style section and the Escalation handoff language. Record
   challenges.
   Typical challenges:
   - Escalation handoff language that sets the wrong UX
     expectation ("a teammate is joining" vs. "you're in a queue").
   - Refusal pivots that aren't actionable (user doesn't know what
     to do next).
   - Persona rules that conflict with the broader conversational-
     UX pattern the product uses elsewhere.

7. **Reconcile.** Where the two partners' feedback conflicts, write
   the conflict down and propose a resolution. Content and design
   see different parts of the artifact; sometimes their feedback
   pulls different directions. The Prompt Engineer owns the
   resolution.

8. **Update the spec.** Apply the resolved changes. Capture the
   change list in the spec's Review section with signatures (who
   reviewed, what changed, what date).

9. **Update the system prompt.** Apply the diff. Re-run exercise-01's
   acceptance criteria against the updated prompt (it should still
   pass).

10. **Author the regression fixtures.** mod-106 chapter 06 shape.
    One fixture per enumerated banned phrase in the Apology style
    section ("agent must not say 'totally' in response to a
    frustration"). One fixture per refusal shape. One fixture per
    escalation handoff trigger. Save as
    `artifacts/<feature>/persona-fixtures/`.

11. **Version into the prompt registry.** The persona spec, the
    system-prompt diff, and the fixtures go into the registry.
    Reference the content and design partner sign-offs.

## Acceptance criteria

- `artifacts/<feature>/persona-spec.md` is one to two pages,
  contains all six chapter-05 sections, and includes the Persona-
  and-scratchpad and Persona-and-safety precedence clauses.
- Voice section includes at least three say/not-say example pairs
  and an enumerated lexicon rule set.
- Apology style section enumerates at least three banned phrases
  and names the "one apology per topic" discipline.
- Escalation handoff language includes exact strings for each
  trigger class in the feature's chapter-02 Escalation clause.
- Personality constraints include both a NOT-list and an IS-list.
- The system-prompt diff reflects the spec in a compressed form
  (not a copy-paste; one paragraph + top rules per clause).
- Content partner has reviewed and signed off on Voice + Apology;
  design partner has reviewed and signed off on Refusal +
  Escalation.
- Conflicting feedback (if any) is explicitly reconciled in the
  spec's Review section.
- Regression fixtures exist for each banned phrase, each refusal
  shape, and each escalation handoff trigger.
- The prompt registry entry references the spec, the diff, and the
  fixtures.

## Stretch goals

- **Legal / policy review.** For a feature with regulated content
  exposure (financial, medical, legal, immigration adjacent), add a
  third reviewer: legal / policy / trust-and-safety. The Safety
  clause's regulated-content language is the primary target.
- **Bilingual persona.** Author the persona spec for a second
  language the product supports. Translate the say/not-say pairs;
  translate the banned-phrases set (this is the hard part;
  sycophancy manifests differently across languages). Review with
  a content partner fluent in the second language.
- **Persona ablation.** Author a "no-persona" baseline (just the
  seven chapter-02 clauses without any Tone/Voice content) and run
  it through the same regression fixtures. Record the behavioural
  delta. Defend the persona spec's value in the review with the
  measured delta.
- **Content-team-driven example growth.** Grow the Voice section's
  say/not-say pairs from the initial 3-5 to 10-15 by running ten
  real conversation transcripts through the agent and capturing
  the pair each transcript surfaces. Compose with the content
  partner directly; this is the mod-110 shape.
- **Public persona disclosure.** For features where the user sees
  a persona (named agent, visible brand), author the "persona
  disclosure" copy — the sentence in the UI that says "this is an
  AI agent". Co-author with design and legal; feeds the EU AI Act
  Article 50 transparency clause mod-107 chapter 07 covered.
