# mod-105-prompt-versioning-and-lifecycle: Prompt Versioning, Libraries, and Lifecycle

**Estimated effort:** 14 hours

The fifth module of the track. mod-101 drew the role; mod-102 gave it vocabulary; mod-103 turned product briefs into specifications; mod-104 taught the authoring idioms across providers. mod-105 is where the prompt artifact gets *managed*. The craft of writing a good prompt is only half the job; the other half is treating the prompt as a first-class product artifact — versioned, reviewed, evaluated, canaried, rolled back — with the same change-management rigour the surrounding code already has.

The learning objective is explicit: every prompt change ships with a semver, a change note, a named owner, review approvals, pinned dependencies, and an eval delta. The lifecycle — authoring, review, staging, canary, production, rollback, retirement — runs on a registry (one of nine credible platforms; you pick one) and gates each transition on evidence.

## Learning objectives

- Treat prompts as first-class product artifacts — semantic versions, change notes, named owners, review approvals, dependency pins (provider + model + decoding config).
- Stand up a prompt registry on one platform of choice — [PromptLayer](https://docs.promptlayer.com/), [Humanloop](https://humanloop.com/docs), [Latitude](https://docs.latitude.so/), [Langfuse](https://langfuse.com/docs/prompts/get-started), [LangSmith](https://docs.smith.langchain.com/), [Portkey](https://portkey.ai/docs), [Vellum](https://docs.vellum.ai/), [Braintrust](https://www.braintrust.dev/docs), or [Mirascope](https://mirascope.com/docs/) — and run a complete authoring → review → staging → rollout loop.
- Gate every prompt change on an eval delta (mod-106 methodology) — no eval, no merge; regression fixtures only ever grow.
- Canary new prompts against a population slice; monitor model-specific signals; roll back safely when the regression shows.
- Author the prompt-change review template — context (what changed and why), eval delta (goldens, regressions, side-by-side), risk (new failure modes), rollout plan (canary slice, rollback trigger), owner (who gets paged).
- Compose with prompt-as-code frameworks ([DSPy](https://dspy.ai/) signatures, [Mirascope](https://mirascope.com/) typed prompts) so the prompt artifact plays well with Git review and semantic diffing; use [Anthropic's prompt generator](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-generator) (meta-prompt) and similar as drafting assistants, not authoritative authors.

## Chapters

1. [Prompts as First-Class Product Artifacts](01-prompts-as-first-class-artifacts.md) — the stance; the nine fields that turn a prompt string into a versioned artifact; semver applied to prompts.
2. [Choosing and Standing Up a Prompt Registry](02-choosing-and-standing-up-a-registry.md) — the nine-platform landscape and a five-question decision cascade; what "stand it up end-to-end" means concretely.
3. [The Authoring → Review → Staging → Rollout Loop](03-the-authoring-to-rollout-loop.md) — the seven-state lifecycle; environment labels; SDK retrieval by label; cache, staleness, and bundled-fallback discipline.
4. [The Eval-Gated Change Workflow](04-eval-gated-change-workflow.md) — the delta report; the flat gating protocol; the regression-fixture ratchet; the boundary with `ai-eval-engineer`.
5. [Canary and Rollback](05-canary-and-rollback.md) — slice mechanisms; the seven monitoring signals that catch drift; automatic vs page-a-human triggers; rehearsing the rollback.
6. [The Prompt-Change Review Template](06-the-prompt-change-review-template.md) — the six-section template with a worked example; common failure modes; hotfix and rollback variants.
7. [Prompt-as-Code and Meta-Prompts](07-prompt-as-code-and-meta-prompts.md) — DSPy signatures, Mirascope typed prompts, and meta-prompt generators as drafting assistants; how they compose with the registry.

## Exercises

- [exercise-01](exercises/exercise-01-stand-up-one-prompt-registry-end-to-end.md) — Stand up one prompt registry end to end: pick a platform, author a prompt, label-promote, rollback (3h).
- [exercise-02](exercises/exercise-02-semantic-versioning-and-change-note-authoring.md) — Semantic versioning and change note authoring for five hypothetical prompt changes (2h).
- [exercise-03](exercises/exercise-03-eval-gated-prompt-change-workflow.md) — Author a golden set, a regression set, and a full delta report; defend the merge against the chapter 04 gate (3h).
- [exercise-04](exercises/exercise-04-canary-and-rollback-for-one-prompt-change.md) — Build a routing shim, run a canary with monitoring signals, inject a regression, execute the rollback (3h).
- [exercise-05](exercises/exercise-05-prompt-review-template-authoring-and-dry-run.md) — Author the reusable review template; fill it in for the 1.1.0 change; add hotfix and rollback variants (2h).

## Resources

See [resources.md](resources.md) for the full external-reference list.
