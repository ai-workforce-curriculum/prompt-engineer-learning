# exercise-03: Lateral Path Decision Tree

**Estimated effort:** 2 hours

## Objective

Convert chapter 03's eight lateral paths into a *personal* decision tree: which lateral is the right next move for you, which is wrong-fit, and which is worth keeping open but not actively pursuing. The output is a short decision memo you can carry into career conversations — not a theoretical table of possibilities.

Reinforces chapter 03 (lateral paths). Builds on exercise-01 (market map) because real pay and segment evidence changes the tradeoffs.

## Prerequisites

- Finished chapter 03 of this module.
- Ideally, completed exercise-01 so you have segment-specific evidence to lean on.
- About 90 minutes of uninterrupted thinking / writing time.
- Honest willingness to answer the self-assessment questions below. The exercise is not useful if you fudge the answers.

## Steps

1. **Run the three self-tests from chapter 03.** For each of the eight laterals (A: PM, B: applied-AI, C: context, D: eval, E: risk, F: agent safety, G: fine-tuning, H: enablement-lead), answer in `notes/03-lateral-decision.md`:
   - **Craft-shape stickiness:** which of the three craft shapes (authoring judgement / measurement discipline / behaviour shaping) is most stuck to you? Rank them 1–3.
   - **The target-role test:** the specific test chapter 03 gives for each lateral (write the pre-spec document, build the production shell, sketch the envelope, run the LLM-as-judge disagreement writeup, sketch a red-team programme, write agent-safety paper opinions, run an SFT comparison, author an internal-upskilling plan). For *each* lateral, note whether you have done the test, would enjoy doing the test, or would dread doing the test. Three-way answer only.
   - **The culture-shift distance:** how far is your current working context from the target role's family? Mark each lateral as `near` (same family or adjacent), `medium`, or `far` (new family / new sub-org / substantial new technical foundation).

2. **Build the decision tree.** In `notes/03-lateral-decision.md`, lay the eight laterals out as a decision tree with these branch points:
   - *First branch — primary craft stickiness.* Group laterals by which craft they most reward (authoring → A, H; measurement → D, E; behaviour-shaping → C, F; applied / envelope → B, C, G).
   - *Second branch — enjoyment of the target-role test.* Keep only laterals you marked "would enjoy" or "have done and enjoyed."
   - *Third branch — culture-shift distance.* Keep only laterals at a culture-shift distance you are willing to invest in.
   The surviving set at the bottom of the tree is your *actionable* lateral shortlist — usually 1 to 3 roles.

3. **Pressure-test the shortlist against exercise-01 market evidence.** For each lateral on the shortlist:
   - Pull 3–5 postings for the target role from your exercise-01 sample (or run a mini-sample if the target role was outside your cohort).
   - Note the pay-band and remote-posture shape of those postings vs. the Prompt Engineer postings in the same sample.
   - Note the apparent demand (how many postings in your sample). Weak demand for an otherwise-right lateral is a timing signal, not a rejection — keep the lateral but note "not now."

4. **Write a single-page decision memo.** `notes/03-lateral-memo.md`, 300–500 words, addressed to yourself a year from now. The memo answers three questions:
   - *Which lateral is my next move* (or "stay in Prompt Engineer and go deeper" — a legitimate answer)?
   - *Why* — grounded in craft-shape stickiness and target-role test enjoyment, not in title aesthetics or pay numbers alone.
   - *What is the first move* — the specific project, skill, portfolio piece, or conversation that would advance the lateral.

5. **Identify the "keep open but not active" shortlist.** Not every ruled-out lateral is permanently off the list. Mark 1–2 laterals as "keep open" — the ones you might re-evaluate in 18–24 months. For each, name a *trigger condition* that would re-open the question (e.g., "if I spend a year on project-103 and the eval work feels like the most interesting part, re-evaluate D").

6. **Sanity-check.** Hand your decision memo to someone who knows you professionally (a manager, a mentor, a peer) and ask: *"Does this match what you would predict I'd pick?"* Capture their reaction in `notes/03-lateral-reaction.md`. The point is not to seek approval; it is to catch obvious self-deception.

## Acceptance criteria

- `notes/03-lateral-decision.md` has the self-test matrix for all eight laterals, filled honestly.
- The decision tree reduces the eight laterals to an actionable shortlist (1–3 roles).
- Each shortlisted lateral is pressure-tested against exercise-01 market evidence.
- `notes/03-lateral-memo.md` is a tight 300–500 word decision memo that names the next move, the reasoning, and the first concrete step.
- At least one "keep open" lateral has a named trigger condition.
- `notes/03-lateral-reaction.md` captures a second-party reaction (even if their reaction is "agreed, no notes").

## Stretch goals

- **Interview a practitioner in the lateral target role.** 30 minutes, open-ended. Ask them: what surprised them about the role vs. what they expected, what skills they wish they had developed before switching, what they would tell someone considering the move. Add their answers as a quoted section at the bottom of `notes/03-lateral-memo.md`.
- **Simulate the lateral for a weekend.** Pick a weekend-sized project that feels like a day in the lateral target role (e.g., build a small eval harness if D; sketch a red-team programme for a public feature if E; run an SFT experiment if G). Did the day energise you or drain you? One-paragraph reflection goes into `notes/03-lateral-memo.md`.
- **Draft a 12-month plan.** If the lateral requires non-trivial new skills, sketch a 12-month learning plan — which external curricula, which internal projects, which writing / speaking outputs would mark progress. Compare the plan effort to the lateral's expected payoff. If the plan feels crushing, ask whether a different lateral would reach similar outcomes with less investment.
- **Write the reverse memo.** For your top shortlisted lateral, write a one-page memo arguing *against* the move. Which of the counter-arguments are real risks and which are rationalisations? Deliberately steelmanning the opposite case is the fastest way to see whether your decision is robust.
