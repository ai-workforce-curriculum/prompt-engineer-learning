# exercise-05: Parallel Tool Use and Reflection Prompts

**Estimated effort:** 2 hours

## Objective

For one multi-turn tool-calling feature, author the **multi-turn
authoring pack** from chapter 06: a parallel-tool-use policy clause, a
reflection scaffold (with trigger policy and per-slot descriptions), and
a fan-out-error-recovery clause. Measure the authored scaffold against
the baseline (no scaffold) on a representative input set, pick the
variant that wins on the feature's success criteria, and commit the
pack.

By the end of the exercise, the feature has a written, measured
multi-turn authoring pack that pairs parallel fan-out behaviour with
an explicit reflection record, with a decision memo on whether to ship
the scaffold.

Reinforces chapter 06. Pairs with mod-106 chapter 03 (pairwise
side-by-side) and mod-109's agent authoring.

## Prerequisites

- Chapter 06 read.
- Exercise-03 completed (tool-use authoring bundle) — this exercise
  layers on top.
- A feature whose typical turn involves more than one tool call. If
  your exercise-03 feature is single-call, either pick a different
  feature or extend the exercise-03 feature with a second read tool
  that gives the fan-out surface a reason to exist.
- Provider access (OpenAI or Anthropic) with parallel-tool-use
  support on the target model. Both current flagship models support
  it; confirm against the provider's docs.
- A short golden set of 10–20 representative inputs for the feature
  (sampled from mod-106 chapter 02's golden set is ideal).

## Steps

1. **Baseline.** Run the current authored prompt (from exercise-03)
   on the 10–20 inputs. For each input, record:
   - Number of tool calls per turn.
   - Which calls (if any) ran in parallel.
   - The model's final response.
   - Any observed failure modes (silent-drop on partial error,
     plan divergence, over-sequential when fan-out was possible).
   Save as `artifacts/<feature>/multi-turn-baseline.md`.

2. **Author the parallel-tool-use clause.** Follow chapter 06's
   shape: when to issue in parallel, when to stay sequential (writes
   never parallel; dependencies must be sequential), and the
   partial-coverage recovery clause. Add to the system prompt.

3. **Author the reflection scaffold.** Pick the trigger policy for
   this feature:
   - Before every write (safest for high-stakes features).
   - End-of-turn only (useful for resumability; low overhead).
   - Between every tool call (debugging / high-stakes; expensive).
   - On error only (minimal; useful on latency-sensitive features).
   Author the scaffold as either a Pydantic model (Structured
   Outputs) with three fields — `just_did`, `know_now`, `will_do` —
   or as an XML envelope (on Anthropic). Per-field descriptions
   spell out the content expectations (terse, factual, one-sentence).
   Declare whether the scaffold is shown to the user or stripped by
   the envelope. Add to the system prompt.

4. **Author the fan-out error-recovery clause.** Specialise the
   chapter-04 error-recovery clause for the parallel case: partial
   coverage must be declared to the user; no silent drops; no
   silent retry at the model layer. Add to the system prompt.

5. **Run the authored variant.** Re-run the 10–20 inputs against
   the authored system prompt. Capture the same measurements as the
   baseline plus:
   - Reflection-slot-fill rate (how often each slot has content
     matching the per-slot discipline).
   - Average reflection length per slot.
   - Whether the reflection content accurately described the action
     (hand-review a sample of 10).
   Save as `artifacts/<feature>/multi-turn-authored.md`.

6. **Compare with mod-106 chapter 03's pairwise side-by-side.**
   For each of the 10–20 inputs, present baseline and authored
   outputs side by side to a reviewer (yourself or ideally another
   engineer). Judge against the feature's product success criteria
   (not against "has the scaffold"). Count wins / ties / losses.
   Save as `artifacts/<feature>/multi-turn-side-by-side.md`.

7. **Measure the latency and token cost.** For each variant, record
   median and p95 end-to-end latency and total tokens per turn.
   Compare. Scaffolds add tokens; parallel fan-out saves wall-clock
   when it works. Report the net.

8. **Author the decision memo.** One page in
   `artifacts/<feature>/multi-turn-decision.md`:
   - Baseline vs. authored measurements (quality, latency, tokens).
   - Trigger-policy choice and rationale.
   - The decision: ship the scaffold, drop it, or ship a reduced
     version (e.g., end-of-turn-only instead of every-call).
   - Known failure modes still present post-authoring.

9. **Commit the pack.** Final artifact set:
   - System prompt with parallel clause + reflection scaffold +
     fan-out error-recovery (updated artifact).
   - Pydantic model or XML envelope for the reflection.
   - Fixture set in mod-106 regression format covering: correct
     parallel fan-out, correct sequential-on-writes, correct partial-
     coverage reporting, reflection-slot content shape.
   - Decision memo.

## Acceptance criteria

- The authored system prompt contains the parallel-tool-use clause,
  the reflection scaffold declaration (schema + trigger policy +
  read-visibility), and the fan-out error-recovery clause.
- The reflection schema has three slots (`just_did`, `know_now`,
  `will_do`) with per-slot descriptions that enforce terse, factual
  content.
- The 10–20 input set has been run on both variants; the
  measurements are captured.
- The pairwise side-by-side has been scored; wins / ties / losses
  are recorded.
- The decision memo recommends ship / drop / reduce with evidence
  pointing to specific measurements.
- The regression fixture set covers at least: parallel fan-out
  works, writes are sequential, partial coverage is declared, and
  reflection slots meet the per-slot discipline.
- The reflection-is-not-shown-to-user clause (if applicable) is
  present and the envelope honours it; verified on at least 3 of
  the sample inputs.

## Stretch goals

- **Reasoning-model pairing.** Run the same experiment against a
  reasoning-class model (OpenAI o-series or GPT-5-class; Claude
  with extended thinking). Chapter 06 flags that scaffolded
  reflection can be redundant or counter-productive on reasoning
  models; empirically confirm or refute for your feature.
- **Reflection summarisation at end-of-turn.** If the feature can
  run several turns, author a post-turn reflection that compresses
  earlier per-call reflections into a one-paragraph audit summary
  stored with the conversation. Useful input to mod-111 (observability).
- **Trigger-policy sweep.** Run four trigger-policy variants
  (every-call, writes-only, errors-only, end-of-turn) on a subset of
  inputs; report the quality / cost trade-off. Pick the Pareto-
  optimal variant.
- **Fan-out cap stress test.** Have the `context-engineer` peer
  impose a concurrency cap at the envelope. Confirm the authored
  prompt still behaves well when the model wanted N calls and only
  min(N, cap) ran — the partial-coverage clause fires on
  envelope-side pruning too.
- **Compose with exercise-04's MCP catalogue.** If the feature
  consumes an MCP catalogue, verify that the parallel-tool-use
  clause and the reflection scaffold still behave correctly when
  the catalogue is dynamic. Namespace drift + fan-out is a
  specifically hostile intersection.
- **Portfolio artifact.** If this is the feature that will anchor
  the `project-103-prompt-engineering-package-for-one-production-
  feature` project, treat this exercise's decision memo as the
  draft of the project's multi-turn section.
