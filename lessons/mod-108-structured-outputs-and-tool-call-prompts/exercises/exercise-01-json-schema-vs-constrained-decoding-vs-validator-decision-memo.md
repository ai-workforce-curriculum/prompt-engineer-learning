# exercise-01: JSON Schema vs. Constrained Decoding vs. Validator — Decision Memo

**Estimated effort:** 2 hours

## Objective

For one feature's structured output, author the **enforcement memo**
described in chapter 02. Pick the structural enforcement mechanism
(strict decoding or validator) and defend it; enumerate the semantic
validators the feature needs; author the retry policy, the repair
prompt, and the fallback behaviour; and get the memo reviewed by the
`context-engineer` peer.

By the end of the exercise, the feature has a one-page memo a reviewer
can challenge mechanism-by-mechanism rather than feature-wide.

Reinforces chapter 02. Feeds exercise-02 (provider-native authoring)
and chapter 07's full artifact set.

## Prerequisites

- Chapters 01 and 02 read.
- A feature with a structured-output surface you can actually author:
  the `support-handoff-summary` running example from mod-106, your
  mod-103 or mod-104 exercise prompt, or a non-trivial prompt from your
  own work. If the chosen feature does *not* currently have a
  structured output but reasonably should (chapter 07's "does the
  schema earn its keep?" check), author one for the exercise.
- Access to the target provider's structured-output docs (OpenAI
  Structured Outputs, Anthropic tool use, Gemini `response_schema`) —
  all bookmarked in `resources.md`.
- The downstream consumers of the output named — application code,
  analytics, audit, obs. If you don't know yet, spend 15 minutes
  finding out before authoring the schema.

## Steps

1. **List the downstream consumers.** For the chosen feature, write
   down every known consumer of the output and what they do with it
   (parse, route, aggregate, audit, display). This is the chapter 07
   consumer map, authored early. Save as
   `artifacts/<feature>/consumer-map.md`. If a consumer is "TBD",
   stop the exercise and go find the consumer — authoring a schema
   without a consumer is chapter 07's #1 anti-pattern.

2. **Author the canonical schema.** As a Pydantic model preferred,
   or as a RAIL spec if the feature already uses Guardrails AI. Keep
   it minimal: every field serves a consumer. Include `description`
   on each field. Save as `artifacts/<feature>/schema.py` (or `.rail`).

3. **Check the strict-decoder support for your target provider(s).**
   For each provider the feature targets, confirm: does the provider
   support strict schema enforcement on your chosen model? Does the
   schema fit in the published subset (OpenAI's `additionalProperties:
   false`, Gemini's OpenAPI subset, Anthropic's `input_schema`
   features)? Record the answer as a short "provider support" table.

4. **Pick the structural enforcement mechanism.** For each provider,
   choose one of:
   - **Strict decoder.** Preferred when supported.
   - **Guardrails AI with `on_fail="reask"`** — when the provider
     doesn't support strict, or when the schema uses features outside
     the supported subset.
   - **Pydantic validation + application retry.** When Guardrails isn't
     in the stack but you still need a validator layer.
   Write a one-sentence rationale per provider. Save as part of the
   enforcement memo.

5. **Enumerate the semantic validators.** Walk the schema field by
   field; for each, list the invariants the schema cannot express
   (cross-field rules, grounding against retrieval, PII checks,
   format constraints beyond pattern, downstream-warehouse
   constraints). For each invariant, decide:
   - **On-every-output validator** — a rule a user would see broken if
     it fired. Author the validator stub; name it in the memo.
   - **Eval-only check** — a rule you measure in mod-106 but don't
     enforce at inference. Author the mod-106 fixture stub; cross-
     reference the fixture ID.

6. **Author the retry policy and the repair prompt.** State the retry
   budget (0 / 1 / 2 is the usual range; higher is a smell). Author
   the repair prompt (the template that cites the validation error
   and asks for a corrected output). Author the fallback behaviour
   when the budget is exhausted — explicit, visible, distinguishable
   from a successful call.

7. **Write the composition order.** Which mechanism runs first? Which
   is defence-in-depth? What happens on a mismatch between layers
   (e.g., the strict decoder emits something the Pydantic validator
   rejects)? A short diagram or numbered flow is enough.

8. **Save the memo.** One page in `artifacts/<feature>/enforcement-memo.md`.
   Structure: consumer-map pointer; provider support table; enforcement
   choice per provider with rationale; semantic validator list with
   rationale per entry; retry policy; composition order; open items
   (schema features not supported, invariants not yet validated,
   fallback behaviours not yet authored).

9. **Review with `context-engineer`.** Walk the memo with the peer
   who holds the schema file and the dispatcher. Challenge each entry.
   Record the challenges and resolutions in the memo under a
   "Review" section.

## Acceptance criteria

- `artifacts/<feature>/consumer-map.md` lists every downstream consumer
  and names at least one field each consumer reads.
- `artifacts/<feature>/schema.py` exists with per-field `description`
  text; no field lacks a declared consumer in the map.
- The enforcement memo names the structural mechanism per provider and
  gives a one-sentence rationale per choice.
- The semantic validator list covers at least cross-field invariants,
  grounding (if the feature uses retrieval), and format constraints
  beyond what the schema expresses.
- The retry policy is explicit: budget (integer), repair prompt (text
  or template file path), fallback behaviour.
- The composition order is written down; a reviewer can trace one
  invalid output through all the layers.
- The memo fits on one page (excluding tables).
- The `context-engineer` peer has reviewed and either approved or
  filed challenges; both are captured.

## Stretch goals

- **Cross-provider enforcement map.** If the feature targets more than
  one provider, document the enforcement delta per provider in one
  table. Flag any schema feature that is supported on one and not
  another.
- **Measured strict-decoder latency.** Run a short benchmark: 100
  calls with strict decoding on, 100 with it off. Report the median
  and p95 latency delta. Not a universal number — provider-specific —
  but useful to defend the mechanism's cost against the enforcement
  benefit.
- **Validator-coverage audit.** For every semantic invariant you
  listed in step 5, confirm: is there an eval fixture (mod-106
  chapter 06) that covers it? Any missing fixtures become a
  FIXTURE-TODO list for mod-106 work.
- **Pathological-input probe.** Run 20 synthetic adversarial inputs
  (truncated input, empty input, contradictory input, input in the
  wrong language) and record which failed under strict vs. validator
  vs. retry. Non-destructive; the point is to characterise the
  failure surface before shipping.
- **Deprecation plan for a legacy response_format.** If the feature
  currently ships with `response_format={"type":"json_object"}` (OpenAI
  JSON mode) or ad-hoc prose-JSON parsing, author the migration path
  to Structured Outputs with a dated cut-over.
