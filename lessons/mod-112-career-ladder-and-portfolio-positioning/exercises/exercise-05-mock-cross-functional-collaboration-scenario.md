# exercise-05: Mock Cross-Functional Collaboration Scenario

**Estimated effort:** 2 hours

## Objective

Run a self-timed mock of the *cross-functional collaboration scenario* from chapter 04 — the interview round that reliably separates specialist candidates from generalists who happen to know some prompt patterns. The signal in this round is your ability to locate tension on the scope contract (mod-101) rather than in personalities, name the decision procedure, and produce the written artefacts a real resolution would require.

Reinforces chapter 04, section 5 (cross-functional collaboration) and ties back to mod-101 (scope contract) and mod-110 (cross-functional prompt collaboration).

## Prerequisites

- Finished chapter 04 of this module.
- Finished mod-101 (the scope contract) and mod-110 (cross-functional collaboration).
- Access to a stopwatch and a document editor.

## Steps

1. **Pick one scenario from the set below.** Do not read all three first — pick blind, or have someone else pick for you.

   **Scenario A — PM wants to ship past the eval.** The PM you work with wants to ship a new AI feature next Tuesday. The eval you ran shows a 12-point regression in refusal-faithfulness vs. the previous feature baseline, on a safety-sensitive subcategory. The PM argues the regression is "edge case" and that user research shows the new feature's upside outweighs it. Launch meeting is Monday morning. How do you handle this?

   **Scenario B — Applied-AI engineer wants the safety clause in code.** The applied-AI engineer on your team wants to move the refusal-trigger logic from the prompt into application code — a hard-coded blocklist that runs before the prompt is sent. Their reasoning is that the prompt-based refusal is "unreliable." Your reasoning is that the blocklist will fragment the refusal story and create a maintenance nightmare over time, and that the real fix is a tighter instruction-hierarchy framing in the prompt. The architecture-review meeting is tomorrow. Resolve it.

   **Scenario C — Legal hands you new disclosure wording that conflicts with content design.** Legal has reviewed the feature and handed you new wording for the EU AI Act Article 50 disclosure that has to appear in the model's first response of every session. The wording is 40 words long and clumsy. Content design has already authored the UX copy for the feature and the new disclosure will push their copy below the fold. Legal cannot soften the wording further; content design is unhappy. You own the prompt that produces the disclosure. Launch is in 10 days. Walk through the next 72 hours.

   **Scenario D — Incident, hour 0.** A user has posted screenshots on social media of a harmful output from a feature you own. The screenshots look real; the trace system confirms the output shape matches your feature. The incident commander (an SRE) has stood up a channel and is pulling in roles. You are the prompt engineer on-call. Walk through the first 24 hours — specifically your prompt-slice responsibilities.

2. **Set a 30-minute timer.** Do not write a prompt or a code snippet. Instead produce three artefacts in a shared document (`notes/05-scenario-X.md`), narrating out loud as you go:

   - **Artefact 1 — Stakeholder map.** Who is involved? What is each person's role, what artefact do they own, what is their likely incentive? Include yourself. Name roles by their curriculum names (`ai-augmented-product-manager`, `applied-ai-engineer`, `ai-risk-engineer`, `context-engineer`, etc.) wherever possible.

   - **Artefact 2 — Scope-contract locate.** Use mod-101's scope-contract framework: which row of the scope contract does the tension sit on? Which rows are co-owned, which defer sideways, which are out of scope? This is where the interview signal comes from — if you can locate the tension cleanly, the resolution often writes itself.

   - **Artefact 3 — Decision procedure.** A numbered procedure, 3–7 steps, each step naming: *who decides*, *who is consulted*, *what artefact is produced*, *what is the deadline*. This is the sentence pattern from chapter 04 ("a prompt-change RFC, routed to PM for sign-off, to risk engineer for review, to content design for the disclosure language"). Make every step name an *artefact*.

3. **Stop the timer and record a 3-minute summary.** Playback is optional, but recording forces you to say the resolution out loud the way you would in an interview.

4. **Score against chapter 04's probes.** `notes/05-scenario-X-review.md`, 300–500 words, scoring:
   - Did you name roles by curriculum title rather than person? ✅ / ⚠️ / ❌
   - Did you locate the tension on the scope contract, or in personalities? ✅ / ⚠️ / ❌
   - Did you produce a decision procedure, or a conversation description? ✅ / ⚠️ / ❌
   - Did every step of the decision procedure name an artefact and a deadline? ✅ / ⚠️ / ❌
   - Did you avoid over-asserting prompt-authority *or* under-asserting? Flag any place in the recording where you did either.

5. **Steel-man the counterparty.** The failure mode in this round is "I'm right and they're wrong." For your chosen scenario, write a one-paragraph argument *from the counterparty's perspective* making the strongest case for their position. If you can't write it convincingly, your proposed resolution is probably weaker than you think.

## Acceptance criteria

- One scenario attempted under a strict 30-minute timer.
- Three artefacts produced: stakeholder map, scope-contract locate, decision procedure.
- Every role named in the scenario appears in the stakeholder map with a curriculum-track name.
- Every step of the decision procedure names a specific artefact and a deadline.
- A 3-minute verbal summary was recorded and played back once.
- `notes/05-scenario-X-review.md` scores honestly against chapter 04's probes (at least one ⚠️ or ❌ is expected).
- A steel-man paragraph exists for the counterparty.

## Stretch goals

- **Do a second scenario.** Pick one of the three unused scenarios and re-run. Compare which parts of your approach were scenario-specific and which generalised — the generalisable parts are the ones to rehearse before a real loop.
- **Ask a peer to roleplay.** Have someone play the counterparty (PM, applied-AI engineer, legal, incident commander). Run the 30-minute timer live. The dynamic is sharper than a solo mock because the counterparty will push back in ways you did not script. Capture the parts of their pushback you were unprepared for.
- **Write the post-mortem.** For scenario A, B, or C, imagine the decision procedure was followed and the resolution shipped. Three weeks later, something has gone wrong. Write a 1-page post-incident retrospective (mod-111 shape) identifying whether the original resolution missed something. If yes, revise the decision procedure.
- **Map every scenario to the public industry.** For each of the four scenarios, find a public writeup of a real incident or decision that resembles it — a product launch retrospective, a published incident, an engineering blog post, a Hacker News discussion. What did the real team do? Where does your decision procedure agree and where does it diverge?
