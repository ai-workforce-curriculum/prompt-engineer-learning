# Resources for mod-102 — Prompt Pattern Vocabulary at Authoring Altitude

Primary references cited across this module's chapters and exercises.

## The organising reference

The single reference the module's vocabulary is organised around.

- [Schulhoff et al. — "The Prompt Report: A Systematic Survey of Prompting Techniques" (arXiv:2406.06608, 2024)](https://arxiv.org/abs/2406.06608)

## In-context learning (chapter 02)

- [Brown et al. — "Language Models are Few-Shot Learners" / GPT-3 (arXiv:2005.14165, 2020)](https://arxiv.org/abs/2005.14165) — the few-shot taxonomy.
- [Agarwal et al. — "Many-Shot In-Context Learning" (arXiv:2404.11018, 2024)](https://arxiv.org/abs/2404.11018) — the many-shot reference signal.
- [Min et al. — "Rethinking the Role of Demonstrations: What Makes In-Context Learning Work?" (arXiv:2202.12837, 2022)](https://arxiv.org/abs/2202.12837).
- [Liu et al. — "What Makes Good In-Context Examples for GPT-3?" (arXiv:2101.06804, 2021)](https://arxiv.org/abs/2101.06804) — exemplar selection.
- [Lu et al. — "Fantastically Ordered Prompts and Where to Find Them" (arXiv:2104.08786, 2021)](https://arxiv.org/abs/2104.08786) — exemplar order.
- [Anthropic — Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI — Prompt caching](https://platform.openai.com/docs/guides/prompt-caching)
- [Google — Gemini context caching](https://ai.google.dev/gemini-api/docs/caching)

## Reasoning-eliciting prompts (chapter 03)

- [Wei et al. — "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (arXiv:2201.11903, 2022)](https://arxiv.org/abs/2201.11903)
- [Kojima et al. — "Large Language Models are Zero-Shot Reasoners" (arXiv:2205.11916, 2022)](https://arxiv.org/abs/2205.11916)
- [Wang et al. — "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (arXiv:2203.11171, 2022)](https://arxiv.org/abs/2203.11171)
- [Yao et al. — "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (arXiv:2305.10601, 2023)](https://arxiv.org/abs/2305.10601)
- [Huang et al. — "Large Language Models Cannot Self-Correct Reasoning Yet" (arXiv:2310.01798, 2023)](https://arxiv.org/abs/2310.01798) — the counter-signal on naive self-correction.
- [Anthropic — Let Claude think (chain-of-thought)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)
- [OpenAI — Reasoning and giving models time to think](https://platform.openai.com/docs/guides/prompt-engineering#give-the-model-time-to-think)

## Decomposition and prompt chaining (chapter 04)

- [Zhou et al. — "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (arXiv:2205.10625, 2022)](https://arxiv.org/abs/2205.10625)
- [Khot et al. — "Decomposed Prompting: A Modular Approach for Solving Complex Tasks" (arXiv:2210.02406, 2022)](https://arxiv.org/abs/2210.02406)
- [Wang et al. — "Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models" (arXiv:2305.04091, 2023)](https://arxiv.org/abs/2305.04091)
- [Anthropic — Chain prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- [OpenAI — Split complex tasks into simpler subtasks](https://platform.openai.com/docs/guides/prompt-engineering#split-complex-tasks-into-simpler-subtasks)

## Tool- and action-shaped prompts (chapter 05)

- [Yao et al. — "ReAct: Synergizing Reasoning and Acting in Language Models" (arXiv:2210.03629, 2022)](https://arxiv.org/abs/2210.03629)
- [Press et al. — "Measuring and Narrowing the Compositionality Gap in Language Models" / self-ask (arXiv:2210.03350, 2022)](https://arxiv.org/abs/2210.03350)
- [Schick et al. — "Toolformer: Language Models Can Teach Themselves to Use Tools" (arXiv:2302.04761, 2023)](https://arxiv.org/abs/2302.04761) — the training-time counterpart; defers to `fine-tuning-engineer`.
- [Anthropic — Tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
- [OpenAI — Function calling](https://platform.openai.com/docs/guides/function-calling)
- [Google — Gemini function calling](https://ai.google.dev/gemini-api/docs/function-calling)

## Meta-prompts, role prompting, self-refine (chapter 06)

- [Madaan et al. — "Self-Refine: Iterative Refinement with Self-Feedback" (arXiv:2303.17651, 2023)](https://arxiv.org/abs/2303.17651)
- [Shinn et al. — "Reflexion: Language Agents with Verbal Reinforcement Learning" (arXiv:2303.11366, 2023)](https://arxiv.org/abs/2303.11366)
- [Dhuliawala et al. — "Chain-of-Verification Reduces Hallucination in Large Language Models" (arXiv:2309.11495, 2023)](https://arxiv.org/abs/2309.11495)
- [Zhou et al. — "Large Language Models are Human-Level Prompt Engineers" / APE (arXiv:2211.01910, 2022)](https://arxiv.org/abs/2211.01910)
- [Yang et al. — "Large Language Models as Optimizers" / OPRO (arXiv:2309.03409, 2023)](https://arxiv.org/abs/2309.03409)
- [Anthropic — Giving Claude a role (system prompts)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Prompt generator (console)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-generator)

## Practitioner canon (cross-checked across the module)

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic prompt library](https://docs.anthropic.com/en/resources/prompt-library)
- [Anthropic Cookbook (GitHub)](https://github.com/anthropics/anthropic-cookbook)
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [Google — Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Lilian Weng — "Prompt Engineering" (2023)](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Learn Prompting](https://learnprompting.org/)
- [Brex — Prompt engineering guide](https://github.com/brexhq/prompt-engineering)

## Prompt-centric evaluation (referenced in exercises)

- [Promptfoo — getting started](https://www.promptfoo.dev/docs/intro/) — the eval runner used in exercises 02 and 03; depth is covered in mod-106.

## Scope-boundary peer tracks (referenced for handoffs)

- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning) — envelope assembly, tool schemas, retrieval, memory, caches.
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) — agent loop controllers, replanning, step budgets.
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) — application code, chain orchestration, tool execution.
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) — retrieval pipelines, K-NN exemplar indices.
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) — eval infrastructure depth, automatic prompt-optimisation loops.
- [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) — fine-tuning as the escalation lane from many-shot.
