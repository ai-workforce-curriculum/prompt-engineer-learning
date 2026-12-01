# mod-108-structured-outputs-and-tool-call-prompts: Structured Outputs and Tool-Call Prompts

**Estimated effort:** 12 hours

The eighth module of the track. mod-107 hardened the authoring surface
against adversarial input; mod-108 turns authoring attention outward,
toward the application code and the tools on the other side of the
prompt. Two authoring surfaces define the module: structured outputs
(the output has a declared shape) and tool calls (the output asks the
application to do something before the model continues). Both run
against a shared boundary with the `context-engineer` peer, who owns
the schemas-as-code, the dispatcher, the tool selection and pruning,
and the MCP server / client plumbing. This role owns the asking: the
schema prose, the tool `description` fields, the system-prompt tool-use
policy, the error-recovery clauses, the MCP catalogue framing, the
parallel / reflection scaffolds.

## Learning objectives

- Author prompts that reliably produce structured outputs — JSON
  Schema, OpenAI Structured Outputs, Anthropic `tool_use`, Pydantic-
  modelled shapes — and defend the choice between schema-constrained
  decoding, Guardrails AI post-hoc validation, and retry-on-invalid.
- Author tool-call prompts — what to ask for, what argument shape to
  request, how to recover from tool errors — knowing the slice this
  role owns (the asking) vs. the slice `context-engineer` owns (tool
  definitions as code, tool selection / pruning, tool-result
  formatting).
- Compose prompts for Model Context Protocol (MCP)-sourced tools at
  authoring altitude — enough to meet an MCP-exposed tool catalog
  with the right prompt framing; MCP server / client engineering
  depth defers to `context-engineer`.
- Author parallel tool-use prompts and tool-reflection prompts (the
  "what-did-you-just-do, what-will-you-do-next" pattern) for
  multi-turn agent features.
- Defend structured-output designs against downstream consumers
  (application code, analytics, policy exhibits); know when a
  free-form answer is cheaper and when the schema earns its keep.

## Chapters

1. [Structured Outputs and Tool-Call Prompts at Authoring Altitude](01-structured-outputs-and-tool-calls-at-authoring-altitude.md)
   — the two surfaces, the three questions per feature, the role
   boundary with `context-engineer`, the six moving parts of a
   reliable prompt in this module's scope, when the schema earns its
   keep.
2. [Choosing the Enforcement Mechanism — Constrained Decoding vs.
   Validator vs. Retry](02-choosing-the-enforcement-mechanism.md)
   — the four layers (prompt text, strict decoder, validator,
   retry); what each catches; the four-step authoring walk; four
   realistic composition scenarios; when strict decoding is the
   wrong call; the reviewable enforcement memo.
3. [Provider-Native Structured Output Surfaces](03-provider-native-structured-output-surfaces.md)
   — OpenAI Structured Outputs (strict schema, Pydantic path),
   Anthropic `tool_use` with `tool_choice` as the structured-output
   path, Gemini controlled generation, open-weight `outlines` /
   `xgrammar` / `lm-format-enforcer`; the portability move; a worked
   cross-provider example.
4. [Tool-Call Prompts and Error Recovery](04-tool-call-prompts-and-error-recovery.md)
   — the five authoring surfaces (tool `description`, per-parameter
   descriptions, system-prompt tool-use policy, argument-
   construction, error-recovery); the role boundary table with
   `context-engineer`; a worked support-agent prompt; common
   failure modes.
5. [MCP-Sourced Tool Catalogues — Authoring at the Right Altitude](05-mcp-sourced-tool-catalogues.md)
   — what changes when the catalogue is MCP-sourced; the six
   authoring moves; untrusted-tool-description defences; cross-
   server namespace discipline; the authoring-vs-envelope boundary
   with `context-engineer`.
6. [Parallel Tool Use and Reflection Prompts](06-parallel-tool-use-and-reflection-prompts.md)
   — when fan-out helps vs. hurts; the three-slot reflection
   scaffold (`just_did`, `know_now`, `will_do`); trigger policies
   (every-call, writes-only, errors-only, end-of-turn); the authoring
   consequences of reasoning models; fan-out error recovery.
7. [Defending the Schema to Downstream Consumers](07-defending-the-schema-to-downstream-consumers.md)
   — who reads structured output (application code, analytics,
   policy exhibits, human reviewers, oncall); when free-form is
   cheaper; the reviewable consumer map; the full module artifact
   set; defending the schema in review.

## Exercises

- [exercise-01](exercises/exercise-01-json-schema-vs-constrained-decoding-vs-validator-decision-memo.md)
  — JSON Schema vs. constrained decoding vs. validator — decision
  memo (2h).
- [exercise-02](exercises/exercise-02-openai-structured-outputs-and-anthropic-tool-use-authoring.md)
  — OpenAI Structured Outputs and Anthropic `tool_use` — authoring
  the same schema twice (2h).
- [exercise-03](exercises/exercise-03-tool-call-prompt-with-error-recovery.md)
  — tool-call prompt with error recovery (2h).
- [exercise-04](exercises/exercise-04-mcp-sourced-tool-prompt-authoring.md)
  — MCP-sourced tool prompt authoring (2h).
- [exercise-05](exercises/exercise-05-parallel-tool-use-and-reflection-prompts.md)
  — parallel tool use and reflection prompts (2h).

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs.
- `quizzes/`: knowledge checks.
- `resources.md`: external references.
