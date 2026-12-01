# Resources for mod-105 — Prompt Versioning, Libraries, and Lifecycle

Primary references cited across this module's chapters and exercises.

## Semantic versioning

Required reading for chapter 01.

- [semver.org 2.0.0](https://semver.org/) — the authoritative definition of `MAJOR.MINOR.PATCH`; the chapter 01 mapping onto prompts is a conservative application of this spec.

## Prompt registries (pick one; chapter 02 and exercise-01)

All nine platforms are credible and active. Each has its emphasis. Consult each vendor's own docs for current features and pricing — the comparison matrix in chapter 02 is deliberately shallow because the landscape moves faster than this curriculum.

- [PromptLayer — docs](https://docs.promptlayer.com/)
- [Humanloop — docs](https://humanloop.com/docs)
- [Latitude — docs](https://docs.latitude.so/) — open-source, self-hostable.
- [Langfuse — prompt management](https://langfuse.com/docs/prompts/get-started) — open-source, pairs with Langfuse tracing.
- [LangSmith — docs](https://docs.smith.langchain.com/)
- [Portkey — docs](https://portkey.ai/docs) — AI gateway with prompt management.
- [Vellum — docs](https://docs.vellum.ai/)
- [Braintrust — docs](https://www.braintrust.dev/docs) — evals-first.
- [Mirascope — docs](https://mirascope.com/docs/) — Python-native prompt-as-code.

## Evaluation (chapter 04 and exercise-03)

mod-106 is the authoritative module for eval authoring. The references here are the specific ones chapter 04 relies on.

- [Promptfoo — getting started](https://www.promptfoo.dev/docs/intro/) — the eval runner used in exercise-03 by default.
- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) — the stance chapter 04 inherits.
- [Eugene Yan — "Task-specific LLM Evals"](https://eugeneyan.com/writing/evals/) — the complement to the Husain piece.

## Prompt-as-code frameworks (chapter 07)

- [DSPy — Stanford NLP](https://dspy.ai/) — the signature abstraction; "programming, not prompting."
- [DSPy — GitHub repository](https://github.com/stanfordnlp/dspy)
- [Mirascope — docs](https://mirascope.com/docs/) — typed prompts as Python functions/classes with provider decorators.
- [Mirascope — GitHub repository](https://github.com/mirascope/mirascope)

## Meta-prompts / prompt generators (chapter 07)

Drafting assistants. Not authoritative authors.

- [Anthropic — Generate a prompt](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-generator)
- [OpenAI — Prompt generation](https://platform.openai.com/docs/guides/prompt-generation)

## Related within the track

The modules this one connects to directly. Read their READMEs before authoring across the boundary.

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md) — the seven artifacts this role owns; the boundary with `applied-ai-engineer`, `context-engineer`, and `ai-eval-engineer`.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md) — the authoring dialects; the model-ID pin that chapter 01 relies on.
- [mod-106 — Prompt-centric evaluation](../mod-106-prompt-centric-evaluation/README.md) — the authoritative module for goldens, regressions, pairwise rubrics, LLM-as-judge calibration; chapter 04 is a user of its outputs.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md) — adversarial fixtures that feed chapter 04's regression set.
- [mod-110 — Cross-functional prompt collaboration](../mod-110-cross-functional-prompt-collaboration/README.md) — the applied-AI-engineer coordination on which the chapter 03 routing / label resolution depends.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md) — the production-trace work that attributes a canary signal (chapter 05) back to a version and feeds incident fixtures into chapter 04's regression ratchet.
