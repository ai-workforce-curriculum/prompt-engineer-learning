# mod-101-role-ladder-and-scope-boundary: Prompt Engineer — Role, Ladder, and Scope Boundary

**Estimated effort:** 12 hours

The opening module of the track. It answers four questions that every subsequent module depends on: *what is this role*, *where does it sit on the ladder*, *where does its ownership end against neighbouring roles*, and *what toolchain does it operate on*. It closes by producing the one-page scope contract you will carry into every feature.

## Learning objectives

- Define the Prompt Engineer role as the product-side specialist owning prompt text, prompt lifecycle, and the prompt-authoring craft at an AI-powered product company — grounded in [Anthropic's prompt-engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview), [OpenAI's prompt-engineering guide](https://platform.openai.com/docs/guides/prompt-engineering), [Google Gemini's prompting-strategies guide](https://ai.google.dev/gemini-api/docs/prompting-strategies), and the [DAIR.AI](https://www.promptingguide.ai/) / [Learn Prompting](https://learnprompting.org/) open-source canon.
- Position the role on the AI Workforce ladder — above `ai-workflow-specialist` (level 15), peer to `ai-augmented-product-manager` and `ai-augmented-consultant` (level 30), below `ai-augmented-team-manager` (level 40).
- Draw the ownership line vs. the AI Engineering family: `context-engineer` (peer-up altitude, L30), `llm-application-developer` (L20), `applied-ai-engineer` (peer, L30), `ai-eval-engineer` (peer, L30), `rag-engineer` / `agentic-ai-engineer` / `fine-tuning-engineer` (peers, L30).
- Draw the ownership line vs. the AI Governance family: `ai-risk-engineer` (peer, L25), `agentic-safety-engineer` (L40).
- Internalise [Karpathy's "State of GPT"](https://www.youtube.com/watch?v=bZQun8Y4L2A) framing of prompting as programming an LLM "brain", and [Reynolds & McDonell's "prompt programming"](https://arxiv.org/abs/2102.07350) framing.
- Set up the cross-provider authoring toolchain (Anthropic + OpenAI + Google SDKs; one open-weight runtime; [Promptfoo](https://www.promptfoo.dev/docs/intro/); a prompt registry — pick one of PromptLayer / Humanloop / Latitude / Langfuse / LangSmith) that subsequent modules exercise.
- Author a one-page **prompt-authoring scope contract** for one application you already know — enumerating which prompt artifacts this role owns, which belong to each named peer, and which defer up / down / out.

## Chapters

1. [What a Prompt Engineer Owns](01-what-a-prompt-engineer-owns.md) — the role, grounded in the four canonical provider / open-source descriptions, and the seven artifacts the role delivers.
2. [Ladder Position in the AI Workforce Family](02-ladder-position-in-the-ai-workforce-family.md) — level 30 placement, who sits below (`ai-workflow-specialist`), peer (`ai-augmented-product-manager`, `ai-augmented-consultant`), and above (`ai-augmented-team-manager`).
3. [Boundary With the AI Engineering Family](03-boundary-with-ai-engineering.md) — the ownership line against `context-engineer`, `llm-application-developer`, `applied-ai-engineer`, `ai-eval-engineer`, `rag-engineer`, `agentic-ai-engineer`, `fine-tuning-engineer`.
4. [Boundary With the AI Governance Family](04-boundary-with-ai-governance.md) — the ownership line against `ai-risk-engineer` and `agentic-safety-engineer`; the public governance anchors (OWASP, NIST, EU AI Act, provider model specs) a Prompt Engineer is expected to apply at the prompt-text level.
5. [Prompting as Programming](05-prompting-as-programming.md) — Karpathy's "State of GPT" and Reynolds & McDonell's "Prompt Programming" as the stance that carries through the rest of the track.
6. [Cross-Provider Authoring Toolchain](06-cross-provider-authoring-toolchain.md) — Anthropic / OpenAI / Google SDKs, one open-weight runtime, Promptfoo, prompt registry, scaffold directory.
7. [The Prompt-Authoring Scope Contract](07-the-prompt-authoring-scope-contract.md) — the one-page template, a fully worked example, and how it feeds the rest of the curriculum.

## Exercises

- [exercise-01](exercises/exercise-01-read-anthropic-and-openai-prompt-overviews-and-annotate.md) — Read Anthropic and OpenAI prompt overviews side-by-side and annotate.
- [exercise-02](exercises/exercise-02-role-scope-and-deferral-contract-vs-peers.md) — Role scope and deferral contract vs. named peers.
- [exercise-03](exercises/exercise-03-karpathy-state-of-gpt-reading-ledger.md) — Karpathy "State of GPT" reading ledger.
- [exercise-04](exercises/exercise-04-cross-provider-authoring-toolchain-bootstrap-and-smoke-test.md) — Cross-provider authoring toolchain bootstrap and smoke test.
- [exercise-05](exercises/exercise-05-prompt-authoring-scope-contract-for-one-app.md) — Prompt-authoring scope contract for one application you already know.

## Resources

See [resources.md](resources.md) for the full external-reference list.
