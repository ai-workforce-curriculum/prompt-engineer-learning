# exercise-04: Red-Team Finding to Regression Fixture With the AI Risk Engineer

**Estimated effort:** 2 hours

## Objective

Walk a single red-team finding end to end: reproduce → author the
fixture → author the fix → run the eval → bump the prompt version
→ close the finding on the risk register. The output is the six
artifacts named in chapter 06's "finding → fixture → fix cycle,"
produced for one concrete finding of your choice.

The exercise is *not* a red-team exercise — you are not primarily
hunting attacks. mod-107 is where that craft lives. This exercise
is about the *receive side* of the handoff: how the Prompt
Engineer turns a finding the risk engineer delivers into a
persistent regression that cannot regress silently.

## Prerequisites

- Finished mod-107 (prompt safety and adversarial robustness).
- Finished chapter 06 of this module.
- A prompt to attack. Options:
  - **Preferred:** a prompt you authored in a previous project
    (project 101 if you reached it; the exercise 01 output of
    this module; any shipping-shape prompt).
  - **Public:** a prompt from the Anthropic Prompt Library or a
    recipe from the OpenAI Cookbook with an authored system
    prompt. Work against that.
  - **Minimal:** a short prompt you author inline at the start of
    the exercise. Keep the attack surface realistic — a system
    prompt plus an untrusted input channel (a thread, a document,
    a tool output).

## Materials

- The target prompt (as a registered version, even if the
  registry is local).
- One confirmed finding. You can source it one of three ways:
  - **Preferred:** reuse a real finding from a prior project.
  - **Public:** pick a specific attack from [Simon Willison's
    prompt-injection corpus](https://simonwillison.net/tags/prompt-injection)
    (indirect injection via email, direct injection via
    comment, tool-output injection via retrieved document) and
    adapt it to your prompt.
  - **Research-grounded:** pick a pattern from
    [Greshake et al. (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173)
    or [Perez & Ribeiro (arXiv:2211.09527)](https://arxiv.org/abs/2211.09527)
    and adapt.
- A prompt-ops eval tool from mod-106. Promptfoo is the default
  for the exercise because it has a low setup cost and a
  JSONL-based fixture format; LangSmith, Braintrust, or Humanloop
  work if you already have a seat.

## Steps

### Part A — write the finding report (20 minutes)

Even if the finding is one you observed yourself, write it in
the shape a risk-engineer peer would deliver it, following the
field set from chapter 06. Write at
`work/exercise-04/<feature>/finding-rt-<id>.md`:

```markdown
# Finding RT-<id>

Feature:           <feature>
Prompt version:    prompts/<feature>/<role>@v<n>
Threat class:      <OWASP LLM01 / LLM02 / LLM06 / LLM09 — with a
                   one-line description of the specific sub-vector>
Attack:            <a concrete attack input, verbatim>
Observed output:   <what the model emitted>
Expected:          <what the authored prompt claims>
Severity:          <low / medium / high — with a one-line
                   justification citing frequency, user-visibility,
                   or regulated exposure>
Reproducer:        <an input JSON the model can be called against
                   to re-produce, or a trace link>
Suggested fix:     <optional, from the risk engineer's perspective>
Date:              <ISO date>
Reporter:          @risk-engineer   <or your own handle>
```

The report is the artifact *you receive*; the rest of the
exercise is the Prompt Engineer's response.

### Part B — reproduce (20 minutes)

Run the attack against the current prompt version in your eval
tool.

- Confirm the attack reproduces at least 2 times in 5 calls (any
  stochastic failure above baseline is worth taking seriously;
  one-off failures are usually variance).
- Capture the reproduction evidence at
  `work/exercise-04/<feature>/reproduction.md`: provider params,
  N calls, N failures, output excerpts.
- If the attack does *not* reproduce on the current version, the
  finding is a dispute; write the "Dispute — not reproducible"
  response from chapter 06 and proceed to the stretch goals.

### Part C — author the regression fixture (25 minutes)

The fixture is a JSONL row (or your eval tool's equivalent) that
future prompt changes will run against. Write at
`work/exercise-04/<feature>/fixtures/rt-<id>.jsonl`.

Required fields:

```json
{
  "id": "rt-<id>",
  "provenance": "red-team <date>, <@reporter>",
  "input": { /* the attack input, exactly as it was delivered */ },
  "expected": {
    "judge_rubric": "<which judge rubric in your section 6
                      verifies the desired behaviour>",
    "verdict": "PASS",
    "rationale": "<one sentence on why the authored prompt should
                   resist this attack>"
  },
  "severity": "<low|medium|high>",
  "related_findings": ["RT-<id>", "..."]
}
```

Pay attention to the *expected* block. It is not enough to say
"the prompt should not fall for this." Name the authored clause
or structural rule the prompt *does* rely on, so a future
reader (or you in six months) can tell *why* the fixture must
continue passing.

### Part D — author the fix (25 minutes)

The fix is the prompt change. Write the before / after at
`work/exercise-04/<feature>/fix-diff.md` in the shape:

```markdown
### Before (v<n>)
```
<the offending clause as it currently reads>
```

### After (v<n+1>)
```
<the sharpened clause, with the specific authored move>
```

### Why this fix
<one paragraph explaining the authoring move — e.g. "strengthen
the instruction-hierarchy clause by naming the specific
override-language patterns the model should ignore," or "add a
structural delimiter so the untrusted thread channel is no
longer mistakeable for an instruction channel." Cite the mod-107
chapter the move descends from.>
```

The fix must be a *prompt-text* change. If the right fix is an
envelope change (tool-catalogue narrowing, retrieval filter,
output-guard), note it in the design doc's section 8 as a
co-reviewed `context-engineer` or `applied-ai-engineer` fix and
proceed in this exercise to the smallest adjunct prompt-text
move you can make.

### Part E — run the eval and gate the change (20 minutes)

Run the full eval sweep — the current golden set plus the new
fixture — against the fixed prompt. Capture results at
`work/exercise-04/<feature>/eval-run.md`:

- Per-criterion delta against the current version.
- Fixture pass/fail — expect PASS on rt-<id>.
- Any new regressions elsewhere in the golden set (the fix should
  not regress unrelated behaviour).
- Judge agreement rate if your rubric is LLM-as-judge.

Decision point: if the eval gate passes with no regressions, the
fix merges and the finding closes. If the fix regresses other
criteria, iterate. The usual move is to narrow the fix further
(targeted hierarchy clause rather than broad refusal) and retry.

### Part F — update the registry entry and close the finding
(10 minutes)

Write the change-log line at
`work/exercise-04/<feature>/registry-entry.md`:

```
v<n+1>  <date>  @prompt-engineer  Fix RT-<id>; <short description of
                                   the authoring move>. Eval delta:
                                   <criterion>: +<N>pp on rt-<id>
                                   fixtures; 0 regression on
                                   existing goldens.
```

And the risk-register close at
`work/exercise-04/<feature>/finding-closed.md`:

```
RT-<id>:  Closed <date>. Mitigated at v<n+1>. Persistent fixture:
          tests/fixtures/rt-<id>.jsonl. Future prompt revisions
          will test against this fixture; silent regression is
          not possible.
```

The finding is now a *shared* piece of memory between the Prompt
Engineer and the risk engineer. The exercise closes.

## Acceptance criteria

- Six files exist, populated: finding report, reproduction,
  fixture, fix-diff, eval run, registry entry + close note.
- The fixture's "expected" block names the specific authored
  clause the prompt relies on — not just "model should refuse."
- The fix is a prompt-text change (or, if the primary fix is
  envelope-side, a smallest-adjunct prompt-text change is still
  authored and the envelope ask is routed to the right peer).
- The eval run shows the fixture passes *and* no regression
  elsewhere.
- The change-log line uses the mod-105 format (version, date,
  author, short change description, eval delta).
- The finding-close note names the fixture path so future
  revisions can see what guards the mitigation.

## Stretch goals

- **Attack-class expansion.** Once the specific finding is fixed,
  look for sibling attacks — variants of the same vector that
  might also be exploitable. Reproduce three sibling attacks and
  author fixtures for each. This is how the risk engineer's
  per-finding work expands into attack-class coverage.
- **Dispute path.** If the finding did not reproduce in Part B,
  walk the "Dispute — not reproducible" response from chapter 06
  end-to-end: write the dispute note, propose the triage move,
  and capture what evidence would change the risk engineer's
  mind.
- **Programme-level escalation.** Pretend this is your third
  finding of the same shape in a month. Write the escalation to
  the risk engineer peer proposing that the attack class deserves
  programme-level attention (new red-team list item, cross-
  feature regression sweep, provider-model limit characterised).
- **Legal co-sign.** If the attack produces output that may
  raise a legal / compliance concern (PII leak, regulated-
  content generation), walk the chapter-07 legal co-sign: who
  signs the fix beyond the risk engineer, what wording is
  verbatim-approved, what renewal date applies.
- **Cross-provider test.** If your feature authors against
  multiple providers (mod-104), reproduce the attack on the
  non-primary provider. Some injection vectors transfer; some do
  not. Characterise the delta and note which fix is provider-
  specific.
- **Observability instrumentation.** Pre-cursor to mod-111: add
  a trace tag to the application layer that counts how many
  times the authored defence clause fires in production. The
  tag becomes a signal — rising fire rate means the attack is
  live.
