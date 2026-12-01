# exercise-05: Regression Fixture Authored From One Incident

**Estimated effort:** 2 hours

## Objective

Walk the chapter-06 six-step loop end-to-end on a real or simulated incident: pull the trace, reproduce the failure, author the pass criterion, verify against a correct output, commit the fixture under the failing prompt version, and attach it to the retro. By the end you have one canonical regression fixture, plus a documented process you can repeat on the next incident.

Reinforces chapter 06 ("The Regression-Fixture Ratchet"). Previews mod-111's incident-response work.

## Prerequisites

- Finished chapter 06.
- The sweep harness from exercise-03 running (or an alternative harness from exercise-04).
- An incident to work with. Any of:
  1. A **real production incident** from your own feature (ideal).
  2. A **simulated incident** you author deliberately: hand-craft an input that your current prompt *does* get wrong, verify it empirically, then treat it as if it had come from production.
  3. A **community-reported failure** — e.g., a published prompt-injection write-up, a jailbreak reported on [Simon Willison's prompt-injection corpus](https://simonwillison.net/tags/prompt-injection/), a failure mode your feature's domain is known to exhibit.

## Steps

1. **Capture the trace.** Document (in `incidents/<date>-<slug>.md`):
   - The input the model saw, byte-for-byte (PII-redacted).
   - The output the model produced.
   - The model, the prompt version, the decoding config at the time.
   - How the failure was detected (production monitor, user report, pre-production catch, hand-crafted for this exercise).
   - Business impact in one or two sentences.

2. **Reproduce the failure** in your sweep harness. Add a *temporary* test case at the current production prompt version with no pass criterion and confirm the model produces the same wrong output class. If it does not reproduce, investigate before proceeding: provider update, retrieval drift, incomplete input capture. Chapter 06 step 2.

3. **Author the pass criterion.** Choose the strictest form chapter 02 allows:
   - A strict assertion that fails on the observed wrong output and passes on the correct output.
   - A rubric that names the specific failure mode (hallucinated field, wrong refusal, ignored constraint) and judges against it.
   Usually both — a cheap assertion that catches the exact failure plus a rubric that catches paraphrases.

4. **Verify the criterion against a correct output.** This is chapter 06 step 4, the step most commonly skipped. Hand-author a correct output (or generate one with a stronger prompt / model) and confirm the criterion passes. A criterion that only fails the known bad output is a *fail-catch*, not a *pass criterion* — it will erode as the prompt evolves.

5. **Commit the fixture** at `evals/<feature>/regressions/v1.yaml` using the chapter-06 four-field template:
   ```yaml
   - id: <feature>-reg-<date>-<seq>
     provenance:
       incident_id: <INC-id>
       incident_retro: ../../incidents/<date>-<slug>.md
       failing_prompt_version: <feature>@<ver>
       production_model: <model-id>
       detected_at: <ISO-8601>
       detected_by: <source>
     vars: { ... }
     expected_behaviour: <one paragraph>
     assert:
       - type: ...
   ```

6. **Write the incident retro** at `incidents/<date>-<slug>.md`. The retro's shape is mod-111's territory; for this exercise a short retro is fine. It must include: timeline, contributing factors, remediation, link to the new fixture.

7. **Run the sweep with the new fixture.** Confirm:
   - Under the failing prompt version, the fixture fails. (It must — it is the reproducer.)
   - Under a proposed fixed prompt version (even a scratch one), the fixture passes. If you cannot author a fix yet, leave the fixture in the failing state and note the open prompt-fix work in the retro.

8. **Write one or two sibling fixtures** — minimal variations on the original that probe nearby failure modes. Example: the original failure referenced the wrong order number; a sibling fixture tests a thread where *two* order numbers are correct and the model must pick the one the customer is actively complaining about. Chapter 06 argues that a class of failure usually produces plural fixtures.

9. **Red-pen your own fixture.** Would a reviewer six months from now be able to understand *why* this fixture exists from the file alone? If not, enrich the provenance and `expected_behaviour` fields.

10. **Update the eval sweep's regression-set pass rate column.** Confirm it feeds the CI gate from exercise-03 (and exercise-04 if you ported). A prompt change that fails this fixture is now blocked by the required-status-check, with no further bureaucracy.

## Acceptance criteria

- A regression fixture is committed at `evals/<feature>/regressions/v1.yaml` using the chapter-06 four-field template.
- `provenance` fields are complete (incident_id, retro pointer, failing prompt version, model, detected_at, detected_by).
- The fixture includes both a strict assertion *and* an LLM-rubric clause (or a justification in the retro for why one form was sufficient).
- The criterion has been verified against a correct output — step 4 is not skipped.
- An incident retro exists at `incidents/<date>-<slug>.md` and links to the fixture.
- The fixture fails under the known-bad prompt version in the sweep and passes under a proposed (or scratch) fix.
- At least one sibling fixture was authored exploring a related failure.
- The CI regression-fixture gate from exercise-03 includes this fixture.

## Stretch goals

- **Replay the ratchet.** Pick a second incident or near-miss and author another fixture. The rule chapter 06 defends is *one fixture per incident, minimum*; running the loop twice makes the cadence feel real, not just the mechanics.
- **Adversarial fixture.** Pick a case from [Simon Willison's prompt-injection corpus](https://simonwillison.net/tags/prompt-injection/) or your own feature's jailbreak surface (mod-107 territory). Author the fixture; confirm your current prompt either passes or fails. Either outcome is informative; if it fails, you have a mod-107 problem to escalate.
- **Nightly tier.** If your sweep is already feeling slow, move the oldest fixture to a nightly-only tier and document the trade-off per chapter 06. Confirm that the fixture still runs in the nightly sweep and that an on-call rotation reads the nightly report.
- **Mod-111 handoff draft.** Author a one-paragraph "incident → fixture handoff" standard the on-call team would follow next time. This is what mod-111 chapter on post-incident retros will formalise.
