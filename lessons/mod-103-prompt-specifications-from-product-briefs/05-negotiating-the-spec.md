# Negotiating the Spec with Product, Design, and Engineering

## Motivation

The spec from chapters 01–04 is not a Prompt Engineer solo artifact. It is a **cross-functional contract** that only survives contact with reality if the right peers have read it, pushed back on it, and signed on it. mod-110 drills the full peer-review protocol; this chapter is the more specific skill: *how to run the spec-authoring conversation with product, design, and engineering without silently shifting scope.*

The failure mode this chapter prevents is textbook. The PM asks for one thing; the Prompt Engineer hears a slightly larger thing; the spec gets authored to the larger thing; the eval target gets set to the larger thing; the prompt gets written, shipped, and six weeks later the PM says "wait, we never agreed to support that." Neither side is lying. The contract was never actually locked.

The move that prevents this is **locking the success-criteria contract before authoring the prompt text.** That contract is the terms on which the team agrees to call the feature "working." Once it's locked, scope changes have to go through a change-management door, not a hallway conversation.

## Who you negotiate with, and over what

Every spec section is a negotiation with a specific peer. Knowing *who* owns the pushback on each section lets you route questions efficiently.

| Spec section | Primary peer | What they will push back on |
|---|---|---|
| Task statement | Product (`ai-augmented-product-manager`) | Framing; what counts as "the task"; scope lines. |
| User-intent frame | Product + Design | Whose job this is; what success looks like from the user's seat. |
| Input-variability map | Product + Engineering | What the system will actually receive; retrieval / envelope shape. |
| Expected outputs | Design + Engineering | UI fit; validator contracts; degenerate-case policies. |
| Structured-output schema | Engineering (`applied-ai-engineer`, `context-engineer`) | Types; versioning; downstream consumption. |
| Failure-mode inventory | Risk (`ai-risk-engineer`) + Engineering | Policy coverage; validator reach; incident history. |
| Success criteria | Eval (`ai-eval-engineer`) + Product | Business-metric linkage; eval instrument validity. |

Two patterns that follow from this table:

- **Do not negotiate everything with the PM.** The PM owns the task statement and the user-intent frame. The schema is engineering's call; the failure-mode safety rows are risk's call; the eval instrument is eval's call. Taking every section back to the PM is slow and often produces a weaker spec.
- **Do not negotiate without a draft.** Walking into a review with "what do you think the task is?" is a scope-leak. Walking in with a written draft and *specific* questions is a scope-anchor. The draft from chapter 02 is what you bring to the conversation.

## The three conversations

The spec negotiation typically happens as three distinct conversations — not one meeting. Running them as one meeting is the single most common authoring mistake.

### Conversation 1 — with product (task + intent + success criteria)

The questions to walk in with:

- "My one-paragraph task statement is this. Is this the task you want this feature to do?"
- "My Jobs-To-Be-Done framing is this. Does this match the user you're building for?"
- "Your success metric was <business metric>. I'm proposing to translate that to <prompt-eval metric>. Agree?"
- "These are the non-goals I inferred. Did I miss anything you'd call out of scope?"
- "These are the inputs I'm planning to support. Any you want added, or any you'd drop?"

What to watch for in the PM's answers:

- **"And it should also …" expansions.** Every expansion is a new line in the input-variability map or a new section in the task statement. Write them down live; do not nod along verbally and reconstruct from memory.
- **"Users will know not to …" assumptions.** These are hidden non-goals. Promote them to explicit rows in the failure-mode inventory.
- **Business-metric drift.** The PM may push back on your translation from business to eval metric ("30% adoption" to "70% golden-set acceptance") because they've linked business metrics to a different thing. Resolving this translation is the single most important move in the conversation.

End the conversation with:

- A revised task statement, intent frame, and candidate success criteria, all written down.
- A short list of open questions for conversations 2 and 3.
- A date by which the PM will sign the task statement and success criteria *as a contract* — not approve, not "look over." Sign.

### Conversation 2 — with design (outputs + degenerate-case policies)

The questions to walk in with:

- "Here's the output schema I'm drafting. These fields map to these UI elements. Do the lengths, enumerations, and types fit the mock?"
- "The happy-path output is specified. What does the UI show in each of these degenerate cases: empty input, over-length input, refused input, escalated input, timed-out input, error from upstream?"
- "Which failure modes are user-visible (the UI says something) vs. silent (the system handles it, the user sees nothing different)?"
- "Is there a 'copy of record' for the voice / tone we want? If so, can I link to it from the spec?"

What to watch for:

- **Designers often have *better-named* degenerate states than you do.** Use their names in the spec.
- **"We haven't designed that state yet" answers.** The spec can be authored with "<design TBD>" rows, but they are a blocker on ship — track them.
- **The output schema fits the mock, but the mock doesn't yet cover the degenerate cases.** This is a design task you've now surfaced; name the artifact that will deliver it (an updated Figma frame, an interaction note) and the owner.

End the conversation with:

- The output schema confirmed or revised.
- Each degenerate-case policy either confirmed or routed to a specific design task.
- The voice/tone reference link added to the spec.

### Conversation 3 — with engineering (schema + envelope + validators + failure handling)

The questions to walk in with:

- "Here's the output schema. Can you compile this to the type you want (Pydantic / Zod / typed response)? Any constraints we should bake in (max lengths, enums)?"
- "Here's the input shape. Where is it coming from — direct user input, upstream retrieval, memory, tool output? Which of those parts are already stable interfaces, and which are still moving?"
- "Of the failure modes I've named, which do you want caught by the schema validator, which by application code, which by the prompt, which by monitoring?"
- "What's the retry policy? Is there a fallback (smaller model, canned response) when the prompt fails?"
- "What's the latency budget and what's the token budget? What's the rate-limit profile?"

What to watch for:

- **Schema disagreements that look stylistic but encode behaviour.** "Should `confidence` be an enum or a float?" is not a style question; enums force the model to commit, floats let it hedge.
- **"The envelope will give you X" promises that aren't yet real.** Note which envelope pieces are *promised* vs. *shipped*; the spec names the contract, not the roadmap.
- **Latency budgets that constrain the pattern choice.** If you have 2s end-to-end and three provider calls budgeted, decomposition into a 5-call chain is off the table — document this in the chapter-06 decision.
- **"Who owns rolling this back if it breaks?" question.** The engineer owns the ship-mechanics; the Prompt Engineer owns the rollback trigger (which eval regression counts as "roll back now"). Agree on both.

End the conversation with:

- Schema confirmed and versioned.
- Failure-mode routing table (prompt / validator / app code / monitoring) agreed.
- Latency, token, and cost budgets numeric.
- Rollback trigger named.

## Locking the success-criteria contract

The success-criteria contract is the single most important artifact out of the negotiation. It is also the easiest to leave soft.

A good success-criteria contract has four properties:

1. **Numeric.** Every criterion has a pass threshold expressed as a number. "Accuracy >= 0.9 on G1" not "accuracy is high on G1."
2. **Dataset-anchored.** Every criterion names *which* eval set it applies to. G1 = the 80-item historical golden; G2 = the 30-item refusal set; G3 = the 20-item adversarial frozen suite. No criterion floats free of a dataset.
3. **Linked to a business metric.** Each prompt-eval criterion names what business metric it is a surrogate for, so you can defend the choice when the business metric moves and the eval doesn't (or vice versa).
4. **Signed.** Product, engineering, and eval put their name on the contract. "Signed" can be a comment on a design doc, a PR review approval, a Slack ack — but it is a *named* ack, not inferred consent.

A signed contract makes scope creep *conspicuous*. When someone asks for "one more thing," the question "does this need a new eval criterion or a threshold change?" is a cheap, mechanical gate.

## Iteration without silent scope-shift

Specs change. A spec that never changes was either trivially small or is being ignored. The discipline is to make every change **explicit and reviewable**.

Four rules for iterating on a locked spec:

- **Changes to the task statement or success criteria require re-signing.** Treat these as amendments to a contract. The amendment lists what changed, why, and who signed.
- **Changes to the failure-mode inventory or input-variability map are PE-authored but peer-visible.** They trigger a note in the spec's change log but not a re-sign (unless the change implies a success-criteria change — which it often does).
- **Changes to the schema require engineering sign.** mod-108 enforces this because downstream code consumes the schema; "just adding one more field" is a breaking change.
- **Changes to the prompt text do not change the spec.** This is the most important rule. Prompt-text iteration (you tried a new exemplar; you reworded the restraining clause; you ported to a new provider) does not require a spec amendment. If a prompt-text change implies a spec change, *that* is the spec amendment, not the prompt text.

Keep the change log at the top of the spec. One line per change:

```
v0.1  2026-11-03  pe@team  initial draft, pre-review
v0.2  2026-11-05  pe@team + pm@team  signed task statement + success criteria
v0.3  2026-11-07  pe@team  expanded input-variability map (+ mixed-language)
v0.4  2026-11-10  pe@team + eng@team  schema v1.1, added confidence field
v1.0  2026-11-14  pe + pm + eng + eval  locked for ship
```

This log is ten minutes of discipline. It is the single artifact that answers "when did we agree to that?" in a disagreement.

## Spec-shift anti-patterns to watch for in yourself

The Prompt Engineer is often the one *causing* the silent scope shift, unintentionally. Recognise these patterns in your own authoring:

- **"The model does it anyway."** You notice the model handles non-English inputs gracefully, so you quietly expand the input-variability map. This is a scope expansion; it needs a PM sign.
- **"The prompt would be cleaner if it also did X."** Cleanness is not a scope reason. A clean prompt that solves a different problem is still not the prompt.
- **"The eval showed we could pass a harder bar."** The eval target is a product-eval-engineer contract; moving it up unilaterally invalidates the signed criteria. Move the bar through the amendment process.
- **"The engineer said the schema should be flexible."** Flexibility usually hides a scope expansion. If the schema has a free-form `notes` string that didn't exist in the signed schema, scope has expanded through the schema.
- **"The designer sketched a new state in the hallway."** Great — bring the sketch into the spec as a design-TBD row. It is not in scope until it is in the spec.

The negotiation skill is largely the discipline of *not* letting yourself drift and *not* letting other peers drift you unaware.

## A worked example: the Smart Reply negotiation

Three short conversation summaries that follow the drafts from chapters 02–04.

**With the PM (Conversation 1), 45 minutes:**

- Task statement confirmed in the first five minutes.
- JTBD frame revised: the agent is hiring the widget to "not look sloppy in reply-heavy days," not "to be faster." The PM's phrasing mattered — it surfaced that *pure speed* isn't the win metric.
- Success-criteria translation agreed: the 30% adoption business metric becomes a 70% draft-acceptability prompt-eval metric on the historical golden, with a 10% over-escalation cap. Signed by the PM over Slack with a link to the spec version.
- Two scope expansions surfaced: (a) "we should probably support internal notes too" — explicitly deferred to v2, named as non-goal. (b) "can you also detect sentiment?" — deferred, not in scope. Both got non-goal rows.

**With the designer (Conversation 2), 30 minutes:**

- Output schema confirmed. Minor change: `suggested_action` enum order changed to match the UI's chip order (send / edit / escalate).
- Degenerate-case policies clarified: on refusal, the widget shows a specific "we can't draft this — <reason> — <button: escalate>" state; the schema already carried the reason, confirmed.
- A design-TBD row was added: "What does the widget show when the model is slower than the latency budget?" The designer owned a follow-up with a mock by the next review.
- Voice reference: linked to the brand voice doc; the spec's restraining clause "use the brand voice in <house-style>" got replaced with a concrete URL.

**With the engineer (Conversation 3), 60 minutes:**

- Schema versioned at v1.0 and compiled to a Pydantic model. The engineer flagged that `draft_reply` should have an explicit `max_length=400` on the Python side, mirrored in the prompt.
- Failure-mode routing: F1 and F2 (file paths; comment count) are validator-caught. F3 (risk level on security diffs) is prompt + eval. F4 (generic commentary) is eval-only. F5 (over-refusal) is monitoring. F6 (injection) is prompt + mod-107 suite.
- Latency / cost: 2.5s p50 end-to-end; budget for one provider call, not a chain. This locked the chapter-06 decomposition decision to single-turn.
- Rollback trigger: if G1 draft-acceptability drops >5pp on the staged canary or over-escalation rate exceeds 15%, the engineer reverts. The Prompt Engineer owns the daily eval-run that produces the signal.

At the end of these three conversations, the spec is at v1.0 with four signatures and a locked success contract. Prompt-text authoring begins now.

## Common mistakes

- **Running the three conversations as one meeting.** Attempting to negotiate task statement, output schema, and failure routing in a single 30-minute call produces a spec with the wrong details locked and the right ones loose.
- **Signing the spec with a verbal "sounds good."** Three weeks later the recollection of "sounds good" will not match. Sign in writing, with a version tag.
- **Treating the spec as a Prompt Engineer notebook.** The spec is a shared contract. If peers don't open it, don't comment on it, don't read it, it's not doing its job.
- **Negotiating the prompt text instead of the spec.** The prompt text is the author's craft; the spec is the team's contract. Wording-level negotiation on the prompt text is a sign the spec didn't carry the weight.
- **Deferring the safety and risk peer until after ship.** Safety-row content in the inventory needs `ai-risk-engineer` sign for features where regulation, PII, or policy matters. Looping them in on ship-day is too late.
- **Confusing "scope creep" with "spec growth."** The spec grows as you learn. Scope creep is unsigned growth. Signed growth is a feature.

## Scope-boundary reminder

- **Task statement and success criteria** are co-signed by product and the Prompt Engineer. The PM owns the task; you own the spec translation.
- **Output schema** is co-signed by engineering and the Prompt Engineer. You propose; engineering wires.
- **Failure-mode inventory safety rows** are co-signed by risk; the Prompt Engineer owns the inventory, risk co-owns the safety-relevant portion.
- **Eval instrument** is owned by `ai-eval-engineer`; the Prompt Engineer owns the pass thresholds *per eval set*, not the eval infrastructure.
- **Design states** are owned by the designer; the spec names them, the designer defines them.

## Summary

- The spec is a cross-functional contract; authoring it is three distinct conversations with product, design, and engineering — not one meeting.
- Walk in with a draft and specific questions; walk out with signed decisions and a shrinking question list.
- The success-criteria contract must be *numeric, dataset-anchored, business-metric-linked, and signed.* Without it, scope creep is invisible.
- Iteration is explicit: task-statement and success-criteria changes require re-signing; failure-inventory changes are peer-visible; schema changes require engineering sign; prompt-text changes do not require spec amendments.
- A versioned change log at the top of the spec is the single artifact that resolves "when did we agree to that?"
- The negotiation skill is mostly the discipline of refusing to expand the spec silently — both from peers and from yourself.
