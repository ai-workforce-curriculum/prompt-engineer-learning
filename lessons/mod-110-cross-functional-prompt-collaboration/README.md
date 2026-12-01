# mod-110-cross-functional-prompt-collaboration: Cross-Functional Prompt Collaboration

**Estimated effort:** 12 hours

A prompt is authored once, by one person, and reviewed by seven or
more peer roles with veto authority over some slice. This module
builds the single artifact that makes that collaboration tractable
— the **prompt design doc** — and walks the pairwise collaboration
patterns with each named peer. By the end you will have authored a
twelve-section design doc, run it through a peer review, captured
sign-offs, and read the public industry reference material the
review discipline descends from.

This is deliberately placed near the end of the technical arc.
mod-103 taught you to write a prompt spec, mod-105 taught you to
version it, mod-106 taught you to evaluate it, mod-107 taught you
to harden it, mod-108 taught structured output and tool-call
authoring, mod-109 taught agent and persona authoring. This module
threads them together into one document peer roles can sign.

## Learning objectives

- Author the **prompt design doc** template — intent / scope,
  prompt text + variants, eval plan, safety review, structured-
  output contract, cross-functional sign-offs — and run one
  through peer review with product, design, applied-AI
  engineering, eval, risk, and legal peers.
- Collaborate with [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning)
  (peer, level 30, AI Workforce) on product-feature intent — PM
  owns the product decision; this role owns the prompt artifact
  and its contract.
- Collaborate with [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
  (peer, level 30) and [`llm-application-developer`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
  (level 20) on the shipped feature — prompt artifact to feature
  integration — and run the token-budget conversation with
  [`context-engineer`](https://github.com/ai-engineering-curriculum/context-engineer-learning)
  (peer-up altitude, level 30).
- Collaborate with [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
  (peer, level 30) on the eval harness — prompt-level eval
  (owned here) plugs into the eval platform (owned there).
- Collaborate with [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
  (peer, level 25) on red-team findings — attach confirmed
  findings as regression fixtures; escalate programme questions
  up.
- Collaborate with content / design peers on persona voice and
  user-facing copy; with legal / compliance partners on
  disclosure strings and content-policy prompts (depth defers to
  legal; this role authors the prompt text under their guidance).
- Study public industry prompt-engineering practice — Brex's
  prompt-engineering guide, the Anthropic prompt library, OpenAI
  Cookbook, public writeups from product teams — as the reference
  shape of the collaboration pattern.

## Chapters

1. [Why Prompt Work Is Cross-Functional](01-why-prompt-work-is-cross-functional.md) —
   who sits around the prompt, what each peer brings, and what
   breaks when the shared artifact is missing.
2. [The Prompt Design Doc Template](02-the-prompt-design-doc-template.md) —
   twelve fixed sections, one named signer per section, a minimal
   worked example.
3. [Collaborating With the AI-Augmented Product Manager](03-collaborating-with-product-management.md) —
   intent restatement, feasibility read, the three negotiation
   moves, the PM-first decisions.
4. [Collaborating With Applied-AI, LLM Application Developer, and Context Engineer](04-collaborating-with-engineering-and-context.md) —
   the integration handoff, the token-budget conversation, the
   three joint failure modes.
5. [Collaborating With the AI Eval Engineer](05-collaborating-with-ai-eval-engineer.md) —
   prompt-level eval plugs into the eval platform; the release
   gate as a shared control.
6. [Collaborating With the AI Risk Engineer](06-collaborating-with-ai-risk-engineer.md) —
   red-team findings to regression fixtures; the finding → fixture
   → fix cycle; the three programme-level escalations.
7. [Collaborating With Content / Design and Legal / Compliance](07-collaborating-with-content-design-and-legal.md) —
   persona voice and user-facing copy; disclosure strings and
   content-policy prompts authored under legal guidance.
8. [Running the Peer Review and Sign-Off](08-running-the-peer-review-and-sign-off.md) —
   the 90-minute review ritual, the sign-off record, the four
   voting outcomes, the escalation paths.
9. [Public Industry Prompt-Engineering Practice](09-public-industry-prompt-practice.md) —
   Brex, Anthropic Prompt Library, OpenAI Cookbook, OpenAI Model
   Spec, Claude's Constitution, Husain / Yan / Huyen, and the
   provider / prompt-ops documentation.

## Exercises

- [exercise-01](exercises/exercise-01-prompt-design-doc-template-and-peer-review.md) —
  author a prompt design doc end-to-end and run it through a peer
  review.
- [exercise-02](exercises/exercise-02-collaboration-script-with-ai-augmented-product-manager.md) —
  the PM intake script, the restated-intent memo, and the
  feasibility read.
- [exercise-03](exercises/exercise-03-integration-handoff-with-applied-ai-and-context-engineer.md) —
  the one-page handoff memo to applied-AI, app developer, and
  context engineer; the token-budget negotiation.
- [exercise-04](exercises/exercise-04-red-team-finding-to-regression-fixture-with-ai-risk-engineer.md) —
  take a confirmed red-team finding through fixture, fix, and
  registry entry.
- [exercise-05](exercises/exercise-05-public-industry-prompt-practice-reading-ledger.md) —
  build the public-industry reading ledger you carry through the
  rest of the track.

## Labs and quizzes

The `labs/` and `quizzes/` directories are scaffolded for future
long-form hands-on and knowledge-check content. Current coverage
lives in the chapters and exercises above.

## Resources

See [resources.md](resources.md) for the curated external
references cited across this module.
