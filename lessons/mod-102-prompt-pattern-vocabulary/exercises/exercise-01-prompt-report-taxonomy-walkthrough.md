# exercise-01: Prompt Report Taxonomy Walkthrough

**Estimated effort:** 3 hours

## Objective

Produce an annotated walkthrough of [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608) so that, for the rest of the track, you can name each technique in the controlled vocabulary once and map it to a Prompt Engineer decision. The walkthrough is a *working reference*, not a book report: when you reach for a pattern in mod-103, mod-104, or any later project, you should be rereading your own notes, not re-skimming the paper.

Reinforces chapter 01 ("The Prompt Report as a Controlled Vocabulary"). Fed forward into every subsequent chapter in this module and into mod-103, mod-105, mod-110.

## Prerequisites

- Finished chapter 01 of this module and chapters 01, 05 of mod-101.
- A text editor you can annotate markdown in.
- About 2.5 hours of uninterrupted reading time.

## Steps

1. **Read the Report in the staged reading pass from chapter 01.** Specifically: Abstract + Section 1 + Section 2 (~20 min); Section 3 — the taxonomy itself (~60 min); Section 4 — prompt-engineering workflow (~30 min); Section 5–7 — multilingual, multimodal, and agent techniques, fast skim (~30 min); Section 8–9 — issues / security / benchmarking cautions (~20 min). Keep Figure 2.2 (the technique taxonomy diagram) open as a cheat sheet.

2. **Build the technique index.** Create `notes/01-prompt-report-index.md`. For each of the six top-level text-only families — In-Context Learning, Zero-Shot, Thought Generation, Decomposition, Ensembling, Self-Criticism — produce a short table with columns:
   - *Technique name (Prompt Report)* — exactly as the paper names it.
   - *Primary citation (first-author, year, arXiv ID)* — the paper the Report cites as origin.
   - *One-sentence summary* — what the technique does, in your own words.
   - *Task shape it fits* — what inputs / outputs trigger reaching for this technique.
   - *Chapter in this module where it is drilled* — or `not drilled here` if it is out of scope.

   Expect ~40–50 rows total across the six tables.

3. **Build the decision index.** Create a second section `Decision → family map`. List at least ten decisions a Prompt Engineer makes on a real feature ("output shape is subtle," "rare class under-predicted," "reasoning answers vary across samples," "multi-hop factual question"), and name the Prompt Report family you would open first for each. This is the reverse direction of step 2: you reach for a *decision*, not a *technique name*.

4. **Mark scope boundaries.** In a third section, list every technique in the Report that *does not* belong to this role's primary ownership. Candidates include:
   - Multimodal techniques (Section 6) — defers to mod-104 and mod-108 for the image/audio/video prompt-text slice, but the modality pipeline defers to applied/context engineers.
   - Agent techniques (Section 7) — the prompt-text slice is ours (chapter 05 and mod-109); the architecture defers to `agentic-ai-engineer`.
   - Safety / prompt-injection / jailbreak techniques (Section 8) — defers to mod-107 and `ai-risk-engineer`.
   - Non-English prompting (Section 5) — defers to mod-104 for the authoring slice; depth to the applicable regional / i18n role.
   - Automatic prompt engineering (APE / OPRO) — defers to mod-105 / mod-106 and `ai-eval-engineer`.

   For each boundary row, write one line on *where* the deferral goes.

5. **Write the "three things most practitioners miss" page.** Append a final short section to the index listing three findings from your reading that the typical blog-post treatment of prompting gets wrong, misses, or oversells. Likely candidates: Section 2.2's warning about unreliable technique-level benchmarks; the paper's note that the 58 techniques are not a hierarchy of effectiveness; the fact that the "best" technique on paper is often task-specific.

6. **Pitch-test it.** Explain the top-level taxonomy to a colleague, rubber duck, or recording in under 5 minutes. If you cannot name the six families and give one archetype per family without the notes, revise the index until you can.

## Acceptance criteria

- `notes/01-prompt-report-index.md` contains:
  - Six family tables, each with at least the archetype technique plus three siblings, with all five columns filled.
  - A decision → family map with at least 10 rows.
  - A scope-boundary section with at least 5 rows, each naming a deferral target role / module.
  - A "three things most practitioners miss" section with three points, each citing a specific Report section.
- Every technique row cites a specific primary source (first-author, year, arXiv ID). If the Report cites a non-arXiv source for a technique, use that source.
- The top-level taxonomy pitch runs under 5 minutes.
- The file renders on one screen in collapsed-table mode (the full index is detail you unfold when you reach for a pattern).

## Stretch goals

- **Cross-check against the other canons.** For each archetype in step 2, add a column noting whether and where it appears in the [Anthropic prompt-engineering techniques pages](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview), the [OpenAI Cookbook](https://cookbook.openai.com/), and [Lilian Weng's prompt-engineering essay](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/). Note divergences in vocabulary (e.g., what the Report calls "Thread-of-Thought" vs. what a provider page may call "step-by-step summarisation").
- **Pick two "cousin" techniques and compare.** Examples: Analogical Prompting vs. few-shot CoT; Step-Back Prompting vs. Plan-and-Solve; Universal Self-Consistency vs. standard Self-Consistency. Write a one-paragraph comparison per pair in a "cousins" section — when would you pick one over the other?
- **Open one issue on your fork of the track repo for a term you disagree with.** If, after reading, you think a technique's name is misleading or a family placement is wrong, write a short issue arguing your position. Disagreement with the Report is fine; *vocabulary discipline* means naming the disagreement, not ignoring it.
