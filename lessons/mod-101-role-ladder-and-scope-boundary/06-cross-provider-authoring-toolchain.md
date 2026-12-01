# Cross-Provider Authoring Toolchain

## Motivation

Mod-104 will drill cross-provider authoring in depth. This chapter sets up the toolchain the rest of the track needs on your laptop: the SDKs for the four model surfaces, one open-weight runtime for local experimentation, a prompt-centric evaluation runner (Promptfoo), and a prompt registry so every prompt you author in subsequent modules lands in version control from day one.

The goal is not to pick winners. The goal is to install enough of the cross-provider surface that you can author, run, evaluate, and version prompts against multiple providers without a tooling blocker, and to understand the role each piece of the chain plays.

## The toolchain in one picture

```
  ┌────────────────────── Prompt Registry ──────────────────────┐
  │   (pick one: PromptLayer / Humanloop / Latitude /           │
  │              Langfuse / LangSmith)                          │
  │                                                             │
  │   prompt artifacts, versions, change notes, rollout state   │
  └──────────────────────────────┬──────────────────────────────┘
                                 │
                                 ▼
  ┌────────────── Prompt Authoring (your editor) ───────────────┐
  │   prompt text, few-shot block, output schema, failure modes │
  └──────────────────────────────┬──────────────────────────────┘
                                 │
  ┌──────────────────────────────┴──────────────────────────────┐
  │                        Model Clients                        │
  │                                                             │
  │   anthropic   openai   google-genai   one open-weight       │
  │   (Claude)    (GPT)    (Gemini)       (Llama / Mistral)     │
  └──────────────────────────────┬──────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────── Promptfoo ──────────────────────────┐
  │   run the prompt across providers, diff outputs, score      │
  │   against goldens and LLM-as-judge rubrics                  │
  └─────────────────────────────────────────────────────────────┘
```

Each box corresponds to a concrete piece of software installed in the exercises for this chapter and exercised across mod-102 through mod-112.

## 1. The three managed-provider SDKs

Install the current Python SDKs for the three major providers. Every example in this track assumes all three are importable; most examples use one, but mod-104 sweeps across all three for the same prompt.

```bash
pip install anthropic openai google-genai
```

Smoke-test prompt — the *same* instruction, authored in each provider's idiom:

```python
import os
import anthropic
from openai import OpenAI
from google import genai

PROMPT = (
    "You are a cross-provider smoke test. Reply with exactly the string "
    "'ok' and nothing else."
)
USER = "ping"

# Anthropic — Claude
claude = anthropic.Anthropic()  # ANTHROPIC_API_KEY env var
resp_claude = claude.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16,
    system=PROMPT,
    messages=[{"role": "user", "content": USER}],
)
print("claude:", resp_claude.content[0].text)

# OpenAI
oai = OpenAI()  # OPENAI_API_KEY env var
resp_oai = oai.chat.completions.create(
    model="gpt-5",
    messages=[
        {"role": "developer", "content": PROMPT},
        {"role": "user", "content": USER},
    ],
)
print("openai:", resp_oai.choices[0].message.content)

# Google Gemini
goog = genai.Client()  # GEMINI_API_KEY env var
resp_goog = goog.models.generate_content(
    model="gemini-2.5-pro",
    config={"system_instruction": PROMPT},
    contents=USER,
)
print("gemini:", resp_goog.text)
```

Observations the smoke test is designed to surface:

- Each provider uses a different message-shape idiom. Anthropic keeps `system` separate; OpenAI treats `developer` as the system-equivalent role; Google uses `system_instruction` inside a `config` object. Prompt text can be portable; *delivery* is provider-specific.
- Model IDs differ per provider and change over time. Confirm the current generally-available model in each provider's docs when you install:
  - [Anthropic — Models overview](https://docs.anthropic.com/en/docs/about-claude/models)
  - [OpenAI — Models](https://platform.openai.com/docs/models)
  - [Google — Gemini models](https://ai.google.dev/gemini-api/docs/models/gemini)
- API keys live in environment variables, never in prompt artifacts. Use a `.env` file loaded via `python-dotenv` or similar; never commit keys.

## 2. One open-weight runtime

The managed providers are not the whole universe. Some features demand a locally-hosted model — data-residency constraints, offline development, cost control, or just to understand what "the model" is independent of a vendor UX. Pick one open-weight runtime and keep a small model running on your laptop.

Three plausible choices, pick one:

- **[Ollama](https://ollama.com/)** — single-binary runtime for Llama / Mistral / Qwen / Gemma; the easiest install if you've never run a local model before.
- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** — the low-level runtime most tools wrap; worth knowing for performance and quantisation control.
- **[vLLM](https://docs.vllm.ai/)** — production-shape inference server; worth knowing if your target deployment is a server rather than a laptop.

Minimal Ollama smoke test (equivalent on the other two is in their quickstarts):

```bash
# install: see https://ollama.com/download
ollama pull llama3.2:3b     # ~2 GB
ollama run llama3.2:3b "reply with exactly 'ok' and nothing else"
```

Then from Python (Ollama exposes an OpenAI-compatible HTTP API):

```python
from openai import OpenAI

local = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
resp = local.chat.completions.create(
    model="llama3.2:3b",
    messages=[
        {"role": "system", "content": "Reply with exactly 'ok' and nothing else."},
        {"role": "user", "content": "ping"},
    ],
)
print("ollama:", resp.choices[0].message.content)
```

Why bother: when mod-107 red-teams prompts, you want a sandbox you can jailbreak without burning managed-provider budget or tripping their abuse detectors. An open-weight model on your laptop is that sandbox. Mod-104 revisits the open-weight dialect in depth.

## 3. Promptfoo — the prompt-centric evaluation runner

[Promptfoo](https://www.promptfoo.dev/docs/intro/) is an open-source CLI that runs the same prompt against multiple providers, captures outputs, and scores them against assertions (exact match, regex, semantic similarity, LLM-as-judge rubric). It is the eval runner the rest of the track uses for examples; mod-106 drills prompt-centric evaluation in depth.

Install:

```bash
npm install -g promptfoo
# or run via npx without installing globally: npx promptfoo@latest
```

Minimal cross-provider eval — the "support-handoff summariser" prompt from chapter 01, evaluated against three providers, scored on two assertions:

```yaml
# promptfooconfig.yaml
providers:
  - anthropic:messages:claude-sonnet-4-6
  - openai:chat:gpt-5
  - google:gemini-2.5-pro

prompts:
  - |
    You are a support-handoff summariser for an on-call engineer.
    Given a customer support thread, produce exactly four labelled
    sections: Customer, Problem, What's been tried, Next step.
    Each section under 40 words. If a section is unknown from the
    thread, write 'unknown' rather than inventing content.

    Thread:
    {{thread}}

tests:
  - vars:
      thread: |
        Customer: Export keeps failing.
        Agent: Which browser? Any error shown?
        Customer: Chrome, says "network error" after 30s.
    assert:
      - type: contains
        value: "Customer:"
      - type: contains
        value: "Next step:"
      - type: llm-rubric
        value: |
          The response contains exactly the four required sections
          (Customer, Problem, What's been tried, Next step) and each
          is under 40 words.
```

Run:

```bash
promptfoo eval
promptfoo view   # launches the results UI
```

Promptfoo is the first *shared* artifact the toolchain produces: a `promptfooconfig.yaml` captures *what you tested and how*, versioned alongside the prompt text in git.

## 4. A prompt registry — pick one

Ad-hoc prompt editing across text files is fine for the first week. It does not survive a shipping product. A prompt registry is the system of record for prompt artifacts — versions, change notes, reviewers, evaluation deltas, rollout state. Mod-105 operationalises the registry workflow.

Pick one of the five below for this track. All five cover the shape the curriculum assumes (versioned prompts, API-addressable by ID, eval attachment). There is no single right answer; the goal is to pick one *now* so every exercise from mod-102 onward writes to the same registry:

| Platform | Docs | Fit |
|---|---|---|
| [PromptLayer](https://docs.promptlayer.com/) | Mature, prompt-library-first product | Good default for this track |
| [Humanloop](https://humanloop.com/docs) | Prompt lifecycle + eval + human feedback | Good if you plan to run human eval |
| [Latitude](https://docs.latitude.so/) | Open-source prompt engineering platform | Good if you want self-hosting |
| [Langfuse](https://langfuse.com/docs/prompts/get-started) | Open-source LLM observability + prompts | Good if you also need tracing (mod-111) |
| [LangSmith](https://docs.smith.langchain.com/) | LangChain's eval + tracing + prompts | Good if you already use LangChain |

Pattern each platform exposes the same way: fetch a prompt by name and version from your application, don't inline the text.

```python
# illustrative — exact SDK varies per platform
prompt = registry.get_prompt(
    name="support-handoff-summariser",
    version="2.3.0",   # or "@production", "@staging"
)
rendered = prompt.render(thread=thread_text)
```

The invariant this sets up: production prompt text never lives only in a Python file. It lives in the registry, under a semantic version, with an owner and an eval delta. The application pulls it by ID.

## 5. The scaffold directory this track assumes

By the end of this chapter's exercise, your working copy has a layout that will carry across mod-102 → mod-112. One suggested shape:

```
prompt-engineering-sandbox/
├── .env                        # API keys (gitignored)
├── pyproject.toml              # pinned SDKs
├── prompts/                    # prompt source of truth, synced to registry
│   └── support-handoff-summariser/
│       ├── prompt.md
│       ├── spec.md             # from mod-103
│       └── versions.json
├── evals/                      # promptfooconfig.yaml per prompt
│   └── support-handoff-summariser/
│       └── promptfooconfig.yaml
├── fixtures/                   # golden + regression inputs
│   └── support-handoff-summariser/
│       └── goldens.jsonl
└── scripts/                    # one-off smoke tests like the one above
```

This is not the only shape; it is one shape that composes with the modules below.

## 6. What to check before you move on

Before leaving this chapter, you should be able to run each of these from a fresh terminal without hunting for a missing dependency or key:

1. A cross-provider smoke test against Anthropic, OpenAI, and Google that prints three `ok` lines
2. An open-weight smoke test against your chosen local runtime
3. `promptfoo eval` against a trivial config that compares two providers
4. A `registry.get_prompt("name", version="v1")`-shape call against your chosen registry

Exercise 04 of this module walks each step.

## Summary

- Install three managed-provider SDKs (Anthropic, OpenAI, Google) and run a `ping -> ok` across all three.
- Install one open-weight runtime (Ollama / llama.cpp / vLLM) for sandboxing and offline work.
- Install [Promptfoo](https://www.promptfoo.dev/docs/intro/) and run a trivial cross-provider eval.
- Pick one prompt registry (PromptLayer / Humanloop / Latitude / Langfuse / LangSmith) and author your first registered prompt.
- Set up a sandbox directory with `prompts/`, `evals/`, `fixtures/` that the rest of the track writes into.
