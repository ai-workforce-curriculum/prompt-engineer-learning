# exercise-05: Cross-Provider Portability and Delta Measurement

**Estimated effort:** 3 hours

## Objective

Take the prompt you authored in exercises 01–04, run it against *every* provider you built a variant for, and produce the portability note that would live in a mod-105 prompt registry. This is the chapter-07 artifact end-to-end: packaging / feature-surface / behavioural / capability deltas, a tight eval table, a shipping decision, and a change note.

By the end of this exercise you have:

- One unified eval harness running the same 30–50 items against ≥4 provider variants.
- A delta table with per-provider metrics.
- A portability change note in the mod-105 shape.
- A shipping decision defended in writing.

This is the capstone exercise of the module. It is also the artifact that most closely resembles what a senior prompt-review conversation looks like in a product organisation.

Reinforces chapter 07 ("Portability, Dialect Delta, and the Boundary Contract"). Fed forward into project-101 and mod-106 (eval depth).

## Prerequisites

- Finished chapter 07 and exercises 01–04.
- At least three provider variants of the same prompt from exercises 01, 03, and 04 (Anthropic, Gemini, Llama / Mistral). If you did exercise-02, add the OpenAI variants.
- An eval runner — [Promptfoo](https://www.promptfoo.dev/) is a strong default for cross-provider comparisons; [LangSmith](https://docs.smith.langchain.com/), [Braintrust](https://www.braintrust.dev/docs), or a plain Python script also work.
- A 30–50 item golden set for your task. Expand from the exercise-01 set of 20 if needed.

## Steps

1. **Freeze the shared spec.** In `notes/05-portability.md`, restate the task spec from exercise-01 in provider-neutral terms. This is the source of truth; the per-provider prompts are its renderings. If you discovered during exercises 02–04 that the spec itself needed sharpening (e.g., a field you didn't define clearly enough), update it here and note the change.

2. **Line up the provider variants.** Confirm that each variant is a faithful rendering of the same spec. If one variant has extra scaffolding or missing fields, bring it into line. The point of this exercise is a *clean* portability measurement; a variant with secret extra scaffolding will contaminate the delta.

3. **Expand the eval set to 30–50 items.** Add items that stress:
    - Degenerate inputs (empty / malformed / unanswerable).
    - Rare categories or long-tail inputs.
    - Inputs that feel subtly different from each other (closely-related classes, edge-of-policy cases).
    Each item has a gold answer or a rubric; save the eval in a runner-friendly format (`promptfoo.yaml`, a JSONL file, etc.).

4. **Set up the unified runner.** In `eval/05-promptfoo.yaml` (or your runner's equivalent), register each provider variant as a distinct prompt. Register the eval set. Set the metric (exact match, field-level F1, LLM-as-judge against a rubric — whichever matches your task). Set temperature to 0 across all providers for determinism where possible; for reasoning models that do not expose temperature, record the setting you used.

5. **Run the eval.** Collect, per provider × item: whether the item passed, latency, input tokens, output tokens (and reasoning tokens if the model exposes them), total cost. Aggregate into per-provider rows.

6. **Produce the delta table.** In `notes/05-portability.md`, build the chapter-07 delta table:

    | Provider / Model | Metric | p50 lat. | p95 lat. | Input tok | Output tok | $ / 1k calls | Failure classes observed |
    |---|---|---|---|---|---|---|---|
    | ... | ... | ... | ... | ... | ... | ... | ... |

    Include every provider you ran. Include every column.

7. **Classify every delta.** For each pairwise difference between providers (not just "Anthropic vs. OpenAI" — pick at least four pairs), classify the delta as *packaging*, *feature surface*, *behavioural*, or *capability* per the chapter-07 rubric. For each: one sentence on what moved, one sentence on whether a prompt change would close the delta, and (if yes) an estimate of the change.

8. **Make the shipping decision.** Pick a primary provider and (if useful) a fallback. Defend the pick in 2–3 paragraphs:
    - The accuracy, cost, and latency numbers that drove the choice.
    - Which non-shipped providers you would use for A/B testing or burst capacity.
    - Which deltas you are accepting (and why) and which you would close in a future iteration.
    - The role your boundary contract (exercise-06) plays — any adjoining code / wiring that needs to know the provider you picked.

9. **Write the portability change note.** Produce the mod-105-shaped change note at the bottom of the notes file:

    ```
    ## Portability change: <prompt-id> ported to <N> providers

    Spec: <link or inline>

    ### Variants
    - anthropic / claude-opus-4-7 — prompts/01-claude.md
    - openai / gpt-5 — prompts/02-openai-classic.md
    - gemini / gemini-2.5-pro — prompts/03-gemini-text.md
    - llama / meta-llama-3.1-70b-instruct — prompts/04-llama-raw.txt
    - mistral / ... — prompts/04-mistral-raw.txt

    ### Packaging changes
    - <delta>
    - <delta>

    ### Feature-surface changes
    - <delta>

    ### Eval delta (30+ items)
    <the table from step 6>

    ### Behavioural notes
    <2-4 sentences>

    ### Capability gaps (not prompt-fixable)
    <bullets>

    ### Shipping decision
    <primary provider, fallback if any, rationale>
    ```

## Acceptance criteria

- `notes/05-portability.md` contains the frozen spec, the delta table across ≥4 providers, the per-pair classification using the chapter-07 rubric, the shipping decision, and the portability change note.
- `eval/05-promptfoo.yaml` (or equivalent) is runnable end-to-end — a fresh clone could rerun the comparison.
- Every row of the delta table includes at least metric, p50 latency, cost per call, and failure classes observed.
- Every pairwise delta you call out is classified as one of the four rubric categories and includes one sentence on whether / how the delta is prompt-fixable.
- The shipping decision names the primary provider, the fallback (if any), and the deltas you are accepting.
- You can defend the shipping decision aloud in under 3 minutes.

## Stretch goals

- **Run an ablation per provider.** Pick one move you used in each variant (prefill on Claude, Structured Outputs on OpenAI, `propertyOrdering` on Gemini, constrained decoding on Llama if you used it) and run the ablation. Add the results to the notes.
- **Reauthor the worst performer.** Identify the provider / model that performed worst and spend 20 minutes re-authoring its variant. Rerun; note whether the gap closed. Record what move closed it.
- **Latency-sensitive variant.** If your product has a latency SLO, pick the fastest-performing provider at the required accuracy bar. Write a one-paragraph defence of the shipping decision in latency-first framing rather than accuracy-first.
- **Cost-sensitive variant.** Pick the cheapest provider that meets the accuracy bar. Repeat the defence.
- **Multimodal row.** If your task has a multimodal variant (from exercise-03), add that row to the comparison. Note that only the subset of providers that support the modality can be compared on multimodal items; mark the others as "capability gap."
