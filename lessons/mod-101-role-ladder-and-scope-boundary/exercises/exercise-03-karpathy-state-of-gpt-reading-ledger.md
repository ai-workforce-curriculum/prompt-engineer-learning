# exercise-03: Karpathy "State of GPT" reading ledger

**Estimated effort:** 2 hours

## Objective

Internalise the two foundational pieces that frame this track's stance on prompting: Andrej Karpathy's "State of GPT" keynote and Reynolds & McDonell's "Prompt Programming" paper. Produce a *reading ledger* you can return to whenever the question "why did we structure the prompt this way?" comes up in a review.

Reinforces chapter 05 ("Prompting as Programming"). Feeds forward into mod-102 (pattern vocabulary) and mod-103 (prompt specifications).

## Prerequisites

- Finished chapter 05.
- About 90 minutes of uninterrupted watching and reading time.

## Steps

1. **Watch, don't skim, [Karpathy — "State of GPT"](https://www.youtube.com/watch?v=bZQun8Y4L2A) (roughly 40 minutes).** Take live notes in `notes/03-karpathy-ledger.md` while watching. Capture:
   - Every claim about *what prompting is doing to the model* (conditioning, biasing, eliciting, etc.) with a timestamp.
   - Every piece of *practical advice* for prompt authors with a timestamp.
   - Every concept you don't yet fully understand, flagged as `[?]` — these become mod-102 reading entry points.

2. **Read [Reynolds & McDonell — "Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350)](https://arxiv.org/abs/2102.07350) in full.** The paper is short and dense; budget 45 minutes. Take notes in `notes/03-prompt-programming-ledger.md`. Capture:
   - The paper's core argument in one sentence of your own.
   - The four framings from chapter 05 (task description vs. training set; semantics defined by the model; task framings; semantics beyond literal instructions) and *where in the paper each one is argued*.
   - At least three concrete examples the paper offers of "task reframing" and your one-line gloss on each.

3. **Build a crosswalk** `notes/03-karpathy-x-reynolds.md` — a two-column table mapping each major claim from Karpathy to the closest claim (or absence) in Reynolds & McDonell. The point is to notice:
   - Where the engineering talk (Karpathy) and the research paper (Reynolds & McDonell) say the same thing in different vocabulary.
   - Where Karpathy (2023) has incorporated *empirical evidence* that post-dated the 2021 paper.
   - Where Reynolds & McDonell (2021) make a theoretical claim Karpathy does not pick up on.

4. **Apply the stance to one prompt you have written in the past.** Pick any prompt you have ever written — a task prompt you gave ChatGPT, a Claude Code bootstrap file, a system prompt for a side project. In `notes/03-applied-stance.md`:
   - Reproduce the prompt verbatim.
   - For each of the ten day-to-day behaviours listed at the bottom of chapter 05, mark which ones that prompt practised and which ones it violated.
   - Rewrite the prompt applying the behaviours it violated. Note which rewrites change the *semantics* (per Reynolds & McDonell) vs. which ones are just "better wording".

5. **Write a one-page "stance statement"** `notes/03-stance.md` that you would be willing to defend in a job-interview whiteboard: *"This is how I think prompts work, and this is how it shapes my daily practice."* 300–500 words. Cite both Karpathy and Reynolds & McDonell at least once each, using their vocabulary.

## Acceptance criteria

- Four ledger files produced: `03-karpathy-ledger.md`, `03-prompt-programming-ledger.md`, `03-karpathy-x-reynolds.md`, `03-applied-stance.md`, plus the closing `03-stance.md`.
- Karpathy ledger has at least 10 timestamped entries across the "what prompting does" and "practical advice" buckets.
- Reynolds & McDonell ledger names all four framings and cites specific paper sections for each.
- The applied-stance file includes a *before/after* prompt with semantic reframes flagged distinctly from wording changes.
- The closing stance statement reads as a position, not a summary.

## Stretch goals

- Add a third source to the ledger: [Lilian Weng — "Prompt Engineering"](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/). Note which of Karpathy's and Reynolds & McDonell's claims Lilian's post *extends* rather than repeats.
- Compare the "prompt as program" framing to the "prompt as spec" framing you will meet in mod-103. Which framing is more productive for which family of tasks? Take a position.
- If you have access to an LLM-powered coding assistant (Claude Code, Cursor, Copilot), review its system prompt (publicly leaked system prompts are easy to find; you can also ask the assistant to *describe* its own system prompt). Score it against the ten behaviours. Note which behaviours a shipped product-grade system prompt practises and which it does not.
