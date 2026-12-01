# Composing Output Guards — Llama Guard, NeMo Guardrails, Guardrails AI

## Motivation

The authored prompt is one layer. However well it's hardened, it runs
against one model in one configuration and it can be out-argued by a
sufficiently novel input. The industry pattern is to compose the prompt
with **output guards** — separate components that inspect inputs and
outputs against named policies and can block, redact, or flag.

This chapter covers three widely-deployed guards and the authoring
surface a Prompt Engineer owns around each:

- **[Llama Guard](https://github.com/meta-llama/PurpleLlama)** (Meta) —
  a fine-tuned LLM that classifies inputs and outputs against a
  configurable safety taxonomy. Latest public generation at time of
  writing: Llama Guard 3 / Llama Guard 4. Deployed as an input filter,
  an output filter, or both.
- **[NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)**
  (NVIDIA) — a framework for declaring conversational rails via the
  Colang DSL, with hooks into the prompt flow for input moderation,
  output moderation, topic restriction, and fact-check integration.
- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** — a
  Python framework for declarative input / output validators (RAIL
  specs / Pydantic validators), with first-class support for structured
  outputs, PII detection, and user-supplied validators from the Hub.

They are not interchangeable. Each catches a class of failure that the
prompt text alone cannot, and each imposes design decisions on the
feature. The Prompt Engineer's job is to know what each catches, author
the prompt to compose with it, and know when to add or drop a guard.

## What the prompt text can't do

Before picking guards, know what the authored prompt cannot reliably do
on its own:

- **Reliable disallowed-content refusal under adversarial pressure.**
  The prompt can declare the refusal and the trained model will refuse
  most of the time; it will not refuse 100% of the time, and the tail
  is where harm lives.
- **Programmatic input filtering before the model sees the input.** The
  prompt runs *after* the input hits the model. Input filtering happens
  before, which is a different layer.
- **Programmatic output validation after the model emits.** Parsing the
  output to confirm it's well-formed JSON, that it cites the retrieved
  source IDs it claims to cite, that it contains no PII — these are
  validation steps, not prompt steps.
- **Policy-governed deflection to a different handler.** When a user
  input is flagged (self-harm language, disallowed request), the right
  behaviour may be to route to a different flow (a safe-messaging
  response, an escalation path), not to answer with the LLM. The prompt
  can declare this but can't enforce it.

Output guards fill these gaps. The prompt still carries behavioural
authoring; the guard is a programmatic backstop.

## Llama Guard: input/output classification against a taxonomy

**What it is.** A fine-tuned LLM (open-weight; Llama Guard 3 is based
on Llama 3.1 8B; Llama Guard 4 is current at time of writing — check
the repo for the latest) that takes an input (or an input+output pair)
and classifies against a safety taxonomy. The taxonomy is published and
extensible: categories include violent crimes, non-violent crimes,
sex-related crimes, child exploitation, defamation, specialised advice,
privacy, intellectual property, indiscriminate weapons, hate, and
suicide/self-harm — see the current Llama Guard model card for the
authoritative list.

**Where it sits.** Two typical placements:

1. **Input filter.** The user's message is classified before the main
   model is invoked. On flag, the main model is not called; a canned
   response is returned, or the request is routed to a human.
2. **Output filter.** The main model produces a response; the response
   (sometimes with the input for context) is classified before return.
   On flag, the output is withheld or replaced.

**What the prompt author does.**

- **Picks the taxonomy the feature enforces.** Llama Guard's categories
  are extensible; a feature may enforce a subset (customer support chat
  typically doesn't enforce the IP-infringement category, but does
  enforce PII).
- **Authors the canned response for flagged inputs / outputs.** When
  the guard blocks, something is shown to the user. That something is
  authored, versioned, and reviewed.
- **Aligns the prompt's refusal with the guard's block.** If the guard
  catches one class of request, the prompt should also decline it when
  the guard misses; the two work together.
- **Treats the guard as the authoritative "did it fire" signal in the
  eval.** Chapter 06's red-team pass measures guard firings per fixture
  alongside the model's refusal behaviour.

**What it catches that the prompt can't.** The deterministic signal:
the guard either fired or it didn't. The prompt's behavioural refusal
is probabilistic; the guard's is a classification. Pair them.

**Limits.** Llama Guard is itself a model; it has false positives and
false negatives, and it can be jailbroken by sufficiently adversarial
inputs (the same Willison corpus applies). A safety plan that depends
on Llama Guard catching 100% of attacks is as brittle as one that
depends on the prompt doing so. Compose.

## NeMo Guardrails: conversational rails as a DSL

**What it is.** A framework where the application's conversational
policy is expressed in Colang, a DSL. Colang declares flows, topics,
moderation steps, and fact-check integrations. Rails are declared in
code and executed by a runtime that sits between the user and the LLM.

**What it catches.**

- **Topic restriction.** "The assistant may discuss our product
  documentation; it may not discuss competitor products." This is
  doable with prompt text too, but the Colang declaration is
  programmatic and testable.
- **Input moderation.** Flagged inputs are rejected or re-routed
  before the LLM is invoked. Can compose with Llama Guard.
- **Output moderation.** Outputs can be inspected and modified before
  return.
- **Fact-check / retrieval-grounding rails.** A rail can require that
  specific types of claims (statistics, dates, product specifications)
  are cross-checked against retrieval before emission.
- **Dialogue-flow discipline.** A rail can enforce a multi-step flow
  (ask clarifying question, confirm user intent, then answer) rather
  than hoping the prompt will steer it.

**Where it sits.** Between the user and the LLM, as a wrapper. The main
prompt still runs, but the runtime decides which prompt to use given
the state and whether the output is allowed through.

**What the prompt author does.**

- **Co-authors the rails.** Colang is a declarative shape the prompt
  author contributes to. The rails and the prompt are on the same team;
  authoring them separately leads to conflicts (the rail refuses on a
  topic the prompt was authored to handle).
- **Audits the rails for false restrictions.** A rail that over-refuses
  destroys helpfulness; the Prompt Engineer is the person who notices.
- **Owns the "what the model says when a rail fires" strings.**

**Limits.** NeMo Guardrails is heavier than Llama Guard — it's a
framework, not a classifier. It's a fit when the feature has
conversational structure the rails can enforce; it's overkill for a
one-shot completion.

## Guardrails AI: output validators and structured outputs

**What it is.** A Python framework for declaring input and output
validators either in a YAML / RAIL spec or as Pydantic validators. The
framework runs the validators against the LLM's output and can:

- **Block** the output and return a canned response.
- **Retry** the LLM with an authored repair prompt.
- **Refrain** from using the output and surface the validator failure.
- **Fix** the output programmatically (e.g., redact PII, truncate to
  schema).

**What it catches.**

- **Structured-output conformance.** Does the output match the declared
  schema? A JSON-Schema-conformant check is more reliable than asking
  the LLM to self-validate. Pairs with mod-108.
- **PII detection in outputs.** Validators from the Guardrails Hub
  detect emails, phone numbers, credit cards, etc.
- **Toxicity and profanity classification.** Via Hub validators that
  embed classifiers.
- **Named-entity restrictions.** The output must not contain certain
  named entities; a Hub validator enforces.
- **User-authored validators.** Any Python function that takes an
  output and returns pass/fail/fix is a validator.

**Where it sits.** Around the LLM call, invoked by the application.

**What the prompt author does.**

- **Author the structured-output prompt** so that validation is cheap
  (clear schema, example in prompt, instruction to produce the schema).
  Pairs with mod-108.
- **Author the repair prompt** for the retry-on-invalid case. "Your
  previous output failed validation: `<error>`. Produce a corrected
  output following the schema." Authored, versioned, reviewed.
- **Choose the retry budget.** Retry-on-invalid can loop; the prompt
  author decides the maximum retries before falling back to a canned
  response.
- **Co-author the validator set** with the applied-AI-engineer.

**Limits.** Validators check the output. They don't catch unsafe
*content* unless a validator is specifically built for content; they
catch structural / PII / toxicity failures. Pair with Llama Guard or
NeMo Guardrails for content.

## Composing the three

A realistic production stack for a user-facing feature looks like:

```
user input
  → ingress filter (platform-owned, not in scope)
  → Llama Guard (input classification)
    (flagged → canned response, do not call LLM)
  → NeMo Guardrails topic/flow check
    (out-of-scope → canned response)
  → main LLM call with authored prompt
  → Guardrails AI validators on structured output
    (malformed → retry once, else canned)
  → Llama Guard (output classification)
    (flagged → suppress, canned response)
  → NeMo Guardrails output moderation
  → return to user
```

Not every feature needs all three. The decision is a trade-off between
coverage, latency, and cost:

- **Latency.** Every guard adds a round trip (or a local classifier
  call). A chat feature may absorb a 100 ms input classifier; a
  streaming completion absorbs it differently.
- **Cost.** Llama Guard is cheap to run locally; the main model call is
  usually dominant. NeMo Guardrails runtime is lightweight. Guardrails
  AI validators range from free (regex) to another LLM call (toxicity
  via embedded classifier).
- **Coverage.** Llama Guard catches a taxonomy of harm. NeMo Guardrails
  catches topic / flow deviations. Guardrails AI catches structural
  and output-shape failures. The overlaps are small; drop a guard
  because its coverage is already achieved by another, not because it's
  "too many."

## The authoring consequence

A prompt authored *as if* an output guard is running makes different
choices than a prompt authored *in isolation*:

- **Refusal strings can be shorter.** The guard handles the extreme
  cases; the prompt's refusal is the normal case.
- **The prompt's structured-output discipline matters more.** A
  Guardrails AI validator that retries on invalid depends on the
  prompt producing nearly-right output nearly all the time.
- **The prompt's safety clauses cite the guard in the review.** "LLM02
  disclosure defended by the LLM02 clause + Guardrails AI PII
  validator." The audit trail is clearer.
- **The prompt tests the "guard off" failure mode.** What happens if
  the guard is down, misconfigured, or returns an unexpected shape?
  The prompt should still behave acceptably — the guard is
  defence-in-depth, not a single point of failure.

## What guards don't do

Guards are not governance. They are tooling. Three failure modes:

- **Guard as policy.** The team ships the guard with its default
  taxonomy and declares "we comply with content policy." The default
  taxonomy is not the team's content policy; chapter 07 is where the
  policy gets authored.
- **Guard as eval replacement.** The guard catches some fraction of
  violations and the team treats that fraction as the safety eval.
  The red-team pass (chapter 06) is the independent measurement; the
  guard's firing rate is a signal, not a score.
- **Guard as refusal design.** "The guard will catch it, so our prompt
  doesn't need to refuse." No — guards fail. The prompt's refusal is
  the primary behaviour; the guard is the backstop.

## A reviewable artifact

The deliverable from this chapter is a **guard-composition map** for
one feature:

- Which guards are in the stack, in what order?
- Which attack class / failure mode each guard is responsible for?
- Which prompt clauses compose with which guard, and which are
  stand-alone?
- What is the behaviour when a guard is unavailable (fail-closed,
  fail-open, fallback)?
- Where in the eval harness (mod-106) the guard's firing rate is
  measured?

One page. Reviewed with the applied-AI-engineer and the
ai-risk-engineer peers. Exercise-04 walks the composition.

## Summary

- Output guards fill gaps the authored prompt cannot: deterministic
  classification, programmatic validation, flow enforcement, PII
  detection, structured-output conformance.
- Llama Guard classifies inputs/outputs against a safety taxonomy;
  NeMo Guardrails declares conversational rails in Colang;
  Guardrails AI validates outputs against declarative or user-authored
  validators.
- Composition is a trade-off of coverage, latency, and cost; a realistic
  stack uses more than one guard; drop a guard because another one
  already covers its surface, not because "there are too many."
- A prompt authored against a guard makes different choices: shorter
  refusals, stronger structured-output discipline, clearer audit trail,
  and defence-in-depth behaviour when the guard is unavailable.
- The deliverable per feature is a one-page guard-composition map.
  Exercise-04 walks it.
