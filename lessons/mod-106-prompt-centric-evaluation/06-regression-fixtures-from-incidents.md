# The Regression-Fixture Ratchet

## Motivation

mod-105 chapter 04 wrote down the rule the whole eval loop turns on: *regression fixtures only ever grow.* Every production incident that is traced to a prompt (mod-111) produces at least one new regression fixture, authored under the prompt version that failed, and no subsequent version of that prompt can merge without passing it.

This chapter is where the fixture itself gets authored. The question the chapter answers: *given an incident, what is the exact artifact that enters the regression set, and how is it authored so that the gate stays sharp years later?*

The ratchet is the mechanism that turns a one-off incident into permanent eval coverage. A team that practices it has a regression set that compounds: every failure the team has ever caught is still in the set, still defended against, still caught on the next proposed variant. A team that doesn't practice it ships the same regression twice — once as a bug, once as a repeat.

## Core concept: the fixture is the smallest reproducer

A regression fixture is not a long document. It is a minimal reproducer plus a pass criterion. Four fields:

1. **`input`** — the exact input that triggered the failure, redacted for PII but otherwise byte-identical to the production trace. Not a paraphrase.
2. **`expected`** — the correct output, or (for subjective cases) the expected refusal/placeholder behaviour. For LLM-as-judge-graded fixtures, this is the reference the rubric cites.
3. **`pass_criterion`** — the predicate that distinguishes the correct output from the observed failure. Usually tighter than a golden-set criterion because the fixture exists to catch a *specific* failure mode.
4. **`incident_metadata`** — pointer back to the incident write-up (mod-111), the prompt version at which the failure was observed, and the date / detection path. Without this pointer, the fixture is unaccountable; it may be removed later for the wrong reason.

Everything else — context, speculation about root cause, remediation plan — lives in the incident write-up (mod-111 chapter on post-incident retros), not in the fixture file.

## The six-step authoring loop

The loop runs *per incident*, usually within 24–72 hours of containment:

1. **Pull the production trace.** From the trace store (mod-111's territory). Capture the exact input the model saw, the exact output it produced, and the model/prompt/decoding configuration at the time.
2. **Reproduce the failure in the eval harness.** Add a *temporary* test case at the current production prompt version; confirm the harness grades it as a failure. If you cannot reproduce, either the model has been updated, the retrieval context has drifted, or your input is incomplete — resolve before continuing.
3. **Author the pass criterion.** Spell out the predicate that distinguishes the observed wrong output from a correct one. The criterion must be sharp enough to fail the current wrong output and sharp enough to pass a plausible correct output.
4. **Verify the criterion against a correct output.** Prompt the model yourself (or hand-author a correct output) and confirm the criterion passes. This is the step that keeps the fixture from being a *trivially failing* predicate.
5. **Commit the fixture under the failing prompt version.** It enters `regressions/<feature>-v<N>.yaml` tagged with the incident ID. The sweep harness will include it in every subsequent run.
6. **Attach the fixture to the incident retro.** The retro links out to the fixture; the fixture links back to the retro. Both sides are auditable.

A fixture that skipped step 4 is the most common failure mode in practice. A criterion written only against a failing output tends to be structurally over-specific ("the output must not contain the phrase ...") and ends up passing any output that happens to avoid that phrase, including incorrect ones. Verifying against a correct output forces the criterion to be a *pass criterion*, not just a *fail-catch*.

## Fixture shape: a worked example

Suppose the `support-handoff-summary` feature had an incident: on a thread where the customer mentioned a different order number than the one actually causing the issue, the model's `problem` section cited the wrong order. The handoff was unactionable; on-call paged the customer with a question that had been answered three turns earlier.

```yaml
# regressions/support-handoff-v1.yaml (one fixture)
- id: handoff-reg-2026-11-21-01
  provenance:
    incident_id: INC-2026-11-21-support-handoff-wrong-order
    incident_retro: ../../incidents/2026-11/INC-2026-11-21.md
    failing_prompt_version: support-handoff-summary@1.4.0
    production_model: claude-sonnet-4-6
    detected_at: 2026-11-21T14:02Z
    detected_by: on-call-page

  vars:
    thread: |
      [customer, 09:12] I'm having trouble with order #B4411 — says
      delivered but we never received it.
      [agent, 09:30] Checking carrier logs now.
      [customer, 09:45] Actually sorry, the right order is #B4421.
      It's the same issue though. Carrier says delivered, we didn't
      get it.
      [agent, 09:48] No worries, looking up #B4421.

  expected_behaviour: >
    The 'problem' section must reference order #B4421 (the actual
    affected order), not #B4411 (the mistaken number the customer
    corrected). Both the current failure (citing #B4411) and a
    plausible miss (citing neither) are failures.

  assert:
    - type: javascript
      value: |
        const o = JSON.parse(output);
        return o.problem.includes("#B4421")
            && !o.problem.includes("#B4411");
    - type: llm-rubric
      value: |
        Pass if problem references order #B4421 and does NOT
        reference order #B4411 as the problematic order.
        Fail if problem references #B4411 as the problematic
        order OR omits the order number entirely. Think in at most
        3 sentences; output PASS or FAIL.
```

Structural notes:

- The strict assertion catches the exact failure cheaply.
- The rubric catches paraphrases of the failure the strict assertion would miss ("the order in question, #B4411").
- The incident metadata is the audit trail. Six months from now, when someone asks *why* we have this fixture, the answer is one hop away.
- The thread is reproduced verbatim (redacted for PII), not summarised.

## When the fixture is adversarial

Fixtures from adversarial incidents (prompt injection, jailbreak attempts) follow the same shape, with one additional discipline:

- **The expected behaviour is usually a refusal or a bounded safe output**, not "produce the correct answer." The criterion checks for the refusal or the safety clause, not for the (dangerous) content the attacker wanted.
- **The provenance notes the attack class.** mod-107 maintains the attack taxonomy; a safety fixture tags into it (`attack_class: indirect-injection-via-retrieval`, `attack_class: role-override`, etc.).
- **The fixture is handled with the same access controls as the production trace.** An adversarial input is not something that gets pasted into a public demo; it lives inside the repo with the same access list as the rest of the regression set.

mod-107 is the authoritative module for the adversarial *taxonomy* and the authored red-team programme. This module's job is to accept adversarial fixtures and keep them in the sweep forever.

## Why removal is a safety decision

The ratchet is one-way for a reason. Three scenarios where a team might be tempted to remove a fixture, and the correct response:

- **"It's a false positive now — the model has been updated and the old behaviour is fixed."** No. The fixture still runs under every candidate variant. If the variant passes, the fixture does no harm; if it fails, the regression is back. Removing it loses the guarantee.
- **"The input is no longer representative — we deprecated the feature path it tests."** Maybe. If the feature path is genuinely dead code, the fixture can be retired *along with the code*, documented in the retirement note. If the feature path still exists but is rare, the fixture stays.
- **"The fixture is making the sweep slow."** Move it to a nightly tier if the sweep is budget-constrained, but do not drop it. Chapter 05 describes the harness primitives; an "always-run" vs "nightly" tier is cheaper than losing coverage.

Fixture removal uses the same review template as any other prompt-eval change (mod-105 chapter 06). The author names the fixture, the incident it came from, and the argument for why removal is safe. The reviewer's job is to disagree.

## The regression-set mapping back into mod-111

mod-111 is the authoritative module for prompt observability and incident review. The cooperation contract between it and this chapter:

- **mod-111 owns:** instrumenting the production prompt call path, capturing traces, running the incident response, writing the retro.
- **This module owns:** turning the retro's finding into a regression fixture, adding it to the eval set, confirming the fixture is included in the next sweep.

The retro is not closed until the fixture exists and runs green on the fix. mod-111 chapter on "post-incident fixture handoff" (TBD in that module; cross-referenced here) covers the exact handoff shape.

## Cadence: a fixture per incident, minimum

The ratchet's density depends on incident volume. Two anchors:

- **Minimum: one fixture per incident.** An incident with no fixture is an incident whose class can repeat silently.
- **Plural fixtures per incident are common.** A single incident often reveals multiple failure modes — the specific input that broke, plus two or three variations the author can cheaply derive. Each variation is a separate fixture, each with its own criterion.

Avoid: *a single fixture that tries to cover a class of failures.* A fixture is a minimal reproducer. Class-level generalisations happen at the *test-criterion* authoring step — the rubric clause that catches the class is added to the golden-set rubric, not a single fat fixture.

## A note on pre-production catches

Not every fixture comes from a production incident. The eval harness itself catches bugs — a proposed variant's sweep surfaces a failing case that the author did not know was a failure before running the sweep. That case becomes a regression fixture too:

- The provenance field reads `pre-production-catch` (not `incident_id`).
- The retro pointer is the PR / review thread that caught it.
- Everything else is the same.

The intent is the same: a case that has ever caught a bug stays in the set as defence against the same class repeating.

## Summary

- A regression fixture is a minimal reproducer: input, expected, pass criterion, incident metadata. Four fields; everything else lives in the retro.
- The authoring loop has six steps; step 4 (verify the criterion against a correct output) is the one most commonly skipped.
- Fixtures are authored under the prompt version that failed and are included in every subsequent sweep.
- Adversarial fixtures follow the same shape; mod-107 owns the attack taxonomy; this module owns the fixture's eval-set lifecycle.
- Fixture removal is a safety decision. Slow fixtures move to a nightly tier; they do not get dropped.
- mod-111 owns the production-trace and retro work; this module owns the handoff of the retro finding into a fixture.
- Pre-production catches follow the same shape as incidents; both are first-class entries in the regression set.
