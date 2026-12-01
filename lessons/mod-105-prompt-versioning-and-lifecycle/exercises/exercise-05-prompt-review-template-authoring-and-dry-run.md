# exercise-05: Prompt Review Template Authoring and Dry Run

**Estimated effort:** 2 hours

## Objective

Author the reusable prompt-change review template for your team (or your solo practice), and run it as a *dry run* against the `1.1.0` change from exercises 03 and 04. The outcome is a template you will carry into every subsequent exercise and real prompt change in the rest of the track, and one worked, review-ready example you can show.

Reinforces chapter 06 ("The Prompt-Change Review Template").

## Prerequisites

- Finished chapter 06.
- The delta report from exercise-03.
- The canary plan from exercise-04.
- Your registry and prompt versions from exercises 01–04.

## Steps

1. **Author the reusable template.** Save a blank, team-usable version of the review template at `templates/prompt-change-review.md`, matching the six-section structure of chapter 06:
   - Header (Prompt ID, Proposed version, Parent version, Author, Owner, Reviewer(s), Submitted, Approved).
   - Section 1: Context (three prose prompts for what / why / out of scope).
   - Section 2: Eval Delta (fields for the registry/CI link + the summary paragraph).
   - Section 3: Risk (enumerated failure modes with id / description / mitigation).
   - Section 4: Rollout Plan (slice, ramp, baselines, signals, automatic triggers, human triggers, rollback command, rehearsal timestamp, runbook, on-call owner).
   - Section 5: Dependencies (provider, model ID, decoding config, tool definitions).
   - Section 6: Observability (where the version is logged, where errors aggregate, dashboard URL).
   Each section should have a short "*What this section is for*" comment at the top that a first-time author can read. Those comments are deleted when the template is filled in for a real change.

2. **Author the dry-run.** Save a filled-in instance of the template at `rollouts/support-handoff-1.0.0-to-1.1.0-review.md`, using the real artifacts from exercises 03 and 04:
   - Context (from exercise-02 or your own change note on 1.1.0).
   - Eval Delta (link your `evals/delta-reports/1.0.0-to-1.1.0.yaml`; write the one-paragraph summary).
   - Risk (enumerate the new failure modes from exercise-03 step 7).
   - Rollout Plan (verbatim from exercise-04 step 1).
   - Dependencies (the exact pins from your registry record).
   - Observability (where the version is logged in the demo program from exercise-01; the trace location in your registry).

3. **Self-review against the common failure modes** from chapter 06. For each failure mode, score your dry-run yes / no / partial:
   - Is Context one sentence, or prose that explains the change?
   - Is Risk empty, or does it name specific new failure modes with mitigations?
   - Is Rollout Plan a bullet, or does it fill in every field?
   - Were Dependency pins actually verified on the proposed version?
   - Is the owner a human, or a team?
   - Are author and reviewer distinct people, or the same?
   Save the self-review in `notes/mod-105/05-self-review.md`.

4. **Peer review (if possible).** Share the filled template with a teammate (or a community partner, or a colleague from a different role). Ask for their 10-minute reaction. Capture their specific pushbacks. If no teammate is available, substitute an AI model acting as reviewer and prompt it with the chapter 06 common-failure-mode list; treat its feedback as a starting point, not the review itself.

5. **Author a hotfix variant and a rollback variant** of the template as additional instances:
   - `rollouts/support-handoff-1.1.0-hotfix-example.md` — a hypothetical hotfix on top of `1.1.0` with the compressed canary window from chapter 06's variants section.
   - `rollouts/support-handoff-1.1.0-rollback.md` — the rollback document if `1.1.0` had failed canary. Chapter 06 says a rollback gets a template too; this is that template filled in.

6. **Commit everything** to the Git repo alongside the sandbox. The templates and filled examples are the shipping deliverable of this module.

## Acceptance criteria

- `templates/prompt-change-review.md` has all six sections, each with a *What this section is for* comment at the top.
- `rollouts/support-handoff-1.0.0-to-1.1.0-review.md` has every section filled in with real content from exercises 03 and 04 — no `TBD`s, no "same as production", no bullet-point rollout plans.
- The Risk section enumerates at least one new failure mode, each with an id, a description, and a mitigation.
- The Rollout Plan section is verbatim the YAML from exercise-04, embedded in the Markdown as a code block or rendered equivalent.
- `notes/mod-105/05-self-review.md` scores the dry-run against all six common failure modes.
- Hotfix and rollback variants exist with the compressed-canary and rollback-specific adjustments described in chapter 06.

## Stretch goals

- Submit the filled template to a teammate as a *real* PR, not just a review-the-doc exercise. Let the back-and-forth of a real PR surface sections you did not think were ambiguous but are.
- Build a small lint script (`scripts/lint-review-template.py`) that checks a filled review template for the common failure modes — empty sections, one-sentence Context, team-shaped owner field, missing dependency pins — and reports pass/fail. Wire it into the CI config from exercise-03's stretch goal.
- For one of the nine registries from chapter 02, check whether the platform models the review template as a first-class field or as free-form metadata. Document the capability gap in `notes/mod-105/05-platform-support.md` — this feeds back into the chapter 02 decision frame on the next prompt-registry review.
