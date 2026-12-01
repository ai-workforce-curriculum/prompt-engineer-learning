# exercise-03: Scope Negotiation with PM, Design, and Engineering

**Estimated effort:** 3 hours

## Objective

Rehearse the three-conversation spec-negotiation protocol from chapter 05 against the spec you authored in exercise-01 (and hardened in exercise-02). Produce the three conversation agendas, run them with real peers if possible or with role-playing stand-ins otherwise, capture the decisions and the open questions, and lock the signed success-criteria contract. Leave the artifact a cross-functional reviewer could inherit with no further briefing.

Reinforces chapter 05 ("Negotiating the Spec with Product, Design, and Engineering"). Feeds forward into mod-110 (full peer-review protocol), mod-105 (registry sign-off), and every capstone project.

## Prerequisites

- Exercise-01 and exercise-02 complete.
- Access to peers in the three target roles — ideally real colleagues (`ai-augmented-product-manager`, a designer, an `applied-ai-engineer` or `llm-application-developer`). If real access is not available, use a role-playing stand-in: another learner, a model you prompt to play the role, or your future self reading the spec with that lens.
- Willingness to record the conversations (with consent) or take detailed notes in real time.

## Steps

1. **Pre-conversation: author three agendas.** In `notes/03-agendas.md`, draft a one-page agenda for each of the three conversations from chapter 05. Each agenda has:
   - The *goal* of the conversation (what decision must be locked before you leave).
   - The specific questions you will walk in with — use the four to six questions from the chapter as the starting template, and add 2–3 of your own tailored to your feature.
   - The *artifacts* you will bring: the draft spec section(s), the brief-to-spec diff from exercise-01, the failure-mode inventory from exercise-02.
   - The *decisions* you need by the end (contrast with "nice to have").
   - A preview of the sign artifact (what does "signed" look like for this conversation — a reply in Slack with a version tag, a comment on the design doc, a PR approval).

2. **Conversation 1 — product (task + intent + success criteria).** Run the conversation. Capture in `notes/03-conv1-product.md`:
   - Revised task statement and user-intent frame (track changes against the exercise-01 version).
   - Agreed business-to-eval metric translation. State explicitly which prompt-eval metric is a surrogate for which business metric.
   - Any scope expansions the PM asked for — mark each as "accepted (added to spec v0.2)," "deferred to v2," or "declined (added to non-goals)."
   - Any assumptions you flagged that the PM confirmed or revised.
   - The sign artifact: pasted Slack ack / review comment / written sign.

3. **Conversation 2 — design (outputs + degenerate-case policies).** Run the conversation. Capture in `notes/03-conv2-design.md`:
   - Output schema confirmed or revised. Note which UI elements map to which schema fields.
   - Each degenerate-case state — empty input, over-length input, model refusal, escalation, upstream error, latency timeout — with its UI policy.
   - Open design-TBD rows: states not yet designed, with an owner and date.
   - Voice / tone reference link added to the spec.
   - Sign artifact.

4. **Conversation 3 — engineering (schema + envelope + validators + failure handling).** Run the conversation. Capture in `notes/03-conv3-engineering.md`:
   - Output schema compiled to engineering's chosen type (Pydantic / Zod / typed response). Capture the type signature or file path.
   - Input envelope: which inputs are stable interfaces, which are moving targets, which are owned by `context-engineer` / `rag-engineer` peers.
   - Failure-mode routing table (prompt / validator / app-code / monitoring) agreed row-by-row for your inventory.
   - Latency, token, and cost budgets as specific numbers.
   - Retry policy, fallback behaviour, and rollback trigger (which eval regression counts as "roll back now").
   - Sign artifact.

5. **Produce the locked success-criteria contract.** In `spec/03-success-contract.md`, write the final locked contract. It must be numeric, dataset-anchored, business-metric-linked, and signed by at least three of {PM, designer, engineer, eval peer}. Each row: `metric_name | eval_set_id | pass_threshold | business_metric | signatories`. The contract is the artifact the rest of the module operates against.

6. **Update the spec and bump the version.** Apply all the changes from the three conversations to `spec/01-prompt-spec.md`. Bump the version to v1.0 (if it was below) or the next appropriate semver. Update the change log at the top of the spec with one line per change — version, date, author, and the one-line summary.

7. **Produce a scope-shift register.** In `notes/03-scope-shifts.md`, list every scope change that happened during the three conversations. For each: direction (expansion / contraction), source peer, reason, cost (added eval cases? new failure modes? new schema fields?), and the signature that approved it. The register is the artifact that proves scope did not silently shift.

8. **Write the retrospective.** In `notes/03-retro.md`, 4-6 paragraphs on:
   - Which section of the spec moved the most during negotiation (and why).
   - Which peer pushed back the hardest and which spec section their push-back strengthened.
   - At least one scope-shift you *caught yourself* making during a conversation — the kind chapter 05's "anti-patterns to watch for in yourself" section names. Acknowledging these is the skill.
   - Which chapter-05 anti-patterns you triggered and corrected (or didn't).
   - What you would do differently with the same feature next time.
   - If you used role-playing stand-ins: how the stand-in failed to reproduce a real conversation, and what signal you're missing.

9. **Rehearse the amendment path.** Author one-page in `notes/03-amendment-protocol.md` describing *how* a future change to the spec will be made. Who signs on what. What amendments trigger a re-sign vs. a change-log entry. Where the amendment history lives. This is the discipline that keeps the contract durable past ship day.

## Acceptance criteria

- `notes/03-agendas.md` has three agendas, each with goal, questions, artifacts, decisions, and sign artifact preview.
- Three conversation notes exist, each with revised spec content, open items, and sign artifacts (or a dated commitment-to-sign if sign is still pending).
- `spec/03-success-contract.md` has a numeric, dataset-anchored, business-linked, signed success-criteria contract.
- `spec/01-prompt-spec.md` is at v1.0 (or appropriate semver) with a change log naming every change from the three conversations.
- `notes/03-scope-shifts.md` has one entry per scope change with the five required fields (direction, source, reason, cost, signature).
- `notes/03-retro.md` names at least one scope-shift the author caught themselves making, and at least two chapter-05 anti-patterns the author recognised in their own behaviour.
- `notes/03-amendment-protocol.md` names the re-sign triggers, change-log triggers, and amendment-history location.

## Stretch goals

- **Run each conversation twice — with and without the draft spec.** In a stand-in setting, first run conversation 1 pretending you did not bring a draft spec. Record how long it takes, what decisions are lockable, and which scope ambiguities surface. Then re-run with the draft spec. The delta is the empirical case for "always walk in with a draft."
- **Interview a real cross-functional partner on their experience of prompt-feature negotiations.** 20-minute interview with a PM, designer, or engineer who has worked on an LLM-powered feature. Capture: what spec sections they wish authors brought, what they wish authors asked, what signs they would consider "signed." Use the answers to refine your agendas.
- **Translate conversation 3 (engineering) into a mod-110 prompt-design-doc review.** mod-110's deliverable is a cross-functional design doc; here you have the conversation transcript and the decisions. Compile them into the mod-110 template and peer-review the doc. The exercise front-loads mod-110's work.
- **Map your scope-shift register to the mod-105 registry change-note template.** Each shift becomes a prospective registry change note. This is practice at the mod-105 cadence.
- **Run a tabletop "incident retro" against the signed success contract.** Imagine the feature shipped and three weeks in, the business metric drops. Walk through which eval metric would have caught it, which signed clause of the success contract is being violated, and which conversation to go back to. mod-111 drills the live version; here it is a tabletop exercise.
