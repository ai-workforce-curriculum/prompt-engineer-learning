# exercise-04: Post-Incident Review — Prompt Slice Walkthrough

**Estimated effort:** 2 hours

## Objective

Run the chapter-06 prompt-slice retro end-to-end against one
incident (real or simulated) and produce all five artifacts: the
pinned bad trace, the prompt diff, the regression fixture, the
control-change proposal, and the sign-off map. The exercise
builds the muscle of authoring the retro *document*, not just
analysing the incident — the document is what peer roles sign
and what mod-106 consumes.

## Prerequisites

- Exercises 01–03 complete.
- A chosen incident. Three paths:
  - **Real.** Your feature has had an incident. Use it.
  - **Simulated.** Reuse the pair from exercise 03: the bad run
    becomes "the incident," and the full retro gets authored.
    This is the default path for most learners.
  - **Public.** Pick one of the public incidents from chapter 09
    (Air Canada chatbot, DPD chatbot, Chevrolet of Watsonville,
    NYC MyCity, or one from the Simon Willison corpus). Run the
    retro *as if* that incident had happened on your feature.
    This bleeds into exercise 05 — fine, but do exercise 05 on a
    *different* public incident.

## Materials

- The incident input — either the real trace, your synthetic
  bad run, or the public-incident scenario transposed onto your
  feature.
- The chapter-06 five-artifact checklist.
- The chapter-05 investigation document (exercise 03) or an
  equivalent diff for the incident.
- Your feature's mod-105 registry entry, mod-106 regression
  suite, and mod-110 design doc. The retro's output lands in all
  three.
- The Google SRE postmortem culture reference if you have not
  read it:
  [sre.google — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/).

## Steps

### Part A — artifact 1: pin the bad trace (15 minutes)

1. Capture the trace ID for the incident call. If simulated,
   that is the bad run from exercise 03; if real, pull from the
   on-call alert or user ticket; if public-incident, record
   "simulated — public incident [cite]; synthetic trace id
   `sim-<date>`."
2. Confirm reproducibility (`reproduce.py` from exercise 02). If
   the trace does not reproduce, resolve before continuing.
3. Attach the trace ID, the registry revision, and the design-doc
   URL to `work/exercise-04/retro.md` under the heading "Prompt
   evidence."

### Part B — artifact 2: deliver the prompt diff (15 minutes)

1. Walk the one-page investigation document from exercise 03
   (or produce a fresh one if the incident is different).
2. Record the one-sentence causal attribution in `retro.md` under
   "What changed."
3. Record the *non-causal* diff elements — the pins that differed
   but were ruled out, with a one-sentence why each.

### Part C — artifact 3: author the regression fixture (30 minutes)

1. Open `regressions/<feature>-v<N>.yaml` (or create it).
2. Author the fixture per the chapter-06 / mod-106 §6 four-field
   shape: `input`, `expected`, `pass_criterion`,
   `incident_metadata`.
3. **Verify the criterion against a correct output.** Hand-author
   or model-prompt a correct output; confirm the criterion
   passes. (This is the step teams skip, and the fixture becomes
   a trivially-failing predicate as a result.)
4. **Verify the criterion against the failing output.** Confirm
   the criterion fails the observed wrong output. Both
   verifications land as a short note in the fixture's commit
   message.
5. Commit the fixture and attach the commit SHA to `retro.md`
   under "Regression fixture."

### Part D — artifact 4: author the control-change proposal (30 minutes)

Pick one or more of the chapter-06 artifact-4 options and author
each verbatim:

- **Model pin:** write out the exact `gen_ai.request.model`
  change in the design doc §4; name the dated checkpoint, the
  sweep that cleared it, and the rollback date.
- **System-prompt addition:** write the exact sentences to add,
  where in the system prompt they go, and the mod-105 revision
  bump that will carry them.
- **Guard-rail rule:** write the rule (pattern, classifier,
  output validator) and the behaviour on trip (refuse /
  sanitize / escalate / log).
- **Canary guard:** write the regression-fixture criterion
  that will be evaluated live on a traffic sample, the sample
  rate, and the auto-halt behaviour.
- **Rollback trigger:** write the metric / judge score /
  thumbs-ratio threshold and the rollback target revision.

For each proposal, record the three fields: scope, signers,
blast radius. Attach to `retro.md` under "Control changes."

### Part E — artifact 5: author the sign-off map (20 minutes)

Produce the chapter-06 table:

| Deliverable | Owner | Signer | Due | Links out |

One row per deliverable above. Timing:

- 24h — fast-path: model pin, hot-fix guard, immediate rollback.
- 72h — fixture committed; retro artefacts complete.
- 1 week — control changes signed via mod-110; canary guard
  landed; runbook updated.
- 2–4 weeks — verification: next revision passes the suite with
  the new fixture before shipping.

Record each row in `retro.md`.

### Part F — write the one-paragraph blameless summary (10 minutes)

Chapter 06 pinned the blameless posture. Write a short paragraph
at the head of `retro.md` that:

- Names what happened in neutral language.
- Locates the finding at the gate / instrumentation / control
  layer, not at a person.
- Flags an explicit non-cause ("this was not a
  prompt-authoring error; the gate did not have a fixture for
  this failure mode").

## Acceptance criteria

- `work/exercise-04/retro.md` exists and contains all five
  artifacts.
- The regression fixture is committed to the eval suite under
  the failing prompt revision.
- The control-change proposal is authored verbatim (for every
  item picked), not described.
- The sign-off map names, by role, who signs what by when.
- The blameless summary names the gate / instrumentation /
  control finding.
- An entry has been added to the mod-110 design doc's change log
  §11 pointing at the retro and the fixture.

## Stretch goals

- **Real peer sign.** If any real peer is available (PM, eval
  engineer, risk engineer, applied-AI), have them sign the row
  they own. Even one real signature changes the retro from a
  rehearsal to a shipped artifact.
- **Follow-the-fixture.** On the next prompt revision for this
  feature, run the full suite including the new fixture, and
  confirm it is now part of the gate. Record the eval run ID in
  the retro as the "verification" step.
- **Promote a watchlist item.** If you have any Tier-2 items from
  exercise 05's ratchet pass (or from past work), use this
  exercise's workflow to promote one to a Tier-1 fixture.
  Include the promotion rationale.
- **Cross-feature blast-radius review.** If the control change
  implicates a shared system fragment, run the
  blast-radius analysis — every feature that composes the
  fragment is on the hook. Author a short note pointing those
  feature owners at the retro.
- **Rehearse under time pressure.** Set a 90-minute wall clock
  (chapter 06's retro cadence) and produce all five artifacts
  within it. The time constraint is a legitimate forcing
  function — a retro that can't close in 90 minutes probably
  needs a scope break, not more analysis.
