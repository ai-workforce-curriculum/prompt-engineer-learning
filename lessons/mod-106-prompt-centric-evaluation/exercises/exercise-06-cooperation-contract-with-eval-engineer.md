# exercise-06: Cooperation Contract With `ai-eval-engineer`

**Estimated effort:** 2 hours

## Objective

Author the one-page cooperation contract from chapter 07 for one real (or realistic) feature. Name the eval surface this role owns, the platform capabilities deferred to `ai-eval-engineer`, the incident-to-fixture handoff, the judge-model swap behaviour, and the escalation paths. At the end you have a document that can be signed off by both peers and reviewed quarterly.

Reinforces chapter 07 ("The Cooperation Contract With `ai-eval-engineer`"). Builds on all prior exercises because the contract references the artifacts they produced.

## Prerequisites

- Finished chapters 01 (role boundary), 07, and ideally 08 (write-up).
- The eval surface from exercises 01, 02, 03, 05 (goldens, pairwise rubric, sweep config, regression set) committed to a repo. If any are placeholders, the contract will list them as "in progress" and that is fine.
- A named peer (real or imagined, inside your organisation). The contract is a two-party document; if there is no real `ai-eval-engineer` on your team, imagine one with a plausible scope — this exercise still lands.

## Steps

1. **Read the five deferrals** in chapter 07 again:
   - Judge-vs-human calibration at scale.
   - Online eval.
   - Eval-gated CI/CD platform work.
   - Drift tracking.
   - Statistical rigour (bootstrap CIs, power analysis).
   For each, pre-write a one-line answer to: "what does this feature actually rely on from the platform today, and what does the Prompt Engineer do when it fires?"

2. **Draft the contract** at `cooperation/<feature>-eval-contract-v1.md` using the chapter-07 seven-section template:
   1. Feature name and owners (Prompt Engineer primary + backup; named eval-engineer peer).
   2. Eval surface owned by this role — links to goldens, regressions, pairwise rubric, sweep config, write-up (chapter 08 output).
   3. Platform capabilities this feature relies on — one row per capability, with owner and location.
   4. Incident-to-fixture handoff — reference mod-111 + chapter 06.
   5. Judge model — current ID, swap behaviour.
   6. Escalation paths — borderline-delta escalation, drift-alert pager path, fixture-removal disagreement.
   7. Review cadence — quarterly, next date, who signs.

3. **For each of the four capabilities this role keeps** (chapter 07 — golden-set authoring, rubric authoring, ship/don't-ship decision, fixture content authoring), add a one-line note explicitly asserting it stays with the Prompt Engineer. The role-boundary module (mod-101) teaches that an un-asserted boundary erodes; this is the eval-specific instance.

4. **Name a concrete escalation scenario** for each of the three escalation paths in section 6:
   - **Borderline delta:** a specific pass-rate drop that is within 1.5σ of the noise floor. What do you do? Who do you page? In what SLA?
   - **Drift alert:** your drift dashboard pages you. What is the runbook? Who confirms the drift is real? What is the "it is drift, not quality" vs "it is quality, write a prompt change" divergence?
   - **Fixture removal disagreement:** you want to retire a fixture; the eval engineer says no. What does the escalation look like? Who is the staff-level tie-breaker?
   Write each as a 2–3 sentence scenario.

5. **Draft one quarterly-review agenda** at the bottom of the contract: the four or five bullets the two peers walk through in the quarterly sync. Example bullets: eval surface drift, platform capability changes, judge-model status, open incident fixtures, write-up cadence check.

6. **Have the contract reviewed** — if you have a colleague playing the eval-engineer peer, walk them through it. If not, simulate: read the contract back aloud as if you were the peer. Where does the contract say "the platform will do X" without naming when, where, or how? Those are the tightening spots.

7. **Revise once based on the review** and commit as `v1`. Future quarterly updates bump the version.

8. **Add a reference entry in the feature's README** pointing to the contract. A contract that is not discoverable from the feature's entry point is a contract that nobody re-reads.

## Acceptance criteria

- `cooperation/<feature>-eval-contract-v1.md` exists with all seven chapter-07 sections populated.
- Section 2 links to real artifacts from exercises 01, 02, 03, 05.
- Section 3 names *all five* of the chapter-07 deferrals and classifies each as "in use today," "planned," or "not applicable to this feature," with a short why.
- Section 4 explicitly asserts the four capabilities this role keeps.
- Section 6 includes three concrete escalation scenarios, each with a path, a named owner, and an SLA.
- A quarterly-review agenda exists at the bottom; the next review date is set.
- The contract is one page in a reasonable viewer — a reviewer reads it in five minutes.
- The contract is linked from the feature's primary README.
- Both peers have signed (literally, if colleagues; otherwise, a note on the sign-off intent).

## Stretch goals

- **Second-feature contract.** Author contracts for two features in the same team. Compare the five-deferral section side-by-side; identify which platform capabilities appear once (one-off) and which appear across both (true platform surface). That is a conversation to have with your eval-engineer peer about where to invest.
- **Mod-101 cross-reference.** Pull the role-boundary language from mod-101 chapter 03. Where does your contract agree with that boundary and where does it tighten / loosen it? Any tightening deserves a one-sentence justification; any loosening deserves two.
- **Dry-run the quarterly review.** Spend 30 minutes walking through the review agenda with a colleague (or yourself) and capture the follow-ups. Every follow-up is either an action, a documentation gap, or an invented dependency; label each. A real quarterly review produces 3–5 follow-ups; if yours produced zero, the review was superficial.
- **Fixture-removal escalation drill.** Pick an actual fixture from exercise-05 and run the removal escalation. Write up the decision (stay or retire). This is the rare path where the boundary is tested in both directions.
