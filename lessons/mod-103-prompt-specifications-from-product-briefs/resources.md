# Resources for mod-103 — Prompt Specifications from Product Briefs

Primary references cited across this module's chapters and exercises. Preferred form is the arXiv or canonical URL; provider docs and vendor docs are linked at the top of their relevant sections.

## Methodological anchors (chapters 01, 03)

- [Reynolds & McDonell — "Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350, 2021)](https://arxiv.org/abs/2102.07350) — the paper that introduced *prompt programming* as a discipline; task framings, interpreter semantics, and the stance that a prompt is a program.
- [Mishra, Khashabi, Baral, Hajishirzi — "Reframing Instructional Prompts to GPTk's Language" (arXiv:2109.07830, 2021)](https://arxiv.org/abs/2109.07830) — the six reframing techniques (pattern, itemizing, decomposition, restraining, specializing, breakdown) that convert ambiguous product asks into prompts the model executes reliably.
- [Schulhoff et al. — "The Prompt Report: A Systematic Survey of Prompting Techniques" (arXiv:2406.06608, 2024)](https://arxiv.org/abs/2406.06608) — the controlled vocabulary carried forward from mod-102; referenced in chapter 03 for the family taxonomy.
- [Karpathy — "State of GPT" (Microsoft Build, 2023)](https://www.youtube.com/watch?v=bZQun8Y4L2A) — the "prompt is the fourth programming layer" framing; cited in chapter 03 and foundational to mod-101 chapter 05.

## Disconfirming evidence and failure-first authoring (chapter 04)

- [Shankar, Zamfirescu-Pereira, Hartmann, Parameswaran, Arawjo — "Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences" (arXiv:2404.12272, 2024)](https://arxiv.org/abs/2404.12272) — human-anchored failure labelling as the validator for LLM-as-judge.
- [Shankar, Arawjo, Zamfirescu-Pereira, Hartmann, Parameswaran — "SPADE: Synthesizing Assertions for Large Language Model Pipelines" (arXiv:2401.03038, 2024)](https://arxiv.org/abs/2401.03038) — the find-failures-then-codify-them loop.
- [Hamel Husain — "Your AI Product Needs Evals" (2024)](https://hamel.dev/blog/posts/evals/) — the operator's case for failure-driven eval authoring.
- [Hamel Husain — "A Field Guide to Rapidly Improving AI Products" (2024)](https://hamel.dev/blog/posts/field-guide/) — practitioner notes on error analysis as the primary loop. <!-- needs-research: confirm final URL slug and co-author list (some versions of this write-up are co-authored with Shreya Shankar) -->
- [Simon Willison — "Prompt injection" series](https://simonwillison.net/series/prompt-injection/) — the canonical corpus of injection patterns used in failure-mode inventories (deeper handling in mod-107).

## Product and intent framing (chapter 02)

- [Christensen, Hall, Dillon, Duncan — "Competing Against Luck: The Story of Innovation and Customer Choice" (HarperBusiness, 2016)](https://www.hbs.edu/faculty/Pages/item.aspx?num=50953) — the Jobs-To-Be-Done framework's canonical treatment.
- [Jobs-To-Be-Done community reference](https://jtbd.info/) — practitioner-facing articulation of the JTBD statement shape.
- [Lenny Rachitsky — "What is Jobs-To-Be-Done?" (2021)](https://www.lennysnewsletter.com/p/the-jobs-to-be-done-framework) — a short, accessible overview of the JTBD framing used in product work.

## Structured-output and typed-prompt surfaces (chapter 07)

- [Khattab, Singhvi, Maheshwari, Zhang, Santhanam, Vardhamanan, Haq, Sharma, Joshi, Moazam, Miller, Zaharia, Potts — "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (arXiv:2310.03714, 2023)](https://arxiv.org/abs/2310.03714) — the DSPy approach to signatures and compilation.
- [DSPy documentation](https://dspy.ai/) — Signature / Module / Predict / ChainOfThought / BootstrapFewShot APIs.
- [DSPy GitHub repo](https://github.com/stanfordnlp/dspy) — canonical source.
- [Mirascope documentation](https://mirascope.com/) — typed prompts as Python functions with `response_model` Pydantic contracts.
- [Mirascope GitHub repo](https://github.com/Mirascope/mirascope) — canonical source.
- [Pydantic documentation](https://docs.pydantic.dev/) — the typed-response-model lingua franca both Mirascope and DSPy work with.

## Decomposition and prompt chaining (chapter 06)

- [Zhou et al. — "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (arXiv:2205.10625, 2022)](https://arxiv.org/abs/2205.10625) — ordered decomposition pattern; introduced in mod-102 chapter 04.
- [Khot et al. — "Decomposed Prompting: A Modular Approach for Solving Complex Tasks" (arXiv:2210.02406, 2022)](https://arxiv.org/abs/2210.02406) — modular sub-prompts routed by a decomposer.
- [Wang et al. — "Plan-and-Solve Prompting" (arXiv:2305.04091, 2023)](https://arxiv.org/abs/2305.04091) — zero-shot planning-plus-execution in one turn.
- [Anthropic — Chain complex prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts) — practitioner guide on chaining.
- [OpenAI — Prompt engineering: split complex tasks into simpler subtasks](https://platform.openai.com/docs/guides/prompt-engineering#split-complex-tasks-into-simpler-subtasks).

## Provider canon (referenced across chapters)

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic — Giving Claude a role (system prompts)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Anthropic prompt library](https://docs.anthropic.com/en/resources/prompt-library)
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI — Structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Lilian Weng — "Prompt Engineering" (2023)](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)

## Prompt-ops platforms (surveyed; selection deferred to mod-105)

- [PromptLayer](https://docs.promptlayer.com/)
- [Humanloop](https://humanloop.com/docs)
- [Latitude](https://docs.latitude.so/)
- [Langfuse — prompts](https://langfuse.com/docs/prompts/get-started)
- [LangSmith](https://docs.smith.langchain.com/)
- [Portkey](https://docs.portkey.ai/)
- [Vellum](https://docs.vellum.ai/)
- [Braintrust](https://www.braintrust.dev/docs)
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) — the eval runner used in several exercises.

## Scope-boundary peer tracks (referenced for handoffs)

- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) — envelope assembly, tool schemas, retrieval, memory, caches. Owns the pipeline side of inputs named in the spec's input-variability map.
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) — chain-runner code, retry / fallback logic, response validation, UI wiring.
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) — retrieval pipelines upstream of spec inputs.
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) — agent loop controllers, step budgets, model-driven branching — the handoff when a chain crosses into model-driven control flow.
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) — eval infrastructure depth, automatic prompt-optimisation loops, measurement-validity work.
- [`ai-risk-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-risk-engineer-learning) — risk programme ownership for safety-sensitive failure-inventory rows.
- [`ai-augmented-product-manager-learning`](https://github.com/ai-engineering-curriculum/ai-augmented-product-manager-learning) — the peer who owns the task-statement and success-criteria contract.

## Downstream modules this spec feeds

- `mod-104-cross-provider-prompt-authoring` — the provider variants that compile from one spec.
- `mod-105-prompt-versioning-and-lifecycle` — the registry that versions the spec and its typed surfaces.
- `mod-106-prompt-centric-evaluation` — the eval sets authored against the spec's success criteria.
- `mod-107-prompt-safety-and-adversarial-robustness` — the red-team suite seeded from the spec's failure-mode inventory.
- `mod-108-structured-outputs-and-tool-call-prompts` — the schema surface named in the spec.
- `mod-109-agent-system-prompts-and-personas` — spec authoring for agent-shaped features; each prompt in the stack gets its own spec.
- `mod-110-cross-functional-prompt-collaboration` — the design-doc wrapping the spec; the peer-review protocol.
- `mod-111-prompt-observability-and-incident-review` — the trace shape named in the spec's observability section; regression fixtures fed back into the failure inventory.
