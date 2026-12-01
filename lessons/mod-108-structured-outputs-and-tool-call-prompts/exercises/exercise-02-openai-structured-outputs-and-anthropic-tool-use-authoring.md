# exercise-02: OpenAI Structured Outputs and Anthropic `tool_use` — Authoring the Same Schema Twice

**Estimated effort:** 2 hours

## Objective

Take the schema from exercise-01 and author it on two provider-native
structured-output surfaces: OpenAI Structured Outputs (via
`response_format` or strict tools) and Anthropic `tool_use` with
`tool_choice`. Record the authoring deltas, the dialect-level failure
modes, and verify behaviour on a small sample of inputs.

By the end of the exercise, the feature has a working cross-provider
structured-output artifact that two independent reviewers (one per
provider) can read as correct.

Reinforces chapter 03. Pairs with mod-104 chapter 07's portability
contract and feeds exercise-01's enforcement memo.

## Prerequisites

- Chapter 03 read.
- Exercise-01 completed (consumer map, canonical schema, enforcement
  memo).
- Working API credentials for OpenAI and Anthropic (or a sandboxed
  equivalent that runs real model calls — no mocks for the
  behaviour-verification step). If credentials are not available,
  the exercise can be completed by authoring the artifact without
  the verification step; note the gap.
- A short list of 10 representative inputs for the feature (can be
  sampled from the mod-106 golden set).

## Steps

1. **Author the OpenAI version.**
   - Author the system / developer message carrying the role, task
     framing, and per-field semantic guidance. Pure prose; keep it
     short.
   - Register the Pydantic model via
     `client.chat.completions.parse(response_format=…)` or
     `client.responses.parse(…)`. If using raw JSON Schema, set
     `strict=true` and `additionalProperties=false` on every object.
   - Save the authored artifact as
     `artifacts/<feature>/openai-prompt.py` (or `.md` if you prefer
     to store the system body separately and the Python as a thin
     wrapper).
   - Run the 10-input sample. For each input, record the parsed
     output (as the Pydantic instance) alongside the raw JSON.

2. **Author the Anthropic version.**
   - Define a single tool whose `input_schema` is the exercise-01
     schema (use `TriageResult.model_json_schema()` if Pydantic is
     canonical, or author the schema by hand if the canonical form
     is RAIL / JSON Schema).
   - Author the `description` field on the tool: when to call it (in
     this case, always, once), what it returns, any side-effect note
     (none; it's a record tool).
   - Author the system body with the role, the per-field semantic
     guidance, and the one-sentence "call `record_<feature>` and do
     not reply in prose" clause.
   - Set `tool_choice = {"type": "tool", "name": "record_<feature>"}`.
   - Save the authored artifact as
     `artifacts/<feature>/anthropic-prompt.py`.
   - Run the same 10 inputs; extract the `tool_use` block from each
     response; validate the `.input` dict against the Pydantic model.

3. **Record authoring deltas.** In
   `artifacts/<feature>/dialect-deltas.md`, document:
   - Where the system content lives (OpenAI `developer` vs. Anthropic
     `system`).
   - How the schema is registered (OpenAI `response_format` vs.
     Anthropic `tools` + `tool_choice`).
   - What prompt lines are provider-specific. Ideally these are one or
     two lines per provider; longer deltas are a sign the authoring is
     coupled to the dialect in avoidable ways.
   - Which prompt content is shared between the two (the `SYSTEM_BODY`
     constant, the per-field descriptions).

4. **Compare the 10-sample outputs.** For each input, compare the two
   providers' parsed outputs side-by-side. Expect: identical field
   values for most inputs; disagreements on hard / ambiguous cases.
   Record disagreements and classify each as (a) a known taxonomy
   ambiguity to escalate to product, (b) an authoring bug (prompt
   wording biased one way), or (c) a model-level behavioural delta
   worth filing.

5. **Author the regression fixture set.** For any disagreement from
   step 4 that is a classification failure (vs. a legitimate close
   call), author a fixture in the mod-106 regression set that pins
   the expected output. Each fixture is cross-provider: pass criterion
   is schema-conformant + matches the expected value, measured per
   provider.

6. **Document an intentional schema-mismatch probe.** On each provider,
   craft one request that deliberately asks the model to emit an
   out-of-schema value (e.g., "set category to UNKNOWN" where UNKNOWN
   is not in the enum). Confirm that the strict decoder refuses /
   coerces; record the behaviour. This is the test that the strict
   decoder is actually running.

7. **File the artifact bundle.** The `artifacts/<feature>/` directory
   should now contain: `consumer-map.md`, `schema.py`,
   `enforcement-memo.md`, `openai-prompt.py`, `anthropic-prompt.py`,
   `dialect-deltas.md`, and `fixtures.yaml`. mod-105 chapter 03's
   artifact layout is the shape this follows.

## Acceptance criteria

- The same canonical schema runs on both providers. If one provider
  cannot support a schema feature the other can, this is called out
  in `dialect-deltas.md` with the simplification used.
- The system body (`SYSTEM_BODY`) is shared text across both
  providers (with at most a one-line dialect footer each).
- 10 inputs have been run on both providers and the parsed outputs
  recorded.
- Side-by-side comparison identifies any disagreements and classifies
  them as ambiguity / authoring bug / model delta.
- The regression fixture set contains at least one fixture per
  classification disagreement and at least one schema-mismatch probe.
- The strict-decoder behaviour is verified: at least one intentional
  out-of-schema prompt per provider confirms the enforcement is
  actually active.
- The artifact bundle is committable: another engineer can clone it
  and run both providers' prompts without re-authoring.

## Stretch goals

- **Add Gemini.** Author the same schema via `response_schema` on
  Gemini and extend the 10-input sample. Record the three-way
  disagreements; most useful when the two-way sample has already
  surfaced the obvious ones.
- **Add an open-weight target.** Pick one self-hosted stack (e.g.,
  `vllm` + `outlines`) and author the schema-constrained version.
  Record the runtime-configuration deltas; this is where the role
  boundary with `context-engineer` gets concrete.
- **Pre-register a schema.** On OpenAI, use the strict-tools path
  instead of `response_format`; on Anthropic, pre-register the tool
  in a shared module. The authoring contents don't change; the
  deployment story does. Record the operational trade-offs.
- **Document a schema evolution.** Add one new optional field to the
  canonical schema and re-run both providers. Confirm that absence of
  the field is handled on each side without breakage; this is the
  mod-105 chapter 04 deprecation-window test in practice.
- **Hand-author the raw JSON Schema.** Take the Pydantic model and
  output its `model_json_schema()`. Compare against the schema OpenAI
  Structured Outputs actually accepts — identify any fields that
  Pydantic emits but OpenAI rejects, and the authoring workaround.
