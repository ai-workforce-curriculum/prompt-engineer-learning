# Prompt Diff — A Pinned Good Run vs. a Pinned Bad Run

## Motivation

The most common prompt question production asks is:
*"Yesterday's answer was correct. Today's answer is wrong. What
changed?"*

If the trace shape from chapter 04 is honest, the question is
answerable without opinion. You pull the trace for a known-good
call, you pull the trace for a known-bad call, and you diff them
across the five pins. The diff names the independent variable.

The craft of this chapter is turning that two-sentence procedure
into a repeatable workflow. The failure mode this prevents is
"we changed four things that week; nobody can tell which caused
the regression." A disciplined diff separates the causal change
from the coincidental ones.

## Core concept: the diff is a set operation on the five pins

A "run" in this chapter means one captured production trace. A
run has five pins (chapter 04). A **run diff** is the set of
pins whose values differ between two runs. The diff is formal:

```
diff(good_run, bad_run) = { pin ∈ pins | good_run[pin] ≠ bad_run[pin] }
```

Every element of the diff is a candidate independent variable.
The investigation is not "what went wrong" (that is the retro);
it is "which subset of the diff is *causal* for the behaviour
change." The diff bounds the search space.

A high-quality diff has one or two elements. A diff with many
elements usually means the comparison is not controlled — the
good and bad runs were drawn from different features, different
tenants, or different windows — and the first move is to pick
better endpoints.

## Picking the endpoints

A "pinned good run" is a specific trace of a specific call whose
output was correct. A "pinned bad run" is a specific trace of a
specific call whose output was wrong. The picking is the
authoring work; the diff tool is downstream of it.

Practical sources:

- **A thumbs-up and a thumbs-down on the same prompt in the same
  day.** These are the most-controlled pair — same deployment,
  same version, different inputs. The diff narrows to pin 3 (the
  rendered input) and sometimes pin 4 (the output alone).
- **The eval baseline and the current regression.** Pull the
  trace from the eval run that gated the shipped revision
  (`app.prompt.eval_run_id`), and pull a current production
  trace for the same fixture input. If they differ, the eval
  baseline has drifted from production.
- **Pre-release and post-release.** Pull a trace from the
  previous prompt revision (v3.0.0) on a given input and a trace
  from the new revision (v3.1.0) on the same input. The diff
  isolates the authoring change.
- **Before and after a provider-side event.** A provider
  deprecates a model alias and rotates the underlying weights.
  Pull a trace from before the rotation and after on the same
  input; the diff will land on pin 2 (`response.model`).

An input-mismatched pair is almost always useless. If the good
and bad runs are on *different* user inputs, the diff will light
up pin 3 regardless of whether the input is the actual cause —
the signal to noise is too low. Resample until you can find a
pair with the same (or near-same) input.

## The diff procedure

Step by step, as a reusable ritual:

1. **Pin the pair.** Record the OTel trace IDs of the good and
   bad run at the top of the investigation document. The rest of
   the investigation refers to them by ID.
2. **Pull both traces.** From LangSmith / Langfuse / Phoenix,
   export the full span data for both. Include span events
   (message content) if captured; if content is hash-only, record
   that the diff is content-blind.
3. **Normalise.** Strip volatile fields — timestamps, latencies,
   request IDs, raw usage counts — that are expected to differ
   but are not causally relevant. Keep the five-pin structure.
4. **Diff by pin group:**
   - **Pin 1 (revision):** did the `app.prompt.revision` change?
     Did any `fragment_revisions` entry change?
   - **Pin 2 (provider / model / decoding):** did
     `gen_ai.system`, `gen_ai.request.model`,
     `gen_ai.response.model`, any decoding parameter, the API
     version, or the deployment alias change?
   - **Pin 3 (input):** compare the rendered message list.
     Section 05 shows the rendered-input diff tactics.
   - **Pin 4 (output):** compare the output. (This is the
     *dependent* variable, but the diff can surface finish-reason
     differences — `tool_calls` vs. `stop` — that classify the
     failure mode.)
   - **Pin 5 (correlation):** did the feature route to a
     different `app.prompt.design_doc_url` or
     `app.prompt.eval_run_id`? (Rare, but a tell for config
     drift.)
5. **Rank hypotheses.** Each element of the diff is a hypothesis
   for the behaviour change. Rank them by *plausibility* (model
   rotation is more plausible than a tenant-ID diff) and by
   *test cost* (can you re-run the call with just the one pin
   held constant?).
6. **Test one at a time.** Hold the suspected cause constant;
   re-run the bad input. If the behaviour reverts to the good
   output, you have the cause. If not, demote the hypothesis and
   try the next.
7. **Write down the answer.** The output is a single sentence
   that names the causal pin. Example: *"The bad run served
   `claude-sonnet-4-6-20260112` where the good run served
   `claude-sonnet-4-6-20251210`; provider-side alias rotation on
   `claude-sonnet-4-6` is the cause."*

The investigation document carries the pair of trace IDs, the
diff table, the hypothesis ranking, and the one-sentence
conclusion. It is a 1–2 page artifact. Longer than that means
the diff wasn't converging and the ritual is being used as
exploratory analysis — go back to step 1 and pick a better pair.

## Rendered-input diff tactics

Pin 3 is the hardest because the rendered message list is a
nested structure that a naive text diff reads poorly. Tactics
that work:

- **Section-by-section diff.** Diff the system prompt as one
  unit, each user turn as one unit, each tool result as one unit.
  The diff tool should report "the system prompt is identical,
  user turn 2 differs by 212 characters" rather than a line-level
  blob.
- **Token-level diff on short, controlled sections.** For the
  system prompt or an instruction block, token-level diff is
  informative.
- **Semantic diff on long, variable sections.** For a long tool
  result (a page of retrieved documents, a database row set),
  text diff is too noisy. Use a structural diff: are the same
  records present, in the same order, with the same fields?
- **Compaction-aware diff.** If the context-engineer peer's
  compaction layer is in the path, record the pre- and
  post-compaction content both. A compaction that dropped a
  critical sentence is a frequent cause and is otherwise
  invisible.

<!-- needs-research: confirm whether LangSmith, Langfuse, or
     Phoenix currently expose a built-in rendered-input section
     diff (as of module authoring, the tooling here lags the
     capability — be ready to roll a thin diff tool on exported
     trace JSON). -->

## The "non-change" problem

A diff with no elements — "nothing changed, but the behaviour is
different" — is a legitimate and common finding. Causes include:

- **Provider-side alias rotation.** The pinned name
  (`gpt-5-mini`, `claude-sonnet-4-6`) resolves to a new
  underlying checkpoint that the provider has not yet surfaced
  in the alias docs. Pin 2's `response.model` *should* catch this
  (chapter 04 mandates recording the served model, not just the
  requested one). If it does not, your trace shape is missing
  the pin and chapter 04's reproducer test will have been
  failing silently.
- **Temperature-driven variance.** For non-deterministic settings
  the same input can produce different outputs on different runs.
  The question becomes *statistical*, not diagnostic — run the
  eval fixture N times and look at the distribution. Mod-106's
  pairwise rubric is the right tool, not diff.
- **Upstream data drift.** Retrieval returns different documents
  because the corpus changed. The rendered input *does* change
  (pin 3 lights up), but if content capture is off for the
  retrieval layer the change is invisible. The fix is at the
  instrumentation layer — insist the retrieval layer emits its
  own spans with the same five-pin discipline.
- **Downstream post-processing.** The model output is correct,
  but the post-processor (JSON parse, schema validation,
  presentation rendering) changed. The diff on pin 4 looks
  identical but the user saw a different thing. Expand the
  trace scope to include the post-processor spans.

The "non-change" answer should always be answered with new
instrumentation, not with "we can't tell." Every non-change is a
pin gap.

## A worked example

Good run: `trace-01HV…` at 2026-11-14 09:20Z.
Bad run: `trace-01HV…` at 2026-11-15 09:21Z.

Diff:

| Pin | Good | Bad |
|---|---|---|
| `app.prompt.revision` | `v3.1.0` | `v3.1.0` |
| `gen_ai.request.model` | `claude-sonnet-4-6` | `claude-sonnet-4-6` |
| `gen_ai.response.model` | `claude-sonnet-4-6-20251210` | `claude-sonnet-4-6-20260112` |
| `temperature` | `0.2` | `0.2` |
| `max_tokens` | `1024` | `1024` |
| Rendered input | (identical) | (identical) |
| Rendered output | *handoff summary mentioning order B4421 correctly* | *handoff summary omitting order number entirely* |

Diff elements: `gen_ai.response.model`, output. The model served
rotated. The prompt did not change. The input did not change.
The decoding did not change.

One-sentence conclusion: *"Provider rotated the underlying
checkpoint on `claude-sonnet-4-6` between runs; the new
checkpoint has a regression on order-number extraction. Rollback
to `claude-sonnet-4-6-20251210` as a pinned alias is the
mitigation; fixture `handoff-reg-2026-11-15-01` added to the
regression suite under the new checkpoint."*

That one sentence drives chapter 06's post-incident review.

## Summary

- A prompt diff is a set operation on the five chapter-04 pins
  between a pinned good and a pinned bad run.
- Endpoint selection — picking controllable, input-matched runs
  — is the authoring work; the diff tool is downstream.
- The ritual: pin pair → pull traces → normalise → diff by pin
  group → rank hypotheses → test one at a time → write the
  one-sentence conclusion.
- Rendered-input diff is section-structured, not line-level.
- "No change but different behaviour" is always a pin gap. Fix
  the instrumentation, don't accept the answer.
- The artifact is a 1–2 page investigation document that feeds
  chapter 06's incident retro.
