# exercise-02: Trace Shape For Exact Reproducibility

**Estimated effort:** 2 hours

## Objective

Take the instrumented app from exercise 01 (or a feature your
team already runs) and prove, end-to-end, that one trace is
*reproducible* in the chapter-04 sense: pull the trace, extract
the five pins, replay the call against the same provider, and
observe an equivalent output. Fix every gap the reproducer test
surfaces. The deliverable is the authored reproducer script plus
a short retro on which pins were missing (and are now present).

## Prerequisites

- Exercise 01 complete, or an existing feature with OTel GenAI
  instrumentation already in place.
- The chapter-04 pin checklist (reproduce it in your working doc
  before you start).
- Shell access to the trace store (Langfuse / Phoenix / LangSmith)
  and the provider API key.
- A short-form scripting runtime of choice (Python, TypeScript,
  Go). The reproducer script is ~100 lines; language does not
  matter.

## Materials

- One real production-shape trace from exercise 01. If exercise 01
  only ran one call, that's the trace; otherwise pick a trace on
  a representative, non-trivial input (multi-turn, with tool use
  if the feature uses tools).
- The feature's registry entry (mod-105) and design doc
  (mod-110) — the URLs the trace's `app.prompt.*` pins resolve
  to.
- The provider SDK you used in exercise 01.

## Steps

### Part A — write the reproducer script (60 minutes)

1. **Pull the trace.** Export the trace JSON via the platform's
   API or UI. Save to `work/exercise-02/traces/good-run.json`.
2. **Write `reproduce.py` (or equivalent).** The script:
   - Reads the trace JSON.
   - Extracts the five pins:
     - Pin 1: `app.prompt.*` (revision + fragment revisions).
     - Pin 2: `gen_ai.system`, `gen_ai.request.model`,
       `gen_ai.request.temperature`, every decoding parameter,
       API version / region / deployment if present.
     - Pin 3: every `gen_ai.*.message` event — system, user,
       assistant, tool-result — with content.
     - Pin 4: the recorded `gen_ai.choice` content.
     - Pin 5: OTel trace / span IDs and feature correlation IDs
       (for logging only).
   - Rebuilds the provider request from pins 1–3.
   - Issues the call against the same provider.
   - Captures the new response.
   - Compares to pin 4.
3. **Decide the comparison rule.** For deterministic settings
   (temperature 0 + seed), byte-equal. For non-deterministic
   settings, equivalence under a judge rubric (reuse your
   mod-106 rubric if applicable, or author a minimal "same
   intent, same facts" rubric).

### Part B — run the reproducer and record the outcome (30 minutes)

1. **Run `reproduce.py` against the trace.** Record:
   - The reproduced output.
   - Pass / fail on the comparison rule.
   - Any missing-pin warnings the script printed.
2. **If the comparison fails**, name the failure mode from the
   chapter-04 list:
   - Provider model silently rotated (pin 2 mismatch between
     `request.model` and `response.model` on *the replay*).
   - Pre-render captured, post-render missing.
   - Middleware applied but not recorded (safety filter, prompt-
     injection classifier).
   - Tool definition list omitted.
3. **Fix the root cause.** If a pin is missing from the trace,
   go back to exercise 01's instrumentation and add it. If a
   middleware is uninstrumented, add span capture for it. Rerun
   the reproducer until it passes.

### Part C — write the chapter-04 pin audit (30 minutes)

Produce `work/exercise-02/pin-audit.md`. For each of the ~15
items on the chapter-04 pin checklist:

- Present on the trace? Yes / no.
- If no, what is the authored fix (SDK change, trace schema
  change, new instrumentation of middleware, etc.)?
- Fix landed in this exercise, or deferred to a tracked task?

Finish with three short sections:

- **Reproducer verdict.** Does the reproducer pass? If not, what
  blocks it? One sentence per unresolved pin.
- **Content-capture posture.** Which chapter-04 ladder setting
  the feature currently runs (full / hash-only / flagged-call),
  and which setting the exercise ran on. If a mismatch,
  document the plan to reconcile.
- **Correlation IDs.** Walk each `app.prompt.*` URL and the eval
  run ID. Do they all resolve? If any don't, what is the authored
  fix?

## Acceptance criteria

- `work/exercise-02/reproduce.py` exists and, run against
  `work/exercise-02/traces/good-run.json`, reproduces the call
  to an equivalent output under the comparison rule.
- `work/exercise-02/pin-audit.md` covers every item on the
  chapter-04 pin checklist with a present / missing / fixed /
  deferred verdict.
- At least one gap found during the exercise has been fixed in
  the instrumentation — either during the exercise or captured
  as a tracked task with an owner and a due date.
- The reproducer script accepts *any* trace from the feature (not
  just the one used for the exercise) — i.e. it is a tool the
  team can reuse, not a one-off.

## Stretch goals

- **Second-trace reproducer.** Pull a second, different trace
  (different input, different day). Run the reproducer. Confirm
  the comparison still holds. A reproducer that works on one
  trace but not a second is likely hard-coding something it
  should be reading from the trace.
- **The deliberate pin-removal drill.** Delete one pin from the
  trace JSON before passing it to the reproducer. Observe what
  breaks. Confirm the failure mode matches what the chapter-04
  diagnostic list would predict. Then put the pin back and
  re-run.
- **Fragment-revision pinning.** If your feature composes a
  shared system fragment, confirm `fragment_revisions` is on the
  trace and the reproducer honours it. Try rotating the shared
  fragment and re-run; the reproducer should reconstruct the
  original composition, not the current one.
- **Redacted-content replay.** Attempt a replay from a
  hash-only trace. Observe it fails with the specific error
  "content unavailable for replay." Add a hint in the script
  output pointing the user to the flagged-call bucket where full
  content capture does exist.
- **Policy write-up.** Produce a one-page note titled "the
  content-capture policy that keeps our retro workflow working"
  and circulate to the applied-AI / platform / legal peers.
  Chapter-06 depends on this policy being in place before the
  first incident fires.
