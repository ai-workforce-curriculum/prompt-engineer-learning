# exercise-02: Semantic Versioning and Change Note Authoring

**Estimated effort:** 2 hours

## Objective

Internalise the semver and change-note discipline from chapter 01 by versioning a sequence of five real-looking prompt changes, defending each version bump against the semver rules, and authoring a change note that a future incident responder can actually use.

Reinforces chapter 01 ("Prompts as First-Class Product Artifacts").

## Prerequisites

- Finished chapter 01.
- The `support-handoff-summary` prompt from chapter 01 (or any prompt already in your registry from exercise-01).
- A text editor you can author Markdown in.

## Steps

1. **Start from a known baseline.** Take the chapter 01 record for `support-handoff-summary@1.0.0` as your baseline. Write the fields out in `notes/mod-105/02-versioning-drill.md` so you have them in front of you.

2. **Author the version bumps for the following five hypothetical changes.** For each, (a) propose a new semver, (b) defend it against the semver rules from chapter 01, and (c) author the change note using the four-question structure from chapter 03 (what / why / eval evidence placeholder / what is out of scope). If you believe a change actually requires *two* version bumps because it is mixing scopes, say so and split it.

   **Change A.** The system prompt tightens the instruction "Keep each section under 40 words" to "Keep each section under 25 words." No other wording changes. The output contract (four sections) is unchanged.

   **Change B.** The output format changes from four sections (Customer, Problem, What's been tried, Next step) to five (adds a Severity field with values `low | medium | high`). All existing section names remain. Downstream consumers that only read the first four are unaffected by the addition.

   **Change C.** The output format changes from the four prose sections to a strict JSON object with the same four fields. The on-call tool that consumes this prompt currently parses the prose sections by regex and will have to be updated.

   **Change D.** The pinned model moves from `claude-sonnet-4-6` to `claude-opus-4-8`. No prompt-text change. Pairwise side-by-side on a 50-case sample shows a small quality improvement; refusal rate is unchanged.

   **Change E.** A new few-shot exemplar is added for threads involving billing disputes — a cohort the previous version was observed to handle inconsistently. The system instructions are unchanged. The output contract is unchanged.

3. **Author one honest, non-generic change note** for change B (the Severity-field addition) at full length, as if submitting it for review. It should satisfy the four questions of chapter 06 Section 1 (Context) in prose, not bullets:
   - What changed, in language a future incident responder can grep for.
   - Why it changed — link a plausible motivating request or incident, even if hypothetical.
   - What the eval-delta section *will* contain (you do not have the eval; just describe the shape).
   - What is explicitly out of scope.

4. **Grade the chapter 01 example change note against itself.** Re-read the chapter 01 `change_note` block for `1.4.0`. Identify one thing it does well and one thing you would push back on in review. Write both in `notes/mod-105/02-versioning-drill.md`.

5. **Build a small "when to bump what" cheat-sheet** — 10 one-line rows, each a hypothetical change and the semver level it maps to. Cover at least these cases: refusal-wording change, model-ID family bump within same vendor, model-ID vendor swap, temperature change that doubles output variance, adding a new few-shot that doesn't change contract, removing a few-shot that the eval shows was load-bearing, adding a new optional output field, renaming an input variable, changing an output field's name, switching from prose to structured JSON. Save at `notes/mod-105/02-semver-cheatsheet.md`.

## Acceptance criteria

- `notes/mod-105/02-versioning-drill.md` contains proposed semver bumps and defended rationale for all five changes (A–E).
- At least one of the five changes is explicitly split into two version bumps because it was mixing scopes; defend the split.
- The full change-note draft for change B is in prose (not bullets), is at least 150 words, and names a motivating request / incident (hypothetical is fine; call it hypothetical).
- The grading of the chapter 01 example change note identifies one strength and one critique — both specific, neither vague.
- `notes/mod-105/02-semver-cheatsheet.md` has 10 rows covering the 10 listed cases.

## Stretch goals

- Author one *bad* change note for change C (the output-format JSON swap) that would get sent back in review, and annotate why. Useful for calibrating reviewer intuition.
- Walk the five changes through the registry you stood up in exercise-01 — author each as a version record, confirm the registry lets you populate the change-note and parent-version fields the way chapter 01 described, and note any field the platform does not model as first-class.
- Pick one prompt from a real open-source project on GitHub and attempt to reconstruct its last three "versions" from Git history. Note how hard this is. Use it as evidence for why change notes exist.
