# mod-102-prompt-pattern-vocabulary: Prompt Pattern Vocabulary at Authoring Altitude

**Estimated effort:** 14 hours

The second module of the track. mod-101 pinned down *what the Prompt Engineer owns and does not own*; mod-102 gives that role the controlled vocabulary it reasons in. Every pattern is grounded in a primary source (a paper, a provider doc, or an open-source canon page), mapped to a *task-shape decision* a Prompt Engineer makes on a feature, and reduced to a decision-rubric line in chapter 07.

The organising reference is [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608), which catalogues 58 text-only prompting techniques as a single taxonomy. Chapters 02–06 pick out the sub-families that show up most often in product work. Chapter 07 compresses the whole catalogue into a decision rubric you carry forward.

## Learning objectives

- Read Schulhoff et al.'s 'The Prompt Report' (arXiv:2406.06608) as the controlled vocabulary for 58 text-only prompting techniques; map each to a task-shape decision a Prompt Engineer makes in product work.
- Author zero-shot, few-shot, and many-shot prompts; defend the choice between them against cost / latency / tail-case coverage (Agarwal et al. many-shot ICL as the reference signal).
- Author reasoning-eliciting prompts — Wei et al. Chain-of-Thought, Kojima et al. zero-shot CoT, Wang et al. Self-Consistency, Yao et al. Tree-of-Thoughts — and defend when the extra cost / latency earns its keep.
- Author decomposition prompts — Zhou et al. Least-to-Most, Khot et al. Decomposed Prompting, prompt chaining — and recognise when a feature is best served by one reasoning turn vs. a chain of shorter turns.
- Author tool-shaped and action-shaped prompts — Yao et al. ReAct scratchpad, self-ask patterns — knowing the slice this role owns (prompt text + scratchpad shape) vs. the slice `agentic-ai-engineer` / `context-engineer` own (agent architecture + envelope assembly).
- Author meta-prompts, prompt chaining, self-refine / self-critique patterns, and role prompting; cross-check against the Anthropic prompt library, OpenAI Cookbook, and Lilian Weng's prompting essay.
- Translate every pattern into a decision rubric — which failure modes it exposes, which task-shapes it fits, which fallbacks apply.

## Chapters

1. [The Prompt Report as a Controlled Vocabulary](01-prompt-report-controlled-vocabulary.md) — how to read Schulhoff et al.'s taxonomy as the shared reference and how each branch maps to a Prompt Engineer decision.
2. [Zero-, Few-, and Many-Shot In-Context Learning](02-zero-few-many-shot-icl.md) — the three ICL regimes, the Agarwal et al. many-shot signal, and how to defend the choice against cost, latency, and tail-case coverage.
3. [Reasoning-Eliciting Prompts](03-reasoning-eliciting-prompts.md) — Wei CoT, Kojima zero-shot CoT, Wang Self-Consistency, Yao Tree-of-Thoughts; when the extra cost earns its keep.
4. [Decomposition Prompts and Prompt Chaining](04-decomposition-and-chaining.md) — Zhou Least-to-Most, Khot Decomposed Prompting, prompt chaining; when one turn beats a chain and vice versa.
5. [Tool- and Action-Shaped Prompts](05-tool-and-action-prompts.md) — Yao ReAct scratchpad, Press et al. self-ask; the slice this role owns vs. `context-engineer` and `agentic-ai-engineer`.
6. [Meta-Prompts, Role Prompting, and Self-Refine](06-meta-role-and-self-refine.md) — meta-prompt authoring, Madaan Self-Refine, role prompting; cross-checked against the Anthropic prompt library, OpenAI Cookbook, and Lilian Weng's prompting essay.
7. [The Pattern Decision Rubric](07-pattern-decision-rubric.md) — the one-page decision rubric mapping each family to task shape, failure modes, cost, and fallback.

## Exercises

- [exercise-01](exercises/exercise-01-prompt-report-taxonomy-walkthrough.md) — Prompt Report taxonomy walkthrough.
- [exercise-02](exercises/exercise-02-zero-few-many-shot-comparison-on-one-task.md) — Zero / few / many-shot comparison on one task.
- [exercise-03](exercises/exercise-03-cot-and-self-consistency-ablation.md) — CoT and Self-Consistency ablation.
- [exercise-04](exercises/exercise-04-decomposition-and-chaining-rewrite.md) — Decomposition and chaining rewrite.
- [exercise-05](exercises/exercise-05-react-scratchpad-and-self-refine-authoring.md) — ReAct scratchpad and Self-Refine authoring.
- [exercise-06](exercises/exercise-06-pattern-decision-rubric-for-one-app.md) — Pattern decision rubric for one application.

## Resources

See [resources.md](resources.md) for the full external-reference list.
