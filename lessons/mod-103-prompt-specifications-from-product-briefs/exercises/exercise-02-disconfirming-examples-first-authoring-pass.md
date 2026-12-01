# exercise-02: Disconfirming-Examples-First Authoring Pass

**Estimated effort:** 3 hours

## Objective

Take the spec drafted in exercise-01 and run the disconfirming-examples-first loop from chapter 04. Produce a populated failure-mode inventory with both the *obvious* set (authored before the prompt text) and the first lap of *subtle* failures (collected from running a draft prompt on a realistic input sample). Author the prompt text to pass the inventory, then run it against the full set and record the pass/fail. Defend your handling policy for every failure class.

Reinforces chapter 04 ("Authoring Against Disconfirming Evidence"). Feeds forward into project-101 goldens, mod-106 (eval surface), mod-107 (adversarial robustness), and mod-111 (regression fixtures from incidents).

## Prerequisites

- Exercise-01 complete; `spec/01-prompt-spec.md` and `schemas/<feature>_v0.{json,py}` exist for the same feature.
- Access to at least one provider (Anthropic / OpenAI / Google / open-weight) you can call programmatically. Promptfoo, DSPy, Mirascope, or a hand-rolled script are all fine.
- An eval harness capable of running a list of input cases through the prompt and recording outputs against expected outputs. Promptfoo is the default (mod-106 drills it); a 50-line Python script is also acceptable.
- A source of *real* inputs for the feature: 50–200 real examples from your product, or a realistic synthetic set you constructed carefully if real data is not available.

## Steps

1. **Pass 1 — author the obvious-failure set.** In `goldens/02-obvious-failures.json`, write 20–40 input cases. Walk the chapter-04 taxonomy (schema / refusal / scope / hallucination / tone / instruction-following / length / over-helpful / mirroring / injection / degenerate / multi-turn / locale / PII) and produce at least one case per *applicable* class. For each case include:
   - `id` (e.g. `F1-01`).
   - `class` (from the taxonomy).
   - `input` (the exact input the prompt will see).
   - `expected_output` (the correct behaviour per the spec; the schema-valid output).
   - `handling_policy` (prevent-in-prompt / schema-validator / app-code / human-escalate / log-and-ignore).
   - `inventory_row_id` (pointer back to the failure-mode inventory in the spec).

   If a category does not apply to your feature, write one line in the spec explaining why. "Not applicable" without an explanation is not acceptable.

2. **Pass 2 — write the prompt text.** Author the actual prompt in `prompts/02-draft-v1.md`. Author it specifically to pass the Pass-1 cases. Use the chapter-03 reframing moves (itemizing, restraining, specialising) as the authoring approach. Avoid clauses that don't close a known failure mode — chapter 04 is clear that the prompt's clauses should map to inventory rows.

3. **Run Pass-1 and record results.** Run the prompt against `goldens/02-obvious-failures.json`. Record pass/fail per case in `notes/02-pass1-results.md`. Expected outcome: not 100% on the first try. Iterate the prompt; re-run; record each iteration in a change log. Converge on 100% pass on the obvious set before moving to Pass 3.

4. **Pass 3 — collect subtle failures from real inputs.** Run the prompt against a sample of 50–200 real-shape inputs (not synthetic failures — real-distribution inputs). Save outputs. Read every output. Flag any that are *wrong, suspicious, or surprising* in a spreadsheet or markdown table. Categorise each flagged case into one of:
   - A new failure class not in Pass 1 (add a row to the inventory and the goldens).
   - An existing failure class the prompt missed (strengthen the prompt and/or add more goldens).
   - A tail case acceptable to the spec (document the acceptable-tail rate).

   Aim to surface at least 6 subtle failures. If you cannot find 6 from 200 real inputs, your spec may be too narrow — expand the input sample or try adversarial inputs (Pass 3b below).

5. **Pass 3b (adversarial) — red-team the prompt.** Author a second, separate prompt whose job is to produce "inputs that would silently fool the Pass-2 prompt." Run it 10–20 times at a creative temperature. Add any surviving candidate failures to the inventory and goldens. Include at least 5 prompt-injection attempts drawn from [Simon Willison's prompt-injection corpus](https://simonwillison.net/series/prompt-injection/) or equivalent public lists.

6. **Pass 4 — codify and iterate.** For every new failure found in Pass 3 / 3b:
   - Add an inventory row with class, description, example, handling policy.
   - Add the test case to the goldens.
   - If the policy is "prevent in prompt," iterate the prompt text; re-run both the obvious and the expanded subtle set; record the delta.
   - If the policy is "schema-validator," note the schema extension needed (mod-108 lane).
   - If the policy is "human-escalate," note the UI state needed (design lane).
   - If "log-and-ignore," set an acceptable-tail rate and the monitoring metric (mod-111 lane).

7. **Author the stopping-rule decision.** In `notes/02-stopping-rule.md`, write 2-3 paragraphs on your convergence rule: at what fresh-failure rate on a new real-input sample do you stop iterating. Default: "stop when a fresh 50-item sample yields fewer than N=3 new subtle failures where N=3 is the number we have team capacity to absorb this sprint." Argue for your N.

8. **Defend the handling policies.** For each of the five handling-policy buckets (prevent-in-prompt, schema-validator, app-code, human-escalate, log-and-ignore), write one paragraph in `notes/02-policy-defense.md` arguing why the failures in that bucket belong there and not in a different bucket. This is the artifact that defends your spec in a mod-110 peer review.

9. **Write the change note.** Author a 1-paragraph registry change note in the style the module teaches: name the failure classes you added coverage for, the techniques you used (cite specific chapter-03 reframes), and the eval delta between v1 and the converged version.

## Acceptance criteria

- `goldens/02-obvious-failures.json` has 20+ cases covering 6+ taxonomy classes from chapter 04.
- `prompts/02-draft-v1.md` passes 100% of the obvious-failure set on the final iteration.
- The subtle-failure collection in `notes/02-subtle-failures.md` has 6+ items, each with input, output, class, and proposed handling policy.
- The prompt-injection sub-set has at least 5 cases, and the final prompt's injection-resistance rate is documented.
- `notes/02-stopping-rule.md` names a specific numeric stopping rule and defends it.
- `notes/02-policy-defense.md` has a paragraph per handling-policy bucket.
- The spec's failure-mode inventory grew by the Pass-3 and Pass-3b additions, with each new row cross-linked to variability map, expected outputs, and success criteria (per the chapter-04 "three cross-links" rule).
- The change note is ready to drop into a mod-105 registry entry.

## Stretch goals

- **Run the ablation against a baseline.** Author a deliberately *under-specified* "just do the task" prompt as a baseline, run it against the full failure set, and record the delta against your v1. The delta is the empirical case for disconfirming-examples-first authoring; useful for teammate persuasion and for project-103 writeups.
- **Score each subtle failure for 'would I have authored this without data?'** For the 6+ subtle failures you found, mark each as "could have authored from spec" or "needed real inputs to see." Over time this calibrates how much of the inventory you can expect to author ahead of running the prompt, and how much requires observation.
- **Replicate the Shankar et al. "Who Validates the Validators?" move.** For 20 outputs the prompt produces on real inputs, have a human reviewer rate them against the spec's success criteria. Measure human-vs-model disagreement. Any disagreement is a candidate for the inventory. Document the human-review protocol in `notes/02-human-review.md`.
- **Translate the inventory to a mod-107 red-team suite.** Take your injection and adversarial subset and format it as a frozen suite that mod-107 would consume. This is the handoff artifact between mod-103 (spec) and mod-107 (safety programme).
- **Commit the failure cases to a regression fixture directory.** In `fixtures/regressions/`, save each confirmed-shipping failure case as a self-contained test that future prompts in the same registry must continue to pass. mod-111 drills the full regression-fixture discipline; here you're planting the first seeds.
