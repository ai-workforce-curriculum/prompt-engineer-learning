# Collaborating With the AI-Augmented Product Manager

## Motivation

The product-management peer — [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning),
level 30, AI Workforce family — owns the *product decision*. What
feature to build, which user population it serves, which metric it
moves, when it launches. The Prompt Engineer owns the *prompt
artifact* that implements that decision. Those are two different
ownership slices on the same feature.

The boundary matters because almost every regression a prompt can
cause after launch — the ones users file bug reports about, the ones
that make a PM reconsider the feature — are either:

- A prompt that correctly implemented an *unclear* intent (the
  prompt did what was specified; the specification did not match
  what the PM meant), or
- A prompt that correctly implemented a *clear* intent against a
  user population that turned out to be different from the one the
  PM had in mind.

Both failure modes live at the handoff between PM and Prompt
Engineer. Both are preventable by walking the handoff as a reviewable
conversation instead of a ticket drop. This chapter is the pattern
for that conversation.

## The ownership line

The Prompt Engineer does not decide:

- Whether a feature exists. That is the PM's call, informed by
  product strategy, customer evidence, revenue, and roadmap.
- What the target user population is. That is the PM's call,
  informed by the segmentation the product team runs.
- What the success metric is. That is the PM's call, usually
  co-authored with analytics / data science.
- When the feature launches. That is the PM's call, informed by
  release cadence, dependencies, and legal clearance.

The Prompt Engineer does decide:

- Whether the feature *as scoped* is implementable with a prompt.
- Which prompt pattern (mod-102) fits the task shape.
- Which provider surface (mod-104) the prompt authors against.
- How the output contract looks (mod-108).
- How the eval plan verifies the PM's success metric at the prompt
  level (mod-106).
- Which refusals the prompt scripts for safety / policy reasons
  (mod-107, chapter 07 of this module).

Section 2 of the prompt design doc ("Intent and scope") is where the
two ownerships meet. The PM's intent sentence goes in verbatim; the
Prompt Engineer's in-scope / out-of-scope bullet lists are the
operationalisation.

## The three artifacts that flow between you

### From PM → Prompt Engineer

**A product brief.** One to three pages. Names the feature, the user
population, the success metric, the dependencies, the launch
timeline, the known risks. Every PM organisation has a template; the
AI-augmented PM track teaches writing one at this altitude.

What the Prompt Engineer needs from the brief, at minimum:

- One unambiguous sentence of *user intent* — what the user is
  trying to accomplish when they encounter this feature.
- An enumerated list of *input conditions* — the states of the
  surrounding system under which the feature is invoked (e.g.
  "whenever a support thread passes 40 messages," "whenever a user
  types `/summarise`," "every weekday at 9 am for every active
  project").
- The *success metric* and the *decision metric* — which signal
  the PM will use to decide whether to keep the feature after
  launch, and what threshold.
- The *user population boundary* — who the feature is for and who
  it is not for. The out-of-population list is as load-bearing as
  the in-population list.
- A *launch date* and a *reversibility stance* — is this an A/B
  flag, a canary, a full rollout?

If the brief is missing any of these, the Prompt Engineer's job on
first contact is to extract them, not to start writing prompt text.

### From Prompt Engineer → PM

**Intent and scope restated in your own words.** Section 2 of the
prompt design doc. The PM should be able to read it and say either
"yes, that's what I meant" or "no — here is the piece you
misinterpreted."

This restatement is the main tool for catching intent drift. It
forces the Prompt Engineer to commit to an interpretation on paper
before authoring, and it forces the PM to confirm or correct the
interpretation before any eval or safety work begins.

**A feasibility read.** A paragraph on whether the feature as scoped
is implementable with a prompt against a current provider model. If
the answer is "yes, but …" the "but" gets its own bullet list —
limits the PM should price into the launch decision:

- "The model cannot reliably emit this output below 500ms; if that
  matters, budget streaming into the UI."
- "The model's refusal rate on inputs that mention medications is
  currently ~15%; expect a user-facing error message in that
  fraction of cases unless we re-scope."
- "The eval gate at the PM's success threshold costs ~N golden
  cases to sustain; we need the data-partner conversation before
  launch."

Feasibility reads prevent the worst handoff: a PM commits publicly
to a feature that the prompt cannot implement. The read happens
before the prompt is written.

### Back to the PM → launch and post-launch

**Eval delta against the success metric.** Before every rollout,
section 6 of the prompt design doc produces an eval delta the PM
reads. The Prompt Engineer owns translating "the eval numbers moved
this way" into "the PM's success metric would move this way." The
PM owns the keep / rollback decision.

**Post-launch traces.** mod-111's observability pipeline gives the
PM visibility into how the feature behaves in production. The Prompt
Engineer owns the trace shape that makes this visibility possible;
the PM owns the product decisions it informs.

## The intake conversation — a scripted first pass

A first conversation with a PM about a new feature should produce,
in under 30 minutes, every input the Prompt Engineer needs for the
prompt design doc section 2. A workable script:

1. **Playback.** "In my words: you want to build *X*, for *Y*
   users, invoked when *Z* happens, measured by *M*. Correct?"
2. **Intent sentence.** "What is the one sentence you would want
   on the top of the prompt design doc describing this feature's
   intent?"
3. **Boundary.** "Walk me through a case this feature should *not*
   handle. What should the user see in that case?"
4. **Failure tolerance.** "If the feature is wrong on 5% of cases,
   is that a bug or an acceptable baseline? What about 20%?"
5. **Reversibility.** "If we ship and the metric moves against us,
   how fast can we roll back? Canary, flag, hard launch?"
6. **Dependencies.** "Who else needs to agree before this ships —
   content, design, legal, risk, compliance? Can you name them?"

The output of the conversation is a half-page memo the Prompt
Engineer writes back to the PM the same day. If the PM reads it and
says "yes, that's what I meant," you have section 2 drafted and
every other peer conversation has a PM-signed anchor to work from.
If the PM reads it and says "no," you had a clarifying conversation
before you wrote any prompt text — which is cheaper than writing a
prompt against the wrong intent.

## Negotiating back — the three moves

Some PM requests cannot ship as scoped. The Prompt Engineer owns the
"here is what is feasible, here is what is not" conversation. Three
moves recur:

### 1. Re-scope the output

The PM asks for an output shape the model cannot reliably produce
(free-form prose where structure is needed, or a structured object
where the model's refusal mode would surface structure as garbage).
The Prompt Engineer proposes a different output shape that preserves
the user value: e.g. "We can emit the four-section brief reliably;
emitting a free-form briefing would push our eval win below the
gate."

Attach the eval evidence. Reference mod-108 output-contract
discipline.

### 2. Re-scope the input

The PM asks for a feature over an input that is too long, too
heterogeneous, or too under-specified for the provider's context
window. The Prompt Engineer proposes an input pre-processor: "If
this prompt runs over the full project history, we blow the context
budget. If we run over a project summary emitted by a prior step,
the budget holds and the eval win is retained."

The pre-processor is `context-engineer`'s craft (chapter 04 of this
module); the Prompt Engineer brings the proposal into the PM
conversation.

### 3. Re-scope the user population

The PM asks for a feature that must serve a population the prompt
cannot serve well. The Prompt Engineer proposes a narrower launch:
"We can ship the full feature to the professional tier where inputs
are richer; we'd regress on the free tier where inputs lack the
context the model needs. Could we stage the launch?"

The staged launch decision is the PM's, but the evidence that
motivates it — the eval delta by segment — is the Prompt Engineer's
to surface.

## Where the PM's decisions outrank the prompt engineer's craft

Three recurring places the Prompt Engineer defers to the PM:

- **Launch date vs. eval win.** The Prompt Engineer may believe the
  prompt needs another round of iteration. The PM, who sees the
  roadmap pressure, may decide to ship what works now and iterate
  post-launch. If the eval gate still fires, the Prompt Engineer
  surfaces the trade-off; the PM decides.
- **User-facing phrasing of a refusal.** The Prompt Engineer knows
  which refusals the prompt scripts. The *exact wording* of a
  user-facing refusal is a content / design decision co-owned with
  the PM. "I can't help with that" vs. "Let's try something else"
  is the PM / content partner's call. Chapter 07 of this module.
- **Which segments get the feature first.** When a staged launch is
  the right move, the PM decides which segment. The Prompt
  Engineer's job is to surface the eval evidence that distinguishes
  segments.

## When the prompt engineer must escalate back to the PM

Three signals that the Prompt Engineer must stop authoring and bring
a question back to the PM:

- **The eval cannot be gated on the PM's success metric.** The
  mod-106 discipline requires a measurable eval contract. If the
  PM's success metric is something the eval set cannot approximate
  (e.g. "user retention over 30 days" — a metric the eval can't
  observe), the Prompt Engineer surfaces this and the PM either
  nominates a proxy or accepts an eval against a proxy and a
  separate observability-based decision gate.
- **The intent requires a capability the model does not have.** If
  the feature as scoped requires behaviour the current provider
  model does not reliably produce (and no in-scope prompt pattern
  from mod-102 fixes), the Prompt Engineer surfaces it. Options:
  re-scope, change provider / model, accept a higher failure rate,
  defer launch. All PM calls.
- **The feature appears to overlap a `context-engineer` or
  `applied-ai-engineer` peer's scope in a way the PM did not
  budget.** If delivering the feature at the quality the PM asked
  for requires work by another peer that the PM did not name in the
  brief, the Prompt Engineer surfaces that work, names the peer,
  and asks the PM to loop them in. The handoff memo in exercise 02
  practises this.

## A worked collaboration — one week of a feature intake

The shape of a first week on a new feature, with a PM peer:

- **Day 1 — intake meeting.** 30-minute scripted conversation per
  the script above. Prompt Engineer writes the intake memo the
  same day.
- **Day 2 — PM reviews the memo.** Clarifications are written back
  into the memo. Section 2 of the prompt design doc is drafted.
- **Day 3 — Prompt Engineer drafts the mod-103 spec (section 3).**
  Pulls the input-variability map, the failure-mode inventory, the
  success criteria. The PM reviews the success criteria specifically
  — that is where the metric alignment is verified.
- **Day 4 — first prompt draft (section 4), minimal variant.** The
  PM is invited to see the prompt against three or four sample
  inputs to pressure-test the intent interpretation. This is often
  where the PM says "wait — on that input the behaviour isn't what
  I had in mind." Cheaper to catch now than after eval authoring.
- **Day 5 — handoff memo to the applied-AI engineer, context
  engineer, eval engineer, and risk engineer.** Each gets the
  design doc in the state it is in, flagged for the section they
  own. The next week's chapters walk those handoffs.

That cadence keeps the PM in the conversation continuously at the
sections that are their ownership slice, without blocking the Prompt
Engineer on PM input for the sections that are not.

## Summary

- The PM owns the product decision; the Prompt Engineer owns the
  prompt artifact. Both are required to ship a feature.
- Section 2 of the prompt design doc is the shared boundary. It is
  the PM's intent in their own words, operationalised into in-scope
  / out-of-scope bullet lists by this role.
- The intake conversation produces section 2 and the memo that
  anchors every other peer conversation. A scripted first pass
  yields it in under 30 minutes.
- The feasibility read is the Prompt Engineer's job on the first
  pass: name what is implementable, what is not, and what the
  limits would cost the PM.
- Three negotiation moves recur — re-scope the output, re-scope the
  input, re-scope the user population — each grounded in eval
  evidence the Prompt Engineer brings.
- Three PM-first decisions outrank the Prompt Engineer's craft:
  launch date vs. eval win, user-facing refusal wording, segment
  prioritisation.
- Three mid-flight escalations to the PM: eval-ungateable success
  metric, capability gap in the model, unplanned peer dependency.
