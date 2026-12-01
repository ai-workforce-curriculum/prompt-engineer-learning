# exercise-03: Prompt Diff Workflow — Pinned Good Run vs. Pinned Bad Run

**Estimated effort:** 2 hours

## Objective

Run the chapter-05 diff ritual end-to-end against a pair of real
traces, converge on a one-sentence causal attribution, and write
the 1–2 page investigation document. The exercise builds the
muscle of using the diff as a *bounded* search — the output is
not open-ended analysis; it is a named pin.

## Prerequisites

- Exercises 01 and 02 complete, so the instrumentation emits the
  chapter-04 pins and traces are reproducible.
- Access to at least ten traces across time on the instrumented
  feature. The pair-selection step requires enough candidates to
  find a *controlled* pair.
- The chapter-05 workflow page open; you will walk its seven
  steps.

## Materials

- One pair of traces to diff. Sources, in order of preference:
  - A **real user-feedback pair**: a thumbs-up trace and a
    thumbs-down trace from the same day on the same prompt
    revision. Highest signal.
  - A **synthetic pair**: pick one trace, keep it as the good
    run, and construct a bad run by *ship-and-revert* — run the
    same input against a deliberately regressed prompt variant
    (drop a key instruction) so you have a matched pair.
  - A **before-and-after revision pair**: a trace on v3.0.0 and
    a trace on v3.1.0 on the same input, if your feature has a
    recent revision bump.
- The exercise 02 reproducer script (reused here to confirm each
  trace in the pair is still reproducible before the diff
  starts).
- A diff tool of choice. Chapter 05 calls out that platform-side
  rendered-input diff is immature; a short Python / jq script is
  typically where the diff lands.

## Steps

### Part A — pick and confirm the pair (20 minutes)

1. **Inventory candidates.** List candidate pairs from the
   instrumented feature. For each, note: same input? same
   revision? same day? known good / bad verdict?
2. **Pick the pair with the fewest uncontrolled variables.** If
   none are clean, construct the synthetic ship-and-revert pair
   as the fallback.
3. **Confirm each trace is reproducible** by running
   `reproduce.py` against each. If a trace does not reproduce,
   pick a different one — the diff on an un-reproducible trace
   is unfalsifiable.
4. **Pin the pair.** Write the two trace IDs at the top of the
   investigation document: `good: <trace-id-1>`, `bad: <trace-id-2>`.

### Part B — run the diff (60 minutes)

1. **Pull both traces.** Save as `work/exercise-03/good.json`
   and `work/exercise-03/bad.json`.
2. **Normalise.** Strip timestamps, latencies, request IDs, and
   raw usage counts. Save as `good.normalised.json` /
   `bad.normalised.json`.
3. **Diff by pin group.** Produce a table with one row per pin
   group (chapter 05 §"The diff procedure"). For each row,
   mark identical / differs and, if differs, name the specific
   attribute or event that diverged.
4. **Rendered-input diff.** Use the chapter-05 tactics —
   section-by-section diff, token-level on short sections,
   semantic diff on long sections. Note whether your
   compaction layer was pre- or post-captured.
5. **Rank hypotheses.** For each element of the diff, write a
   one-sentence hypothesis for why it might be the cause and a
   one-sentence test cost ("cheap — re-run with model held
   constant"). Rank by plausibility × 1/cost.

### Part C — test one at a time and conclude (30 minutes)

1. **Hold the top hypothesis constant** and re-issue the bad
   input. If the output becomes good, the hypothesis is the
   cause. If not, demote.
2. **Walk down the ranking** until one tests positive or the list
   is exhausted.
3. **Write the one-sentence conclusion.** Use the chapter-05
   template: *"The [good / bad] run served [X] where the [other]
   served [Y]; [stated cause]."*
4. **If the diff has no elements**, declare a non-change finding
   per chapter 05. Name the likely cause (provider rotation,
   temperature variance, upstream drift, downstream post-
   processing) and the authored instrumentation fix that would
   make the cause visible on future traces.

### Part D — write the investigation document (10 minutes)

Produce `work/exercise-03/investigation.md` with the structure:

- Trace pair (two IDs).
- Diff table (five rows, one per pin group).
- Hypothesis ranking (table).
- Tests run (bullets).
- One-sentence conclusion.
- Follow-up: fixture proposed (name the fixture ID), control
  change proposed (one of the chapter-06 artifact-4 options).

Keep it 1–2 pages. If it is longer, the diff was being used for
exploratory analysis; go back to pair selection and try a
different pair.

## Acceptance criteria

- `work/exercise-03/investigation.md` exists and follows the
  five-part structure above.
- The pair is named by trace ID; both traces are reproducible
  per exercise 02.
- The diff table names, by pin, which values differ.
- The hypothesis list is ranked; at least one hypothesis was
  tested by holding the pin constant and re-running.
- The one-sentence conclusion names the causal pin (or declares
  a non-change finding with the instrumentation fix).
- A follow-up fixture and a follow-up control change are
  proposed. (The *authoring* of these is exercise 04's scope;
  the *proposal* lands here.)

## Stretch goals

- **Second pair, same feature.** Repeat on a different pair from
  the same feature. The ritual gets faster the second time; the
  muscle you are building is "90 minutes to a conclusion," not
  one-time analytical depth.
- **Non-change drill.** Force a non-change finding: pick two
  traces you know are on the same revision with the same input
  and the same provider snapshot, where behaviour differed. Run
  the ritual; the output should be an instrumentation-gap finding
  (which pin was missing?) or a temperature-variance finding
  (run the fixture N times and look at the distribution).
- **Automate the diff.** Package the normalise + diff + ranking
  as a CLI (`prompt-diff good.json bad.json`). The CLI is useful
  as a team tool and, incidentally, it forces you to write down
  exactly what "diff" means in the five-pin vocabulary.
- **Diff on a thread.** If the feature is multi-turn, run the
  diff across every turn in the thread, not just the final call.
  The causal pin may be upstream of the final turn.
- **Cross-platform diff.** Run the same pair through two
  platforms' diff UIs (if more than one is wired up). Compare
  how each surfaces the diff. Note which pin groups each
  renders well and which require your own tooling.
