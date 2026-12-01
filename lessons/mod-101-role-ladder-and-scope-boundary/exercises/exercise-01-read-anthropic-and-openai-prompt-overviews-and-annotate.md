# exercise-01: Read Anthropic and OpenAI prompt overviews side-by-side and annotate

**Estimated effort:** 2 hours

## Objective

Produce a side-by-side annotated reading of the two primary provider-authored prompt-engineering overviews, so that for the rest of the track you can speak either dialect fluently and recognise when a provider-specific recommendation reflects a *provider-specific interpretation* rather than a universal truth about prompting.

Reinforces chapter 01 ("What a Prompt Engineer Owns") and chapter 05 ("Prompting as Programming").

## Prerequisites

- Finished chapters 01 and 05 of this module.
- A text editor you can annotate markdown in.
- About 90 minutes of uninterrupted reading time.

## Steps

1. **Read, don't skim, these two pages in full:**
   - [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) and the linked sub-pages Anthropic groups under "Techniques" (role prompting, examples / multishot, chain-of-thought, prefill, XML tags, long-context tips, system prompts).
   - [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) end-to-end.

2. **Build a side-by-side table** in a markdown file `notes/01-provider-overview-annotations.md`. Columns:
   - *Topic* (one of: role / goal framing; instructions; examples; decomposition; reasoning elicitation; output formatting; context grounding; refusal and safety; test and iterate; cross-provider portability note).
   - *Anthropic says* (paraphrase in your own words, 1–3 sentences, with a link to the specific page/section).
   - *OpenAI says* (same shape).
   - *Agreement or divergence* — one line on whether the two providers tell you to do the same thing or something different.
   - *Your takeaway* — one line on which half of the guidance you would adopt first on a new feature.

3. **For each divergence, propose a hypothesis** (one or two sentences) for *why* the two providers' guidance differs. Candidate reasons: pretraining mix, instruction-tuning data, model-family temperament, API-surface conventions (e.g. system role naming), documentation audience. You do not need to be *right*; you need to form a view and write it down.

4. **Read three cross-provider examples side-by-side.** Pick any prompt example in the Anthropic docs that also appears in a functionally equivalent form in the OpenAI docs — e.g. summarisation, classification, structured extraction. Re-render both into the opposite provider's idiom (XML tags → sections with Markdown; `system=` → `developer` role; etc.). Write a short note on which decisions were *mechanical translation* and which were *judgment calls*.

5. **End the note with a one-paragraph synthesis**: the three most important behaviours a Prompt Engineer must perform *regardless of provider*, based on reading both overviews.

## Acceptance criteria

- The side-by-side table has at least 8 topic rows, each with both Anthropic and OpenAI columns populated and a takeaway line.
- Every row cites a specific linked section of the provider docs — not just the top-level URL.
- At least 3 divergences are flagged and each has a written hypothesis for the divergence.
- Three worked cross-provider translation examples are included, with a `mechanical vs. judgment` annotation on each.
- The closing synthesis is a single paragraph, no bullet points, and argues a position (not a hedge).

## Stretch goals

- Add a third column for Google Gemini, drawing from [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies). Note which topics Gemini covers that neither Anthropic nor OpenAI emphasises (hint: multimodal prompting).
- Add a fourth column for the open-source canon ([DAIR.AI](https://www.promptingguide.ai/) or [Learn Prompting](https://learnprompting.org/)), tracking which topics the open-source guides cover that no provider does (hint: the Prompt Report taxonomy — multiple decoding strategies, decomposition families, reasoning-elicitation variants).
- Submit the annotated table as the first entry in your `prompt-engineering-sandbox/notes/` directory from exercise-04, so the rest of the track has it ready to reference.
