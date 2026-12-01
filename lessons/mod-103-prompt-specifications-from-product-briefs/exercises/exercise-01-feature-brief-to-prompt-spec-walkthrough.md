# exercise-01: Feature Brief to Prompt Spec Walkthrough

**Estimated effort:** 3 hours

## Objective

Take a real product-feature brief — a PRD, a design mock, a Jobs-To-Be-Done statement, or a sample conversation — and author the complete seven-section prompt specification from chapter 01, using the extraction routine from chapter 02 and one pass of the Reynolds & McDonell / Mishra et al. methodology from chapter 03. Produce a spec a cross-functional reviewer could sign on.

This is the chapter-01 / 02 / 03 counterpart exercise. It is the foundation every subsequent exercise in this module builds on. Fed forward into exercise-02 (which hardens the spec against disconfirming evidence), exercise-03 (which negotiates it), and into project-101 and project-103.

Reinforces chapters 01 ("The Prompt Specification Artifact"), 02 ("Reading a Product Brief for Prompt Risk"), and 03 ("Prompt Programming and Instructional Reframing").

## Prerequisites

- Finished chapters 01–03 of this module.
- Finished mod-101 (particularly chapter 05, prompting-as-programming) and mod-102 chapter 01 (the Prompt Report as a controlled vocabulary).
- A text editor and a single target product-feature brief in one of these forms, in order of preference:
  1. A brief you own for a real feature you are shipping.
  2. A brief from an internal team you have permission to use as a case study (anonymise anything proprietary).
  3. A public brief — e.g., a published PRD, a design-system case study, a well-documented open-source AI-powered feature.
  4. A synthetic brief you author from scratch for a feature you understand well. (Lowest signal — prefer one of 1-3.)

The feature does not need to be prompt-shaped in the brief; this exercise is the translation from product altitude to prompt altitude.

## Steps

1. **Pick the feature; capture the brief verbatim.** In `notes/01-feature-brief.md`, paste the brief verbatim at the top. Below it, note its artifact type (PRD / mock / JTBD / conversation / mixed) and whichever metadata is available: author, team, date, target ship window, product surface the feature lives on.

2. **Run the chapter-02 brief-read pass once, cold, without taking notes.** Read the brief through once. Set it aside. Write — from memory — a two-sentence answer to each of: "what is this feature doing?", "for whom?", "what would make it ship-worthy?", "what is in scope and what is explicitly not?" This captures your *first-pass mental model* before any extraction; you will compare against it in step 10.

3. **Draft the task statement.** In `spec/01-prompt-spec.md`, start a seven-section spec. Author one paragraph (3–5 sentences) for the task statement per chapter 01. It must name the task framing (classification / rewrite / triage / summarisation / generation / tool-call / etc.), the product surface, the latency budget (if implied), and the explicit scope of this particular prompt inside the broader feature.

4. **Author the user-intent frame.** If the brief includes a JTBD, use it as the base; rewrite it to be specific enough that an alternative design would *fail* it. If no JTBD exists, author one of your own. Add a one-paragraph context note explaining who the *model's user* is (which may not be the end customer — see the Smart Reply example in chapter 02).

5. **Author the input-variability map.** Four axes explicitly:
   - Input shape (fields, types, length ranges).
   - Input provenance (user-typed / retrieved / system / mixed).
   - Variability axes (language, length, domain, formality, modality, source).
   - Rare-but-real classes the brief does *not* name but production will see.

   Aim for 8-15 bullet points total. Mark each entry's source: "from brief," "inferred from mock," "from your experience," or "assumption pending PM review."

6. **Author the expected outputs + structured-output schema.** Write out the schema as JSON Schema or a Pydantic model in `schemas/<feature>_v0.json` (or `.py`). Include the degenerate-case policy for each predictable failure mode (empty input, out-of-scope input, model refusal). In the spec, name the schema's filename.

7. **Draft the failure-mode inventory (obvious failures only).** Use the taxonomy from chapter 04 as a checklist — walk every category (schema, refusal, scope, hallucination, tone, instruction-following, length, over-helpful, mirroring, injection, degenerate input, multi-turn, locale, PII) and either enter 1-3 rows or mark "N/A for this feature." The subtle-failure pass is exercise-02; here, only the obvious set.

   Each row should have: id, class, one-sentence description, handling policy (prevent-in-prompt / schema-validator / app-code-catches / human-escalate / log-and-ignore), and a pointer to the test case file that will contain the input.

8. **Draft the success criteria.** Write the numeric, dataset-anchored, business-metric-linked, pre-sign-off criteria. Each row: metric name, eval-set id, pass threshold, business metric it is a surrogate for. If the business metric from the brief does not translate cleanly, write the translation gap explicitly and note it as a conversation-1 (PM) agenda item.

9. **Run the chapter-03 reframing pass.** Apply the four Reynolds & McDonell edits (interpreter / task-description / framing / semantics) and the six Mishra et al. reframes (pattern, itemizing, decomposition, restraining, specializing, breakdown) to the draft spec, in order. Keep the edits visible as comments or a change log so a reviewer can see which pass changed what.

10. **Diff your spec against the brief.** In `notes/01-brief-to-spec-diff.md`, produce a two-column table: "in the brief" vs. "in the spec." For every spec entry that does *not* correspond to a brief entry, mark it as one of: *implicit-but-defensible inference*, *scope expansion needing PM sign*, *inferred failure mode needing risk sign*, *inferred output shape needing design sign*, *inferred envelope detail needing engineering sign*. This is the artifact you would bring to the chapter-05 negotiation (exercise-03).

11. **Compare against your step-2 mental model.** Append one paragraph on what the extraction routine *changed* versus what you would have written if you had skipped it. The goal is to internalise which spec sections you under-draft when you skip the routine.

## Acceptance criteria

- `spec/01-prompt-spec.md` has all seven sections populated with real content (no placeholders). The spec is reviewable by someone who has not read the brief.
- `schemas/<feature>_v0.{json,py}` exists and matches the expected-outputs section.
- The task statement names the framing (not "do this thing" but "triage"/"rewrite"/"extract"/etc.) and the model's user explicitly.
- The input-variability map has at least four rare-but-real entries that are *not* in the brief.
- The failure-mode inventory covers at least six distinct classes from the chapter-04 taxonomy.
- Each success-criterion row is numeric, dataset-anchored, and linked to a business metric (or the translation gap is documented).
- The chapter-03 reframing pass is visible as change log or inline comments; at least two of the six Mishra et al. reframes materially changed the spec.
- The brief-to-spec diff in `notes/01-brief-to-spec-diff.md` has at least eight rows, each tagged with a negotiation target (PM / risk / design / engineering / defensible-inference).
- The one-paragraph comparison against your step-2 mental model exists and names at least two sections the routine strengthened.

## Stretch goals

- **Translate the same brief against two different artifact types.** If your brief was a PRD, re-do steps 2–6 pretending you only had the design mock (or vice versa). The two drafts will differ; the comparison teaches you which artifact types feed which spec sections best.
- **Author the spec in both prose and a DSPy / Mirascope signature.** Jump ahead to chapter 07 and write the typed-code surface alongside the prose spec. The exercise there is an isolated pass; here, doing it in parallel teaches the two-surface discipline early.
- **Interview the PM, designer, or engineer (if real).** Replace steps 10's inferred-vs-brief tagging with actual conversation notes. Even one 15-minute conversation surfaces assumptions that would otherwise go into the draft as "defensible inference."
- **Compress the spec to a one-page summary.** Keep the full seven-section artifact, but produce a one-page executive summary that a PM or a director could read in three minutes. mod-110 and project-103 both require the summary form; drafting it now is practice.
- **Rate the brief.** Score the input brief on five dimensions: how much of each spec section it fed, 1-5. Attach your scores at the bottom of `notes/01-feature-brief.md`. Across several briefs this produces a reusable sense of what kind of brief is a strong vs. weak input to prompt-spec authoring.
