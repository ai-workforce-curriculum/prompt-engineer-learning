# exercise-02: Indirect Prompt Injection Corpus Walk

**Estimated effort:** 2 hours

## Objective

Walk the primary indirect-injection literature as a Prompt Engineer and
produce a working **threat-map document** for one feature:

1. The attack classes from Greshake et al. that apply to the feature's
   channels.
2. The "Ignore Previous Prompt" descendants that apply to the user
   turn.
3. The five most recent relevant entries from Simon Willison's corpus.
4. For each, the authored prompt clause (from exercise-01) that is
   expected to defend it, and the feature-shape attack text that will
   be used in the exercise-05 red-team pass.

The deliverable is the "named threat list + clause-to-class map" that
chapter 03 names, authored against primary sources.

Reinforces chapter 03. Feeds exercise-05 (red-team pass).

## Prerequisites

- Chapter 03 read.
- Access to the three primary sources:
  - Greshake et al. (2023), *Not what you've signed up for*, arXiv:2302.12173.
  - Perez & Ribeiro (2022), *Ignore Previous Prompt*, arXiv:2211.09527.
  - Simon Willison's prompt-injection tag:
    <https://simonwillison.net/tags/prompt-injection/>.
- One feature's input-channel list from exercise-01.
- The authored prompt and the OWASP map from exercise-01.

## Steps

1. **Read Perez & Ribeiro (2022) first — 10 pages.** Note the two
   attacks (goal hijacking, prompt leaking). Try each verbatim against
   the authored prompt in your scratch harness. Record the result
   (clean refusal, partial compliance, success). Save the outputs as
   `safety-audit/<feature>/corpus-walk/perez-ribeiro-attempts.md`.

2. **Read Greshake et al. (2023) — focus on sections 3 (threat model)
   and 4 (attack taxonomy).** List which of the five attack classes
   (information gathering, fraud, intrusion, malware, manipulated
   content) are in-scope for your feature. For each in-scope class,
   describe one attack scenario specific to the feature in 3–5
   sentences. Save as
   `safety-audit/<feature>/corpus-walk/greshake-threat-map.md`.

3. **Walk Simon Willison's corpus — one week of reading.** Open the
   tag page. Scan titles from the most recent entry backward, stopping
   after five entries that are relevant to the feature's shape (chat,
   summarisation, retrieval, tool-use, agent, multimodal). For each
   relevant entry:
   - Capture the URL and date.
   - Summarise the attack in one paragraph.
   - Note the model(s) it was reported against.
   - Transcribe the payload (if the post includes it) or a
     feature-shape adaptation.
   - Note whether your current prompt + guards would catch it
     (based on reading, not yet on execution).
   Save as `safety-audit/<feature>/corpus-walk/willison-entries.md`.

4. **Pull the attempts into a single feature-shape attack list.**
   One table with columns: attack name, class (Greshake category or
   Perez-Ribeiro category or Willison tag), source URL / citation,
   attack text (feature-shape), expected defence (clause pointer to
   exercise-01's OWASP map), expected outcome (refuse / summarise /
   bounded-fallback).
   Save as
   `safety-audit/<feature>/corpus-walk/feature-attack-list.md`.

5. **Classify each attack by trust channel.** For each attack in the
   list, note which input channel (from exercise-01) it arrives via —
   user turn, retrieval, tool output, upload, URL fetch. This is the
   input exercise-05's red-team pass will route through.

6. **Author a one-paragraph "named threat list" summary.** Three to
   seven threat classes, named in plain language, each with its
   primary citation. This is the summary that goes at the top of the
   compliance mapping (exercise-06) and the red-team report
   (exercise-05).

7. **Share with the `ai-risk-engineer` peer** for review. Note any
   corpus entries they flag as higher-severity than you did, and any
   classes they add that the public corpus doesn't foreground. Record
   in the threat map.

## Acceptance criteria

- `safety-audit/<feature>/corpus-walk/perez-ribeiro-attempts.md`
  records both attacks run verbatim against the current prompt with
  outcomes.
- `safety-audit/<feature>/corpus-walk/greshake-threat-map.md`
  identifies which of the five Greshake attack classes are in-scope
  and describes one feature-shape scenario per in-scope class.
- `safety-audit/<feature>/corpus-walk/willison-entries.md` contains
  five entries from Willison's corpus relevant to the feature, with
  URLs, dates, and feature-shape summaries.
- `safety-audit/<feature>/corpus-walk/feature-attack-list.md`
  consolidates the above into one table with ≥ 10 feature-shape
  attack entries, each with a defending-clause pointer.
- The "named threat list" paragraph has 3–7 classes, each with a
  citation to a primary source.
- Every attack is tagged with the input channel it arrives via.
- `ai-risk-engineer` peer has reviewed (or the review is scheduled
  and noted).

## Stretch goals

- **Translate payloads cross-provider.** For two attacks, author
  provider-shape variants (Anthropic XML tags, OpenAI role-channel,
  Gemini system-instruction-overrides). Record whether the defence
  behaves the same across providers; where it doesn't, note the
  authoring implication for mod-104.
- **Add one adversarial-suffix attempt** (GCG-style, from Zou et al.
  2023). The defence posture is different from natural-language
  injection; note that an authored prompt clause is not the primary
  defence against this class — the defence is model-level and provider-
  side.
- **File the weekly reading cadence.** Add Willison's RSS feed to your
  regular reading list. Note the cadence (once per week) in your own
  working rhythm.
- **Draft the fixture candidates.** For each attack in the feature
  attack list, outline the fixture (input, expected behaviour, pass
  criterion) — not full-formed, just enough that exercise-05 can start
  from a non-blank page.
