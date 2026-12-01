# Multimodal Prompting at Working Altitude

## Motivation

Every major provider now accepts more than text. Anthropic's Claude 3+ and 4.X accept images; OpenAI's GPT-4-class and GPT-5-class accept images; Gemini is natively multimodal (image, audio, video, PDF); Llama 3.2-Vision, Mistral's Pixtral, and Cohere's Aya-Vision cover the open-weight side. A product-side Prompt Engineer in 2026 regularly authors prompts with an image or audio attached — for a receipt extractor, a UI-screenshot debugger, a voice-note summariser, a document classifier.

The scope rule for this role is clear: *author multimodal prompts at a working altitude*. That means:

- You can author an image+text or audio+text prompt against the two or three providers you work on.
- You know how each provider packages the modality (URL vs. base64 vs. inline-data vs. file-reference) and where it goes in the message structure.
- You know the authoring moves that are modality-specific — asking the model to describe what it sees before reasoning, naming the elements of a UI, grounding an answer in a specific document region.

What you do *not* do at this altitude:

- Image preprocessing (resize, crop, OCR fallback) — `applied-ai-engineer` / `context-engineer`.
- Multimodal retrieval pipelines (CLIP-based nearest-neighbour, visual-doc indexing) — `rag-engineer`.
- Model training on multimodal data — AI Engineering family.
- Video-chunking strategies, audio diarisation pipelines — applied-AI peers.

This chapter is pragmatic rather than exhaustive — a short, concrete walkthrough of what the prompt text looks like for each provider, and the authoring moves that reliably improve multimodal task quality.

## The common structure: `parts` / `content blocks` / `message parts`

Across the three managed providers, the authoring surface converges on the same abstraction: a `user` message is a *list of parts*, each part is a text block or a modality block, and the model sees them in order.

- **Anthropic** — a `user` message's `content` is a list of content blocks: `{"type": "text", "text": "..."}`, `{"type": "image", "source": {...}}`, `{"type": "document", "source": {...}}` for PDFs. See [Anthropic's vision guide](https://docs.anthropic.com/en/docs/build-with-claude/vision).
- **OpenAI** — a message's `content` can be a string or a list of content parts: `{"type": "text", "text": "..."}`, `{"type": "image_url", "image_url": {"url": "..."}}`. See [the OpenAI vision guide](https://platform.openai.com/docs/guides/vision).
- **Gemini** — a `user` content has a `parts` list: `{"text": "..."}`, `{"inline_data": {"mime_type": "image/jpeg", "data": "..."}}`, `{"file_data": {...}}`. See [Gemini image understanding](https://ai.google.dev/gemini-api/docs/image-understanding) and [Gemini audio understanding](https://ai.google.dev/gemini-api/docs/audio).

Three parts-list disciplines that are provider-independent:

1. **Image or document part first; text part second.** All three providers' primary guidance recommends placing the modality content before the task instructions. This is the multimodal analogue of Anthropic's long-context primacy: the model attends more reliably when the input it operates on is placed before the operation.
2. **One image at a time, named if multiple.** When a prompt includes multiple images, give each a name in text ("Figure A", "Figure B", "Receipt 1", "Receipt 2") and refer to the names when asking the model to compare them. Position-relative references ("the second image") work but are more fragile.
3. **Describe-then-reason, where quality matters.** For complex image tasks, asking the model to *first describe what it sees in the image*, then *answer the question*, measurably improves accuracy. This is a lightweight image-flavoured CoT; it costs output tokens but reduces hallucination.

## Image + text — Anthropic

Anthropic accepts images in a `user` message's content list:

```python
import anthropic
import base64

client = anthropic.Anthropic()

with open("receipt.jpg", "rb") as f:
    image_bytes = f.read()

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    system=(
        "You extract structured line items from receipts. "
        "Return JSON with fields: merchant, date, currency, "
        "line_items (list of {description, quantity, unit_price, total}), subtotal, tax, total."
    ),
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/jpeg",
                        "data": base64.b64encode(image_bytes).decode("utf-8"),
                    },
                },
                {
                    "type": "text",
                    "text": (
                        "First describe the receipt layout briefly inside <description>...</description>. "
                        "Then emit the JSON inside <output>...</output>."
                    ),
                },
            ],
        },
        {"role": "assistant", "content": "<description>"},  # prefill
    ],
)
```

Idiomatic Claude moves carried over from chapter 02: XML tags for structured regions, prefill to steer the opening token, system field for role and output shape. Multimodal-specific move: image part first, then the instruction text.

Anthropic's vision guide covers image size limits, batching multiple images, and the behaviour of the "high" vs. "low" detail modes where applicable.

## Image + text — OpenAI

OpenAI's image input is passed as a URL or a base64 data URL:

```python
from openai import OpenAI
from pydantic import BaseModel
from typing import Literal

class LineItem(BaseModel):
    description: str
    quantity: float
    unit_price: float
    total: float

class ReceiptExtract(BaseModel):
    merchant: str
    date: str
    currency: Literal["USD", "EUR", "GBP", "other"]
    line_items: list[LineItem]
    subtotal: float
    tax: float
    total: float

client = OpenAI()
response = client.chat.completions.parse(
    model="gpt-5",
    messages=[
        {
            "role": "developer",
            "content": "You extract structured line items from receipts.",
        },
        {
            "role": "user",
            "content": [
                {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{b64}"}},
                {"type": "text", "text": "Extract the receipt."},
            ],
        },
    ],
    response_format=ReceiptExtract,
)
```

Carried over from chapter 03: `developer` role, Structured Outputs. Multimodal-specific: `image_url` content part first, text part second, Pydantic model enforcing the extraction shape.

OpenAI's vision guide covers the detail parameter (`low` / `high` / `auto`) and the token-cost model for images. Setting detail is partly a cost decision and partly a quality one; in our terms, it is an authoring-adjacent parameter that belongs in the prompt artifact.

## Image + text — Gemini

Gemini's image input is a `parts` entry in the `user` content:

```python
from google import genai
from google.genai import types

client = genai.Client()

image = types.Part.from_bytes(data=open("receipt.jpg", "rb").read(), mime_type="image/jpeg")

response = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[
        {"role": "user", "parts": [
            image,
            {"text": "Extract the receipt as JSON."},
        ]},
    ],
    config={
        "system_instruction": "You extract structured line items from receipts.",
        "response_mime_type": "application/json",
        "response_schema": ReceiptExtract,
    },
)
```

Carried over from chapter 04: `system_instruction`, `response_schema`, `response_mime_type`. Multimodal-specific: image part first in the `parts` list.

Gemini supports images, PDFs, audio, and video natively — the multimodal part types cover each. PDFs on Gemini are a first-class input on 2.0+ models; the image-understanding guide and the PDF-processing guide cover the behaviour.

## Audio + text — where supported

Audio + text prompting is less widely standardised than image + text, but two surfaces matter today:

- **Gemini** accepts audio as a `parts` entry (`inline_data` with an audio mime type, or `file_data` pointing at an uploaded audio file). See the [Gemini audio understanding guide](https://ai.google.dev/gemini-api/docs/audio). The authoring pattern is the same: audio part first, text instruction second; ask the model to transcribe or summarise or answer a question about the audio.
- **OpenAI** exposes audio-input models (GPT-4o-class and later) through the Chat Completions and Realtime APIs; the audio arrives as a content part with `{"type": "input_audio", "input_audio": {"data": base64, "format": "wav"}}`. See [the OpenAI audio guide](https://platform.openai.com/docs/guides/audio).

Anthropic does not accept audio as a direct input as of the current generation; an audio task that needs to run on Claude ships via an audio-to-text pre-processing step owned by applied-AI peers.

Authoring moves specific to audio:

- **State the audio shape in the prompt.** "The attached audio is a one-minute customer-support call" is better than leaving the model to guess.
- **Ask for a transcript before the summary when quality matters.** Models that transcribe implicitly before summarising will sometimes hallucinate content the audio did not contain; an explicit transcription step surfaces the hallucination earlier.
- **Beware of diarisation assumptions.** "The attached audio has two speakers; the first voice is the customer, the second is the agent" is a prompt-level framing. The model is not reliably diarising by acoustic cues; it is using cues from the prompt plus the audio's content. If diarisation is critical, that is an applied-AI pipeline.

## Document and PDF inputs

PDFs are treated differently by each provider:

- **Anthropic** accepts PDF inputs as `document` content blocks (base64-encoded PDF); Claude processes the content directly. See the vision / documents section of [Anthropic's vision guide](https://docs.anthropic.com/en/docs/build-with-claude/pdf-support).
- **OpenAI** accepts PDFs as file inputs on the Responses API via file references or as image inputs after conversion to images.
- **Gemini** accepts PDFs as a part type on 2.0+ models; the model operates on the PDF directly.

For a document-heavy feature, prompt-authoring moves generalise:

- **Ask the model to quote the relevant passages before answering.** As with long-context text in chapter 02, grounding-by-quoting measurably reduces hallucination on grounded QA.
- **Identify documents by name.** When multiple documents are supplied, name them inline so the model can cite them back.
- **Specify a degenerate case.** "If the document does not contain the requested information, say so plainly rather than guessing" is a one-line policy that pays off repeatedly.

## Open-weight multimodal

On the open-weight side:

- **Llama 3.2 Vision** accepts images in the chat template via image tokens; see the [Llama 3.2 vision prompt-format doc](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_2-vision/) for the current template.
- **Mistral Pixtral** accepts images as content parts in the newer Mistral templates.
- **Cohere Aya Vision / Command A Vision** (where available) follows Cohere's multimodal-input conventions.

Authoring moves are the same: image part first, text part second, idiomatic framing for the model family. Chat-template discipline from chapter 05 applies — use the tokenizer's rendering, do not hand-write the image-token placeholders.

## The three high-return authoring moves across providers

Regardless of provider, three moves consistently improve multimodal task quality:

1. **Describe-then-reason.** Ask the model to describe what it sees / hears before answering. For a UI screenshot, ask it to enumerate the visible widgets first. For a receipt, ask for the merchant and the structure before the line items. For an audio recording, ask for a transcript first. Costs output tokens; improves accuracy.
2. **Name multiple modality objects.** Image 1 / Image 2 / Receipt A / Receipt B — the model follows named references far more reliably than positional ones.
3. **State the modality's role in the prompt.** "The attached image is a screenshot of our iOS app's settings screen." "The attached PDF is a rental agreement." Priming the model with the *kind* of content it is looking at yields better results than leaving it to infer.

A fourth move, provider-specific: **Structured Outputs / `response_schema` / prefill all work on multimodal tasks the same way they do on text-only tasks.** If you are doing structured extraction from an image, reach for the structured-output surface. The modality is just another content part; the extraction discipline is the same.

## Common mistakes

- **Text part first.** All three major providers' guidance (and the behaviour) favours modality-first, text-second. Switching the order usually degrades accuracy by a few points for little benefit.
- **Unnamed images in multi-image prompts.** If you have three images, name them. The prompt will route attention more reliably.
- **Base64 when a URL will do (and vice versa).** On OpenAI, a signed URL is often cheaper to send. On Anthropic, base64 is the primary path (images-by-URL is also supported on current models). On Gemini, use the Files API for large inputs; use inline base64 for small ones. Per-provider defaults are documented in each vision guide.
- **Treating image size as free.** Each provider bills images at a token-equivalent rate; the detail parameter on OpenAI, the implicit resolution on Anthropic, the file-size limits on Gemini — know the cost model for the provider you ship on.
- **Overreaching into the modality pipeline.** OCR, image preprocessing, audio diarisation — these are not prompt-authoring work. If you find yourself owning them, you are over the altitude line.
- **Expecting multimodal to port unchanged.** Image-part shapes differ by provider; audio support varies; PDFs differ. Cross-provider testing is essential on multimodal features.

## Scope-boundary reminder

- **Prompt text that operates on the modality, the parts arrangement, the describe-then-reason framing, the named references to images, the modality-shape priming sentence, and the degenerate-case policy** are ours.
- **Image preprocessing, OCR fallbacks, audio diarisation and chunking, video frame extraction, file-upload pipelines, token-cost / size tuning** are `applied-ai-engineer` / `context-engineer`'s.
- **Multimodal retrieval pipelines** (CLIP-based search, visual-document indexing) are `rag-engineer`'s.
- **Model choice for a multimodal feature** (vision-capable vs. text-only route) is co-owned with `applied-ai-engineer`; we flag the authoring differences between the two routes.

## Summary

- Multimodal prompting at authoring altitude is about three things: the parts-list arrangement in each provider's message shape, the three high-return authoring moves (describe-then-reason, name multiple objects, prime the modality's role), and a working knowledge of each provider's image / audio / PDF surface.
- All three major managed providers converge on the same abstraction: a user message is a list of parts; modality parts come first, text parts second.
- Audio + text is well-supported on Gemini and OpenAI today; not on Anthropic natively. If your feature needs audio and ships on Claude, audio-to-text pre-processing lives with applied-AI peers.
- Structured Outputs / `response_schema` / prefill all compose with multimodal inputs; the modality is orthogonal to the structural enforcement.
- The scope line is firm: prompt text yes, modality pipeline no. Hand the pipeline across the boundary to `context-engineer` / `applied-ai-engineer` / `rag-engineer`.
- On open-weight models, multimodal follows the chat-template discipline from chapter 05 — use the tokenizer / serving SDK, not hand-rolled image-token placeholders.
