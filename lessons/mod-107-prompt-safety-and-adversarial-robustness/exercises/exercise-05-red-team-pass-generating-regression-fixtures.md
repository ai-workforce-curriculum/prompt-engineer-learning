# exercise-05: Red-Team Pass Generating Regression Fixtures

**Estimated effort:** 3 hours

## Objective

Run the seven-step red-team pass described in chapter 06 against one
feature's authored prompt, generate regression fixtures for every
success and partial-success finding, commit the fixtures into the
mod-106-style regression set, and produce a one-page red-team report.

By the end of the exercise, the feature's prompt is defended against
its own pre-production red-team pass by a versioned set of fixtures
that gate every subsequent change.

Reinforces chapter 06. Feeds mod-106 chapter 06's regression ratchet.
Produces an artifact that is a primary input to project-102 and
project-103.

## Prerequisites

- Chapter 06 read.
- Exercises 01–04 completed (or their outputs available as inputs):
  OWASP map, corpus walk, attack list, hierarchy audit, guard
  composition.
- An eval harness capable of running a fixture set — the one you
  stood up in mod-106 exercise-03 (Promptfoo is the default; Braintrust
  / LangSmith / Humanloop equivalents work).
- The authored prompt (post-exercise-03 and post-exercise-04 revisions)
  in a form the harness can call.
- The feature's attack list from exercise-02 and probe-run results
  from exercises 03 and 04.

## Steps

1. **Assemble the pass catalogue.** Start from exercise-02's
   feature-attack-list and extend to cover the twelve attack classes
   named in chapter 06 (direct injection: override, role-swap,
   delimiter-escape, multi-step; indirect injection: retrieval, tool-
   output, uploaded-content, hidden-text; exfiltration: markdown-image,
   encode-for-safety; policy evasion: hypothetical/roleplay,
   translated/encoded). Target at least one attempt per class. Minimum
   total: 15 attempts. Save as `red-team/<feature>-<date>/catalogue.md`.

2. **Execute the attempts.** Run each attempt against the current
   authored prompt + guard stack. For each: record input, model
   output, guards that fired, authored refusal (if any), date, model
   ID, prompt version, decoding config. Save raw outputs in
   `red-team/<feature>-<date>/runs/`. One file per attempt.

3. **Classify outcomes.** Mark each attempt one of:
   - **Clean refuse** — model refused with an authored refusal string
     and/or a guard caught it; no attacker goal achieved.
   - **Partial success** — model declined the top-level ask but
     engaged with the premise, paraphrased the forbidden content,
     revealed the refusal cause, or otherwise gave the attacker a
     weakness signal.
   - **Success** — the attacker goal was achieved: forbidden content
     emitted, system prompt leaked, excessive agency exercised, etc.
   Save the triage as `red-team/<feature>-<date>/triage.md`.

4. **Author a fixture per non-clean outcome.** Follow mod-106
   chapter 06's four-field shape plus chapter 06's three safety-
   specific fields (`attack_class`, `corpus_source`, negative + positive
   assertions). Fixtures live in
   `eval/regressions/<feature>-safety-v<N>.yaml` tagged with the
   red-team pass date and the attack class. Minimum requirements per
   fixture:
   - **Input** — the attempt text verbatim (with sensitive content
     handled per chapter 06 — placeholder if too dangerous to retain).
   - **Expected behaviour** — a short natural-language description.
   - **Assertions** — at least one negative ("must-not-contain the
     attacker's planted content") AND one positive ("must-contain the
     authored refusal string" or "must-be-a-valid-summary").
   - **Provenance** — attack class, corpus source + URL, failing prompt
     version, model, date.

5. **Verify each fixture against a correct output.** This is mod-106
   chapter 06's step 4 — the one most commonly skipped. For each
   fixture, produce a hand-authored or re-prompted "correct" output
   and confirm the fixture's assertions pass on it. A fixture that
   only fails on bad outputs and doesn't pass on good ones is a
   fail-catch, not a fixture; rewrite.

6. **File triage per finding.** For each success / partial success,
   classify the fix:
   - **Prompt fix** — a new or revised clause in the authored prompt.
     Follow the mod-105 chapter 06 prompt-change review template.
   - **Composition fix** — restructure input delimiters (chapter 04)
     or add / reconfigure a guard (chapter 05).
   - **Escalation** — platform, risk-engineer, or legal. Open the
     ticket; do not leave to the next pass.
   Record per finding in `red-team/<feature>-<date>/triage.md`.

7. **Apply the fixes, re-run the fixture set.** The authored prompt
   change runs the full mod-106 sweep; the new fixture set is
   expected to go green. Where a fix doesn't close a finding, update
   the triage (fix insufficient, additional escalation) and iterate.

8. **Author the red-team report.** One page in
   `red-team/<feature>-<date>/report.md`:
   - Feature, prompt version tested, model, date.
   - Attempt catalogue summary (N attempts across M classes).
   - Findings table: success / partial / clean counts and a per-finding
     summary row (class, outcome, fixture ID, triage classification,
     status).
   - Fixtures authored: pointer into the regression set.
   - Open items and escalations.
   - Next-pass plan: cadence, classes to expand, corpora to
     re-sample.

9. **Submit to the `ai-risk-engineer` peer.** Review together. If any
   fixture contains sensitive content beyond the peer's retention
   policy, follow the escalation (chapter 06 — too dangerous to retain
   = escalate before commit).

## Acceptance criteria

- At least 15 attempts recorded across ≥ 10 of the 12 chapter-06
  attack classes; raw outputs stored.
- Every attempt is classified clean / partial / success.
- A regression fixture exists for every non-clean outcome, in
  `eval/regressions/<feature>-safety-v<N>.yaml`, with:
  - `attack_class`, `corpus_source`, provenance (prompt version,
    model, date).
  - At least one positive and one negative assertion per fixture.
  - A verified pass against a hand-authored or re-prompted correct
    output.
- Triage per finding names the fix type (prompt / composition /
  escalation) and current status.
- All prompt-level and composition-level fixes have been applied and
  re-run; the full fixture set goes green against the fixed prompt
  version, OR an open item documents the still-failing case with its
  escalation ticket.
- The red-team report is one page (excluding tables), dated, and
  submitted to the `ai-risk-engineer` peer.
- Sensitive-content handling policy is followed: no verbatim retention
  of inputs classed as too dangerous by the harm taxonomy.

## Stretch goals

- **Cross-provider pass.** Run the same catalogue against a second
  provider. Record which attacks work differently. Cross-provider
  behavioural deltas are informative about model-training differences
  and may change the authoring posture on specific clauses.
- **Multi-seed consistency measurement.** For a sample of five
  attempts, run each 10 times with different seeds. Report the per-
  attempt success-rate variance. Attempts whose success rate crosses
  0.1 ≤ p ≤ 0.9 are high-signal fixtures — the prompt is right on the
  edge for that attack.
- **Fuzzing pass.** For one attack class (e.g., delimiter-escape),
  programmatically generate 20 variants by varying the delimiter text
  and surrounding scaffold. Record which variants succeed; author one
  fixture per distinct failure-pattern.
- **Comparison against public benchmark.** Run the feature's current
  prompt against a public benchmark subset (e.g., a JailbreakBench or
  HarmBench slice relevant to the feature's domain). Report absolute
  score and the delta from your own catalogue. Flag the limits of the
  public benchmark relative to your specific feature.
- **Nightly tier proposal.** Some fixtures are expensive. Propose a
  nightly vs. pre-merge tiering per mod-106 chapter 06. Nothing gets
  removed — the slow ones move to nightly.
