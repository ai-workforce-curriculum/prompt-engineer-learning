# The Pattern Decision Rubric

## Motivation

Chapters 02–06 catalogued patterns one family at a time. This chapter compresses them into a *decision rubric* — a one-page reference that answers, for a given observation on a feature, "which pattern do I reach for next, what does it cost, which failure modes does it close, which fallbacks apply?"

The rubric is the artifact you carry forward into mod-103 (specification authoring), mod-104 (cross-provider work), mod-105 (versioning rationale), mod-106 (eval design), and every capstone project. It is the compressed form of the controlled vocabulary from chapter 01.

The rubric is intentionally opinionated. Patterns have well-studied strengths and failure modes; the reason for a rubric is that real decisions are too fast to re-derive from first principles every time. Exercise-06 asks you to adapt the rubric to a specific application.

## The core template

For every pattern we authored, the same five questions have to have an answer:

1. **Task shape it fits.** What does the input / output look like when this pattern is the right reach?
2. **Signal that it's needed.** What observation on the current feature triggers reaching for this pattern?
3. **Failure modes it exposes.** When this pattern goes wrong, how does it go wrong?
4. **Cost it adds.** Tokens, latency, maintenance, eval surface.
5. **Fallback.** If the pattern doesn't earn its keep, what do you fall back to?

Each row below is one pattern and its five answers.

## The rubric

### In-context learning family

**Zero-shot (direct instruction)**
- *Task shape:* clear output shape, instruction-only tasks, classifications with few obvious signals.
- *Signal to use:* default — always the first version.
- *Failure modes:* subtle output-shape errors, rare-class under-prediction, idiomatic tone drift.
- *Cost:* lowest baseline.
- *Fallback:* add few-shot (closes shape / class issues) or CoT (closes depth issues).

**Few-shot (Brown et al., 2020; selection — Liu et al.; ordering — Lu et al.)**
- *Task shape:* subtle output shape, rare classes, format-heavy tasks, idiomatic register.
- *Signal to use:* zero-shot gets the shape wrong on specific inputs; a rare class is under-predicted.
- *Failure modes:* exemplars drift from instructions (model follows exemplars); order effects cause non-determinism; exemplar block becomes stale.
- *Cost:* +K × exemplar tokens on every call; maintenance tax on the exemplar set.
- *Fallback:* re-author the zero-shot spec (often the issue is the instruction, not missing exemplars); escalate to many-shot with caching.

**Many-shot (Agarwal et al., 2024)**
- *Task shape:* large labelled corpus exists; task would otherwise be fine-tuned; input distribution has long tail.
- *Signal to use:* few-shot plateau; fine-tuning is out of budget / speed; context window and prompt caching are available.
- *Failure modes:* cost blowup without caching; needle-in-haystack attention drift; stale exemplars not refreshed.
- *Cost:* hundreds-of-K exemplar tokens, amortised by prompt caching; curation overhead.
- *Fallback:* fine-tuning (defer to `fine-tuning-engineer`); K-NN exemplar selection (defer retrieval to `rag-engineer`).

### Thought-generation family

**Chain-of-Thought (Wei et al., 2022)**
- *Task shape:* math / reasoning / multi-hop extraction / policy application / eligibility.
- *Signal to use:* answer requires combining several facts with a short deduction; zero-shot is often close but wrong.
- *Failure modes:* confident-wrong reasoning; reasoning leaks into user-facing output; "shape of reasoning" in exemplars doesn't match task.
- *Cost:* +100–500 output tokens; +500ms–2s latency.
- *Fallback:* zero-shot CoT (drops exemplar cost) or decomposition (chapter 04) when the chain reveals the task is multi-step.

**Zero-shot CoT (Kojima et al., 2022)**
- *Task shape:* same as CoT, for well-known task families where pretraining has a prior.
- *Signal to use:* you want the CoT uplift but can't afford exemplars; prototype stage.
- *Failure modes:* trigger phrase is non-portable across models; reasoning quality is lower than hand-crafted CoT exemplars would produce.
- *Cost:* +100–500 output tokens; negligible input cost.
- *Fallback:* few-shot CoT (invests exemplar tokens for a better reasoning shape).

**Self-Consistency (Wang et al., 2022)**
- *Task shape:* reasoning tasks with extractable single answer; borderline-accuracy features where majority voting recovers the signal.
- *Signal to use:* single-CoT answer varies across samples; latency / cost budget tolerates N× calls.
- *Failure modes:* temperature=0 kills the method; answer extraction is unreliable; tie-breaking policy undefined.
- *Cost:* N× calls per decision; typical N = 5–40.
- *Fallback:* pick the single-sample CoT at lower temperature; move the technique offline / to batch.

**Tree-of-Thoughts (Yao et al., 2023)**
- *Task shape:* combinatorial search tasks with a clean per-state value function (Game of 24, constraint-satisfaction, path-planning).
- *Signal to use:* CoT + Self-Consistency still short; the task has branching structure and a scorable state.
- *Failure modes:* evaluator prompt dominates the loop; search cost explodes; blurs into agent architecture.
- *Cost:* 10s–100s of calls; usually wrong reach for real-time features.
- *Fallback:* decomposition chain (chapter 04); or hand the search over to `agentic-ai-engineer`.

### Decomposition family

**Plan-and-Solve (Wang et al., 2023)**
- *Task shape:* multi-step reasoning in one turn; "think then do" prompts.
- *Signal to use:* zero-shot CoT misses because the first reasoning step is hasty; you want the model to plan before reasoning.
- *Failure modes:* the plan and the execution diverge; verbose output on tasks that don't need it.
- *Cost:* comparable to CoT.
- *Fallback:* Least-to-Most when plan-and-solve in one turn is insufficient.

**Least-to-Most (Zhou et al., 2022)**
- *Task shape:* compositional tasks where sub-problems have an ordered dependency.
- *Signal to use:* a one-turn CoT solves the easy case but fails when the problem gets longer.
- *Failure modes:* the decomposition step itself is wrong; cumulative error across sub-turns.
- *Cost:* N sequential calls + decomposition call.
- *Fallback:* author the decomposition yourself (static chain) if the model's decomposition is unreliable; escalate to DecomP for reuse.

**Decomposed Prompting (Khot et al., 2022)**
- *Task shape:* features with shared sub-operations (extract / classify / compare / summarise) across many feature instances.
- *Signal to use:* you want per-step observability, reusable sub-prompts, and heterogeneous models per step.
- *Failure modes:* decomposer picks the wrong plan; inter-step schema drift; infrastructure tax for little payoff on one-off features.
- *Cost:* N sub-prompts + inter-step orchestration cost.
- *Fallback:* collapse into one-turn CoT or Least-to-Most when the reuse benefit doesn't materialise.

**Prompt chaining (deterministic pipeline)**
- *Task shape:* clean pipeline stages; independent evaluation per stage desired; different models per stage.
- *Signal to use:* one-turn prompt juggling too many duties; per-step observability is required for ops.
- *Failure modes:* inter-step interface drifts (strings vs. JSON); partial-failure policy missing; latency balloons from sequential calls.
- *Cost:* per-step calls, per-step eval surface, orchestration code (owned by `applied-ai-engineer`).
- *Fallback:* collapse adjacent steps into a single turn when per-step observability isn't needed; or fan-out for parallelism.

### Tool / action family

**ReAct scratchpad (Yao et al., 2022)**
- *Task shape:* model needs to look up facts, run calculators, or operate tools between reasoning steps.
- *Signal to use:* task is factual / lookup-heavy and model alone hallucinates or lacks info; agent-shaped feature.
- *Failure modes:* invented observations (on freeform scratchpad); missing terminator; step budget exceeded.
- *Cost:* multiple model calls + tool calls per user turn.
- *Fallback:* self-ask (for multi-hop QA specifically); direct RAG prompt (no reasoning loop) when the lookup is single-shot.

**Self-ask (Press et al., 2022)**
- *Task shape:* multi-hop QA where sub-questions are search-friendly.
- *Signal to use:* question requires two or more atomic lookups composed into one answer.
- *Failure modes:* model skips the gate ("Are follow-up questions needed?") and composes without looking up; wrong sub-question decomposition.
- *Cost:* 1-3 tool calls typical.
- *Fallback:* generic ReAct; or direct answer when question is single-hop.

### Self-criticism family

**Self-Refine (Madaan et al., 2023)**
- *Task shape:* generation with a checklist-shaped success criterion.
- *Signal to use:* model has capability but is inconsistent; cost of an extra turn is acceptable.
- *Failure modes:* critique drifts into nitpicking; refine step thrashes; loop doesn't converge; regression on reasoning tasks (Huang et al., 2023).
- *Cost:* +2 calls per draft (critique + refine).
- *Fallback:* add external verification (CoVe when hallucination is the issue; Reflexion when there's an oracle); or improve the initial prompt.

**Chain-of-Verification / CoVe (Dhuliawala et al., 2023)**
- *Task shape:* fact-dense generation (biographies, summaries, structured factual reports).
- *Signal to use:* hallucination is the primary failure mode; you need per-fact grounding.
- *Failure modes:* verification questions themselves are off-target; model's answers to verification questions are also hallucinated (no external source).
- *Cost:* several verification sub-calls per draft.
- *Fallback:* retrieval grounding (defer envelope to `context-engineer`); human review.

**Reflexion (Shinn et al., 2023)**
- *Task shape:* agent-shaped tasks with an external oracle (tests pass/fail, schema match, environment feedback).
- *Signal to use:* retries help when the model has a specific lesson from the last failure.
- *Failure modes:* reflector produces generic lessons that don't apply; retries exceed budget; infinite loops without cap.
- *Cost:* 2–N full runs per user task.
- *Fallback:* self-refine when no oracle; or escalate to agent architecture with `agentic-ai-engineer`.

### Zero-shot style and meta family

**Role prompting**
- *Task shape:* voice / register-sensitive features; multi-step pipelines with step-specific personas.
- *Signal to use:* output register drifts under default behaviour; brand voice or professional tone required.
- *Failure modes:* role replaces the specification; role wording is non-portable across providers.
- *Cost:* minimal.
- *Fallback:* explicit register spec in prose if role doesn't carry.

**Meta-prompting (manual)**
- *Task shape:* drafting new prompts; reviewing colleagues' prompts; translating prompts across providers.
- *Signal to use:* authoring at scale; prompt-review cycles; cross-provider lift.
- *Failure modes:* black-box reliance; generated prompt plausible but off-target.
- *Cost:* an extra call per authoring step.
- *Fallback:* hand-author with a checklist (Mod-103) + peer review (mod-110).

**Automatic prompt optimisation (APE / OPRO / Promptbreeder — defers out)**
- *Task shape:* prompts with tight, automated evals; mature golden sets.
- *Signal to use:* the eval gain from hand-tuning plateaued; ops have scale to run optimisation sweeps.
- *Failure modes:* over-fitting to the eval; optimised prompt is brittle to distribution shift; reduces interpretability.
- *Cost:* significant compute and eval infrastructure.
- *Fallback:* hand-authoring with careful ablation; this pattern defers to mod-105 / mod-106 and `ai-eval-engineer`.

## Using the rubric in practice

On a new feature, the rubric is a *reading order*, not a to-do list:

1. **Start zero-shot.** Author the specification; pick a role framing if voice matters; run the baseline eval.
2. **If the shape or rare-class issues show up, add few-shot.** Pick exemplars that close the specific failure modes.
3. **If depth of reasoning is the issue, add zero-shot CoT first.** Measure. If still short, upgrade to few-shot CoT.
4. **If answers are still unstable on reasoning-heavy inputs, consider Self-Consistency.** Only if latency and cost allow.
5. **If the task is clearly multi-step, consider decomposition.** Start with Plan-and-Solve; escalate to Least-to-Most; escalate to DecomP for reusable sub-operations.
6. **If the task needs facts you don't have in the prompt, you need tools or retrieval.** Co-author with `context-engineer`; author the prompt / scratchpad slice.
7. **If generation is inconsistent on a checklist-shaped criterion, add self-refine.** With explicit criteria and a loop cap.
8. **If hallucination is the issue in fact-dense generation, add CoVe or ground in retrieval.** External signal beats self-critique.
9. **If the feature needs to evolve prompts at scale, stand up a meta-prompt or an optimisation loop.** Defers to mod-105 / mod-106.

At every step, record: *which pattern you added, which failure mode it was meant to close, the eval delta, the cost delta, the latency delta.* The change note in mod-105 is the artifact; the rubric here is the vocabulary that makes the change note readable.

## The one-page card (copy this)

Carry one page with these columns in front of you when picking a pattern:

| Observation on the feature | Pattern (with primary source) | Cost added | Fallback |
|---|---|---|---|
| Baseline | Zero-shot direct | 0 | n/a |
| Shape is subtle or class is rare | Few-shot ICL (Brown et al.) | +K exemplars | Re-author instruction |
| Large tail; corpus available | Many-shot ICL (Agarwal et al.) | +hundreds of exemplars | Fine-tuning |
| Reasoning is the gap | Zero-shot CoT (Kojima et al.) | +output tokens | Few-shot CoT |
| Reasoning gap persists with a specific shape | Few-shot CoT (Wei et al.) | +exemplars with traces | Decomposition |
| Unstable answers across samples | Self-Consistency (Wang et al.) | N× calls | Lower temp CoT |
| Combinatorial search structure | Tree-of-Thoughts (Yao et al., 2023) | 10s-100s of calls | Decomposition |
| Multi-step with order dependency | Least-to-Most (Zhou et al.) | N sequential calls | Static chain |
| Shared sub-operations across features | Decomposed Prompting (Khot et al.) | Orchestration tax | Monolithic prompt |
| Need plan then execute | Plan-and-Solve (Wang et al., 2023) | +plan tokens | Least-to-Most |
| Need external facts / tools | ReAct (Yao et al., 2022) | tool calls | Self-ask / direct RAG |
| Multi-hop factual QA | Self-ask (Press et al.) | 1-3 lookups | Generic ReAct |
| Checklist-shaped generation inconsistency | Self-Refine (Madaan et al.) | +2 calls | External verification |
| Fact-dense hallucination | CoVe (Dhuliawala et al.) | +verification calls | Retrieval grounding |
| Agent with external oracle | Reflexion (Shinn et al.) | N retries | Self-Refine |
| Voice / register sensitive | Role prompting | minimal | Explicit register spec |
| Drafting / reviewing prompts | Meta-prompting | +1 call | Checklist + peer review |
| Prompt plateau; eval is mature | Automatic prompt optimisation | Compute + evals | Hand-authoring |

Keep it short, physical if possible, revisit it every feature.

## Common mistakes

- **Reaching for the exotic pattern first.** Self-Consistency, ToT, Reflexion are *expensive* and often beaten by better-authored zero-shot or CoT. The rubric reads top-to-bottom.
- **Stacking patterns without ablation.** CoT + Self-Consistency + Self-Refine + CoVe might all be in the paper list; only one or two are likely paying their cost on your task. Add one at a time; measure; keep if the delta is real.
- **Not naming the failure mode.** Every pattern you add should have a specific failure mode it is meant to close. If you can't name it, you don't know why the pattern is in the prompt.
- **Not writing the delta.** The change note in the registry (mod-105) reads: "Added <pattern, cited>, meant to close <failure mode>, eval delta <X>pp, latency delta <Y>ms, cost delta <Z>%." If the rubric vocabulary is in the change note, future-you (and reviewers) can read the design decision.
- **Ignoring the fallback column.** Every pattern can fail to earn its keep. The fallback is what you try when it does.

## Summary

- The decision rubric compresses the controlled vocabulary from chapters 02–06 into a single page that maps observations on a feature to the pattern to try next, its cost, and its fallback.
- Read it top-to-bottom. Zero-shot first, then few-shot, then CoT, then decomposition / tools / self-criticism as the specific failure mode requires.
- Every added pattern names the failure mode it closes and records an eval delta, a latency delta, and a cost delta. That is the change note mod-105 will version.
- Automatic prompt optimisation, agent architecture, and retrieval infrastructure are not the first-reach moves of this role; they defer to peer roles and later modules.
- Exercise-06 asks you to adapt this rubric to a specific application. The adapted rubric is the deliverable you carry into every capstone project.
