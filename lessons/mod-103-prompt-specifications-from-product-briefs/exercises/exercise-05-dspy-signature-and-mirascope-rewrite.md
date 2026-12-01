# exercise-05: DSPy Signature and Mirascope Rewrite

**Estimated effort:** 3 hours

## Objective

Take the prose spec you authored in exercise-01 (and the single-turn-or-chain decision from exercise-04) and translate it into both a DSPy Signature and a Mirascope typed prompt. Run both against a shared eval set. Compare authoring experience, review experience, and runtime behaviour. Produce a short recommendation on which surface fits the feature, and a two-surface-maintenance protocol so the prose spec and the typed-code artifact do not drift.

Reinforces chapter 07 ("Authoring the Spec as Prompt-as-Code"). Feeds into mod-105 (platform selection for the prompt registry) and mod-108 (structured outputs).

## Prerequisites

- Exercises 01-04 complete; the prose spec exists, the failure-mode inventory is populated, and the single-turn-vs-chain decision is made.
- Python 3.10+ environment with both [DSPy](https://dspy.ai/) and [Mirascope](https://mirascope.com/) installable (`pip install dspy mirascope pydantic`).
- API keys for at least one provider the two libraries both support (Anthropic / OpenAI / Google / Ollama for local open-weight models).
- The eval harness from exercise-02 that can run a batch of cases through a callable and record outputs.

## Steps

1. **Read the primary references.** Spend 20-40 minutes on:
   - [DSPy docs](https://dspy.ai/) — the Signature, Module, Predict / ChainOfThought primitives, and the compilation story (BootstrapFewShot, MIPROv2). The paper is [Khattab et al. — "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (arXiv:2310.03714, 2023)](https://arxiv.org/abs/2310.03714).
   - [Mirascope docs](https://mirascope.com/) — the `@<provider>.call` decorator, the `@prompt_template` / docstring prompt, the `response_model` Pydantic contract.

   Note: the two libraries evolve. If an API has changed, use the current docs, not the exact snippets in chapter 07. The authoring *discipline* is what transfers.

2. **Author the DSPy signature.** In `code/05_signature.py`, write a `dspy.Signature` subclass for your feature. Capture:
   - The task statement as the docstring.
   - Each input as a typed `InputField` with a `desc` carrying the variability notes from the spec.
   - Each output as a typed `OutputField`, using `Literal[...]` for enumerations, `Optional[...]` for conditional fields, and explicit `desc`s derived from the spec's expected-outputs section.
   - A sibling `FAILURES: list[dict]` encoding the failure-mode inventory.
   - A sibling `EvalContract(pydantic.BaseModel)` encoding the signed success criteria from exercise-03.

   Load the signature via `dspy.Predict(YourSignature)` (or `dspy.ChainOfThought`, if your chapter-06 decision calls for reasoning) and call it against two or three inputs to confirm it works end-to-end.

3. **Author the Mirascope typed prompt.** In `code/05_mirascope.py`, write the equivalent as:
   - A `pydantic.BaseModel` for the output schema, matching your exercise-01 `schemas/` file.
   - A `@<provider>.call(response_model=...)` decorated function with the prompt authored in the docstring via `@prompt_template(...)` (or the current equivalent).
   - The function parameters carry the inputs with explicit types.

   Same sibling `FAILURES` and `EvalContract` definitions, shared between both code files if possible (a `code/05_shared.py` import for both).

4. **Run both against the shared eval set.** Use 20-40 cases from your exercise-02 goldens (mix of obvious failures and real-input samples). Record for each case:
   - Output from the DSPy surface.
   - Output from the Mirascope surface.
   - Pass/fail against the spec's success criteria.
   - Observed tokens in / out per call.
   - Observed latency per call.

5. **Measure drift vs. the prose spec.** In `notes/05-drift-audit.md`, do the two-surface drift check:
   - For each field in the prose spec's expected-outputs section, confirm the DSPy `OutputField` type and `desc` and the Mirascope Pydantic field match.
   - For each row in the failure-mode inventory, confirm both `FAILURES` lists cover it.
   - For each row in the success criteria, confirm both `EvalContract` models carry the threshold.
   - Flag any drift (a mismatch is a bug in one of the three surfaces; fix it).

6. **Write the authoring-experience note.** In `notes/05-ae-note.md`, 3-5 paragraphs comparing:
   - Time to author the DSPy signature vs. the Mirascope function.
   - Review surface: what would a peer reviewer have to open in each case to re-read the task statement, the schema, the failure inventory.
   - IDE / typing experience: how well does each cooperate with pyright / mypy and your editor's completion.
   - Test experience: how easy is it to mock the function for tests, and to run eval against it.
   - Automatic optimisation: did you use (or plan to use) DSPy's compilation to tune few-shot or chain-of-thought selection? If yes, record the results briefly; mod-105/mod-106 drill this in depth.

7. **Produce the recommendation.** In `notes/05-recommendation.md`, one page:
   - Which surface you recommend for this feature, with 2-4 specific reasons.
   - What you would *not* use the losing surface for.
   - The conditions under which you would revisit the choice (feature changes shape, optimisation lane opens up, team adopts a different registry platform).

8. **Author the two-surface-maintenance protocol.** In `notes/05-maintenance-protocol.md`:
   - When the prose spec changes, which side changes first and who owns the catch-up.
   - How drift is detected (a pre-commit hook, a CI check, a quarterly manual audit).
   - What a "spec change" is vs. a "prompt text change" vs. a "code refactor" — only the first requires updating all three surfaces.
   - Where the sign artifacts for the prose spec live vs. where the code reviews for the typed surface live, and how they cross-reference.

9. **Cross-provider check.** Change the backend model in each surface — in DSPy via `dspy.configure(lm=...)`, in Mirascope via swapping the decorator. Run the same eval set against a second provider (Anthropic → OpenAI, or vice versa). Record the behavioural delta. This is a preview of mod-104; here, the point is that the typed surface *carries across providers* without a prompt rewrite.

## Acceptance criteria

- `code/05_signature.py` is a complete DSPy signature with typed input/output fields, descriptions, sibling failures list, and sibling eval contract. It is callable end-to-end.
- `code/05_mirascope.py` is a complete Mirascope typed prompt with a Pydantic response model. It is callable end-to-end.
- The shared eval run produces pass/fail numbers for both surfaces on 20+ cases.
- `notes/05-drift-audit.md` confirms (or flags) field-level correspondence between prose spec, DSPy, and Mirascope surfaces.
- `notes/05-ae-note.md` has concrete observations on the five dimensions (authoring time, review surface, typing, testing, optimisation). Not generic.
- `notes/05-recommendation.md` has a specific recommendation with specific reasons tied to your feature.
- `notes/05-maintenance-protocol.md` is implementable — a new author could pick it up and run it next week.
- The cross-provider check records a second-provider eval run for at least one of the two surfaces.

## Stretch goals

- **Add an optimisation lap in DSPy.** Pick a metric (schema-validity rate, F1 against goldens, or a judge-rubric-based score) and run `BootstrapFewShot` or `MIPROv2` against your signature with 20-30 training examples. Record the delta against the hand-authored version. Note where the optimisation helped and where it hurt interpretability. The exercise is the first touch of what mod-105 / mod-106 and `ai-eval-engineer` drill; keep the results handy for those modules.
- **Decompose the chain in DSPy.** If your exercise-04 decision was a chain, write each sub-step as its own `Signature` and compose them in a `dspy.Module`. Measure vs. the same chain hand-authored in Mirascope (or hand-rolled Python calling your Mirascope functions in sequence).
- **Author a hand-rolled minimal wrapper.** Write a third version using neither library: a 50-line Python module with a Pydantic response model, a plain-string prompt template, and a direct provider-SDK call. Compare to DSPy and Mirascope on authoring time and observable behaviour. For some teams this is the right starting point; the exercise clarifies when the frameworks pay back their dependency cost.
- **Score a mod-105 registry platform's fit.** Pick one of the mod-105-candidate platforms (PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Portkey, Vellum, Braintrust) and sketch how your typed surface would check into its registry. Which platform's model matches DSPy's compilation story? Which matches Mirascope's typed-prompt-as-file story? Capture in `notes/05-registry-fit.md`.
- **Run a design-doc pass with the typed code embedded.** mod-110 will ask for a prompt design doc; prototype it now with the typed-code surface embedded as a code block. The design doc reviewer should be able to read the code block and know what the prompt does without opening the prose spec. If they cannot, the typed surface is under-commented.
