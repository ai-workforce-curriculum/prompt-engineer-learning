# The Post-Incident Review — Prompt Slice

## Motivation

An incident fires. The pager has gone off; the feature has been
rolled back or hot-patched; the customer-facing damage has been
contained. In the hours and days that follow, the organisation
runs a post-incident review (PIR, "retro," "postmortem" — the
name varies). The review is owned by the incident commander and
documented against a programme-wide template.

The Prompt Engineer does not own the retro. The Prompt Engineer
owns *the prompt slice of it*. This chapter names exactly what
that slice looks like, what the Prompt Engineer brings to the
room, what the Prompt Engineer accepts as input from peer roles,
and what gets committed to the eval suite and the registry as a
result.

The industry reference for the retro shape itself is well
established:

- [Google SRE Book — "Postmortem Culture: Learning from Failure"](https://sre.google/sre-book/postmortem-culture/)
  — blameless-retro posture.
- [PagerDuty — Post-mortem documentation](https://response.pagerduty.com/after/post_mortem_process/)
  — operational template.

This chapter assumes the organisation runs some variant of that
ritual; the chapter authors only the prompt slice.

## Core concept: the prompt slice is five artifacts

Whatever the broader retro template, the prompt slice reduces to
five artifacts the Prompt Engineer brings to the review:

1. **The pinned bad trace.** A specific OTel trace ID whose
   five pins (chapter 04) reproduce the incident call.
2. **The prompt diff** (chapter 05). The pair of traces and the
   one-sentence causal attribution.
3. **The regression fixture.** A new entry in the mod-106
   regression suite, authored under the failing prompt revision,
   that replicates the incident input and specifies the correct
   output.
4. **The control-change proposal.** The specific authored change
   that will prevent recurrence — a model pin, a system-prompt
   addition, a guard-rail rule, a canary guard, a rollback
   trigger.
5. **The sign-off map.** Which peer roles are on the hook for
   the control change and the fixture gate.

Each of these is a *deliverable* the Prompt Engineer commits to
within the retro timeline. The rest of the retro — SRE's
timeline reconstruction, the customer-impact assessment, the
programme-level control recommendations — defer to the incident
commander and peer roles.

## Artifact 1 — the pinned bad trace

The trace is the evidence. Before the retro meeting, the Prompt
Engineer:

- Pulls the trace ID that correlates to the incident (from the
  alert, from the thumbs-down, from the guardrail trip, from the
  customer ticket). If multiple traces exist for the same user
  journey, pick the one with full content capture and record the
  others as siblings.
- Confirms the trace passes the chapter-04 reproducer test. If
  the replay does not reproduce, you are looking at the wrong
  trace or an instrumentation gap — resolve before the retro
  starts.
- Attaches the trace ID, the registry revision, and the design
  doc URL to the retro document under the "prompt evidence"
  heading.

An incident whose bad trace is not reproducible by the time the
retro starts is an incident whose root cause will be guessed at.
Resist that outcome — delay the retro to the next working day
rather than enter it blind.

## Artifact 2 — the prompt diff

Chapter 05's one-page investigation document joins the retro as
the "what changed" exhibit. In the retro the Prompt Engineer
delivers two findings:

- **The causal pin.** In the vocabulary of chapter 04 (revision,
  model, decoding, input, output, correlation). One sentence.
- **The *non-causal* elements of the diff.** The other pins that
  differed but were ruled out. This is the discipline that
  prevents spurious blame — "yes, v3.1.0 shipped two days before
  the incident, and no, it's not causal; here is the pinned run
  on v3.1.0 pre-incident that was correct."

This is also where **absence of a change** is authored. If the
diff is empty and the behaviour differed, the retro's prompt
slice is a *non-change* finding: the environment changed under
the prompt (provider rotation, retrieval drift, downstream
post-processing). The authoring is the same; the controls differ.

## Artifact 3 — the regression fixture

Mod-106 chapter 06 named the authoring loop for this artifact.
In the PIR context, the fixture is the first *forward-looking*
deliverable. Its properties:

- **Authored under the failing prompt revision.** Not under the
  hot-patched / rolled-back revision. The fixture encodes the
  behaviour at the moment of failure.
- **Four fields** (mod-106 §6): `input`, `expected`,
  `pass_criterion`, `incident_metadata`.
- **Verified against a correct output.** The criterion passes
  when the prompt is correct; it fails for the observed wrong
  output. No fixture that was only verified against the failure
  joins the suite.
- **Committed to the regression set** (`regressions/<feature>.yaml`)
  within 24–72 hours.

The fixture is the control that prevents the *same* failure
twice. It is not the control that prevents novel but similar
failures — that is artifact 4.

## Artifact 4 — the control-change proposal

The Prompt Engineer brings a specific, authored proposal for what
*the prompt artifact* will change to prevent recurrence. The
proposal is one or more of the following, named concretely:

- **A model pin.** Change `gen_ai.request.model` from a rotating
  alias (`claude-sonnet-4-6`) to a dated checkpoint
  (`claude-sonnet-4-6-20251210`) until a new eval sweep clears
  the newer checkpoint on the regression suite.
- **A system-prompt addition.** A new instruction that the
  prompt engineer has authored to address the failure mode.
  Spelled out verbatim in the proposal, not described.
- **A guard-rail rule.** A new content-filter rule, output
  validator, or refusal pattern. Authored, not gestured at.
- **A canary guard.** A new runtime check that compares the
  model's output against the regression fixture's criterion on
  a traffic sample and halts rollout if the fixture fails live.
- **A rollback trigger.** A new metric / judge-score threshold
  that automatically rolls the feature back to the previous
  prompt revision if production behaviour degrades.

Each proposal carries three fields:

- **Scope** — which prompt revision it lands on; whether it
  requires a mod-105 bump or a point release.
- **Signers** — which peer roles must approve (per mod-110 §12).
- **Blast radius** — which other features may be affected by the
  same change (a shared system fragment, for example, affects
  every feature that composes it).

The Prompt Engineer *proposes*. The sign-off happens through the
mod-110 design-doc channel. If the control change implicates a
peer craft — a new guard needs the `ai-risk-engineer` to approve
the rule; a model pin needs the `ai-eval-engineer` to approve the
sweep that cleared it — that peer is on the sign-off map.

## Artifact 5 — the sign-off map

The retro closes with a one-page map of *who* is doing *what* by
*when*. The prompt slice's rows look like this:

| Deliverable | Owner | Signer | Due | Links out |
|---|---|---|---|---|
| Fixture `handoff-reg-2026-11-15-01` added to suite | Prompt Engineer | `ai-eval-engineer` | PIR + 72h | regressions/support-handoff-v1.yaml |
| Model pin to `claude-sonnet-4-6-20251210` | `applied-ai-engineer` | Prompt Engineer | PIR + 24h | mod-105 registry entry |
| System-prompt addition "always cite order number if present" | Prompt Engineer | PM, `ai-eval-engineer` | PIR + 1wk | mod-110 design doc §3 |
| Canary guard on fixture criterion | `applied-ai-engineer` | Prompt Engineer | PIR + 1wk | runbook link |
| Runbook update for similar future triage | SRE / IC | Prompt Engineer | PIR + 1wk | runbook link |

This is the row the Prompt Engineer owns in the retro document.
Everything else — customer-impact assessment, programme-level
pattern analysis, SLO burn, cost impact — is authored by peer
roles under the incident commander.

## The blameless posture, specifically

The Google SRE book names blameless retros as the cultural
baseline. In the prompt slice, "blameless" has a concrete meaning
beyond "no one gets yelled at":

- **A prompt is not a person.** The authoring process shipped
  the prompt, not one engineer. If the shipped prompt was
  eval-clean (mod-106 gate passed) and legal-signed (mod-110
  §10), the retro locates the gap in the *gate*, not the
  *author*. "The eval suite did not include an order-correction
  fixture" is a finding; "the Prompt Engineer should have
  thought of it" is not.
- **A model change is not a prompt change.** If the provider
  rotated, the retro should not read as if the Prompt Engineer
  shipped a regression. The finding is about the model-pinning
  policy, not the prompt text.
- **A silent instrumentation gap is a programme finding.** If the
  retro reveals that the trace lacked a chapter-04 pin and the
  cause took six hours longer to find because of it, the finding
  is at the instrumentation layer. That is a joint
  Prompt Engineer / `applied-ai-engineer` / platform
  programme-level action, not a personal failure.

Blameless does not mean consequence-less. It means consequences
land on *processes and controls*, not on *people*. The prompt
slice is a particularly good fit for this posture because the
prompt is a text artifact that was reviewed by seven or more
peers before shipping — if it broke, the review process has
something to learn.

## The retro cadence

In normal operation the prompt slice fits into the broader
retro cadence as:

- **Containment** (hours 0–4): hot-patch or rollback. The Prompt
  Engineer pulls the bad trace and confirms reproducibility.
- **Investigation** (hours 4–48): the diff (chapter 05); the
  fixture draft; the control-change proposals.
- **Retro meeting** (day 2–3): the five artifacts delivered;
  sign-off map authored; actions assigned.
- **Follow-through** (week 1): fixture in suite, controls
  landed, runbook updated.
- **Verification** (week 2–4): the next prompt revision runs
  against the suite including the new fixture and passes before
  shipping.

Each of these is an upper bound, not a minimum. A low-severity
retro can collapse the timeline; a programme-level retro may
require weeks. The prompt-slice deliverables are the same shape
at any scale.

## When the prompt is *not* the cause

Not every incident on an LLM feature is a prompt incident. The
Prompt Engineer's job in those cases is to *rule out* the prompt
with evidence and hand the retro back:

- "The diff shows the prompt revision, model, and decoding all
  identical to the known-good baseline; the input differs by the
  presence of a new field in the retrieval context. Routing the
  retro to the `context-engineer` and `rag-engineer` peers."
- "The trace reproduces correctly on replay; the production
  failure was downstream of the model (post-processor crash).
  Routing to `llm-application-developer`."

A clear hand-off is more valuable than a half-owned finding. The
Prompt Engineer's sign is on the diff and the ruling-out
evidence; the fixture-and-control artifact is authored by the
peer whose craft owns the real cause.

## Summary

- The retro is owned by the incident commander. The Prompt
  Engineer owns the *prompt slice* — five artifacts delivered
  within the retro timeline.
- The artifacts are: the pinned bad trace, the prompt diff, the
  regression fixture, the control-change proposal, the sign-off
  map.
- Each control-change proposal is authored verbatim and names
  its signer per the mod-110 sign-off map.
- Blameless means consequences land on processes and controls,
  not on people — and the gate (eval suite, instrumentation,
  design-doc review) is where findings live.
- If the prompt is not the cause, hand off cleanly to the peer
  whose craft owns the real cause.
