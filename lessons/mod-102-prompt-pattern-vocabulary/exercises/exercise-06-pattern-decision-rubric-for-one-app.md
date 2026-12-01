# exercise-06: Pattern Decision Rubric for One Application

**Estimated effort:** 2 hours

## Objective

Take the generic pattern decision rubric from chapter 07 and *specialise it to one concrete application*. The deliverable is a one-page rubric you would pin above your desk when authoring prompts for that application — written in its vocabulary, scoped to its failure modes, and ordered by the patterns that actually earn their keep in that domain.

This is the capstone for mod-102: everything up to here has been building vocabulary; this exercise forces you to apply that vocabulary to one feature surface and defend the choices you encoded.

Reinforces chapter 07 ("The Pattern Decision Rubric"). Closes mod-102. Fed forward into mod-103 (spec authoring), mod-105 (change-note vocabulary), mod-110 (prompt design docs), and every capstone project.

## Prerequisites

- Finished all seven chapters of this module.
- Finished mod-101 chapter 07 and exercise-05 — you already have a *scope contract* for one application. If possible, reuse the same application here so your mod-101 scope contract and your mod-102 rubric reference the same feature.
- Have in mind one LLM-powered application whose feature surface you understand well enough to list its distinct prompt-shaped sub-features. Candidates in order of ease:
  1. An application at your current / recent employer with 3–6 distinct prompt-shaped features.
  2. A side project with similar scope.
  3. A publicly-documented AI product (e.g., Linear's AI features, Notion AI, Shopify Sidekick, Cursor, GitHub Copilot Chat) where you can enumerate the features from public write-ups.
  4. The fallback refund-assistant/support-triage example used in mod-101, extended with details of your own invention. Use only if (1)–(3) are unavailable.

## Steps

1. **Fix the application and enumerate its prompt-shaped features.** In `notes/06-rubric.md`, open with a one-sentence application description and a bulleted list of 3–6 distinct prompt-shaped features. Examples: "AI meeting-summariser," "AI action-items extractor," "AI draft-reply generator," "AI incident triage," "AI retrieval-grounded QA."

2. **For each feature, name the task shape.** In a table, list: feature name; input shape; output shape; latency budget (user-facing / batch); primary success metric. This is the context the rubric will be specialised against.

3. **Produce the specialised rubric.** Rewrite the chapter-07 rubric as a table with the following columns:
   - *Observation on the feature.* Named failure mode or trigger ("summariser misses action items," "triage model mis-labels the `high` urgency class," "incident reply drops the ticket id").
   - *Pattern to try next (with primary source citation).*
   - *Specific application-level reasoning on why* (half a sentence tying to the feature's actual failure mode, not the generic one).
   - *Cost added* (tokens / calls / latency / observability tax).
   - *Fallback.*

   Order rows top-to-bottom in the sequence you would actually try them for this application. Expect 12–20 rows across the feature set.

4. **Highlight application-specific overrides.** The generic rubric says "try zero-shot CoT before few-shot CoT" because the former is cheaper. Your application may have a reason to flip that default (strict output shape, latency budget, provider constraint). Call out at least two places where your application-specific rubric diverges from the generic rubric, with a one-sentence reason each.

5. **List the patterns you would *not* reach for** on this application, with a one-sentence reason each. Common candidates: Tree-of-Thoughts (too expensive for real-time features); Reflexion (no external oracle in this domain); many-shot (corpus doesn't exist); automatic prompt optimisation (deferred until the eval surface matures).

6. **Add the scope-boundary annotations.** For each row that crosses into another role's territory (ReAct, chaining, many-shot, APE), add a "co-owned with" / "defers to" annotation naming the peer role. This ties mod-102 back to mod-101's scope contract.

7. **Write the usage story.** Append a short section: "How I would use this rubric when a new feature lands." Narrate one hypothetical incident: PM reports "the summariser is dropping action items." Walk through the rubric: which row do you reach for first, what do you measure, what do you change, how do you record it in the change note.

8. **Pressure-test.** Append "Five surprises this rubric should survive" — pick five plausible future events (a new reasoning model drops; a provider changes pricing; retrieval starts returning stale docs; a jailbreak surfaces; a UX redesign cuts the latency budget in half) and for each, note which row of the rubric changes, if any. If the rubric is too brittle, revise it.

9. **Pitch it.** Explain the rubric to a colleague, rubber duck, or recording in under 5 minutes. If the pitch takes longer, the rubric is not compressed enough.

## Acceptance criteria

- `notes/06-rubric.md` contains:
  - The application description and feature enumeration.
  - The task-shape table (one row per feature).
  - The specialised rubric table (12–20 rows), ordered top-to-bottom in the sequence you would actually try.
  - At least two application-specific overrides vs. the generic rubric, each with a one-sentence reason.
  - At least three patterns explicitly excluded, each with a one-sentence reason.
  - Scope-boundary annotations on every chain / tool / optimisation row.
  - A usage-story narrative.
  - A five-surprises pressure test.
- Every pattern row cites its primary source (Prompt Report family + first-author / year / arXiv).
- The rubric fits on one screen (roughly one page of markdown) when rendered.
- The pitch runs under 5 minutes.

## Stretch goals

- **Second application, then diff.** Produce the same rubric for a second, different application (e.g., your first is a chat assistant; your second is a batch-processing pipeline). Diff the two rubrics. What rows are the same? What rows differ, and *why* — latency budget, task shape, ops needs? The generalisable template emerges from the diff.
- **Share with a peer role.** Walk the rubric through with an applied-AI engineer, a context engineer, or a product manager on the application. Capture their feedback: which rows do they push back on, which deferrals do they want to reframe, which patterns do they want added. Log each disagreement.
- **Compare to a public writeup.** Find a public blog post from an AI-native company about how they prompt their equivalent feature (Linear, Shopify, Notion, Brex's [prompt-engineering guide](https://github.com/brexhq/prompt-engineering)). Which patterns do they lead with? Does their implicit rubric match yours? Where does yours disagree, and why?
- **Fold into your prompt registry.** When you set up a prompt registry in mod-105, make this rubric the "pattern decisions" section of the per-feature README or spec. The rubric becomes a living artifact, not a one-off exercise.
