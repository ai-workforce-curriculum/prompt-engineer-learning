# exercise-04: Open-Weight Llama / Mistral Dialect

**Estimated effort:** 2 hours

## Objective

Author the same prompt against two open-weight model families — Llama 3.x and Mistral — using each family's chat template. The exercise forces you to render through the tokenizer (not by hand) and to see the template differences at the token level.

By the end you have:

- A Llama 3.x instruction prompt rendered via `apply_chat_template`.
- A Mistral instruction prompt rendered via `apply_chat_template`.
- Both running against a short eval set, either locally (Ollama / llama.cpp / vLLM) or via an inference provider (Fireworks, Together, Groq, Bedrock, OpenRouter).
- Notes showing the raw rendered prompt for each, with the special tokens named.

Reinforces chapter 05 ("Open-Weight Dialects — Llama, Mistral, Cohere"). Fed forward into exercise 05.

## Prerequisites

- Finished chapter 05.
- Finished exercise-01 (you reuse its spec).
- Access to inference for an instruction-tuned Llama 3.x model and an instruction-tuned Mistral model. Options:
  - **Local** — Ollama (`ollama pull llama3.1:8b-instruct`, `ollama pull mistral:7b-instruct`), llama.cpp, or vLLM on a machine with sufficient GPU / CPU.
  - **Hosted** — Fireworks, Together, Groq, OpenRouter, Bedrock, Hugging Face Inference. Any of these will do.
- `transformers` installed to use the tokenizer's chat template, even if you call inference via another SDK. (`pip install transformers`.)
- You do NOT need the same exact model as a teammate; the Llama 3.1 / 3.3 and Mistral 7B / Mistral Large family all share the authoring pattern.

## Steps

1. **Port the exercise-01 spec.** The text content of your `system` and `user` messages is close to what you authored for Claude in exercise-01. Carry the same role framing, format spec, and degenerate-case policy. Drop prefill and drop XML tags where Markdown sectioning reads better. Drop long-context grounding scaffolds that were Claude-specific.

2. **Render the Llama 3 prompt through the tokenizer.** In `src/render_llama.py`:
    ```python
    from transformers import AutoTokenizer

    tokenizer = AutoTokenizer.from_pretrained("meta-llama/Meta-Llama-3.1-8B-Instruct")
    messages = [
        {"role": "system", "content": SYSTEM_TEXT},
        {"role": "user", "content": USER_TEXT},
    ]
    prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
    ```
    Print `prompt` to stdout and save it to `prompts/04-llama-raw.txt`. Verify you see `<|begin_of_text|>`, `<|start_header_id|>system<|end_header_id|>`, `<|eot_id|>`, and the trailing `<|start_header_id|>assistant<|end_header_id|>\n\n`.

3. **Render the Mistral prompt through the tokenizer.** Same shape, with a Mistral tokenizer (`mistralai/Mistral-7B-Instruct-v0.3` or a newer Mistral Large tokenizer). Save to `prompts/04-mistral-raw.txt`. For the classic `[INST]`-style template, you should see `[INST]`, `[/INST]`, and `<s>` / `</s>`. For the v3+ template, you see a dedicated system turn.

4. **Set the stop tokens.** In the inference client, set the stop sequences to include `<|eot_id|>` for Llama and the appropriate end-of-turn tokens for Mistral. Without these, the model will sometimes continue into an invented turn.

5. **Call inference for both.** In `src/run_open_weight.py`, call your chosen inference backend for Llama and Mistral. Run both against the exercise-01 eval set (the same 20 items). Parse the output according to the structure you specified.

6. **Compare prompts across the full dialect range.** You now have the same spec rendered against Claude (exercise-01), OpenAI (exercise-02, if applicable), Gemini (exercise-03), Llama, and Mistral. In `notes/04-open-weight.md`, produce a table with one column per provider: *role field*, *delimiter idiom*, *structural enforcement (prefill / Structured Outputs / `response_schema` / none)*, *stop sequence*, *special tokens*. Fill in every cell.

7. **Write the observations.** Append to `notes/04-open-weight.md`:
    - **Which moves disappeared on open-weight.** Prefill is gone; Structured Outputs is gone (unless your serving stack layers something like `outlines` / `guidance` / `xgrammar` on top — note if so); built-in grounding is gone.
    - **Which moves became harder.** JSON output on Llama / Mistral without constrained decoding is best-effort. Note the parse-failure rate on 20 items.
    - **Which moves ported cleanly.** Markdown sectioning, role framing, degenerate-case policy — all survive.
    - **Template-version sensitivity.** Rerender your Mistral prompt against a *different* Mistral tokenizer version (e.g., v0.2 vs. v0.3, or 7B vs. Large). Diff the rendered strings. This is chapter-05's "pin the template to the model version" claim.

## Acceptance criteria

- `prompts/04-llama-raw.txt` and `prompts/04-mistral-raw.txt` are tokenizer-rendered, not hand-written. Each includes the correct special tokens and the generation prompt (where applicable).
- `src/render_llama.py` and `src/render_mistral.py` use `apply_chat_template` from the respective tokenizer.
- `src/run_open_weight.py` runs both models against the 20-item eval set with appropriate stop tokens set.
- `notes/04-open-weight.md` includes the five-column cross-provider dialect table and the four observation sections.
- At least one observation demonstrates the tokenizer-version sensitivity (two renders of the Mistral prompt against different versions, with the diff noted).

## Stretch goals

- **Constrained-decoding comparison.** Pick one open-weight inference stack that supports a JSON-grammar mode (`outlines`, `xgrammar`, vLLM's `guided_json`, Ollama's `format: json`). Rerun the open-weight prompts with constrained decoding on; compare parse-failure rate against the unconstrained run. Note that this is strictly envelope-side work — `context-engineer` / `applied-ai-engineer`'s territory — but your prompt-side framing changes when it's available (you can remove some of the "respond with JSON only" scaffolding).
- **Tool use on Llama 3.1+.** Add one tool (`get_time` or `get_weather` — whatever is easy to stub). Author the tool `description` and the system-message policy for when to call it. Run a few inputs through. Note the differences between Llama's tool-call region (`<|python_tag|>` in 3.1+) and OpenAI's `tool_calls` field.
- **Cohere Command variant.** If time allows, author a Cohere Command R / Command A variant using the `preamble` + `documents` + `message` shape from chapter 05. Observe how the first-class `documents` input changes what the prompt text has to say about grounding.
- **Base-model side-glance.** For curiosity: render the Llama 3.x *base* model's input for the same task (no chat template). Note how different the authoring pattern is. You will not ship against a base; the glance is diagnostic.
