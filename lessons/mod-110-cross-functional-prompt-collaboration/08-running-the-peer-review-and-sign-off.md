# Running the Peer Review and Sign-Off

## Motivation

Chapters 03–07 described the pairwise collaboration pattern with
each peer role. This chapter is the ritual that assembles them into
one review event — the peer review of the prompt design doc — and
the artifact that records the result — the sign-off record in
section 12.

A peer review done well takes 60–90 minutes for one feature, runs
once before launch, repeats on major revisions, and leaves a
signed document behind. A peer review done poorly is Slack threads
that drift for a week and a prompt that ships without anyone being
sure which peer actually agreed to what.

The point of the ritual is not bureaucracy. It is to create a
*single moment* at which every peer who can veto the prompt has
seen the full document, raised their blockers, and either signed
or dissented with a recorded reason. Post-launch incidents cite the
sign-off record; the register of approvals is how the organisation
locates authority when the prompt is challenged after the fact.

## When to run the review

Three triggers call the full peer review:

- **Before first launch** of a feature. Section 2 (intent),
  section 7 (safety), section 10 (disclosures) are reviewed from
  scratch. Signs the design doc into a shipping state.
- **Before a major revision.** A material change to section 2
  (scope), section 5 (output contract), section 7 (threat model
  expansion), section 9 (persona), or section 10 (disclosures)
  re-triggers the review for the affected sections.
- **Scheduled renewal.** Legal reviews and some risk reviews
  carry an expiry (mod-109 chapter 08's safety-review cadence is
  an example). The renewal date is a trigger.

Minor revisions — a wording tweak that passes the eval gate, a new
few-shot example, an in-section wording improvement — do not
require a full peer review. They require the eval gate (mod-106)
and the registry entry (mod-105). The peer review is for
*material* change.

## The review roles

Every review has three fixed roles:

- **The author.** The Prompt Engineer who owns the design doc.
  Drives the agenda, surfaces open questions, drafts the sign-off
  record.
- **The driver.** Usually the author. Keeps time; moves the
  agenda forward; captures decisions.
- **The peer signers.** One representative from each named role:
  `ai-augmented-product-manager`, `applied-ai-engineer` (or
  `llm-application-developer` for simpler features),
  `context-engineer` (if the feature has non-trivial envelope),
  `ai-eval-engineer`, `ai-risk-engineer`, content / design, legal
  / compliance. Not every feature needs every peer; the author
  decides the roster at review-schedule time, using the signal
  lists from chapters 03–07.

For a large feature a project manager may also attend to track the
launch readiness; they are not a signer.

## The agenda — 90 minutes, fixed shape

A review agenda that reliably produces a signed document:

```
00:00  Open — the author walks the feature in two minutes.
00:02  §1 Header + §2 Intent and scope — PM confirms the intent.
       Open questions on scope or user population are settled now.
00:10  §3 Prompt specification + §4 Prompt text — the author
       presents the prompt and the rejected variants. Each peer
       is asked for the one question they have about the prompt
       as it stands.
00:25  §5 Output contract + §8 Envelope and integration notes —
       applied-AI eng and context eng confirm. Budget split
       reviewed numerically.
00:40  §6 Eval plan — eval eng walks the current run. Peers see
       the delta. The release gate is confirmed.
00:55  §7 Safety review — risk eng walks the threat model slice
       and any open findings. Unresolved findings are either
       moved to post-launch fixtures or block the sign-off.
01:10  §9 Persona and voice — content / design walks the voice
       alignment. Specific-string edits captured.
01:20  §10 Disclosures and policy strings — legal walks the
       mandated strings and the triggering conditions.
01:30  §11 Change log + §12 Sign-off record — each peer votes:
       sign, sign-conditionally, or dissent. The author captures
       in §12.
01:35  Close — the author restates every conditional and every
       follow-up; these are tracked tasks with owners.
```

Ninety minutes. Reviews that run longer are a symptom — the design
doc arrived under-specified, or a material peer disagreement should
have been pre-aligned before the meeting.

## Pre-review preparation

The author's work in the week before the review:

- **Circulate the design doc two business days ahead.** Every peer
  reads before the meeting. A review where peers read the document
  for the first time in the meeting is not a review.
- **Pre-align blockers.** The one peer most likely to dissent gets
  a 1:1 before the review. Dissent is not disallowed; it is
  surfaced early so the review itself can decide whether to
  dissent-sign or to reschedule.
- **Dry-run the eval delta.** The eval engineer should have run
  the sweep against the current draft. The review sees real
  numbers, not placeholders.
- **Confirm the attendee list.** Every signer needs a human to
  attend; if a peer cannot attend, their sign-off is asynchronous
  on the shared document and the review notes capture the lag.
- **Post the agenda in the meeting invite.** Fixed shape per above.

Reviews that skip preparation collapse into design discussions.
That is not what this ritual is for.

## Voting — the four outcomes

Each peer has four possible positions at the close:

- **Sign.** The sections this peer owns are in a shippable state.
  Captured as a dated signature in section 12.
- **Sign conditionally.** The peer signs provided a named
  follow-up lands before launch. The condition is captured
  verbatim in section 12. Follow-ups are tracked tasks with the
  author as owner.
- **Dissent.** The peer refuses to sign. Section 12 records the
  dissent with the reason. The feature does not ship against a
  dissent from a peer whose section is affected. The resolution
  path is either a design change that closes the dissent or an
  escalation (see below).
- **Defer.** The peer is not ready to sign because an input they
  need has not landed (e.g. legal is waiting on a regulatory
  mapping from a different function). The review notes the
  blocker and reschedules the specific slot.

The author's job is to *force the vote*. A review that closes
without a clear outcome per peer per section is incomplete.

## Escalation paths — three

Dissent is rare but real. When it happens, the author knows the
escalation path by peer role:

- **PM dissent.** Escalates to the PM's engineering-manager peer
  and, if unresolved, to product leadership. The question is
  usually whether the feature should ship at all.
- **Applied-AI / context-engineer dissent.** Escalates to the
  engineering-manager peer. Usually a technical argument the
  review itself cannot resolve; the manager sets a technical
  decision cadence.
- **Eval-engineer dissent.** Usually procedural — the eval gate
  is not met, the judge is not calibrated, the dataset is not
  ready. The eval engineer's dissent is a blocker and the usual
  response is to iterate the prompt or the eval, not to override.
- **Risk-engineer dissent.** Escalates into governance — AI
  governance review, CISO function, or trust-and-safety
  leadership. Overriding a risk-engineer dissent is an executive-
  level decision; the Prompt Engineer does not have the authority
  to do so.
- **Content / design dissent.** Escalates to the design manager
  or content-leadership peer. Often resolvable by a revision to
  the persona spec or by an eval criterion that catches the voice
  drift.
- **Legal / compliance dissent.** Non-overridable at the
  feature-team level. Escalates into the legal / compliance
  function. The Prompt Engineer waits for the resolution.

Escalation is not a failure. It is the ritual acknowledging that
the feature team cannot resolve the question alone.

## The sign-off record — the artifact the organisation keeps

Section 12 of the prompt design doc is the authoritative artifact.
Its contents outlive the review meeting and the author. A worked
example at the close of a review:

```markdown
## 12. Sign-off record — support-handoff summariser v3

| Peer | Role | Date | Scope | Position |
|---|---|---|---|---|
| @pm-partner | ai-augmented-product-manager | 2026-11-08 | §2, §3 | Sign |
| @appliedai-eng | applied-ai-engineer | 2026-11-09 | §3, §5, §8 | Sign |
| @ctx-eng | context-engineer | 2026-11-09 | §3, §8 | Sign conditionally — budget split assumes retrieval off; if retrieval is enabled later, re-review §8 |
| @eval-eng | ai-eval-engineer | 2026-11-10 | §5, §6 | Sign |
| @risk-eng | ai-risk-engineer | 2026-11-11 | §7 | Sign conditionally — must land fixture RT-2026-0142 before merging v3 |
| @content-partner | content designer | 2026-11-08 | §9 | Sign |
| @legal-partner | legal counsel | 2026-11-05 | §10 | Sign (renewal 2027-11-05) |

Conditions captured as tracked tasks:
- #4433 — add fixture RT-2026-0142 (owner: @prompt-engineer, due: 2026-11-13)
- #4434 — re-review §8 when retrieval enabled (owner: @prompt-engineer, blocks: feature v4)
```

Four readable facts for anyone looking at the record six months
later: who signed, what they signed, when they signed, what
conditions attached.

## Making the review legible to the organisation

Three places the sign-off record is cited outside the feature team:

- **mod-105 registry entry.** The versioned prompt entry in the
  prompt-ops platform links to the signed design doc. When
  someone wonders "is this prompt version authorised?" the
  registry is the lookup.
- **mod-111 post-incident review.** When a production incident
  touches this prompt, the incident-review template asks "was
  this behaviour authorised by the shipped prompt doc, or a
  departure from it?" The sign-off record is the answer.
- **Governance audit.** AI-governance audits (NIST AI RMF
  conformance, EU AI Act Article 9 documentation, customer-
  requested security reviews) ask for authored artifacts and
  their approvals. The signed design doc is the primary
  artifact.

The ritual is the moment the organisation agrees. The record is
how it remembers.

## Running the review async

Not every team can get every peer in one meeting. The ritual
works async with the same shape, taking 3–5 business days
instead of 90 minutes:

- Day 1: circulate the design doc. Each peer is tagged against
  their section(s).
- Days 2–3: peers comment in-line and vote. The author resolves
  comments and, if needed, holds pairwise calls.
- Day 4: close the review. Each section has an owner-sign; the
  author updates section 12.
- Day 5 (buffer): any follow-ups that could not land in Day 4
  are tracked; the author decides whether to block launch.

Async works until a cross-peer disagreement lands. At that point
the author pulls the involved peers into a sync call rather than
trying to resolve across comment threads.

## Common failure modes

Four shapes the author watches for:

### 1. The ghost signer

A peer signs because the deadline is close and they did not have
time to read the doc deeply. Six weeks later, an incident reveals
the peer did not actually review section 7 or section 10. The
sign-off record is nominally complete but the review was not.

Prevention: the review agenda asks each peer for *one question*
on their section (agenda item at 00:10 and 00:25). A peer who has
no question has not read the section; the author presses.

### 2. The missing signer

A section with no clear owner — e.g. a feature with no content
designer — ends up without a signature. The author ships against
an unsigned section 9 because "nobody owns it on this team."

Prevention: every section in the design doc has a *named* owner
at the project's outset. If the team genuinely has no content
designer, the PM steps in or the design-system reference becomes
the de-facto signer. The sign-off record notes the gap.

### 3. The retro-sign

A peer who was not in the review signs after the fact when the
author chases them. The signature is on the document but the
review was not the moment of agreement.

Prevention: retro-signs are permissible but called out in section
12 ("signed asynchronously 2026-11-12, after the 2026-11-10
review"). A pattern of retro-signs from one peer is a signal to
rework the review cadence to accommodate them.

### 4. Review drift

A design doc revised after the review but before launch gets
shipped on the old sign-off record. The ship is unauthorised,
even if the revision was innocuous.

Prevention: material revisions after sign-off re-trigger the
review (as a section-scoped mini-review, not the full 90 minutes).
The §11 change log line flags every re-reviewed section.

## The one-person team

Not every Prompt Engineer has seven peers to run through. On a
small team one person may wear several of the hats this chapter
names. The ritual still works, with two adjustments:

- **The author plays each role explicitly** in the review, walking
  each section against the corresponding chapter 03–07 discipline.
  The output is still a signed document, but the signatures include
  "@prompt-engineer (acting as PM)."
- **External review** substitutes for internal peer review when
  possible: a consultant, a design-review service, a legal
  partner outside the organisation, an eval benchmarking service.
  These are paid substitutes for the missing peer and may be
  worthwhile for load-bearing sections (disclosures, especially).

The one-person review is weaker than the many-person review by
design — one perspective is cheaper than seven. The author
compensates by being more disciplined on section 7 (safety) and
section 10 (disclosures) specifically, because those are the
sections where a single perspective is most likely to miss a
blind spot.

## Summary

- The peer review is a 60–90 minute ritual that assembles every
  signer into one event, with a fixed agenda per section of the
  prompt design doc.
- Three triggers call the review: before first launch, before a
  material revision, on scheduled renewal.
- The agenda follows the design-doc section order; each peer is
  asked for one question on each section they own.
- Four voting outcomes per peer: sign, sign conditionally,
  dissent, defer. The author's job is to force the vote.
- Dissent has named escalation paths — PM → product leadership,
  risk engineer → governance, legal → legal function, and so on.
- The sign-off record (section 12) is the authoritative artifact.
  It is cited by the mod-105 registry entry, mod-111 post-incident
  reviews, and governance audits.
- Async reviews work in 3–5 business days with the same shape;
  cross-peer disagreements pull back to a sync call.
- Four failure modes to watch for: the ghost signer, the missing
  signer, the retro-sign, and review drift.
- A one-person team runs the ritual with the author playing each
  role explicitly; external review substitutes for load-bearing
  sections where possible.
