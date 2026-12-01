# exercise-01: Anthropic Dialect With XML Tags and Prefill

**Estimated effort:** 2 hours

## Objective

Author a Claude prompt for a document-grounded task from scratch, using every move chapter 02 drilled: `system` field for role / format / policy, XML tags around retrieved documents, prefill on the assistant turn to force the output's opening token, stop sequences paired with the prefill, and long-context primacy (documents first, question last).

The task is one you will keep reaching back to in exercises 02–05, so pick it carefully. By the end of this exercise you have:

- A single Claude prompt artifact (`prompts/01-claude.md` and a runnable Python caller).
- A ~20-item eval set you ran the prompt against.
- A short notes file describing which dialect moves you used and why.

Reinforces chapter 02 ("The Anthropic Dialect"). Fed forward into exercises 03, 04, and 05 (you re-author the same task against Gemini, Llama / Mistral, and measure the cross-provider delta).

## Prerequisites

- Finished chapter 02 of this module.
- An [Anthropic API key](https://docs.anthropic.com/en/docs/get-started) and the `anthropic` Python SDK installed.
- About 1.5 hours of hands-on time; the remaining ~30 minutes for notes.
- A document-grounded task of your choice (see step 1). Suggestions: a product-FAQ assistant grounded in 5–10 internal docs; a contract-clause extractor grounded in a sample lease / NDA / SOW; a release-note summariser grounded in a `CHANGELOG.md`.

## Steps

1. **Pick the task.** Choose a document-grounded task where the input is a set of documents + a question, and the output is a structured answer (one or more fields, at least one of them extractable for evaluation). Open `notes/01-claude.md` with a two-paragraph spec: inputs, outputs, success criterion. The spec must be provider-neutral — you reuse it in exercises 03 and 04.

2. **Assemble the documents.** Pick 5–10 real documents (your own product's docs, an open-source project's docs, a public dataset — anything you can legally use). Each document should be between 500 and 5,000 tokens. Save them as individual files; your prompt will concatenate them at call time.

3. **Author the Claude prompt.** In `prompts/01-claude.md`, produce the prompt in the full chapter-02 idiom:
    - **`system` field** with four XML-tagged sections: `<role>`, `<format>`, `<signals>`, `<policy>`. The `<format>` section specifies the exact output shape; the `<policy>` section states "do not speculate beyond the documents" and the degenerate case ("if the documents do not support an answer, say ...").
    - **User turn** opens with a `<documents>` block containing each document as `<document index="N"><source>FILENAME</source><document_content>...</document_content></document>`, followed by a blank line and a `<question>...</question>` block.
    - **Assistant-turn prefill** that forces the opening of your target output shape. If you are emitting XML (recommended for this exercise), prefill with `<answer>`. If you are emitting JSON, prefill with `{`.
    - **Stop sequence** paired with the prefill (e.g., `</answer>` if you prefilled `<answer>`).
    - **Grounding scaffold** inside the format: require the model to emit a `<relevant_quotes>` region before the user-facing answer.

4. **Build the caller.** In `src/run_claude.py`, write a short Python script that: (a) loads the prompt from `prompts/01-claude.md` (or a structured representation of it); (b) loads the documents; (c) builds the `messages` array (one `user` turn with the assembled content, one `assistant` turn with the prefill); (d) calls `client.messages.create(...)` on a current Claude model with your `system`, `messages`, and `stop_sequences`; (e) prepends the prefill back onto the response text before parsing.

5. **Build a mini eval set.** In `eval/01-eval.yaml` (or a plain JSON file), define 20 inputs for your task. Half should be answerable from the documents; a quarter should be answerable only partially; a quarter should be unanswerable (to test the degenerate case). For each input, record the expected answer or expected behaviour ("declines gracefully").

6. **Run the eval.** Score each input against your criterion. For classification-style outputs, score exact-match. For free-form outputs, use a short rubric (correctness, groundedness, degenerate-case handling). Record the per-item scores and a total.

7. **Write the notes.** In `notes/01-claude.md`, append sections for:
    - **Which moves you used.** Enumerate each chapter-02 move (XML-tag regions, prefill, long-context primacy, grounding scaffold, policy section) and how it appears in the prompt.
    - **What you observed.** Was prefill necessary? Did the model attempt to include preamble when prefill was removed? Did the grounding scaffold reduce hallucination on unanswerable inputs?
    - **One ablation.** Remove the prefill (or the XML tags, or the grounding scaffold) and rerun the eval on 10 items. Record the delta. This is your first real taste of chapter 07's portability work — in-dialect, removing one move at a time.

## Acceptance criteria

- `prompts/01-claude.md` contains a Claude-dialect prompt with every move from chapter 02: `system` field with XML-tagged sections, user turn with `<documents>` block and `<question>` block, assistant-turn prefill, paired stop sequence, and a grounding scaffold.
- `src/run_claude.py` renders the prompt into `messages`, calls Claude, and parses the response. It runs end-to-end against your 20-item eval set.
- `eval/01-eval.yaml` contains 20 inputs covering answerable / partially-answerable / unanswerable cases.
- `notes/01-claude.md` describes which moves were used and why; identifies at least one behavioural observation; and includes a 10-item ablation with a numeric delta.
- The prompt is not longer than necessary. You should be able to defend each move as closing a specific failure mode, not as cargo-culted from chapter 02.

## Stretch goals

- **Ablate the long-context primacy.** Swap the order so the question comes before the documents. Rerun on 10 items. Record the delta. This is a chapter-02 claim you should see with your own eyes.
- **Add a second prefill variant.** Author a variant that prefills `<reasoning>` instead of `<answer>` and forces the model to emit reasoning before the user-facing answer. Compare groundedness on 10 items.
- **Try extended thinking.** If your account has access to Claude extended thinking, enable it and remove any CoT-style scaffolding in the prompt. Compare on 10 items. Note the latency and token-budget deltas.
- **Hand the artifact to a colleague.** Ask them to read `prompts/01-claude.md` and the notes, and tell you which decisions they would push back on. Record the pushback in the notes.
