# One Spec or Several: the Decomposition Decision

## Motivation

A task statement looks like one task. The underlying work often is not. Chapter 03's decomposition-reframing move already surfaced the question: *is this one task or several?* This chapter is where the spec answers it, and where the author defends the answer against the three real costs of decomposition — **latency**, **cost**, and **observability**.

mod-102 chapter 04 drilled the pattern vocabulary for decomposition (Least-to-Most, Decomposed Prompting, Plan-and-Solve, prompt chaining). This chapter does not re-introduce those patterns. It asks a narrower, spec-altitude question: **when does a feature need one spec, and when does it need several — one per sub-goal — chained together by application code?**

The decision matters because *the spec is the unit of review, versioning, evaluation, and ownership.* A single spec covering multiple sub-goals quietly defers decomposition to the prompt text, which makes it invisible to reviewers and to the registry. A split into several specs makes the decomposition a first-class artifact that mod-105 can version and mod-106 can evaluate step-by-step.

## The five signals a task needs decomposition

Look for these five signals in the draft spec. Each is a reason to consider splitting the spec into multiple sub-specs.

1. **The task statement has more than one verb linked by "and."** "Summarise the contract **and** flag risky clauses **and** suggest redlines." Each "and" is a candidate split point.
2. **Different sub-tasks have different success criteria.** Summary quality is scored on a readability rubric; risk flagging is scored on precision/recall; redline suggestions are scored on style-match. Three criteria structures ≈ three sub-specs.
3. **Different sub-tasks reward different patterns (mod-102).** The extraction sub-task is zero-shot; the reasoning sub-task benefits from CoT or Plan-and-Solve; the style sub-task benefits from few-shot. Different patterns per sub-task is a sign the sub-tasks want their own prompts.
4. **Different sub-tasks have different reliability or cost targets.** The classification sub-task needs 99% accuracy on a cheap small model; the generation sub-task needs 85% quality on a bigger model. Different providers / models per sub-task = split.
5. **Different sub-tasks are reused across features.** The same "extract entities from a document" sub-task shows up in three features. Factor it out; version it once; evaluate it once.

If none of these signals is strong, the task is a single-spec task. If two or more are strong, the task is probably a decomposed-spec task. If one is strong, it's a judgment call — document the call in the spec.

## The three real costs of decomposition

Chapter 04 of mod-102 established that the per-subtask failure rate *compounds*; chapter 07 of mod-102 established that chaining is often the right reach for shared sub-operations. But the chain is not free. Three costs have to be defended explicitly in the spec.

### Latency

Each additional prompt in a chain adds a provider round-trip. For a 2s user-facing latency budget, each call is typically 300ms-1s of latency (including network, model generation, parsing, retries). Three sequential prompts max out most inline-feature budgets. For near-real-time UIs (auto-complete, in-line reply drafting, chat turns), decomposition is often off the table — collapse to one prompt.

For asynchronous or review-shaped features (document reviews, batch analysis, overnight jobs), the latency budget is forgiving and the decomposition decision tilts the other way.

**Defensible in the spec:** "Latency budget = 2s p50; the chain of 4 prompts has measured latency of 1.8s p50; staying inside the budget. If a variant reduces to 1 prompt, latency falls to 500ms p50 but misses the eval target on <named class>. Accept the latency cost."

**Indefensible:** "We chained it because chaining is cleaner."

### Cost

Each additional prompt is additional input/output tokens. For long-context prompts (large retrieval envelopes, big few-shot blocks), the input cost often dominates. A naive chain duplicates the input across every step — the extractor sees the full document, the classifier sees the full document, the risk scorer sees the full document — and the cost is 3-4x a single prompt.

The cost is manageable via (a) **prompt caching** (Anthropic, OpenAI, Google all support it at the provider level — a repeated static prefix is cached), (b) **pruning** (passing only the extracted subset downstream), and (c) **model heterogeneity** (cheap model for extraction, expensive model only for generation). The spec should name the cost tactic.

**Defensible:** "Each step passes forward only the extracted subset (≤ 2KB), not the raw document (≤ 50KB). Chain cost per request = step1 (50KB input + 2KB output) + step2 (2KB input + 1KB output) + step3 (3KB input + 1KB output) ≈ 1.1x single-prompt cost."

**Indefensible:** "Cost will probably be fine."

### Observability

The observability argument *cuts both ways*. A chain is more observable than a single prompt *if* the trace infrastructure exists to see each step; a chain is less observable than a single prompt *if* every failure manifests as "something in the chain broke."

mod-111 drills the trace shape; here the spec's obligation is to name:

- The per-step trace span names (one per sub-prompt).
- The input / output shapes at each step.
- The policy when a step fails (halt, retry, degrade, return a partial answer).

If the Prompt Engineer or the engineering peer cannot stand up per-step traces, the observability benefit of the chain is theoretical, and single-prompt may be the better choice.

**Defensible:** "Four trace spans: `extract`, `classify`, `score`, `draft`. Each span records input tokens, output tokens, latency, prompt version. On step failure, halt and surface `<reason>`; no automatic retry (manual escalation required)."

**Indefensible:** "The chain is more debuggable."

## The single-vs-multi-spec rubric

Compressed to a one-page decision:

| Factor | Single spec (one prompt) | Multiple specs (chain) |
|---|---|---|
| Task statement "and" count | 0-1 | 2+ |
| Success criteria shape | One rubric | Multiple rubrics |
| Latency budget | Tight (<2s inline) | Forgiving (>5s or async) |
| Sub-task reuse across features | Low | High |
| Sub-task cost / model heterogeneity | Uniform | Heterogeneous |
| Observability requirement | Coarse (output-level) | Fine (per-step) |
| Partial-failure policy | Either succeed or refuse | Can tolerate per-step degradation |
| Team ownership | Single owner per prompt | Multiple reviewable sub-prompts |
| Peer-review cadence | One review | Independently-versioned specs |

Not every row has to tilt the same way. The author weighs them and records the reasoning in the spec.

## How a decomposed spec is organised

When the decision is "multiple specs," the artifact is a **spec stack**, not one longer spec. The stack has:

- **A master spec** — the top-level task statement, user-intent frame, system-level input shape, system-level output shape, chain diagram, and chain-level success criteria. This is the artifact product peers read.
- **A sub-spec per prompt** — complete seven-section spec for each sub-prompt. Each sub-spec has its own input-variability map (the step's inputs), its own expected outputs (the step's outputs — usually a JSON object consumed by the next step), its own failure-mode inventory, its own success criteria.
- **A chain-interface document** — the exact schema passed between each adjacent pair of steps, versioned alongside the schemas in mod-108.
- **A failure-propagation policy** — what happens when step N fails: halt vs. retry vs. degrade.
- **A per-step-model table** — which model serves which step (cheap small model for step 1, expensive reasoning model for step 3, etc.), and the rationale.

Each sub-spec is a *mod-105 unit of versioning*. A step-1 extractor can be re-authored and re-released independently of the step-4 draft writer; the chain's master spec names the versions it composes.

## When a chain is actually an agent (and defers out)

mod-102 chapter 04 drew the line between a deterministic chain (application code picks the next step) and an agent (model-driven control flow decides the next step). The spec must name which it is:

- **Deterministic chain.** The author of this spec owns the chain structure and the prompt texts. The *runner* — application code that calls each prompt in order, handles retries, formats inputs — is co-owned with `applied-ai-engineer`.
- **Agent with model-driven branching.** The author of each prompt in the stack is this role; the *architecture* of the agent loop (planner / actor / reflector / replanner, step budgets, tool selection logic) is owned by `agentic-ai-engineer` and detailed in mod-109.

Confusing the two in a spec is the fastest way to a scope fight. "We'll chain these three prompts" is a prompt-engineer deliverable. "The agent will decide which of these three prompts to run next based on the situation" is an agentic-ai-engineer deliverable where the Prompt Engineer contributes the prompt texts.

## A worked example: the contract-review feature revisited

mod-102 chapter 04's contract-review example framed the one-turn-vs-chain decision; this chapter drafts the spec stack when the chain wins.

**Master spec (compressed):**

```
Task statement
Produce a reviewer-ready note on one sales contract: executive summary,
non-standard clauses with rationale, risk level with justification, and
suggested redlines in house style. Target audience: legal reviewer at
the company. Feature is asynchronous (review requested at ingest, note
delivered within 10 minutes).

User-intent frame
The reviewer is hiring the feature to "cut my first-read time in half
so I can focus my attention on the clauses that actually need it."
The reviewer wants the note to be wrong *conservatively* — over-flag
risky clauses, under-flag safe ones.

Chain diagram
  [contract] → extract → filter → score → write → aggregate → [note]

Chain-level success criteria
- E2E note on 50 historical contracts, approved by 2 legal reviewers:
  acceptability >= 0.8 on a shared rubric.
- Over-flag rate on non-standard-clause detection: <= 15%.
- Under-flag rate: <= 2% (the business-critical direction).
- End-to-end latency p50 <= 6 min; p99 <= 10 min.
- End-to-end cost per contract <= $0.80.

Per-step-model table
  extract   → fast small model (cheap; high-volume)
  filter    → fast small model
  score     → reasoning-oriented model (justification quality matters)
  write     → mid-tier model (style fidelity matters)
  aggregate → fast small model

Failure-propagation policy
On any step error, halt the chain and surface a reviewer-friendly
"we couldn't process this contract; here's why" note. No silent
degradation. Humans finish from scratch.
```

**Sub-spec for the `score` step (compressed):**

```
Task statement
Given a list of non-standard clauses extracted from a contract, assign
each clause a risk level (low | medium | high) with a one-paragraph
justification. In scope: commercial sales contracts in English, US
counterparty. Out of scope: multi-jurisdictional contracts (escalate),
contracts with named-adversary clauses (escalate).

User-intent frame
The downstream `write` step uses the risk levels to decide which
clauses get redlines. A wrong risk level propagates to a wrong
redline. The user-visible effect is reviewer trust in the note.

Input-variability map
Input: list of 1-30 extracted clauses with text, type, position in
contract, and a reference to the source paragraph. From the upstream
`filter` step.
Variability axes: clause type (indemnity, liability, IP, confidentiality,
termination, warranty, data-processing); length (single sentence to
multi-paragraph); boilerplate vs. negotiated markers.
Rare-but-real: clauses that reference other clauses by number; clauses
with nested conditionals; clauses that are deliberately vague.

Expected outputs
A list of { clause_id, risk: low|medium|high, justification: <= 400 chars,
key_factors: [str] }. One output row per input clause.

Structured-output schema
See schemas/score_v1.json.

Failure-mode inventory
F1 Model assigns "high" to boilerplate clauses that don't merit it.
F2 Model assigns "low" to clauses with a hidden dependency on
   another clause.
F3 Model's justification is generic (would apply to any clause).
F4 Model skips input clauses.
F5 Model halluciniates clause content not in the input.
(... each with a handling policy ...)

Success criteria
- On a 200-clause golden set: risk level within one step of the
  legal reviewer's call on >= 90% of clauses.
- Zero skipped clauses on the golden.
- Justification novelty rate (compared to a canned-text baseline):
  >= 0.7 on cosine similarity.
- Latency p95 per call <= 15s (chain budget 10 min end-to-end).
```

Each sub-spec is reviewable, versionable, and evaluable on its own. The master spec is the contract product signs; the sub-specs are the contracts engineering and eval consume.

## Defending the decomposition in the spec

The master spec must contain an explicit paragraph justifying the choice to decompose. The paragraph answers four questions:

1. **Why not one prompt?** Which of the five signals triggered the split. Include the specific failure the single-prompt version produced in a pilot (if any).
2. **Why this many steps?** Why five and not three or ten. Each merged step is a potential future split; each split step is a potential future merge. Name the reasoning.
3. **Which costs are being accepted and at what measured level?** Latency per step, cost per step, total.
4. **What is the fallback?** If decomposition turns out not to pay back the complexity tax (an observed signal in production — e.g., per-step traces show the failure is actually in one step, not distributed), the spec names the path back to a merged version.

The fourth question is the one most authors skip. It prevents the chain from becoming permanent by accident.

## Common mistakes

- **Decomposing because the task statement is long.** Length is not a signal. Count verbs and count criteria, not words.
- **Collapsing a decomposition that the task actually needs.** For latency-tight features on genuinely multi-step tasks, the right answer is often "we can't ship this feature in this product surface," not "let's cram it into one prompt." Push back on the latency budget before cramming.
- **Writing a chain's master spec without sub-specs.** The master spec without sub-specs is a diagram; sub-specs are the artifacts that get reviewed and evaluated.
- **Merging two sub-specs because they feel small.** If each has its own success criteria and reliability target, keep them separate. Merging merges the eval.
- **Not naming the per-step model.** Model heterogeneity is one of the strongest reasons to decompose; if the spec says "we'll figure out which model later," the benefit is theoretical.
- **Letting the chain become an agent by accident.** If application code starts picking "which prompt to run next" based on the previous step's output in a non-trivial way, you may have crossed the deterministic-chain / agent line. mod-109 and `agentic-ai-engineer` is the handoff.
- **No fallback-to-merged path.** The chain can't be rolled back if there's no story for what "rolled back" means.

## Scope-boundary reminder

- **Decomposition into sub-specs** is the Prompt Engineer's call, co-signed by engineering (chain runner feasibility) and eval (per-step eval surface).
- **Chain runner / orchestration code** (deterministic) defers to `applied-ai-engineer`; the spec names the runner's contract (inputs, outputs, failure policy).
- **Agent architecture** (model-driven branching) defers to `agentic-ai-engineer` and mod-109; the Prompt Engineer owns the per-step prompt texts and the agent system prompt.
- **Per-step observability traces** defer to `applied-ai-engineer` + mod-111; the spec names what the traces must contain.

## Summary

- The decomposition decision is the question of *one spec vs. a stack of sub-specs*, not the question of pattern choice (mod-102 chapter 04 is where the patterns live).
- Five signals push toward decomposition: multi-verb tasks, multi-rubric success criteria, mixed pattern fit, mixed reliability/cost targets, cross-feature reuse.
- Three costs must be defended in the spec: latency (per-step round-trips), cost (per-step token + model spend), observability (per-step trace surface area).
- A decomposed spec is a stack: master spec, sub-spec per prompt, chain-interface schemas, failure-propagation policy, per-step-model table.
- The master spec must justify the decomposition — why not one prompt, why this many steps, which costs are accepted, what the fallback-to-merged path is.
- Agent-shaped features (model-driven branching) are not a chain; they defer to `agentic-ai-engineer` and mod-109.
