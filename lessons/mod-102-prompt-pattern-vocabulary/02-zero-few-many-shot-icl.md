# Zero-, Few-, and Many-Shot In-Context Learning

## Motivation

In-context learning (ICL) is the first lever a Prompt Engineer reaches for after task framing. It is the move of putting *examples of the task* directly into the prompt — and then defending the number, the shape, and the ordering of those examples against the task's failure modes, the feature's cost budget, and the model's context window.

Three regimes anchor the discussion:

- **Zero-shot** — no examples. [Brown et al. — "Language Models are Few-Shot Learners" (GPT-3, arXiv:2005.14165, 2020)](https://arxiv.org/abs/2005.14165) coined the taxonomy and showed GPT-3 could perform many tasks with zero examples.
- **Few-shot** — a small number of examples (typically 1–32). The Brown et al. paper is still the reference for "classic" few-shot. Order and selection matter: [Lu et al. — "Fantastically Ordered Prompts and Where to Find Them" (arXiv:2104.08786, 2021)](https://arxiv.org/abs/2104.08786) and [Liu et al. — "What Makes Good In-Context Examples for GPT-3?" (arXiv:2101.06804, 2021)](https://arxiv.org/abs/2101.06804) formalise this.
- **Many-shot** — hundreds to thousands of examples, enabled by million-token context windows. [Agarwal et al. — "Many-Shot In-Context Learning" (arXiv:2404.11018, 2024)](https://arxiv.org/abs/2404.11018) is the reference signal: as the number of exemplars climbs well past the few-shot regime, accuracy keeps improving on many task families — and on some tasks only crosses the "useful" threshold at the hundred-example mark.

This chapter is about *which regime to pick and how to defend the pick*. It is not about "few-shot is good." Every regime has a cost, a latency, a maintenance tax, and a failure mode.

## Core concept: ICL is conditioning, not training

A piece of vocabulary from mod-101 chapter 05 to internalise before touching exemplars: **ICL does not update weights**. [Reynolds & McDonell (arXiv:2102.07350)](https://arxiv.org/abs/2102.07350) argued this explicitly: the examples in a few-shot prompt do not *teach* the model the task; they *remind* the model of a related pattern from pretraining. [Min et al. — "Rethinking the Role of Demonstrations" (arXiv:2202.12837, 2022)](https://arxiv.org/abs/2202.12837) showed experimentally that for some models and tasks, randomising the labels of in-context examples barely dents accuracy — what the exemplars primarily do is specify the *input/output format* and *task framing*, not the correct mapping.

Three consequences flow from that:

1. **Exemplars are a format spec, not a training set.** Treat them like a type signature plus a worked example. The exemplars tell the model: here is the kind of input you will see, here is the kind of output you will produce, in exactly this shape.
2. **Exemplar *coverage* matters more than exemplar *count*.** A well-chosen 4-shot that covers the four hardest input shapes usually beats a random 16-shot.
3. **Exemplar *order* and *recency* matter.** Instruction-tuned models attend heavily to the last exemplar before the task. For small-N few-shot, put the hardest or most representative example *last*.

## Authoring zero-shot

A zero-shot prompt relies on instruction-following behaviour trained in during SFT and RLHF. For modern instruction-tuned models, zero-shot often works well and is the right first draft: cheap, low-latency, no exemplar-maintenance tax.

Author it in this order:

1. **Role / goal.** "You are a <role> working on <feature>."
2. **Task statement.** "Given <input shape>, produce <output shape>."
3. **Format specification.** Exact output shape — JSON schema, section labels, delimiters.
4. **Signals that discriminate the hard calls.** The two or three cues that separate the categories or qualities you care about.
5. **Refusal / degenerate case policy.** "If the input does not contain <X>, produce <degenerate output>."

Example — zero-shot classification:

```
System: You are triaging customer feedback for a mobile-app team. Given one
feedback message, produce a JSON object with fields:

  category: one of "bug" | "feature-request" | "praise" | "support-question"
  urgency: one of "low" | "medium" | "high"
  one_line_summary: string, <= 100 characters

Signals:
- Unexpected behaviour or crashes -> category=bug
- Request for new capability -> category=feature-request
- Positive sentiment with no ask -> category=praise
- "How do I..." / "Where is..." -> category=support-question
- Mentions of data loss, security, or app-unusable -> urgency=high

If the message is empty or not in English, return
{"category": "support-question", "urgency": "low", "one_line_summary": "unparseable"}.

User: <message>
```

The failure modes zero-shot leaves exposed are the ones we add few-shot to cover: rare input shapes, idiosyncratic output shapes, label ambiguities that an instruction can describe but not disambiguate.

## Authoring few-shot

Reach for few-shot when the task has at least one of:

- **Output shape that is hard to describe verbally** but easy to show.
- **Label ambiguity** the instruction cannot fully resolve — the model needs to *see* which call we would make on a borderline case.
- **Idiomatic phrasing, tone, or rhythm** that is specific to the feature.
- **A rare class** the model under-produces at zero-shot.

Selection discipline, drawing on [Liu et al. (arXiv:2101.06804)](https://arxiv.org/abs/2101.06804) and [Lu et al. (arXiv:2104.08786)](https://arxiv.org/abs/2104.08786):

- **Cover the failure modes.** Pick examples that correspond to inputs the zero-shot version got wrong. Each exemplar is paying its token cost by closing a failure mode.
- **Balance classes.** For classification, do not give four "bug" exemplars and zero "praise"; the model will drift toward the dominant class.
- **Put the hardest / most-representative exemplar last.** Recency effects are real; use them deliberately.
- **Fix the order once** — exemplar order affects outputs; randomising per call introduces non-determinism in behaviour.
- **Prefer K-NN-selected exemplars when the input varies widely.** For high-variance input streams, dynamically selecting the K nearest exemplars to the current input (by embedding) can lift accuracy; this starts to blur into retrieval and defers to `rag-engineer` for the infra side.

Example — few-shot classification (same task):

```
System: You are triaging customer feedback for a mobile-app team. Given one
feedback message, produce a JSON object with fields `category`, `urgency`,
`one_line_summary`. Examples:

Input: "App froze and I lost my draft."
Output: {"category": "bug", "urgency": "high", "one_line_summary": "freeze, data loss"}

Input: "Love the new theme!"
Output: {"category": "praise", "urgency": "low", "one_line_summary": "likes new theme"}

Input: "Can you add a dark mode for the calendar screen?"
Output: {"category": "feature-request", "urgency": "low", "one_line_summary": "dark mode on calendar"}

Input: "Where do I change my email on file?"
Output: {"category": "support-question", "urgency": "low", "one_line_summary": "change email address"}

Input: <message>
Output:
```

Four exemplars, one per class, borderline case ("lost my draft") placed to clarify the bug / data-loss urgency bump. If 4-shot isn't enough, look first at *which* exemplars are missing, not at *how many more* to add.

## Authoring many-shot

[Agarwal et al. — "Many-Shot In-Context Learning" (arXiv:2404.11018, 2024)](https://arxiv.org/abs/2404.11018) is the signal that changed the default framing. With million-token context windows, you can put hundreds or thousands of exemplars into the prompt. The paper reports three findings this role should carry:

1. **Accuracy keeps climbing well past the few-shot regime.** On many tasks, the performance curve is not flat after 16 or 32 exemplars; it keeps rising through 100s and into 1000s.
2. **Many-shot can rival supervised fine-tuning on some tasks.** For tasks where you *would* have fine-tuned at a smaller context size, many-shot ICL is now a prompt-only alternative to consider first.
3. **"Reinforced ICL" and "Unsupervised ICL"** — when ground-truth labels are scarce, model-generated rationales or unlabeled inputs can substitute for real labels in many-shot. This does not mean "fabricated labels are free"; it means the exemplar budget can be stretched when ground truth is expensive.

Caveats this role has to carry into the room:

- **Cost scales with the context window.** If each of 500 exemplars is 100 tokens, the prompt base is 50k tokens *before* the user input. Per-call cost and latency can be an order of magnitude higher than few-shot.
- **Prompt caching is load-bearing.** Providers' prompt-cache features ([Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching), [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching), [Google Gemini context caching](https://ai.google.dev/gemini-api/docs/caching)) are what make many-shot economically viable. The exemplar block must be the *prefix* of the prompt so the cache hits on every call.
- **Needle-in-a-haystack failure modes.** With hundreds of exemplars, models can lose attention to the actual task description or to a specific exemplar buried in the middle. Put the task statement at the start *and* re-state it at the end, after the exemplar block.
- **Freshness.** An exemplar block that is 500 examples long will not stay curated unless you commit to a workflow for it. This is a maintenance cost often ignored at authoring time.

Skeleton:

```
System:
<Role, task, output schema, signals.>

Examples (K=240, drawn from the labelled corpus v4.2, stratified by class):
<example 1>
<example 2>
...
<example 240>

Reminder: produce output in exactly the schema above. Return only the JSON.

User: <message>
```

The exemplar block is a *managed artifact*. Version it, store it outside the prompt string, assemble it at build time, and treat its cache prefix as load-bearing.

## Defending the choice: cost / latency / tail-case coverage

A Prompt Engineer must be able to answer three questions out loud:

1. **How much does each regime cost per call?** Zero-shot: baseline. Few-shot: baseline + K * exemplar tokens. Many-shot: baseline + hundreds-of-K * exemplar tokens, amortised by prompt caching.
2. **What latency does each add?** For uncached prompts, latency scales roughly with total input tokens on most provider stacks. For cached prompts, only the uncached tail (user input + any post-cache tokens) is paid on each call.
3. **Which failure modes does each close?** Zero-shot closes none; few-shot closes shape and ambiguity; many-shot closes long-tail coverage and can start approaching fine-tuned quality on well-defined tasks.

A defensible rubric:

| Observation on the task | Regime to try | Why |
|---|---|---|
| Output shape is clear from instructions; accuracy is already acceptable | Zero-shot | Lowest cost, lowest maintenance. |
| Output shape is subtle (idiom, tone, borderline-label calls) | Few-shot (4–8) | Exemplars teach the shape far more cheaply than words. |
| Rare class or rare input shape is under-predicted | Few-shot (K up to ~32), with explicit coverage of the rare case | Exemplar coverage closes the recall gap. |
| High variance in inputs; one static few-shot can't cover them | K-NN few-shot (retrieval-chosen) | Exemplar relevance per call > exemplar count. Blurs into retrieval — coordinate with `rag-engineer`. |
| You would have fine-tuned if the data existed; now there's a million-token window | Many-shot | Agarwal et al.-style: exemplar budget can approximate supervised performance. |
| You can fine-tune and the task is stable | Fine-tuning (defers to `fine-tuning-engineer`) | When the exemplar cost per call outweighs training amortisation, re-escalate. |

The last row is the escalation point. Many-shot ICL and fine-tuning are *alternatives to each other*. A Prompt Engineer who can defend many-shot as "cheaper total cost for a feature that changes every week" or "worse total cost for a feature that will not change for a year" is doing the job. Both decisions need to be made in a room with `fine-tuning-engineer`, `applied-ai-engineer`, and whoever holds the budget — this role presents the prompt-side option; it does not unilaterally pick fine-tuning.

## A worked ablation sketch

A concrete sequence you would run when picking a regime for a new feature:

1. **Baseline zero-shot** on a 50-item golden set. Record accuracy, latency, cost.
2. **Add a hand-picked 4-shot** covering the four most common failure modes observed in step 1. Rerun.
3. **Expand to 16-shot**, adding exemplars that cover the next-worst failure modes.
4. **If accuracy is still short of the target** and the task is well-defined, pull together a 100–500-example many-shot block from your labelled corpus (if you have one) and rerun with prompt caching on.
5. **Record the frontier curve**: `(regime, exemplar_count, accuracy, p50_latency, cost_per_call)` for each point.
6. **Pick the lowest-cost point that meets the target**. Document the alternatives you rejected and why in the prompt-change note (mod-105).

Exercise-02 walks this sequence end-to-end on a small task.

## Common mistakes

- **Adding a third exemplar because two didn't work.** If two didn't work, look at *which* two and whether the shape or the signals are wrong — do not keep adding until something sticks. More exemplars rarely rescue a prompt whose task framing is broken.
- **Letting exemplars contradict the instructions.** The exemplars and the written instructions must agree on the output shape. If the instructions say "lowercase" and one exemplar is mixed-case, the model will drift to the latter.
- **Randomising exemplar order per call.** It makes evaluation non-reproducible. Fix the order, version it, change it deliberately.
- **Shipping many-shot without prompt caching.** The cost model does not survive without caching. Confirm the provider's caching behaviour (prefix match, minimum tokens, TTL) before costing a many-shot rollout.
- **Treating many-shot as a license to skip evals.** More exemplars != better. [Agarwal et al.](https://arxiv.org/abs/2404.11018) report cases where many-shot *underperforms* few-shot on some tasks and models.
- **Picking exemplars by convenience.** The exemplars in your prompt are a public statement of what you consider correct. Reviewers and future-you will read them more carefully than the instructions.

## Scope-boundary reminder

- **The exemplar block is ours.** The prompt-text, selection, order, versioning.
- **K-NN exemplar selection as infrastructure** (embedding index, retrieval endpoint, latency budget) defers to `rag-engineer` and `context-engineer`.
- **Fine-tuning as an alternative to many-shot** defers to `fine-tuning-engineer`.
- **Prompt-cache performance monitoring** (hit rate, eviction, cold-start latency) is co-owned with `applied-ai-engineer` / `context-engineer`.

## Summary

- Three regimes: zero-shot (no examples), few-shot (1–32, [Brown et al.](https://arxiv.org/abs/2005.14165)), many-shot (100s–1000s, [Agarwal et al.](https://arxiv.org/abs/2404.11018)).
- ICL is conditioning, not training: exemplars specify shape and framing more than they teach mappings ([Min et al.](https://arxiv.org/abs/2202.12837)).
- Author zero-shot first; add few-shot when the shape is subtle or a class is under-predicted; reach for many-shot when you would have fine-tuned and the context window allows it.
- Defend the pick against cost, latency, and failure-mode coverage. Record the frontier curve and the point you chose.
- Exemplar order, coverage, and freshness are all first-class concerns. Exemplars are an artifact, not throwaway text.
- Scope: ICL exemplar authoring is ours; retrieval / cache infrastructure defers to peers; fine-tuning is the escalation lane.
