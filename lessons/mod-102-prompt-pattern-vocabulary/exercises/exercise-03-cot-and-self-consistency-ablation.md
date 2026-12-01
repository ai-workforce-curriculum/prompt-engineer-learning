# exercise-03: CoT and Self-Consistency Ablation

**Estimated effort:** 3 hours

## Objective

Pick one reasoning-heavy task and author four prompt variants — direct (no reasoning elicitation), zero-shot CoT, few-shot CoT, and few-shot CoT + Self-Consistency. Run each against a small golden set at a measured temperature setting and record the ablation. Defend when the Self-Consistency step earns its multiplicative cost on this task and when it does not.

This is the chapter-03 counterpart to exercise-02. It builds the empirical judgment behind "the reasoning techniques earn their keep only on reasoning-heavy tasks, and Self-Consistency only on a subset of those."

Reinforces chapter 03 ("Reasoning-Eliciting Prompts"). Fed forward into project-101, mod-106 (eval), and mod-111 (observability).

## Prerequisites

- Finished chapters 01–03 of this module.
- Exercise-02 completed, so the cross-provider toolchain and eval runner are already wired up.
- A reasoning-shaped task where the answer is *extractable* and has a clean right/wrong signal. Options in order of preference:
  1. An internal reasoning-heavy task you own (eligibility decisions, multi-field extraction with constraints, structured auditing).
  2. A public dataset: GSM8K (grade-school math) is the canonical reference; also usable are MATH (competition math), StrategyQA (multi-hop commonsense), or DROP (reading comprehension with arithmetic).
  3. A hand-curated set of 30–50 reasoning items for a product-shape task.
- Access to a model with controllable temperature. Reasoning-specific model surfaces (OpenAI o-series, Claude extended thinking) can be included as a **bonus column**, but the primary ablation uses a non-reasoning model so the effect of your prompt changes is visible.

## Steps

1. **Pick the task; freeze the extractor.** In `notes/03-cot-ablation.md`, open with a one-paragraph spec and — critically — the *answer extractor* you will use on every run. For arithmetic tasks, an `Answer: <number>` prefix + a numeric comparator usually works. For other tasks, document what counts as a match. Without a reliable extractor, Self-Consistency voting is meaningless.

2. **Author four prompt variants.** Save each as `prompts/03-<variant>.md`:
   - `03-direct.md`: zero-shot, no reasoning elicitation. Instruction + input + direct answer.
   - `03-zero-shot-cot.md`: identical to direct, with the Kojima et al. trigger ("Let's think step by step.") and the `Answer:` extractor contract.
   - `03-few-shot-cot.md`: 3–8 exemplars, each with explicit reasoning + `Answer:`.
   - `03-few-shot-cot-sc.md`: same prompt as few-shot CoT, but the *runner* samples N=10 times at T=0.7 and votes on the extracted answer.

3. **Run and record.** For each variant, run on the golden set and record:
   - Accuracy (metric appropriate for your task).
   - p50 / p95 latency per user turn.
   - Input / output tokens per call.
   - Cost per user turn (for Self-Consistency, cost = N × single-call cost).

4. **Ablate N on Self-Consistency.** For the SC variant, sweep N ∈ {1, 3, 5, 10, 20}. Record the frontier. Note where the gain plateaus. A typical finding is that most of the gain is captured by N=5–10; confirm or refute on your task.

5. **Ablate temperature on Self-Consistency.** Hold N=10 and sweep T ∈ {0.0, 0.3, 0.7, 1.0}. The finding from [Wang et al.](https://arxiv.org/abs/2203.11171) is that T=0.0 collapses the vote (all samples identical) and that the method needs non-zero diversity. Replicate this on your task and record the curve.

6. **Write the defense.** 5–7 paragraphs covering:
   - Which variant you would *ship* for this task, and at what N / T setting.
   - How much of the lift came from CoT vs. from voting. (Compare few-shot CoT at N=1 to few-shot CoT + SC at your chosen N.)
   - Which errors CoT fixed vs. which it left behind. Pull 2–3 concrete examples.
   - What the failure modes of your SC voting look like: tied votes, extraction failures, cases where the majority was confidently wrong. Describe your tie-break policy.
   - What a non-expert reviewer would misread about your ablation — the "practitioners oversell CoT / SC" anti-pattern.
   - When you would *not* ship SC even though it won on accuracy: UX latency, cost, downstream review cost.

7. **Try one reasoning-model surface.** On the same task, run the direct variant (no CoT in the prompt) against a reasoning-oriented model (o-series, Claude extended thinking, Gemini 2.5 thinking) with the model's native reasoning turned on. Record the same metrics. Note whether the native-reasoning surface outperforms your best CoT+SC prompt on a non-reasoning model, and at what cost. This is the data point you need for the chapter-03 claim that "on reasoning-model surfaces, explicit CoT in the prompt is often redundant."

8. **Rehearse the change note.** As in exercise-02, write a one-paragraph prompt-registry change note for the shipping variant, naming the technique (cite Wei / Kojima / Wang), the failure mode addressed, and the cost / latency deltas.

## Acceptance criteria

- `notes/03-cot-ablation.md` contains:
  - The task spec + extractor definition.
  - A table of the four primary variants with accuracy / latency / cost columns.
  - An N-ablation table for Self-Consistency.
  - A temperature-ablation table for Self-Consistency.
  - A multi-paragraph defense covering the seven points in step 6.
  - A reasoning-model-surface comparison row.
  - A rehearsed change note.
- `prompts/03-*.md` files exist for each of the four variants.
- The extractor is documented well enough that someone else could re-run the ablation.
- The defense explicitly states *when you would not ship Self-Consistency* on this task.

## Stretch goals

- **Replicate the Wang et al. figure.** On GSM8K or a similar benchmark, plot accuracy vs. N for Self-Consistency. Does your result match the shape of the figure in [Wang et al. (arXiv:2203.11171)](https://arxiv.org/abs/2203.11171) — rapid gain to N=5–10, plateau by N=40?
- **Try Universal Self-Consistency.** The Prompt Report describes a variant where the vote is on *semantic* equivalence (model-judged) rather than exact-match extraction. Implement it and compare on a task where exact-match is fragile.
- **Compare against Tree-of-Thoughts on one small combinatorial task.** Pick a task with search structure (Game of 24, mini-crossword, path-planning) and compare CoT+SC vs. a minimal ToT setup. Observe the cost ratio and where the ToT buys you something CoT+SC cannot.
- **Measure the "practitioner oversell."** Pick three public prompt-engineering blog posts that recommend CoT or Self-Consistency and read them against your ablation. In the notes, write a short "what the blogosphere gets right vs. wrong on this task" paragraph. This is calibration practice for mod-110 prompt reviews.
