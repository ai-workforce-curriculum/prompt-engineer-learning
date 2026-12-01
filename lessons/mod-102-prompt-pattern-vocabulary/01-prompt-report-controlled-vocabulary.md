# The Prompt Report as a Controlled Vocabulary

## Motivation

Prompting has a sprawling folk vocabulary. One practitioner's "chain of thought" is another's "step-by-step prompt"; one blog's "reflection" is another's "self-critique"; "scratchpad," "deliberation," and "inner monologue" get used interchangeably. A Prompt Engineer who moves between teams, papers, provider docs, and prompt-review discussions needs a single reference that *names each technique once*.

That reference is [Schulhoff et al. — "The Prompt Report: A Systematic Survey of Prompting Techniques" (arXiv:2406.06608, 2024)](https://arxiv.org/abs/2406.06608). It is the result of a PRISMA-style systematic review across 1,500+ papers, and it standardises:

- A set of **terms** (what counts as a prompt, what counts as a technique, what counts as a prompting "pattern").
- A **taxonomy** of 58 text-only prompting techniques grouped into families (in-context learning, zero-shot, thought generation, decomposition, ensembling, self-criticism, retrieval-based prompting, and so on).
- A separate axis of **multimodal**, **agent**, and **non-English** prompting techniques, which the Prompt Engineer role touches only partially.

For this track, the Prompt Report is the *single vocabulary of record*. Every pattern we author in chapters 02–06, and every row of the decision rubric in chapter 07, is a term the Prompt Report has already standardised.

## Core concept: a controlled vocabulary, not a set of recipes

The Prompt Report is not a cookbook. It does not tell you *when* to use Chain-of-Thought or whether Tree-of-Thoughts "works" on your task. It tells you: here are 58 techniques that the literature has named distinctly, here are the papers that introduced each, and here is the family tree that lets you reason about relationships between them.

Read it the way you would read a glossary attached to a specification. Three disciplines fall out of that:

1. **Name things the way the Report names them.** When you write a prompt-change note (mod-105) or a prompt design doc (mod-110), use the Report's term. Not "we added a thinking section" but "we added zero-shot CoT (Kojima et al., 2022)." Not "we tried a few variations and voted" but "we applied Self-Consistency (Wang et al., 2022) with n=5 samples." This one discipline makes prompt reviews and incident retros an order of magnitude more productive.
2. **Know the family, not just the term.** CoT, zero-shot CoT, step-back prompting, plan-and-solve, thread-of-thought, contrastive CoT — these are *siblings in the Thought Generation family*. Knowing the family lets you reach for the sibling when the first attempt doesn't fit the task shape.
3. **Keep multimodal and agent techniques in a separate column.** The Report cleanly separates text-only prompting (what this role primarily owns) from multimodal prompting (shared with the model-specific guides) and agent prompting (shared with `agentic-ai-engineer` and `context-engineer`). Know which column each term lives in so a scope-boundary conversation does not stall on vocabulary.

## The taxonomy at a glance

The Report organises its 58 text-only techniques into six top-level families. For each, this chapter names the family, the archetypal technique, the module where this track drills it, and the Prompt Engineer decision it informs.

| Family (Prompt Report) | Archetype | Drilled in | PE decision it informs |
|---|---|---|---|
| In-Context Learning | Few-shot, many-shot, K-NN exemplar selection | chapter 02 | "How many examples (if any), picked how, costing what?" |
| Zero-Shot | Role prompting, style prompting, emotion prompting, "let's think step by step" | chapters 03, 06 | "Can I elicit the behaviour with instructions alone, no exemplars?" |
| Thought Generation (reasoning elicitation) | CoT, zero-shot CoT, Self-Consistency, Step-Back, Analogical | chapter 03 | "Does this task reward an explicit reasoning trace? At what cost?" |
| Decomposition | Least-to-Most, Decomposed Prompting, Plan-and-Solve, Tree-of-Thoughts, prompt chaining | chapters 03, 04 | "One reasoning turn or a chain of shorter turns?" |
| Ensembling | Self-Consistency, DiVeRSe, Universal Self-Consistency, Prompt Paraphrasing | chapter 03 | "Does a vote across samples / prompts earn its latency and spend?" |
| Self-Criticism (self-correction) | Self-Refine, Reflexion, Chain-of-Verification (CoVe), Self-Verification | chapter 06 | "Do I ask the model to critique and revise before committing to an output?" |

The Report also separates:

- **Prompt-engineering techniques** (automatic prompt generation / APE / meta-prompting / soft prompting): we revisit meta-prompting in chapter 06; automatic prompt optimisation defers to mod-105 and mod-106.
- **Agent-use techniques** (ReAct, Reflexion, PAL, Toolformer): we cover the *prompt-text and scratchpad-shape* slice in chapter 05; the agent-architecture slice defers to `agentic-ai-engineer`.
- **Retrieval-based techniques**: the prompt-text side (how to instruct a model to use retrieved context) stays with us; the pipeline side defers to `rag-engineer` / `context-engineer`.
- **Multimodal techniques**: outside this chapter's scope; revisited briefly in mod-104 and mod-108.
- **Safety / adversarial techniques** (prompt injection, jailbreak, instruction hierarchy): defers to mod-107.

Keep the Report's full taxonomy figure (Figure 2.2 in the paper) open as a cheat-sheet while you work through chapters 02–06.

## How to read the Report once, then reuse it forever

The paper is ~75 pages; you do not read it like a novel. The reading pass this module assumes:

1. **Abstract, Section 1 (Introduction), Section 2 (Methodology).** ~20 minutes. Understand that this is a systematic survey, not a "how to prompt" guide, and that the taxonomy is the artifact.
2. **Section 2.2 "A Meta-Analysis of Prompting Techniques" and Section 3 (the taxonomy itself).** ~60 minutes. Skim every technique name so you have at least seen all 58. For each family, slow down on the archetype (CoT for Thought Generation, Least-to-Most for Decomposition, Self-Refine for Self-Criticism, few-shot for ICL).
3. **Section 4 (Prompt Engineering as a Workflow).** ~30 minutes. Internalise the process diagram and compare it to what we authored in mod-101 chapter 06 and will deepen in mod-103, mod-105, mod-106.
4. **Section 5 (Beyond English Text) and Section 6 (Multimodal) and Section 7 (Agents).** ~30 minutes. Fast skim. Note which techniques are text-only vs. multi-modal vs. agent-flavoured. This is the scope-boundary pass.
5. **Section 8 (Issues / Security) and Section 9 (Benchmarking).** ~20 minutes. Earmark Section 8 for mod-107; note Section 9's warning about unreliable technique-level benchmarking.

Total: about three hours the first time. After that you use the Report as a reference, not a text.

## Mapping Prompt Report terms to Prompt Engineer decisions

A Prompt Engineer does not reach for a *technique* first; they reach for a *decision* first, and the technique is the answer. The mapping below is the one this track operationalises.

| Decision the PE is making on a feature | Which Prompt Report family to open first |
|---|---|
| "The model gets this wrong when the input looks unusual" | In-Context Learning — add few-shot / many-shot with coverage of the tail |
| "The model is fast but shallow on reasoning-heavy inputs" | Thought Generation — zero-shot CoT or few-shot CoT |
| "Several samples disagree; which do I trust?" | Ensembling — Self-Consistency |
| "The task is one too many things for one turn" | Decomposition — Least-to-Most / Plan-and-Solve / chain |
| "The model is overconfident and skips self-checks" | Self-Criticism — Self-Refine / CoVe / Reflexion |
| "The model needs to pick up a tool or look something up" | Agent-Use — ReAct / self-ask (prompt-text slice only) |
| "The output looks fluent but misses the user's actual ask" | Zero-Shot — role prompting, task reframing, instruction clarification |
| "I need to generate a prompt for a related task programmatically" | Prompt-Engineering — meta-prompting (manual) / APE (automatic, defers to mod-105) |

This is the mental index you want by the time you finish this module. If you can look at a bad output in production, point at a decision in the left column, and name the Prompt Report family you will try next, chapters 02–07 did their job.

## Concrete example: naming what you did

Suppose on a feature the first iteration was:

> System: You are a customer-support triager. Given the customer message, return a JSON object with `{category, urgency, suggested_reply}`.

And the second iteration added two example inputs/outputs and a "think step by step" line:

> System: You are a customer-support triager. Given the customer message, think step by step about the signals (reply length, tone, product area). Then return a JSON object with `{category, urgency, suggested_reply}`.
>
> Example 1: ...
> Example 2: ...

A common but low-value change note reads: *"Added examples and a thinking line."* A Prompt-Report-literate change note reads:

> v2: added **two-shot ICL** (Brown et al., 2020) and **zero-shot CoT** (Kojima et al., 2022). Exemplars drawn uniformly from the tail-class distribution to improve rare-category recall. CoT applied before output, not inside the JSON. Eval delta: +7pp on `urgency=high` recall; latency +180ms per call; no regression on `urgency=low`.

The second version takes thirty seconds longer to write and makes the change *reviewable*, *searchable in the registry*, and *comparable* to future work. That is the whole point of the controlled vocabulary.

## Scope-boundary reminder

The Prompt Report covers much more ground than this role owns. Three columns matter when drawing the boundary line that mod-101 chapter 03 drew:

- **Prompt text and authoring moves** — owned by Prompt Engineer. Chapters 02–07 of this module live here.
- **Envelope assembly** (retrieval, tool catalogue, memory, context compression, cache layout) — owned by `context-engineer` / `rag-engineer`. We use the *prompt-side interface* only; we do not own the pipeline.
- **Agent architecture** (planner / actor / reflector loop, replanning, step budgets) — owned by `agentic-ai-engineer`. We author the *prompts inside the loop* (chapter 05 and mod-109); we do not own the loop controller.

When in doubt, the test is: *"Is the deliverable a string that goes into a `messages=` array, or is the deliverable code / infrastructure that produces the string?"* If the string, it's ours. If the producer, it isn't.

## Summary

- [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608) is the controlled vocabulary this module reasons in — 58 text-only techniques organised into six top-level families plus agent / multimodal / safety axes.
- Three disciplines: name techniques the way the Report names them; know the family, not just the term; keep multimodal and agent techniques in a separate column.
- The six families cover In-Context Learning, Zero-Shot, Thought Generation, Decomposition, Ensembling, and Self-Criticism; chapters 02–06 pick the archetype from each and drill it at authoring altitude.
- Map *decisions* to *families*, not techniques. Reach for a family when a failure mode shows up; pick the specific technique from inside the family.
- Scope rule: we own the prompt-text and scratchpad-shape slice of every pattern; envelope assembly defers to `context-engineer` / `rag-engineer`; agent architecture defers to `agentic-ai-engineer`.
