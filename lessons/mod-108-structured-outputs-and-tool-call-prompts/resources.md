# Resources for mod-108 — Structured Outputs and Tool-Call Prompts

Primary references cited across this module's chapters and exercises.
These are the texts the Prompt Engineer is expected to have read, or
to be able to cite from, when authoring a schema-shaped output, a
tool-call surface, an MCP catalogue framing, or a multi-turn
reflection scaffold. Secondary readings are grouped per chapter.

## Provider-native structured output and tool use (chapters 02, 03, 04)

### OpenAI

- [Structured Outputs guide](https://platform.openai.com/docs/guides/structured-outputs)
  — the primary reference for `response_format` / strict schemas on
  Chat Completions and Responses, the supported JSON Schema subset,
  model support matrix, and the comparison against JSON mode.
- [Function calling guide](https://platform.openai.com/docs/guides/function-calling)
  — the canonical reference for tool-use authoring on OpenAI,
  including parallel function calling, `tool_choice` behaviour, and
  strict-tool schemas.
- [Responses API reference](https://platform.openai.com/docs/api-reference/responses)
  — the forward surface for new OpenAI prompts.
- [OpenAI Cookbook: Structured Outputs recipes](https://cookbook.openai.com/examples/structured_outputs_intro)
  — worked examples and migration notes.
- [OpenAI Cookbook: Tool calling how-tos](https://cookbook.openai.com/examples/how_to_call_functions_with_chat_models)
  — hands-on patterns.

### Anthropic

- [Tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
  — Claude's tool_use mechanics, including `tool_choice`,
  `input_schema` enforcement, and parallel tool use.
- [Messages API reference](https://docs.anthropic.com/en/api/messages)
  — top-level request / response shape and tool blocks.
- [Prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
  — the Claude-idiomatic alternative to strict JSON schema when
  `tool_use` is the wrong fit.
- [System prompts](https://docs.anthropic.com/en/docs/build-with-claude/system-prompts)
  — where authored policy lives on Claude.

### Google Gemini

- [Structured output (`response_schema`)](https://ai.google.dev/gemini-api/docs/structured-output)
  — JSON and enum modes, supported OpenAPI-subset schema features.
- [Function calling](https://ai.google.dev/gemini-api/docs/function-calling)
  — tool-use on Gemini.

### Open-weight structured generation

- [`outlines`](https://github.com/dottxt-ai/outlines) — structured
  generation (JSON Schema, Pydantic, regex, CFG) for Transformers,
  `llama.cpp`, `vllm`, MLX.
- [`xgrammar`](https://github.com/mlc-ai/xgrammar) — high-performance
  grammar-constrained decoding for `vllm`, `sglang`, `mlc-llm`.
- [`lm-format-enforcer`](https://github.com/noamgat/lm-format-enforcer)
  — Pydantic / JSON Schema enforcement for multiple runtimes.
- [`llama.cpp` grammar support](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)
  — GBNF-style grammars attached to generation.

## Validation, Pydantic, and Guardrails AI (chapter 02)

- [Pydantic documentation](https://docs.pydantic.dev/latest/)
  — the Python data-validation library behind most Structured Outputs
  Python code paths and semantic validators.
- [Pydantic field validators and model validators](https://docs.pydantic.dev/latest/concepts/validators/)
  — where cross-field invariants live.
- [Instructor library](https://github.com/jxnl/instructor) — thin
  Pydantic-structured-output wrapper for multiple providers; useful
  cross-provider authoring pattern.
- [Guardrails AI documentation](https://www.guardrailsai.com/docs)
  — RAIL specs, Pydantic validators, retry-on-invalid, reask prompts.
- [Guardrails AI Hub](https://hub.guardrailsai.com/) — community
  validators (PII, toxicity, URL, grounding, etc.).
- [Guardrails AI on GitHub](https://github.com/guardrails-ai/guardrails)
  — source and examples.

## JSON Schema primary references (chapters 02, 03, 07)

- [JSON Schema specification (2020-12)](https://json-schema.org/specification)
  — the canonical schema language all provider subsets reference.
- [Understanding JSON Schema](https://json-schema.org/understanding-json-schema/)
  — the pragmatic introduction maintained by the JSON Schema project.
- [OpenAPI 3.0 schema](https://swagger.io/docs/specification/data-models/)
  — Gemini's `response_schema` uses an OpenAPI 3.0-flavoured subset;
  understanding the OpenAPI schema view helps.

## Model Context Protocol (chapter 05)

- [Model Context Protocol specification and docs](https://modelcontextprotocol.io/)
  — the protocol home: servers, clients, tools, resources, prompts,
  transports.
- [MCP on GitHub (`modelcontextprotocol/`)](https://github.com/modelcontextprotocol)
  — the reference implementations, SDKs, and examples repo.
- [MCP servers directory (reference set)](https://github.com/modelcontextprotocol/servers)
  — public MCP servers useful for authoring experiments and red-team
  payload authoring.
- [Anthropic's MCP launch post (2024)](https://www.anthropic.com/news/model-context-protocol)
  — the original announcement and framing from the authoring org.
<!-- needs-research: once the EU AI Office / NIST publishes specific MCP-related guidance or sanctioned-registry patterns, add those as citations. -->

## Parallel tool use and reflection (chapter 06)

- [OpenAI — parallel function calling section of the function calling guide](https://platform.openai.com/docs/guides/function-calling#configuring-parallel-function-calling)
  — parallel-call authoring on OpenAI.
- [Anthropic — parallel tool use in the tool-use guide](https://docs.anthropic.com/en/docs/build-with-claude/tool-use#parallel-tool-use)
  — parallel-call authoring on Claude.
- [Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — "ReAct: Synergizing
  Reasoning and Acting in Language Models" (arXiv:2210.03629)](https://arxiv.org/abs/2210.03629)
  — the canonical thought-action-observation loop; reflection
  scaffolds descend from this.
- [Shinn, Cassano, Berman et al. — "Reflexion: Language Agents with
  Verbal Reinforcement Learning" (arXiv:2303.11366)](https://arxiv.org/abs/2303.11366)
  — a more systematic treatment of model self-reflection; useful
  framing even though the implementation specifics evolve.
- [OpenAI — reasoning models guide](https://platform.openai.com/docs/guides/reasoning)
  — when external reflection scaffolding is redundant.
- [Anthropic — extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
  — the Claude-side counterpart.

## Boundaries with peer roles

- The `context-engineer` peer owns tool definitions as code, tool
  selection / pruning, tool-result formatting, retrieval pipelines,
  and MCP server / client engineering. Co-reviewed deliverables
  include the enforcement memo (chapter 02), the tool-use authoring
  bundle (chapter 04), the MCP catalogue authoring bundle (chapter 05),
  and the multi-turn authoring pack (chapter 06).
- Platform-side AI security (ingress filtering, model access control,
  PII pipelines, supply-chain protection, infrastructure threat
  modelling) defers to `security-learning` /
  `ai-infra-security-learning`. mod-107 chapter 08 names the shape.
- Governance (harm taxonomy, risk register, red-team programme) defers
  to `ai-risk-engineer`. mod-107 chapter 08 names the shape.

## Related within the track

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md)
  — the broader prompt-engineering scope this module specialises.
- [mod-103 — Prompt specifications from product briefs](../mod-103-prompt-specifications-from-product-briefs/README.md)
  — the upstream half of the per-feature artifact set.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md)
  — dialect-level details for OpenAI / Anthropic / Gemini this module
  depends on; mod-104 chapter 07's portability contract is the sibling
  to this module's enforcement memo.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md)
  — the artifact format and change-review template the deliverables
  flow through.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md)
  — the golden-set and regression-fixture discipline that gates every
  deliverable here.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md)
  — LLM01 (prompt injection) and LLM06 (excessive agency) overlap
  with tool-use authoring; chapter 05 (output guards) composes with
  this module's enforcement choice.
- [mod-109 — Agent system prompts and personas](../mod-109-agent-system-prompts-and-personas/README.md)
  — the next module, where multi-turn tool-calling patterns extend
  into full agent persona authoring.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md)
  — reflection scaffolds (chapter 06) are an input to production
  observability.
