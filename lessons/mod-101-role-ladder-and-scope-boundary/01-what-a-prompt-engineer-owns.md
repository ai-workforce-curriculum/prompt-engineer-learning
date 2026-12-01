# What a Prompt Engineer Owns

## Motivation

Many job titles in the AI boom touch "prompts." Most of them author prompts incidentally as part of a larger job — shipping a feature, building an agent, running an eval, writing policy. A **Prompt Engineer** is the person on an AI-powered product team whose primary artifact *is the prompt itself*: the system prompt, the user-template, the few-shot block, the output schema, the agent persona, the tool-call brief, and the lifecycle around all of them.

Before the scope-boundary modules (02, 03, 04 below) can draw lines against neighbouring roles, we have to be precise about what this role carries day-to-day. This chapter pins that down by cross-walking four authoritative descriptions of the practice:

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/) and [Learn Prompting](https://learnprompting.org/)

Each provider describes the same craft in slightly different words. The intersection is where the role lives.

## Core concept: the prompt as a first-class product artifact

At a product company shipping LLM-powered features, there is a stable set of artifacts that *only the Prompt Engineer owns end-to-end*:

1. **The prompt text itself** — system prompts, user-message templates, few-shot exemplars, instructional preambles, role-framing blocks, output-format specifications, refusal and safety clauses. The literal strings that go into `messages=[{"role": "system", "content": ...}]`.
2. **The prompt's input-variability map** — every slot the surrounding application fills in (user query, retrieved chunks, tool-call results, prior-turn summaries). The Prompt Engineer specifies what each slot is for, what shape it must arrive in, and how the prompt degrades when a slot is missing or malformed.
3. **The expected output contract** — natural-language shape, JSON Schema, tool-call envelope, Markdown structure, refusal wording. This is a contract the surrounding application and its downstream consumers are entitled to rely on.
4. **The prompt's failure-mode inventory** — the enumerated list of ways this prompt can produce a wrong, unsafe, or off-spec output, and the mitigations the prompt text itself applies (instruction hierarchy, guardrails, fallbacks).
5. **The prompt's version history** — every change tracked in a prompt registry, with a change note, an eval delta, a reviewer, and a rollout decision. Prompts are not edited in place in production.
6. **The prompt's evaluation surface** — the golden set, the pairwise side-by-side rubric, the regression fixtures. The Prompt Engineer *owns the eval at the prompt level* (mod-106); eval-infrastructure depth defers to the eval engineer peer.
7. **The prompt's agent-level composition** — in agentic features, the planner / actor / reflection / replanning prompts, the persona and safety clauses, the ReAct scratchpad shape (mod-109).

These seven artifacts are the Prompt Engineer's deliverables. Everything else on the feature — the framework, the SDK code, the retrieval pipeline, the tool definitions as code, the serving stack, the UI, the eval harness itself — belongs to a different role on the team.

## What the four provider docs agree on

Read the four sources side-by-side and the same seven duties keep reappearing under different vocabulary:

| Duty | Anthropic | OpenAI | Google (Gemini) | DAIR.AI / Learn Prompting |
|---|---|---|---|---|
| Be explicit about role / goal / tone | "Give Claude a role," "Be clear and direct" | "Write clear instructions" | "Give clear and specific instructions" | "Role prompting," "System messages" |
| Use examples (few-shot) | "Use examples (multishot prompting)" | "Provide examples" | "Include few-shot examples" | "Few-shot prompting" |
| Decompose complex tasks | "Chain complex prompts" | "Split complex tasks into simpler subtasks" | "Break down complex tasks" | "Chain-of-thought," "Least-to-most" |
| Elicit reasoning explicitly | "Let Claude think (CoT)" | "Give models time to think" | "Use chain-of-thought prompting" | "CoT," "Self-consistency," "ToT" |
| Prefill / shape the output | "Prefill Claude's response," "Control output format" | "Specify the desired format," "Structured Outputs" | "Specify the output format" | "Output formatting," "Output indicators" |
| Ground responses in context | "Long context tips" | "Use reference text" | "Use context to tailor responses" | "In-context learning," "Retrieval augmentation" |
| Test and iterate | "Define success criteria," "Develop test cases" | "Test changes systematically" | "Experiment with prompts" | "Prompt iteration cycle" |

The craft is the composition of those seven duties into a single artifact that ships. Anthropic calls it "prompt engineering"; OpenAI calls it "prompt engineering"; Google calls it "prompt design"; DAIR.AI and Learn Prompting call it "prompting." Four names, one job.

## Concrete example: the same artifact in each dialect

A "summarise a customer support thread for the next on-call engineer" feature has one prompt-engineering artifact — the system prompt — expressed in three provider dialects. The *prompt text* is the Prompt Engineer's artifact; the SDK wrapper around it is not.

Anthropic (Claude) — XML-tag idiom, system parameter separate from messages:

```python
import anthropic

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system=(
        "You are a support-handoff summariser for an on-call engineer. "
        "Given a <thread> of customer messages and agent replies, produce "
        "a <handoff> block with exactly four sections: Customer, Problem, "
        "What's been tried, Next step. Keep each section under 40 words. "
        "If a section is unknown from the thread, write 'unknown' rather "
        "than inventing content."
    ),
    messages=[{"role": "user", "content": f"<thread>\n{thread_text}\n</thread>"}],
)
```

OpenAI — Chat Completions / Responses, developer role, structured outputs:

```python
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-5",
    messages=[
        {
            "role": "developer",
            "content": (
                "You are a support-handoff summariser for an on-call engineer. "
                "Given a customer support thread, produce a JSON object with "
                "fields {customer, problem, tried, next_step}. Each string "
                "under 40 words. If unknown, use the literal string 'unknown'."
            ),
        },
        {"role": "user", "content": thread_text},
    ],
    response_format={"type": "json_object"},
)
```

Google Gemini — single system instruction, content parts:

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-2.5-pro",
    config={
        "system_instruction": (
            "You are a support-handoff summariser for an on-call engineer. "
            "Given a customer support thread, produce exactly four labelled "
            "sections: Customer, Problem, What's been tried, Next step. "
            "Each section under 40 words. If a section is unknown from the "
            "thread, write 'unknown' rather than inventing content."
        ),
    },
    contents=thread_text,
)
```

Across all three the *authoring decisions* are identical: give it a role, define the output contract, cap the length, specify the refusal behaviour when inputs are missing. The idiom differs; the craft is the same. Mod-104 drills the cross-provider work in depth.

## Where the role lives on the team

A product team shipping LLM features typically has:

- A **product manager** who owns the feature decision and the success metrics
- A **designer** / **content designer** who owns the user-facing wording and interaction model
- One or more **applied-AI engineers** who own the feature's code — framework, integration, UI
- A **context engineer** who owns the context envelope — tool definitions, retrieval, memory, caches
- An **eval engineer** who owns the eval infrastructure
- A **risk engineer** who owns the harm model and red-team programme
- A **Prompt Engineer** — the role this track prepares you for — who owns the seven artifacts above, as the product-side specialist on prompt text, prompt lifecycle, and the prompt-authoring craft

Smaller teams collapse multiple roles into one person. That doesn't change what the *prompt-engineering artifact* is; it just means one person is wearing more hats that week. The point of the role name is that *someone* must own prompts as a product artifact with the same change-management rigour as code — version them, review them, evaluate them, roll them out, roll them back. When that work is nobody's job, prompts rot and ship regressions into production silently.

## Summary

- The Prompt Engineer is the product-side specialist whose primary deliverable is the prompt itself and its lifecycle.
- The four authoritative descriptions (Anthropic, OpenAI, Google Gemini, DAIR.AI / Learn Prompting) agree on the seven core duties: role/goal framing, examples, decomposition, reasoning elicitation, output shaping, context grounding, test-and-iterate.
- The seven deliverables are: prompt text, input-variability map, output contract, failure-mode inventory, version history, evaluation surface, agent-level composition.
- The next chapters pin down where this role sits on the ladder (chapter 02) and where its ownership ends against the AI Engineering (chapter 03) and AI Governance (chapter 04) families.
