# Open-Weight Dialects — Llama, Mistral, Cohere

## Motivation

Open-weight models change a Prompt Engineer's job in three specific ways:

1. **The chat template is first-class and visible.** On a managed provider, the template that wraps your `messages` array into the string the model sees is hidden. On an open-weight model served locally, in a private VPC, or via a third-party inference provider, the chat template is a file — usually `chat_template.jinja` in the tokenizer directory — and a wrong template silently degrades output quality.
2. **Authoring against the base model is sometimes on the table.** Most open-weight families ship a base model and one or more instruction-tuned variants; when the instruct variant doesn't fit, authoring directly against the base is a lever, not a last resort.
3. **The "same model" can behave differently across inference stacks.** vLLM, Hugging Face `transformers`, Ollama, llama.cpp, and private-cloud serving (Fireworks, Together, Bedrock) do not all apply the chat template the same way. You must know the template at the token level.

This chapter covers three current open-weight families a product-side Prompt Engineer is most likely to see: **Meta Llama 3.x**, **Mistral**, and **Cohere Command R / Command A** (which ships as both a managed API and an open-weights release). For each, we name the chat-template idiom, the special tokens, and the authoring moves specific to that family.

Related material from `context-engineer` and the applied-AI stack covers *serving*; this chapter stays on the prompt-authoring side.

## Why the chat template matters

An instruction-tuned open-weight model was trained with a specific wrapper around the conversation: special tokens that mark the start of a system message, a user turn, the model's turn, the end of a turn, and the end of generation. If you pass raw text instead of the correct wrapper, the model sees a prompt that is out-of-distribution relative to its training surface — and will frequently produce lower-quality output, refuse incorrectly, or ramble past the stop point.

The canonical reference for this is the Hugging Face chat-templates documentation: every tokenizer config ships a Jinja template under `chat_template`, and the tokenizer's `apply_chat_template(messages, tokenize=False)` method renders a `messages` list into the model-correct string. Use `apply_chat_template` whenever you are authoring directly against the tokenizer; use the serving provider's SDK when one is available. Know which is happening in your stack.

Three disciplines fall out of this:

- **Read the chat template once per model family.** You should be able to read the Jinja template and name every special token.
- **Prefer the tokenizer's rendering over hand-written templates.** Hand-rolling a Llama 3 chat template "by looking at the docs" is a common source of silent bugs; `apply_chat_template` does it right.
- **Pin the template to the model version.** Llama 3.0 and Llama 3.1 differ in subtle template details; so do Mistral v0.1, v0.2, and v0.3. A template hard-coded in your prompt-serving layer needs to be versioned with the model.

## Llama 3.x — header-token template

Meta's [Llama 3 model card and prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/meta-llama-3/) is explicit about the instruction format. The core special tokens:

- `<|begin_of_text|>` — the sequence prefix.
- `<|start_header_id|>` *role* `<|end_header_id|>` — opens a role-tagged turn (`system`, `user`, `assistant`, `ipython`).
- `<|eot_id|>` — end-of-turn marker closing the turn.
- `<|end_of_text|>` — the end-of-sequence marker.
- `<|python_tag|>` (Llama 3.1+) — function-call region marker, for the tool-use surface.

A minimal Llama 3 instruction prompt, rendered:

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

You triage customer feedback for a mobile-app team. Given one feedback message, output a JSON object with fields category, urgency, one_line_summary.<|eot_id|><|start_header_id|>user<|end_header_id|>

App froze and I lost my draft.<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

The trailing `<|start_header_id|>assistant<|end_header_id|>\n\n` is the generation prompt — the model continues from there.

In practice, you render this with:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Meta-Llama-3.1-8B-Instruct")
prompt = tokenizer.apply_chat_template(
    [
        {"role": "system", "content": "You triage customer feedback..."},
        {"role": "user", "content": "App froze and I lost my draft."},
    ],
    tokenize=False,
    add_generation_prompt=True,
)
```

Authoring disciplines specific to Llama 3.x:

- **One `system` turn, then alternating `user` / `assistant`.** The template is strict about alternation; if you need multiple system messages, concatenate them into one.
- **No raw newlines inside a role header.** The template has a specific `\n\n` between the role header and the content — the tokenizer handles this; you do not.
- **Set the stop tokens.** Llama 3 uses `<|eot_id|>` as the end-of-turn marker; set your inference stack's `stop_tokens` to include it, or the model will sometimes continue into an invented `user` turn.
- **Follow the system-prompt shape in the model card.** Meta publishes example system prompts and recommends an ordering: role + task + constraints + output spec.
- **Tool use uses `<|python_tag|>` in Llama 3.1+.** The [Llama 3.1 prompt format doc](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_1/) details the tool-call region. Prompt-authoring responsibility: the system message that enumerates the available tools and describes when to call each. Wiring the tool call into a function dispatcher is `context-engineer` / `applied-ai-engineer`'s.

The Llama variant ecosystem — Llama 3.2 vision, Llama 3.3 — share the base template but add modality or tool-use details. When you adopt a new Llama variant, re-read the per-variant prompt-format doc.

## Mistral — `[INST]` and v3 chat template

Mistral's prompting idiom evolved across two major template versions:

- **Classic Mistral 7B Instruct (v0.1 / v0.2)** and Mixtral used the `[INST]` / `[/INST]` idiom:

  ```
  <s>[INST] You triage customer feedback. App froze and I lost my draft. [/INST]
  ```

- **Mistral v3 and Mistral-Large / Codestral / Devstral** use a richer template with explicit system / tool-call support. See the [Mistral tokenization and chat template guide](https://docs.mistral.ai/guides/tokenization/) for the current template per model.

Three authoring disciplines on Mistral:

- **Use `apply_chat_template`.** Mistral's template versioning makes hand-templating particularly error-prone. Render through the tokenizer.
- **Author the system message in a dedicated role.** The newer Mistral templates support a first-class system role; the classic `[INST]` idiom stuffed system content into the `[INST]` block prefixed by a tag. Match your model's template.
- **Follow the Mistral "prompting capabilities" idioms for role-tagged examples.** The [Mistral prompting capabilities guide](https://docs.mistral.ai/guides/prompting-capabilities/) demonstrates few-shot by alternating `[INST]...[/INST]` and model-response turns, with a system framing in the first `[INST]` block. On the newer template, use the system turn + alternating turns pattern.

Example on the classic Mistral-Instruct template, for the triage task:

```
<s>[INST] You triage customer feedback for a mobile-app team. Respond with JSON only, with fields category, urgency, one_line_summary.

App froze and I lost my draft. [/INST] {"category":"bug","urgency":"high","one_line_summary":"freeze, data loss"}</s>[INST] Where do I change my email on file? [/INST]
```

On the newer template, the same prompt uses dedicated `system`, `user`, and `assistant` turns rendered via `apply_chat_template`.

Mistral's tool-use surface and function-calling format is documented in the [Mistral function-calling guide](https://docs.mistral.ai/capabilities/function_calling/); authoring responsibility is the tool `description` and the system-message policy for when to call which tool.

## Cohere Command R / Command A

Cohere's [prompt engineering docs](https://docs.cohere.com/docs/crafting-effective-prompts) describe a few family-specific authoring moves. Current Cohere models (Command R, Command R+, Command A) ship with:

- A **preamble** — Cohere's name for the system-level instruction block. Supported via the `preamble` field on the Co-here chat API.
- An explicit **documents** input — a structured list of document snippets that the model treats as grounded retrieval context, automatically cited in the output.
- A **tool-use framework** with a declarative `tools` schema similar to OpenAI / Anthropic.
- An **optional multi-step reasoning mode** for agentic use.

Authoring disciplines specific to Cohere:

- **Preamble carries role + task + style.** The [Cohere preamble guide](https://docs.cohere.com/docs/preambles) recommends a specific shape: Task and Context, Style Guide, and (optionally) a short example. This structural order improves adherence on Cohere models in Cohere's own evaluations.
- **Use the `documents` input for grounded QA.** Cohere's API accepts a `documents=[{title, snippet}, ...]` field; the model's response includes a `citations` field keyed to the documents. Prompt-authoring responsibility: the preamble's instructions for citing and the degenerate-case policy ("if the documents do not support an answer, say so"). The retrieval pipeline is `rag-engineer`'s; the document slot is first-class on Cohere.
- **Author the tool `description` fields.** As on OpenAI / Anthropic, the tool descriptions are prompt text. Review and version them.
- **Open-weight Command models run on standard Hugging Face chat templates.** If you serve Cohere's open-weight releases (e.g., Command R 35B) via vLLM or local inference, use `apply_chat_template` as with any other open-weight model; the tokenizer config carries the template.

Example — Cohere chat with a preamble and documents:

```python
import cohere

co = cohere.Client()
response = co.chat(
    model="command-a",
    preamble=(
        "## Task and Context\n"
        "You are a customer-support assistant for Mozart, a cloud-accounting SaaS.\n"
        "Answer the user's question strictly from the supplied documents.\n\n"
        "## Style Guide\n"
        "- Plain prose. One or two paragraphs.\n"
        "- Cite document titles inline when relevant.\n"
        "- If the documents do not support an answer, say 'Not covered in current documentation.'"
    ),
    documents=[
        {"title": "onboarding-FAQ.md", "snippet": "..."},
        {"title": "security-policy-v3.md", "snippet": "..."},
    ],
    message="What is the policy on MDM enrollment for contractors?",
)
```

Three moves from this chapter in one prompt: preamble-shaped system content, Cohere's first-class `documents` input, and a Style Guide section.

## Base models vs. instruction-tuned models

On every open-weight family, there is an instruction-tuned variant (what you ship against 99% of the time) and a base model (no chat template, no safety tuning, no instruction-following default). Authoring directly against the base is occasionally the right move — when the instruct variant over-refuses, when you want a specific completion-style output, or when you are fine-tuning on top of the base.

At this role's altitude, the discipline is:

- **Default to the instruct variant.** It is what the vast majority of prompts ship on.
- **Know that the base exists.** When you see unexpected behaviour from the instruct, the base is a diagnostic lever (does the base complete this differently?).
- **Base-model prompting is a different craft.** It is closer to completion-style prompting from the GPT-3 era — no chat wrapping, no system message, careful control of stop sequences. Out of scope for this module; mentioned here so you can point at it when it is the right answer and hand it to the right peer.

## Open-weight tool-use prompt-authoring

Across Llama 3.1+, Mistral, and Cohere Command, the tool-use surface has converged on a declarative tool-schema + a structured response format. The *prompt-authoring* slice is the same on all three:

- The **system / preamble** says when to call tools, how to compose multiple calls, and what to do with the results.
- The **tool `description`** sentence (one or two lines) is the single most important piece of prompt text for tool selection. Model families vary on how heavily they weight it, but every family reads it.
- The **parameter `description`** is prompt text; name parameters semantically.

The *wiring* — how the tool-call message is parsed on your inference stack, how the function is dispatched, how the response is fed back — varies substantially across serving stacks (vLLM, Ollama, Fireworks, Together) and is `context-engineer` / `applied-ai-engineer`'s surface, not ours.

## A worked Llama 3 prompt

Pulling the chapter together — a Llama 3.1 prompt for the document-grounded QA task:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Meta-Llama-3.1-70B-Instruct")

system_message = """
You are a product-support assistant for Mozart, a cloud-accounting SaaS.
Answer the user's question strictly from the supplied internal documents.

Rules:
- Never speculate beyond the documents.
- Decline politely if the question is not about the product.
- Cite document filenames at the end of your answer.
- If the documents do not support an answer, respond with
  "Not covered in current documentation."
""".strip()

documents_block = "\n\n".join(
    f"## {doc.filename}\n{doc.text}" for doc in retrieved_documents
)
user_message = documents_block + "\n\n---\n\nQuestion: " + user_question

prompt = tokenizer.apply_chat_template(
    [
        {"role": "system", "content": system_message},
        {"role": "user", "content": user_message},
    ],
    tokenize=False,
    add_generation_prompt=True,
)

# prompt now contains the correct <|begin_of_text|><|start_header_id|>... wrapping.
```

Five moves from this chapter in one prompt: tokenizer-rendered chat template, dedicated system message, Markdown delimiters in the user turn, documents-before-question ordering, and a degenerate-case policy.

## Common mistakes

- **Hand-writing the chat template.** Use `apply_chat_template`. The special tokens, whitespace, and generation-prompt handling are easy to get wrong.
- **Shipping a Llama prompt without setting `<|eot_id|>` as a stop token.** The model will sometimes invent a new `user` turn.
- **Using the old `[INST]` template on a newer Mistral model.** Check the model's tokenizer config; v3+ templates have a dedicated system role.
- **Treating open-weight serving stacks as interchangeable.** vLLM, Ollama, Hugging Face `transformers`, and Bedrock may apply the template slightly differently, especially around trailing whitespace and generation prompts. Test on the stack you ship on.
- **Dropping Anthropic XML tags verbatim into a Llama prompt.** They *mostly* work — the model does not have Claude's trained preference for XML — and will usually behave sensibly, but Markdown sectioning is the more idiomatic choice on Llama / Mistral / Cohere.
- **Forgetting the Cohere `documents` input.** On Cohere, document grounding has a first-class API field; smuggling the documents into the `message` body throws away Cohere's built-in citation support.
- **Treating "open-weight" as a single dialect.** Llama, Mistral, and Cohere each have their own templates, their own tool-use idioms, and their own base-model relationships. Read per family.

## Scope-boundary reminder

- **System / preamble text, tool `description` text, documents-slot framing, chat-template choice (which model variant to ship on), stop tokens**, and the *decision* to use `apply_chat_template` vs. a provider SDK are ours.
- **Serving infrastructure** (vLLM, Ollama, inference provider choice, batching, quantization) is `context-engineer` / `applied-ai-engineer`'s.
- **Base-model direct prompting** is a specialised craft; when a prompt would ship against a base model, the authoring handoff typically includes `fine-tuning-engineer` or applied-AI peers.
- **Tokenizer config pinning** — co-owned; we flag which model and template version our prompt was authored against.

## Summary

- Open-weight models expose the chat template as a first-class artifact; use `apply_chat_template` or the serving SDK, never hand-template.
- Llama 3.x uses header tokens (`<|start_header_id|>…<|end_header_id|>`) and `<|eot_id|>` as the turn terminator; follow the per-variant prompt-format docs.
- Mistral evolved from the classic `[INST]` idiom to a dedicated system / user / assistant template in v3+; check the model's tokenizer config.
- Cohere Command uses a `preamble` field with a documented Task-and-Context / Style-Guide shape, and a first-class `documents` input for grounded QA.
- Tool-use prompt authoring is similar across the three families: system-level policy + tool `description` text + parameter `description` text. Wiring and dispatch are `context-engineer`'s.
- The base model exists on every family; direct base-model authoring is a specialised craft that sits with `fine-tuning-engineer` and applied-AI peers, not this role's daily work.
- Pin the template to the model version; template details evolve across patch releases.
