# Prompt-as-Code and Meta-Prompts

## Motivation

Chapters 01 through 06 treated the prompt as a record in a registry. That is one of two valid shapes for the artifact. The other is *prompt as code* — the prompt lives as a typed Python (or TypeScript) construct inside the application repo, moves through Git review alongside the code that calls it, and is published to a registry only as a last step. Both shapes end up at the same lifecycle; the question is where the authoring, diff, and review experience lives.

A separate question — and worth keeping separate — is *where the prompt text came from*. For the past couple of years, the major providers and open-source projects have shipped *meta-prompts* — prompts that generate prompts — as drafting assistants. They are useful. They are not authoritative. The learning objective is explicit: *use Anthropic's prompt generator (meta-prompt) and similar as drafting assistants, not authoritative authors*.

This chapter addresses both: the prompt-as-code frameworks that let the artifact ride Git review well (DSPy, Mirascope), and the meta-prompt drafting tools that get a first draft onto the page.

## Why prompt-as-code at all

The registry-first path (chapters 02–03) makes the prompt readable and editable by non-engineers, which is often the right wedge. The prompt-as-code path optimises for a different wedge: reviewers who read code anyway see the prompt as part of the code review, and the prompt's input shape, output shape, and call site change together in a single commit.

Two consequences follow:

- **Semantic diffs are structural.** When a prompt is a Python class with typed fields, renaming an input field shows up in a diff as a renamed attribute — a signal Git review tooling already knows how to handle — rather than as a changed string a reviewer has to visually parse.
- **Type-check-at-import-time.** If the prompt's input template references a variable the application does not pass, a type-checked prompt catches that at CI rather than at runtime. String-interpolated prompts cannot.

Prompt-as-code is not a replacement for the registry. In mature setups the two layers compose: the prompt is authored as code, reviewed as code, and *published* to the registry as a version. The registry remains the system of record for what is live; the code remains the system of record for what is authored. The lifecycle from chapter 03 is unchanged — draft, eval, review, staging, canary, production, retired — only the authoring surface differs.

## DSPy signatures

[DSPy](https://dspy.ai/) is the Stanford NLP group's framework for programming language models. Its argument, which the [DSPy documentation](https://dspy.ai/) states up front, is that "prompting" treats the LM like a black box and produces brittle strings; "programming" declares what a module takes and returns, and lets the framework compose and optimise the prompt. In DSPy, the central unit is the *signature* — a typed declaration of a task's inputs and outputs.

A DSPy signature is either an inline string (`"question -> answer"`) or a class with typed fields. The class form, which is what you want for anything non-trivial, reads like this (consult the [DSPy documentation](https://dspy.ai/) for current API):

```python
import dspy

class HandoffSummary(dspy.Signature):
    """Summarise a customer support thread into a four-field on-call handoff.
    If a section is unknown from the thread, write 'unknown' rather than inventing content."""

    thread: str = dspy.InputField(desc="The full support thread, oldest message first.")
    customer: str = dspy.OutputField(desc="Short phrase identifying the customer or account.")
    problem: str = dspy.OutputField(desc="The problem the customer is reporting, under 40 words.")
    tried: str = dspy.OutputField(desc="What has already been tried, under 40 words.")
    next_step: str = dspy.OutputField(desc="The next concrete action, under 40 words.")

summariser = dspy.Predict(HandoffSummary)
handoff = summariser(thread=thread_text)
```

Two observations relevant to this module:

- The *prompt text* is no longer a hand-authored string. It is generated at call time from the signature's docstring, field descriptions, and types. The artifact under Git review is the signature; the rendered prompt is an output.
- The surface a reviewer diffs is small and structural. Adding an output field, tightening a description, renaming an input — each shows up as a few-line Python diff.

For versioning, the signature lives in the repo and moves with Git (commit SHA, semver tag). When the artifact is published to the registry, a tool renders the signature into prompt text and writes it to a version record. The registry record carries the full dependency pins (chapter 01); the Git commit carries the signature. mod-106's eval harness and this module's lifecycle work on top of both.

DSPy has more machinery than signatures — modules, compilers, teleprompters that *optimise* prompts against a metric. That optimisation layer is in scope for `applied-ai-engineer` and `ai-eval-engineer`, not necessarily this role. A Prompt Engineer using DSPy is primarily using the signature abstraction as an authoring surface. The optimisation layer is a tool you adopt deliberately, with the understanding that machine-generated prompts need the same eval gate and review template as hand-authored ones.

## Mirascope typed prompts

[Mirascope](https://mirascope.com/) takes a different stance on the same problem. Rather than a signature that is rendered into a prompt, Mirascope lets you author the prompt text directly as a Python function or class decorated with a provider-specific call, with Pydantic types for input and output. From the Mirascope docs:

```python
from mirascope.core import anthropic, prompt_template
from pydantic import BaseModel

class Handoff(BaseModel):
    customer: str
    problem: str
    tried: str
    next_step: str

@anthropic.call(model="claude-sonnet-4-6", response_model=Handoff)
@prompt_template(
    """
    SYSTEM:
    You are a support-handoff summariser for an on-call engineer.
    Given a <thread> of customer messages and agent replies, produce
    a Handoff object with the four fields.
    If a section is unknown, write 'unknown' rather than inventing content.

    USER:
    <thread>
    {thread}
    </thread>
    """
)
def summarise_handoff(thread: str) -> Handoff: ...

handoff = summarise_handoff(thread=thread_text)
```

Mirascope sits closer to the hand-authored shape than DSPy does: the prompt text is still visible and editable in the file. What it adds:

- **Typed inputs and outputs via Pydantic.** The Python type checker enforces the input shape; the response model enforces the output shape by requesting a structured output from the provider (mod-108).
- **Provider abstraction.** The `@anthropic.call` decorator has peers for other providers; the prompt text itself is still in the file. Cross-provider authoring (mod-104) works through this surface.
- **Composability.** Prompts are functions; functions compose.

Consult the [Mirascope documentation](https://mirascope.com/) for the current API and feature set; the illustrative code above is to communicate the authoring shape.

As with DSPy, the artifact under Git review is the decorated function. Publishing to the registry extracts the prompt template, the model ID, the structured-output schema, and the decoding config into a registry record.

## Choosing: signature-style, mirascope-style, or neither

A compact decision frame:

- **If prompts are the object of iteration and the eval loop drives changes** — frequent variant exploration, metric-driven optimisation, formal structure matters more than readable prompt text — DSPy's signature abstraction and its compiler infrastructure earn their complexity.
- **If prompts are hand-authored by humans and read by reviewers who want the literal text on the page** — Mirascope's decorator shape preserves human authorship while adding Python typing and provider abstraction.
- **If the team's wedge is non-engineer editability** — neither. Stay with the registry-first path from chapters 02–03, and treat these frameworks as a later optimisation.

Both frameworks compose with the registry, not against it. The registry remains the system of record for what is live. The code frameworks are authoring surfaces.

## Meta-prompts as drafting assistants

The major providers now ship *prompt generators* — prompts that take a task description and emit a draft prompt. They are useful first drafts. They are not authoritative.

- [Anthropic — Generate a prompt](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-generator) ships inside the Anthropic Console and as a documented API. Given a task description, it produces a Claude-flavoured system prompt — well-structured XML, named role, chain-of-thought stub where appropriate.
- [OpenAI — prompt generation in the Playground](https://platform.openai.com/docs/guides/prompt-generation) similarly drafts a prompt from a description in the OpenAI Playground / Prompts surface.
- Open-source and community meta-prompts (Latitude's prompt generator, PromptLayer's prompt-writing assistant, community-maintained libraries) do the same.

Use them. They save time on the blank-page problem. A Prompt Engineer using the Anthropic prompt generator on a Monday can walk into Tuesday's review with a well-structured draft they then shaped, evaluated, and documented against this module's lifecycle.

Two guardrails:

- **A generated prompt is a candidate, not a committed artifact.** Every generated prompt enters the lifecycle at *draft* (chapter 03). It gets the same eval gate (chapter 04) and the same review template (chapter 06) as a hand-authored one. The fact that a model drafted it is not evidence that it works.
- **A generated prompt reflects the generating model's priors.** Anthropic's prompt generator produces Anthropic-dialect prompts (XML tags, assistant-turn prefill patterns, long-context framings); OpenAI's produces OpenAI-dialect prompts (developer role, structured-output idioms). Those priors are useful when authoring for the matching provider and misleading when porting. mod-104's cross-provider authoring work applies: do not use a generator trained on provider A as the author for a prompt deployed to provider B, at least not without re-authoring the dialect-specific pieces by hand.

The role name for this kind of work is *drafting assistant*. Call it what it is. The Prompt Engineer remains the author of record.

## Composing meta-prompts, prompt-as-code, and the registry

A realistic end-to-end that uses all three layers:

1. **Draft** the system prompt with Anthropic's prompt generator, given a short task description and a few example inputs.
2. **Transcribe** the draft into a DSPy signature (or a Mirascope-decorated function) in the application repo. Rename fields, tighten descriptions, cut the parts that are provider-idiomatic drift.
3. **Review** as code, through a normal pull request. The prompt text and the call site change in the same commit.
4. **Eval** (chapter 04) on the goldens and regression fixtures.
5. **Publish** the rendered prompt to the registry as a version with pinned model + decoding config (chapter 01).
6. **Rollout** through the lifecycle from chapter 03 — staging, canary, production.
7. **Rollback** through chapter 05's mechanisms if the canary catches a regression.

Each layer earns its complexity. The meta-prompt gets a draft on the page faster. The prompt-as-code framework makes the diff reviewable. The registry resolves labels and allows label-based rollback. None of them removes the need for the lifecycle.

## Where the role ends and the neighbours begin

Two scope notes that matter here:

- **The registry's platform infrastructure (SDKs, admission control, observability of the registry itself) is not this role's problem.** Platform teams, SRE, or `applied-ai-engineer` own that. mod-101 chapter 03 drew the line.
- **The optimisation side of DSPy — teleprompters, compilers, metric-driven prompt search — crosses into `ai-eval-engineer` and sometimes `applied-ai-engineer` territory.** Using an optimised prompt is this role's job; running the optimisation is often not. The artifact review template (chapter 06) still applies: a machine-optimised prompt ships with the same eval delta and the same review.

## Summary

- Prompt-as-code frameworks (DSPy signatures, Mirascope typed prompts) make the prompt artifact a typed construct in the repo, so Git review sees semantic diffs instead of changed strings.
- DSPy renders prompts from signatures; Mirascope keeps the prompt text in the file and adds typed I/O and provider abstraction.
- Neither framework replaces the registry. The registry remains the system of record for what is live; the code is the system of record for what is authored.
- Meta-prompts (Anthropic's prompt generator, OpenAI's prompt generation, community equivalents) are drafting assistants, not authors. Every generated prompt enters the lifecycle at draft and passes the same gates as a hand-authored one.
- Generator priors leak dialect. Do not use a provider-A generator as the author for a provider-B deployment without re-authoring.
- Optimisation-side work (DSPy compilers, metric-driven prompt search) crosses the peer boundary with `ai-eval-engineer`.
