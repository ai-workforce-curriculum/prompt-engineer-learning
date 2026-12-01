# Resources for mod-106 — Prompt-Centric Evaluation

Primary references cited across this module's chapters and exercises.

## The Husain stance (chapter 01, chapter 08)

The practitioner canon the module is modelled on. Read the first piece before any other.

- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) — the canonical statement of the eval-loop stance.
- [Eugene Yan — "Task-specific LLM Evals"](https://eugeneyan.com/writing/evals/) — complementary practitioner synthesis.
- [Chip Huyen — AI Engineering (O'Reilly, 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) — the evals chapter in particular.
<!-- needs-research: add Hamel Husain's follow-up LLM-as-judge essay and Eugene Yan's companion LLM-evaluators piece once the canonical URLs are verified. -->


## LLM-as-a-judge and calibration failure modes (chapter 03)

The empirical literature the chapter-03 defences are built against.

- [Zheng et al. — "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (arXiv:2306.05685)](https://arxiv.org/abs/2306.05685) — position bias, verbosity bias, self-enhancement bias documented empirically.
- [Panickssery, Bowman, Feng — "LLM Evaluators Recognize and Favor Their Own Generations" (arXiv:2404.13076)](https://arxiv.org/abs/2404.13076) — model-family preference / self-preference.
- [Shankar et al. — "Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences" (arXiv:2404.12272)](https://arxiv.org/abs/2404.12272) — practitioners iterate eval criteria more than they iterate prompts; look-at-your-data discipline.
- [LMSYS — Chatbot Arena leaderboard](https://chat.lmsys.org/) — length-controlled rankings in practice.
<!-- needs-research: add a second primary-source paper quantifying length bias in LLM judges once verified (candidates: a follow-up to MT-Bench, AlpacaEval's length-controlled study, or the Arena-Hard-Auto write-up). -->


## Eval harnesses (chapter 05, exercise-03, exercise-04)

All four are actively maintained. Pick one at feature altitude; the artifacts port.

- [Promptfoo — getting started](https://www.promptfoo.dev/docs/intro/) — open-source, CLI-first, used as chapter 05's worked example.
- [Promptfoo — GitHub repository](https://github.com/promptfoo/promptfoo)
- [Promptfoo — LLM-as-judge configuration](https://www.promptfoo.dev/docs/configuration/expected-outputs/model-graded/)
- [Promptfoo — GitHub Action](https://github.com/promptfoo/promptfoo-action)
- [Braintrust — docs](https://www.braintrust.dev/docs) — hosted evals-first platform; dataset + playground + eval UI.
- [Braintrust — evals quickstart](https://www.braintrust.dev/docs/guides/evals)
- [LangSmith — docs](https://docs.smith.langchain.com/) — eval harness integrated with LangChain traces.
- [LangSmith — evaluation concepts](https://docs.smith.langchain.com/evaluation/concepts)
- [Humanloop — docs](https://humanloop.com/docs) — prompt-management + eval hybrid.

## Golden-set discipline (chapter 02, exercise-01)

- [OpenAI Evals — GitHub repository](https://github.com/openai/evals) — reference implementations of many eval shapes; useful as a vocabulary source.
<!-- needs-research: add Hamel Husain's "field guide" essay and relevant Shreya Shankar practitioner-ML-observability writing once canonical URLs are verified. -->


## Decoding configuration and model behaviour (chapter 05)

- [Anthropic — Messages API (parameters)](https://docs.anthropic.com/en/api/messages) — temperature, max_tokens, top_p semantics.
- [OpenAI — Reproducible outputs with the seed parameter](https://platform.openai.com/docs/guides/text-generation/reproducible-outputs) — seed behaviour.
- [Google — Gemini API — generation config](https://ai.google.dev/gemini-api/docs/text-generation) — Gemini-side decoding parameters.

## Regression-set and incident-driven eval (chapter 06, exercise-05)

- [Simon Willison — prompt-injection corpus](https://simonwillison.net/tags/prompt-injection/) — real incident write-ups that feed regression fixtures.
- [Greshake et al. — "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection" (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173) — the canonical indirect-injection paper, used as a fixture source in mod-107 and this module.
- [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — the attack-class taxonomy a fixture tags into.

## Cooperation contract (chapter 07, exercise-06)

The sibling learning track and governance anchors.

- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) — the peer role's own track; read the module boundary from the other side.
- [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) — governance language for role boundaries at scale.
- [NIST GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) — generative-AI-specific eval guidance.

## Statistical rigour (deferred to `ai-eval-engineer`, chapter 07)

These are references for the *concepts* a Prompt Engineer should recognise, not for the implementation work (which defers up).

- [Efron & Tibshirani — "An Introduction to the Bootstrap" (1993)](https://www.taylorfrancis.com/books/mono/10.1201/9780429246593/introduction-bootstrap-bradley-efron-robert-tibshirani) — the methodological reference for bootstrap confidence intervals.
- [Dror et al. — "The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing" (ACL 2018)](https://aclanthology.org/P18-1128/) — testing discipline the eval-engineer peer will apply at corpus scale.

## Related within the track

The modules this one connects to directly. Read their READMEs before authoring across the boundary.

- [mod-101 — Role, ladder, and scope boundary](../mod-101-role-ladder-and-scope-boundary/README.md) — the boundary with `ai-eval-engineer` that chapter 07 pins concretely.
- [mod-103 — Prompt specifications from product briefs](../mod-103-prompt-specifications-from-product-briefs/README.md) — chapter 04's product-altitude success criteria come from here.
- [mod-104 — Cross-provider prompt authoring](../mod-104-cross-provider-prompt-authoring/README.md) — the model-ID pinning discipline the sweep harness relies on.
- [mod-105 — Prompt versioning and lifecycle](../mod-105-prompt-versioning-and-lifecycle/README.md) — the gate this module's artifacts feed.
- [mod-107 — Prompt safety and adversarial robustness](../mod-107-prompt-safety-and-adversarial-robustness/README.md) — adversarial fixtures that enter chapter 06's regression set.
- [mod-109 — Agent system prompts and personas](../mod-109-agent-system-prompts-and-personas/README.md) — where agent-trajectory eval (out of scope here) is picked up.
- [mod-111 — Prompt observability and incident review](../mod-111-prompt-observability-and-incident-review/README.md) — the production-trace work and incident retros that chapter 06's regression ratchet consumes.
- [mod-112 — Career ladder and portfolio positioning](../mod-112-career-ladder-and-portfolio-positioning/README.md) — the compounding portfolio role the chapter-08 write-up plays.
