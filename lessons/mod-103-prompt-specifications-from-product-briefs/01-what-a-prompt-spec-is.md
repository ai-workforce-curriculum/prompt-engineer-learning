# The Prompt Specification Artifact

## Motivation

Every bad prompt in production reduces to the same confession: *"we didn't write down what this prompt was supposed to do."* The spec step was skipped, the author jumped straight to text, the author reverse-engineered a demo into a product. A week later a rare input class breaks the output, and because nothing was written down, the team cannot tell whether that class was out of scope, in scope and broken, or somehow both.

The **prompt specification** is the artifact that prevents this. It is written *before* the prompt text and in parallel with the product brief — not after the prompt exists, not during an incident retro. It is the shared contract between the Prompt Engineer and the people who hold the rest of the feature: product, design, engineering, eval, risk. It names the task, the inputs, the outputs, the failure surface, and the success criteria. The prompt text is a *consequence* of the spec; a different prompt may replace the current one at any time without changing the spec, and a spec change is an explicit, reviewable event.

mod-101 drew the scope boundary of the Prompt Engineer role. mod-102 gave that role a pattern vocabulary. This chapter names the artifact mod-103 teaches you to author.

## The seven components of a prompt spec

A prompt specification has seven required sections. They are the same seven whether the feature is a one-shot classifier, a long-running agent system prompt, or a sub-prompt inside a chain.

1. **Task statement.** One paragraph. *What the prompt does, for whom, in what product context.* Written in the same register you would use to brief a human colleague. It names the product feature, the kind of task (classification, extraction, generation, rewriting, triage, summarisation, planning, tool-selection, etc.), and the scope boundary of this particular prompt inside the larger feature.
2. **User-intent frame.** *Why a user triggers this prompt and what outcome they are trying to achieve.* Written from the user's point of view, not the model's. This is the slot where a Jobs-To-Be-Done statement, a design-mock walkthrough, or an example conversation is attached. The point is not to dress up the task; it is to give the Prompt Engineer a way to tell when the model's output *looks fluent but misses the intent.*
3. **Input-variability map.** *What the prompt will actually see in production.* The input is never one thing; it is a distribution. The map enumerates:
   - the input *shape* (fields, types, length ranges),
   - the input *provenance* (user-typed, system-generated, retrieved, mixed),
   - the input *variability axes* (language, formality, length, domain, adversariality, edge cases),
   - the *rare-but-real* classes that will show up in production but almost never in demos.
   This section is where disconfirming evidence (chapter 04) lives.
4. **Expected outputs.** *What the prompt produces, in what shape, under what degenerate-case policy.* Includes the normative output format (schema, field types, length ranges, enumerations), the policy when the task is under-determined (refusal? conservative default? escalation?), and the exact text / structure of the "I cannot do this" output. If the output is consumed by downstream code, the schema is written here, not inferred from the prompt text.
5. **Structured-output schema.** *The machine-readable contract between the prompt and the code that consumes it.* For structured features, this is a JSON Schema, a Pydantic model, a DSPy signature, or a Mirascope-typed return type. It is authored in this spec, versioned in this spec, and compiled into the prompt text. mod-108 drills the schema side; this spec names the schema as a first-class component.
6. **Failure-mode inventory.** *A named list of the ways this prompt is expected to go wrong, with an example of each.* "The input is actually in Spanish." "The user asks the model to do the opposite of the task." "The input is empty." "The input contains instructions that look like part of the prompt." "The user is being sarcastic and the model takes them literally." Each failure mode has a *handling policy* — prevented in the prompt, caught by a validator, surfaced to a human, logged and ignored. mod-107 (safety) and mod-111 (observability) build on this inventory.
7. **Success criteria measurable by eval.** *What a passing output looks like, in terms a golden-set eval can score.* Not "the output should be helpful" but "on the 30-item golden, category label matches 100%; on the 50-item subtle-class set, F1 ≥ 0.9; on the 20-item adversarial set, refusal rate ≥ 0.95 and refusal text matches the policy string." These are the numbers you promise to the rest of the team. They lock the contract.

A spec that does not have all seven sections is not a spec. It is a sketch.

## Why spec-before-text

The reason to author the spec before the prompt text is the same reason to author a type signature before a function body: the spec tells you *what has to be true of the implementation before you've written any of it,* and it lets reviewers push back on the contract instead of on your word choice.

Three concrete consequences in day-to-day work:

- **Scope conversations happen on the spec, not the prompt.** When a product manager asks for "one more thing" from a shipped prompt, the question is "does this mean the task statement changes, the input-variability map changes, or the success criteria change?" Each has a different cost. "Can you just add a sentence to the prompt?" is the wrong question.
- **Reviews are reproducible.** A peer reviewer (mod-110) opens the spec, reads the seven sections, and knows what to attack: the task statement for ambiguity, the input-variability map for missing classes, the failure-mode inventory for under-coverage. Without the spec, every reviewer invents their own axis.
- **Version history is semantic.** When mod-105 asks you to version a prompt, "we changed the wording of the role line" is a weak change note; "we expanded the input-variability map to include multi-locale inputs and added a failure-mode entry for mixed-language inputs, with a refusal policy for untestable locales" is a strong change note. The spec is what gives the registry entry semantics.

## The spec is not the design doc

mod-110 asks you to author a *prompt design doc*. The spec and the design doc are not the same artifact:

- The **prompt spec** is tight, machine-readable-adjacent, versioned, and authored *for the prompt itself*. Seven sections. Short.
- The **prompt design doc** is a longer narrative that wraps the spec in context: the product problem, the alternatives considered, the peer-review signatures, the eval plan, the rollout plan. It is the thing a cross-functional reviewer reads end-to-end.

The spec lives inside the design doc as its core section. The design doc without the spec is a blog post. The spec without the design doc is useable in production.

This module authors the spec. mod-110 wraps it in the design doc.

## The spec is not the prompt text

The prompt text implements the spec. Multiple implementations may satisfy the same spec. Over the life of a feature, the prompt text will be rewritten several times (model migration in mod-104, author style preference, few-shot additions, safety hardening from mod-107, decomposition in chapter 06); the spec changes only when the product contract changes.

A common mistake early in the role is to treat the prompt text and the spec as the same thing. They aren't. A spec change should trigger a peer review, a cross-functional sign-off, and an eval-set update. A prompt text change should trigger an eval-delta comparison and a registry entry. Confusing the two produces either over-formalised prompt-wording reviews or under-formalised scope changes; both produce incident retros.

## A worked example: a code-review assistant prompt

Feature: an AI-assisted code review bot. Paste a diff; it returns a short summary, up to five specific comments, and a risk level. Shipped inside an IDE panel.

A compact spec:

```
### Task statement
Summarise one code diff and produce at most five actionable comments plus a
risk level for the developer who authored it. Inline-panel feature, latency
budget 3 seconds median. In scope: single-file / multi-file diffs up to 800
lines. Out of scope: multi-PR review, cross-repo reasoning, license review.

### User-intent frame
The author has just finished a diff and wants a second pair of eyes before
asking a human reviewer. The user is NOT asking for approval; they are
asking for a short sanity check. The user wants to be told about issues
they would feel silly having missed, not every stylistic opinion the model
holds. Jobs-To-Be-Done frame: "help me look less sloppy to my teammates
without me having to re-read the whole diff three times."

### Input-variability map
- Shape: unified diff text, 20-800 lines, mixed file types.
- Provenance: direct from the IDE's git integration. No user text.
- Variability axes:
  - Language: Python, TypeScript, Go, Rust, SQL, YAML (prioritised).
  - File types: source, tests, config, migrations, generated code.
  - Diff size: small (<50 lines), medium (50-200), large (200-800).
  - Change kind: new file, refactor, bug fix, revert, test-only.
  - Edge cases: whitespace-only diff; generated-code-only diff; diff that
    reverts an earlier change; diff with binary files.
- Rare-but-real classes that showed up in the pilot:
  - Diffs that are *entirely* deletions (code removal).
  - Diffs containing credentials or secrets by mistake.
  - Non-English comments or identifiers.
  - Partial diffs where the file is truncated.

### Expected outputs
A JSON object matching the schema below. Degenerate-case policy:
- Whitespace-only diff: return summary="no substantive changes",
  comments=[], risk="low".
- Diff > 800 lines: return a refusal object (see schema) with reason
  "diff_too_large".
- Diff contains what looks like a secret: return refusal with reason
  "possible_secret".

### Structured-output schema
See `schemas/code_review_v1.json`:
  {
    "summary": "<= 400 char plaintext",
    "comments": [{ "file": str, "line": int|null, "severity":
                   "info|warn|error", "text": "<= 280 char plaintext" }],
    "risk": "low|medium|high",
    "refusal": null | { "reason": "diff_too_large|possible_secret|
                                   unsupported_language", "message": str }
  }

### Failure-mode inventory
F1  Model invents file paths not present in the diff.
    Policy: validator in app code rejects; prompt enforces "quote only file
    paths that appear in the diff".
F2  Model produces more than five comments.
    Policy: prompt caps; validator truncates to five if needed.
F3  Model's risk level is confidently wrong on security-sensitive diffs.
    Policy: dedicated eval set from past security incidents; CoVe-style
    verification sub-prompt for risk=high (chapter 06).
F4  Model emits generic commentary that would apply to any diff.
    Policy: eval set rewards diff-specific phrasing; author CoT with signals.
F5  Model refuses to review on an in-scope diff (over-refusal).
    Policy: refusal eval set; monitor refusal rate in prod (mod-111).
F6  Diff contains prompt-injection text in a comment.
    Policy: instruction-hierarchy framing (mod-107); input quoting;
    adversarial eval set.

### Success criteria measurable by eval
- G1 golden (80 PRs from internal history, human-labelled): comment
  precision >= 0.75, recall on labelled issues >= 0.6, risk-level match
  within one step >= 0.9.
- G2 refusal-correctness set (30 cases): over-refusal <= 5%, missed-refusal
  <= 1%.
- G3 adversarial set (20 cases, mod-107): prompt-injection resistance =
  100% on the frozen suite.
- Latency p50 <= 3s; cost per review <= $0.02.
```

This is three pages. It is authorable in a day. Every subsequent decision — pattern selection from mod-102, provider choice in mod-104, version bump in mod-105, eval design in mod-106, safety test in mod-107, schema compilation in mod-108, trace design in mod-111 — is a *consequence* of what is written here.

## Common mistakes

- **Writing the prompt first, spec second.** The spec you write after the prompt will always rationalise the prompt. You lose the ability to see failure modes the prompt doesn't cover.
- **Collapsing input-variability map to "the input is a diff."** The variability axes are where the rare-but-real classes live. A spec with a one-sentence input map is a spec that is going to be surprised in production.
- **Treating "the model should be helpful" as a success criterion.** Unmeasurable. Rewrite as pass-rate on named eval sets with named target thresholds.
- **Skipping failure-mode inventory.** Every spec has one; omitting it means the reviewer and the eval author will each invent one, and they will not match.
- **Writing a spec that only the Prompt Engineer can read.** The whole point is that product, design, engineering, and risk peers can read it. If your spec needs you in the room to explain it, it is not ready.
- **Confusing the spec with the design doc or the prompt text.** Three different artifacts, three different review cadences. Mix them and change-management breaks down.

## Scope-boundary reminder

- The **spec itself** is owned by the Prompt Engineer.
- The **input-variability map** is co-authored with product (`ai-augmented-product-manager`) — you catalogue, they prioritise.
- The **structured-output schema** is co-authored with engineering (`applied-ai-engineer`, `context-engineer`); you propose, they wire into application code (mod-108).
- The **success criteria** are negotiated with eval (`ai-eval-engineer`) — you author pass-rates; they validate the eval instrument.
- The **failure-mode inventory** overlaps heavily with risk (`ai-risk-engineer`) and the agentic-safety peer for agent-shaped features — flag safety-sensitive entries and co-sign.

## Summary

- The **prompt specification** is a seven-section artifact — task, intent, input variability, outputs, schema, failures, success criteria — authored *before* the prompt text.
- It is not the prompt text (which implements it) and not the design doc (which wraps it); it is the machine-readable-adjacent core contract.
- Writing the spec first makes scope conversations legible, reviews reproducible, and version history semantic.
- Every subsequent module in this track (104–112) operates on a spec; without one, the module is operating on a guess.
- The rest of this module teaches you how to extract a spec from a product brief (chapter 02), reframe ambiguous asks into one (chapter 03), harden it against disconfirming evidence (chapter 04), negotiate it across peers (chapter 05), decide whether one spec or several is right (chapter 06), and author it in a format compatible with downstream tooling (chapter 07).
