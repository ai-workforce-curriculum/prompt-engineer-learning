# Why Prompt Work Is Cross-Functional

## Motivation

A prompt that ships inside a user-facing AI feature is never authored
alone. By the time the text leaves the registry and lands in
production it has touched a product manager (who owns the feature
decision), one or more applied-AI engineers (who own the code around
it), a context engineer (who owns the envelope the prompt sits in),
an eval engineer (who owns the eval platform), a risk engineer (who
owns the red-team programme), content / design partners (who own the
user-facing voice), and legal / compliance partners (who own the
disclosure sufficiency). Each of those peers can block the release
and each has standing to push a prompt back for re-authoring.

The Prompt Engineer is the person who holds the artifact through all
of those conversations. That means two things:

- The authoring itself must be legible to each peer in their own
  vocabulary — the eval engineer sees a measurable contract, the risk
  engineer sees a threat-model slice, the PM sees the feature intent
  restated.
- The *process* of getting from "intent" to "signed-off prompt" must
  be reproducible. A one-off review done well does not generalise;
  a documented review pattern does.

Both of those things are solved by the same artifact: a **prompt
design doc** that the Prompt Engineer authors, owns, and carries
through peer review. This module builds that artifact and the
collaboration patterns around it.

## Core concept: the prompt is a shared artifact with a single author

The prompt is *shared* because every peer role has a legitimate
stake in some part of it. The prompt is *singly authored* because
somebody has to hold the pen or the text drifts.

The canonical reference for this shape is [Brex's "Prompt
engineering" guide](https://github.com/brexhq/prompt-engineering), a
public internal guide that Brex (a fintech) released on GitHub in
2023. The guide is not just prompt-writing tips — it is a document
authored by one function (applied AI) that product, design, and
content partners can read, comment on, and pattern-match their own
work against. The same posture appears in
[Anthropic's prompt library](https://docs.anthropic.com/en/resources/prompt-library)
(public prompts with explicit role / task / context / tone framing)
and across the [OpenAI Cookbook](https://cookbook.openai.com/) (one
author per recipe, with inputs and outputs specified in a way a
non-author can execute). The common thread: a prompt is treated as
a *document*, not a line in a Python file.

The prompt design doc you will author in chapter 02 is this role's
version of the Brex / Anthropic / OpenAI pattern. It is the carrier
for every subsequent cross-functional conversation.

## The cast around one shipped prompt

Pick any LLM-powered product feature and the same set of roles shows
up around its prompt artifact. Named with the roles this track
already distinguishes:

| Peer role | Family | Level | Primary artifact they bring |
|---|---|---|---|
| [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) | AI Workforce | 30 (peer) | Feature intent, success metric, user-population scope |
| [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) | AI Engineering | 30 (peer) | Feature build — SDK integration, dispatch, retries, fallbacks |
| [`llm-application-developer`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) | AI Engineering | 20 | Application code and framework glue |
| [`context-engineer`](https://github.com/ai-engineering-curriculum/context-engineer-learning) | AI Engineering | 30 (peer-up altitude) | Context envelope — tool definitions as code, retrieval, memory, cache layout, compaction |
| [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) | AI Engineering | 30 (peer) | Eval platform, dataset pipeline, judge infrastructure, release gates |
| [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) | AI Governance | 25 (peer) | Harm taxonomy, red-team programme, risk register |
| Content / design | — | — | User-facing voice, interaction model, copy |
| Legal / compliance | — | — | Disclosure sufficiency, content-policy obligations, regulatory mapping |

None of these roles is a bystander. Each has a slice of authority the
Prompt Engineer cannot override — the PM can veto a feature, the
context engineer can refuse a prompt that blows the token budget, the
eval engineer can refuse to wire eval infrastructure to an undefined
output contract, the risk engineer can gate a release on an
unaddressed finding, legal can gate on a missing disclosure. The
prompt artifact has to speak to all of them.

## What goes wrong when the cross-functional artifact is missing

A failure-mode catalogue, drawn from the shape of regressions this
track teaches you to prevent:

- **Intent drift.** PM wrote a one-page product brief, the Prompt
  Engineer authored a prompt that *interpreted* the brief, and neither
  party noticed the interpretation diverged from intent until users
  complained. Without a prompt design doc restating intent in the
  Prompt Engineer's words and getting the PM's sign-off, nothing
  catches this early.
- **Integration surprise.** The Prompt Engineer authored a prompt
  assuming a 128K-token context window. The applied-AI engineer
  integrated it into a feature whose budget is 16K after retrieval,
  tool-call result formatting, and prior-turn summary. The integration
  fails in staging; the prompt is thrown back for re-authoring at the
  worst possible moment.
- **Un-evaluable output contract.** The output is described as "a
  helpful summary." The eval engineer cannot wire a judge rubric to
  "helpful." The eval gate the mod-105 lifecycle depends on cannot
  fire. The team ships without a release gate, or the launch slips
  while the contract gets redefined on deadline.
- **Unattached red-team finding.** The risk engineer ran a red-team
  pass that found three jailbreaks against the feature. Without a
  shared artifact that names *which prompt variant* was tested and
  *which clause* is responsible, the findings sit in a Jira ticket
  and the fix is attempted on the wrong prompt revision.
- **Legal / compliance ambush.** The prompt contains a user-facing
  disclosure string the Prompt Engineer *drafted* ("I'm an AI
  assistant, not a medical professional"). Legal was never asked
  whether the wording satisfies EU AI Act Article 50 or an
  industry-specific regulation. The feature ships; legal flags it
  three weeks later; the prompt is rolled back under pressure.
- **Persona voice mismatch.** The persona reads as "corporate" in
  the prompt but the product's design system reads as "warm." Content
  / design catches it in UAT and the prompt is re-authored against
  a voice spec that should have been imported before any text was
  written.

Each of these is a *collaboration* failure, not a prompt-writing
failure. The prompt text was probably fine against some interpretation
of the requirements. The requirements weren't shared.

## Where this module sits in the track

This module is deliberately placed near the end of the technical arc,
after you have:

- A role definition and scope contract (mod-101).
- A prompt-pattern vocabulary (mod-102).
- A method for writing a prompt specification from a product brief
  (mod-103).
- The cross-provider authoring toolchain (mod-104).
- A versioning and rollout discipline (mod-105).
- An evaluation discipline (mod-106).
- A safety and adversarial-robustness discipline (mod-107).
- A structured-output and tool-call authoring discipline (mod-108).
- An agent-authoring discipline (mod-109).

Each of those modules gave you one slice of the authored artifact.
This module threads them together into one document that peer roles
can read, challenge, sign, and depend on.

mod-111 (observability and incident review) then takes the review
cadence operationally — the prompt design doc is the artifact that
post-incident reviews refer back to when the question is "was this
behaviour authorised by the shipped prompt?"

## What this module will not teach you

Three legitimate adjacent crafts are deferred here because they are
owned elsewhere on the curriculum:

- **Product discovery.** How the PM figures out what feature to
  build is [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning)'s
  craft. This module teaches you to *collaborate* on the handoff;
  it does not teach you to run product discovery yourself.
- **Red-team programme ownership.** How the risk engineer designs a
  red-team programme, picks a harm taxonomy, runs a cohort, and
  reports to governance is [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)'s
  craft. This module teaches you to *attach findings as regression
  fixtures* and *escalate programme questions up*; it does not teach
  you to own a red-team programme.
- **Eval platform engineering.** How the eval engineer builds the
  eval harness, dataset pipeline, judge infrastructure, and release
  gates is [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)'s
  craft. This module teaches you to *author prompt-level eval* that
  plugs into that platform; it does not teach you to build the
  platform.

The pattern repeats across every peer — this role owns the prompt
artifact, defers the peer craft to the peer, and uses the design doc
as the shared boundary where the two meet.

## Summary

- A prompt that ships in a product feature is authored once, by one
  person, but reviewed by seven or more peer roles, each with veto
  authority over some slice.
- The carrier for that cross-functional conversation is a **prompt
  design doc** — an artifact that restates intent, specifies inputs
  and outputs, lists eval and safety work, and records sign-offs.
- The Brex / Anthropic prompt library / OpenAI Cookbook pattern is
  the public reference shape: a prompt treated as a *document* that
  non-authors can read and act on.
- Collaboration failures are what rolls prompts back after launch —
  intent drift, integration surprise, un-evaluable output contract,
  unattached red-team finding, legal / compliance ambush, persona
  voice mismatch. Each is prevented by a design doc the relevant
  peer signed before rollout.
- Chapter 02 builds the template. Chapters 03–07 walk the
  collaboration pattern with each peer. Chapter 08 runs the review.
  Chapter 09 reads the public industry reference material.
