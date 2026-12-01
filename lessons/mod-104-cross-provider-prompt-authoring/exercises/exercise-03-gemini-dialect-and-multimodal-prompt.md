# exercise-03: Gemini Dialect and Multimodal Prompt

**Estimated effort:** 2 hours

## Objective

Author two Gemini prompts: one text-only prompt against the same spec you used in exercise-01 (so you can port directly from Claude in exercise-05) and one multimodal prompt (image + text) against a new spec. Both use `system_instruction` and `response_schema`.

The multimodal half is where chapter-06 comes in — image part first, text part second, describe-then-reason framing, Pydantic-schema extraction.

By the end of this exercise you have:

- A Gemini text-only prompt (`prompts/03-gemini-text.md`) for the exercise-01 spec.
- A Gemini multimodal prompt (`prompts/03-gemini-multimodal.md`) for a new image-input task.
- Notes comparing the Gemini text-only variant against the Claude variant from exercise-01.

Reinforces chapter 04 ("The Google Gemini Dialect") and chapter 06 ("Multimodal Prompting at Working Altitude"). Fed forward into exercise 05.

## Prerequisites

- Finished chapters 04 and 06 of this module.
- Finished exercise-01 (you reuse its spec and eval set).
- A [Google AI Studio / Gemini API key](https://ai.google.dev/gemini-api/docs/quickstart) and the `google-genai` Python SDK installed.
- A small image corpus (10–20 images) for the multimodal task. Suggestions: a handful of receipts (for structured extraction), screenshots of app settings screens (for widget enumeration), a set of charts (for data read-off).

## Steps

1. **Port the exercise-01 spec to Gemini.** In `prompts/03-gemini-text.md`, re-author the exercise-01 prompt against the Gemini dialect:
    - `system_instruction` carrying role / format / policy (replacing the Anthropic `system` field).
    - Delimiters: switch Anthropic XML tags to Markdown sectioning (`## Documents`, `## Question`, `---`) *or* keep selected XML tags where they measurably help — document the choice in the notes.
    - No prefill — Gemini does not expose a prefill equivalent. Use `response_mime_type="application/json"` and a `response_schema` for structural enforcement if the exercise-01 output was JSON-like. If exercise-01 used XML regions (`<answer>`, `<relevant_quotes>`), decide: convert to a JSON object with those as fields, or keep the XML and parse manually.
    - Documents-before-question ordering preserved.
    - Degenerate-case policy preserved.

2. **Run the text-only Gemini prompt.** Use the exercise-01 eval set. Record the same metrics as exercise-01: `(metric, p50 latency, p95 latency, cost per call)`. Observe where the behaviour matches and diverges from Claude on the same inputs.

3. **Pick the multimodal task.** Choose a small, specific task with image inputs — structured extraction from receipts, widget enumeration from UI screenshots, or chart-data read-off are all good. The task must produce a structured JSON output that you can score programmatically. Write a short spec in `notes/03-gemini.md`.

4. **Author the multimodal response schema.** In `src/schemas.py`, define a Pydantic model for the multimodal task.

5. **Author the multimodal Gemini prompt.** In `prompts/03-gemini-multimodal.md`:
    - `system_instruction` carrying the extraction role and the describe-then-reason framing: "You extract structured data from receipts. For each receipt, first briefly describe the layout you see; then populate the structured output."
    - `contents` arranges the image part before the text part. Use `types.Part.from_bytes(...)` for inline images or the Files API for larger ones.
    - `response_mime_type="application/json"`, `response_schema=<PydanticModel>`, and `propertyOrdering` set with the dependent field ordering you want (e.g., `merchant` before `line_items` before `total`).

6. **Build the multimodal eval set.** 15–20 images with gold-standard JSON. Score by field-level F1 (or exact match where the field is enumerated).

7. **Run the multimodal prompt.** Score. Record the metrics.

8. **Write the notes.** In `notes/03-gemini.md`, document:
    - **Text-only Gemini vs. Claude (exercise-01).** Side-by-side eval table. Where did Gemini match Claude? Where did it diverge? For each divergence, classify the delta as *packaging*, *feature surface*, *behavioural*, or *capability* (chapter-07 rubric).
    - **Multimodal observations.** Where did describe-then-reason help? Where did `propertyOrdering` affect which field the model got right first? Did any images fail entirely — if so, was it a prompt problem or a resolution / preprocessing problem (which would belong to `applied-ai-engineer`)?
    - **One ablation on the multimodal prompt.** Move the text part before the image part. Rerun on 10 items. Record the delta. (This is the multimodal analogue of the chapter-02 primacy ablation.)

## Acceptance criteria

- `prompts/03-gemini-text.md` ports the exercise-01 spec to the Gemini dialect — `system_instruction`, Markdown or selected XML, no prefill, `response_schema` where appropriate.
- `prompts/03-gemini-multimodal.md` authors a fresh multimodal task — image part first, describe-then-reason framing, Pydantic schema with `propertyOrdering`.
- Both prompts run end-to-end against their eval sets.
- `notes/03-gemini.md` contains the text-only comparison with Claude (classified by chapter-07 rubric), the multimodal observations, and the one ablation with a numeric delta.
- You can explain, out loud: which Claude moves did not survive the port to Gemini; which Gemini moves (`propertyOrdering`, `system_instruction` shape) have no direct Claude equivalent.

## Stretch goals

- **Enable Gemini `thinking` on the text-only prompt.** Remove any chain-of-thought scaffolding. Measure the delta on the exercise-01 eval set. Note the latency and token-budget changes.
- **Audio-input variant.** If you have access to a Gemini audio-capable model, add a third variant that takes a short audio clip (a voice note summarised, a one-minute meeting clip). Compare the authoring moves against the image-input variant.
- **Grounding tool.** Enable Google Search grounding in the text-only prompt on a few inputs where current information matters. Note where it changed the answer. This is strictly envelope wiring on Gemini's side; your prompt-side responsibility is the system-instruction sentence that says when to ground.
- **Portability prep.** When you write the chapter-07 portability note for this prompt (exercise-05), the delta you observed in step 8's comparison is half the artifact. Draft that note here if you have time; iterate in exercise-05.
