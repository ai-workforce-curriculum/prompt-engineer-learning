# mod-103-prompt-specifications-from-product-briefs: Prompt Specifications from Product Briefs

**Estimated effort:** 12 hours

The third module of the track. mod-101 pinned the role; mod-102 gave it the pattern vocabulary. mod-103 is where the role's primary daily artifact — the **prompt specification** — gets written. Everything downstream (cross-provider authoring in mod-104, versioning in mod-105, evaluation in mod-106, safety in mod-107, structured outputs in mod-108, agent prompts in mod-109, peer review in mod-110, observability in mod-111, portfolio in mod-112) operates against a spec. Without one, those modules are operating on a guess.

The methodological grounding uses [Reynolds & McDonell — "Prompt Programming for Large Language Models" (arXiv:2102.07350)](https://arxiv.org/abs/2102.07350) and [Mishra et al. — "Reframing Instructional Prompts to GPTk's Language" (arXiv:2109.07830)](https://arxiv.org/abs/2109.07830) as the lens for turning ambiguous product asks into prompts the model can execute. Chapter 03 operationalises both as an authoring pass; chapter 04 hardens the spec with the failure-first authoring loop drawn from [Shankar et al. — "SPADE" / "Who Validates the Validators?"](https://arxiv.org/abs/2401.03038) and [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/).

## Learning objectives

- Translate a product-feature brief (PRD, design mock, Jobs-To-Be-Done, example conversation) into a written prompt specification — task statement, user-intent frame, input-variability map, expected outputs, structured-output schema, failure-mode inventory, success criteria measurable by eval.
- Apply Reynolds & McDonell 'Prompt Programming' and Mishra et al. 'Reframing Instructional Prompts' as the methodology for reframing ambiguous product asks into prompts the model can execute.
- Author the spec against disconfirming evidence: generate the obvious failure examples first, then write the prompt to pass them; then collect the subtle failure examples the obvious prompt misses.
- Negotiate the spec with product, design, and engineering peers; iterate without silently shifting scope; lock the success-criteria contract before authoring the prompt text.
- Compose decomposed prompts (one prompt per sub-goal) when a single prompt cannot cover the task; defend the decomposition against cost / latency / observability trade-offs.
- Author the prompt spec in a prompt-as-code style compatible with downstream versioning (mod-105) and evaluation (mod-106) — DSPy signatures and Mirascope-style typed prompts as alternative authoring surfaces.

## Chapters

1. [The Prompt Specification Artifact](01-what-a-prompt-spec-is.md) — the seven-section artifact, spec-vs-text-vs-design-doc, and a worked code-review-assistant spec.
2. [Reading a Product Brief for Prompt Risk](02-reading-a-product-brief.md) — the ten-step brief-to-spec extraction routine; what PRDs, design mocks, JTBD statements, and example conversations each feed into the spec best.
3. [Prompt Programming and Instructional Reframing](03-prompt-programming-and-reframing.md) — Reynolds & McDonell's four-pass edit; Mishra et al.'s six reframes (pattern, itemizing, decomposition, restraining, specializing, breakdown) applied as a 30–60 minute spec-authoring pass.
4. [Authoring Against Disconfirming Evidence](04-disconfirming-examples-first.md) — the four-pass failure-first loop; the chapter-04 taxonomy of failure classes; obvious vs. subtle failures; red-teaming; stopping rules.
5. [Negotiating the Spec with Product, Design, and Engineering](05-negotiating-the-spec.md) — three distinct conversations; locking the numeric / dataset-anchored / signed success-criteria contract; iteration without silent scope shift.
6. [One Spec or Several: the Decomposition Decision](06-decomposition-decision.md) — the five signals, three real costs (latency / cost / observability), the spec-stack artifact, and the line with agent-architecture peers.
7. [Authoring the Spec as Prompt-as-Code](07-prompt-as-code-authoring.md) — DSPy signatures and Mirascope typed prompts as alternative typed surfaces; the two-surface-maintenance discipline.

## Exercises

- [exercise-01](exercises/exercise-01-feature-brief-to-prompt-spec-walkthrough.md) — feature brief to prompt spec walkthrough (3h).
- [exercise-02](exercises/exercise-02-disconfirming-examples-first-authoring-pass.md) — disconfirming-examples-first authoring pass (3h).
- [exercise-03](exercises/exercise-03-scope-negotiation-with-pm-design-eng.md) — scope negotiation with PM, design, and engineering (3h).
- [exercise-04](exercises/exercise-04-decomposed-prompt-vs-single-turn-decision-memo.md) — decomposed prompt vs single-turn decision memo (3h).
- [exercise-05](exercises/exercise-05-dspy-signature-and-mirascope-rewrite.md) — DSPy signature and Mirascope rewrite (3h).

## Resources

See [resources.md](resources.md) for the full external-reference list.
