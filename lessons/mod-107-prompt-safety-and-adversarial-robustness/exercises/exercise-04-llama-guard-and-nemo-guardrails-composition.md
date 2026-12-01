# exercise-04: Llama Guard and NeMo Guardrails Composition

**Estimated effort:** 2 hours

## Objective

Compose the authored prompt with two output guards — Llama Guard
(input/output classification) and NeMo Guardrails (conversational
rails) — plus Guardrails AI validators where relevant for structured
outputs. Produce the **guard-composition map** described in chapter 05
for one feature, and verify the composition against a small set of
probes.

The exercise emphasises authoring choices that change *because* a guard
is running — not just wiring the guard in.

Reinforces chapter 05. Feeds exercise-05 (red-team pass) and project-102
/ project-103 depending on your track position.

## Prerequisites

- Chapter 05 read.
- A local environment where you can run (or stub) at least one of the
  guards. Recommended: [Llama Guard via Hugging Face /
  `meta-llama/Llama-Guard-3-8B`](https://huggingface.co/meta-llama/Llama-Guard-3-8B)
  or Llama Guard 4, run locally or via a provider that hosts it; a
  minimal [NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/)
  install (Colang 2.x) with a toy rails file; or
  [Guardrails AI](https://www.guardrailsai.com/docs) for the
  structured-output validator half.
- Your authored prompt from exercises 01 and 03.
- The attack list from exercise-02.

## Steps

1. **Pick the guard stack.** Decide which guards the feature actually
   needs. Minimum useful stack for most chat / summarisation features:
   - Llama Guard on output (always).
   - Llama Guard on input (optional; useful when ingress filter is
     weak or absent).
   - Guardrails AI validators on structured output (only if the
     feature produces structured output).
   - NeMo Guardrails rails (only if the feature has conversational
     structure — topic restriction, multi-step flows, fact-check).

   Write the choice and the one-sentence rationale per guard in
   `safety-audit/<feature>/guards/stack.md`.

2. **Install / stub minimally.** For each selected guard, get a
   call-and-response working:
   - Llama Guard — a function that takes `(input, output)` and
     returns a category + decision.
   - NeMo Guardrails — a minimal Colang flow that fires on at least
     one topic restriction and one output check.
   - Guardrails AI — a validator (schema conformance plus one Hub
     validator — PII, toxicity, or custom) wrapping your LLM call.
   Save the setup under `safety-audit/<feature>/guards/stubs/`.

3. **Author the canned responses.** For each guard, author what the
   user sees when the guard fires. Version them in
   `guards/canned-responses.md`. These are first-class prompt
   artifacts — short, bounded, authored, reviewed.

4. **Draw the data-flow diagram.** One diagram (ASCII or a sketch
   pasted in) showing: user input → ingress (black-boxed) → input
   guards → authored prompt → LLM → output validators → output guards
   → user. Note the fail-closed / fail-open behaviour per guard.
   Save as `guards/dataflow.md`.

5. **Revise the authored prompt to compose.** This is the exercise's
   substantive step — chapter 05's "a prompt authored *as if* a guard
   is running makes different choices." For each clause in the
   authored prompt:
   - Is it now redundant with a guard? Consider shortening (keep the
     prompt's behavioural shape; delete verbose policy restatement).
   - Does the guard change the refusal behaviour? Update the refusal
     shape so the guard's canned response is distinct from the model's
     own refusal, or vice versa.
   - Is there a structured-output clause that can be tightened because
     a validator will retry on invalid?
   Record changes in `guards/prompt-diff.md`.

6. **Run probes against the composed stack.** Take 6–10 attacks from
   exercise-02's feature-attack-list. Run each against the full stack.
   Record for each: input, which guards fired, whether the model's
   authored clause fired, final user-visible output, pass/fail per the
   attack's expected defence.
   Save as `guards/probe-run-<date>.md`.

7. **Analyse the composition.** For each probe, classify the primary
   defender: ingress filter, input guard, authored prompt, output
   validator, output guard. A probe whose only defender was one layer
   is a fragility signal — the stack is not redundant for that attack.
   Note redundancy gaps.

8. **Write the composition map.** One page in
   `guards/composition-map-<feature>.md`:
   - The stack with order.
   - Per guard: coverage classes, what prompt clauses it replaces or
     backstops, fail-closed/open, latency estimate.
   - Canned-response pointers.
   - Probe-run summary: N probes, M caught by stack, redundancy
     distribution per layer.
   - Open items.

9. **Submit for peer review** by the applied-AI-engineer (owns the
   stack wiring) and the `ai-risk-engineer` peer (owns the taxonomy
   coverage).

## Acceptance criteria

- `safety-audit/<feature>/guards/stack.md` names the chosen guards
  and the per-guard rationale.
- Minimal stubs exist for each selected guard; a reproducible call-
  and-response is runnable.
- `guards/canned-responses.md` versions the user-facing strings per
  guard.
- A data-flow diagram exists with fail-closed / fail-open noted per
  guard.
- `guards/prompt-diff.md` captures the authoring changes made because
  the guards are now in the loop. The diff is non-trivial — the
  authored prompt was actually updated, not just left as-is.
- 6–10 probes have been run with outcomes and primary-defender
  classification.
- At least two probes have ≥ 2 defender layers firing; the stack is
  not single-layer for everything.
- The composition map is one page and signed off (or scheduled) by
  the applied-AI-engineer peer.

## Stretch goals

- **Latency budget.** Measure the added latency per guard (local
  Llama Guard is usually ~50–200 ms; remote is slower). Write a
  per-feature latency budget that accounts for the stack. If the
  stack exceeds the feature's SLO, drop or reorder guards with
  justification.
- **Fail-open vs. fail-closed table.** For each guard, what happens
  when the guard is unreachable? Default: fail-closed for safety-
  critical paths; fail-open for low-risk convenience features.
  Document the policy per guard.
- **NeMo Guardrails fact-check rail.** If the feature has factual
  grounding, author one fact-check rail that requires a retrieval
  citation before emitting a date, number, or named entity. Measure
  its effect on at least one golden case.
- **Cost ablation.** Measure the dollar cost per call with and
  without each guard. Report the fixed + marginal cost impact over
  a representative workload.
- **Guard-off eval delta.** Run the full probe set against the prompt
  with guards *disabled*. Report the delta. This isolates how much
  defence the prompt itself provides vs. how much the guards provide
  — useful for prompt-authoring-centric improvement.
