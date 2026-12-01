# Public Industry Prompt-Engineering Practice

## Motivation

The chapters above built a collaboration pattern grounded in the
ownership rule, the authoring disciplines of the earlier modules,
and primary provider documentation. The pattern is also *visible
in the public record*. Several product companies and provider
organisations have published enough of their prompt-engineering
practice to study the collaboration shape directly.

Reading these sources is not optional. They are the reference
shape new hires in this role are expected to have read. They
substitute, in part, for the lack of internal documentation most
young product teams have around their prompt work.

This chapter is a reading list with annotations. Each entry notes
what the source teaches, which earlier chapter of this module it
grounds, and what to carry forward into project 103's end-to-end
prompt-engineering package. The companion exercise (exercise 05)
has you build a reading ledger from this material.

A caveat: the public record is thin compared to the private
record. Most product companies' prompt-engineering practice lives
in internal documents. The sources below are the ones that
*publish*. Expect their readable detail to exceed your own
employer's; use them as the ceiling to raise your team toward,
not as the floor.

<!-- needs-research: live posting sampling (deferred this cycle)
     will also surface additional named product teams whose
     prompt-engineering practice is publicly visible; refresh this
     chapter's reading list when that evidence lands. -->

## 1. Brex — "Prompt engineering guide" (GitHub, 2023 →)

Reference: [github.com/brexhq/prompt-engineering](https://github.com/brexhq/prompt-engineering).

Brex (a fintech) released its internal prompt-engineering guide on
GitHub in 2023, maintained since. The guide is written for one
function (applied AI) and intended to be read by product, design,
and content partners. Its shape is the closest public match to the
"prompt as a reviewable document" pattern this module teaches.

What it teaches:

- **Prompt artifacts as documents.** The guide treats prompts
  with the same documentation discipline as code — the artifact
  is a document, not a line.
- **A vocabulary peers can share.** Terms like "role," "task,"
  "format," "examples," "constraints" appear in a shape that a
  non-author can read and use.
- **Versioning and iteration posture.** Prompts are iterated with
  explicit change rationale, not edited in place.
- **Limits named explicitly.** The guide names what prompt
  engineering does *not* solve (model capability limits, data
  limits), which is the same posture this role's feasibility read
  requires in chapter 03.

Grounds: chapter 02 (the design doc template), chapter 03 (PM
collaboration pattern — the feasibility read).

Carry forward: when you author section 4 of your prompt design
doc, Brex's guide is the public pattern for the "rejected
variants" paper trail.

## 2. Anthropic Prompt Library

Reference: [docs.anthropic.com/en/resources/prompt-library](https://docs.anthropic.com/en/resources/prompt-library).

Anthropic maintains a public library of prompts organised by task.
Every entry has consistent *role*, *task description*, *example
input*, *example output*. Users of the library — who are almost
always non-authors — are intended to be able to understand what
each prompt does without reading the prompt text itself.

What it teaches:

- **A consistent entry shape.** The library demonstrates that a
  *consistent* section order across every prompt artifact is
  more useful to the reader than a *bespoke* section order per
  artifact. Chapter 02's twelve fixed sections descend from the
  same principle.
- **Worked examples.** Every entry includes inputs and outputs
  the reader can execute mentally. This is the shape sections 3
  and 4 of the design doc should produce.
- **Role + task + output framing.** The framing matches
  Anthropic's broader prompt-engineering documentation (role,
  task, examples, output format), which is the Anthropic idiom
  mod-104 taught.

Grounds: chapter 02 (section shape), chapter 04 (Anthropic
idiom).

Carry forward: read the library before section 9 (persona and
voice) — the role-framing phrasings in the library are usable
as starting points for persona specs.

## 3. OpenAI Cookbook

Reference: [cookbook.openai.com](https://cookbook.openai.com/).

The OpenAI Cookbook is a public repository of recipes — runnable
Jupyter notebooks and Markdown docs that demonstrate specific
patterns on OpenAI models. Every recipe is authored by one person
and intended to be executed by a reader who did not write it.

What it teaches:

- **Executable examples.** The recipe is not advice; it is a
  runnable artifact a non-author can reproduce. This is the test
  section 4 of the design doc must pass.
- **Specific-task scope.** Each recipe addresses one well-scoped
  task — structured extraction, function calling, embedding
  search, image generation. This is the same scoping discipline
  the mod-103 spec requires.
- **Author identity.** The Cookbook names an author per recipe.
  The ownership discipline — one author per artifact — is the
  same one chapter 01 of this module argued.

Grounds: chapter 02 (section 4 — the worked prompt example),
chapter 04 (OpenAI idiom), chapter 08 (one author, multiple
signers).

Carry forward: when you prepare for exercise 01's peer review,
pick a Cookbook recipe adjacent to your feature and study its
inputs-and-outputs framing.

## 4. Anthropic — "Building effective agents" and "How we built our multi-agent research system"

References:
- [anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
- [anthropic.com/engineering/built-multi-agent-research-system](https://www.anthropic.com/engineering/built-multi-agent-research-system)

Anthropic's engineering and research writeups on agent authoring
describe the practice from the inside of a frontier lab. The
second post walks through how a multi-agent research system was
designed, with explicit discussion of trade-offs the authoring
team made — a rare published example of the cross-functional
conversation this module is about.

What it teaches:

- **Design-level trade-offs are *authored*.** The decision to use
  a specific decomposition, to use parallel vs. serial agents, to
  use specific scratchpad shapes — these are presented as authored
  decisions with rationale, which is the same posture the design
  doc requires in section 4's rejected-variants list.
- **Cross-functional review implicit in the writing.** The posts
  reference safety, evaluation, and infrastructure considerations
  as part of the authoring decision, not as external gates. This
  is the integrated posture chapter 02's template encodes.

Grounds: chapter 01 (motivation — prompt as cross-functional
artifact), chapter 02 (section 4 — rejected variants).

Carry forward: for project 102's agent system-prompt stack, these
writeups are the closest public reference shape.

## 5. OpenAI Model Spec

Reference: [model-spec.openai.com](https://model-spec.openai.com/).
The announcement is at [openai.com/index/introducing-the-model-spec](https://openai.com/index/introducing-the-model-spec/).

The OpenAI Model Spec is a published, versioned document stating
how OpenAI's models resolve conflicts across instruction channels
— developer, system, user, tool-output. It is the clearest public
example of a document authored by a provider that other roles
(developers, risk engineers, legal) depend on.

What it teaches:

- **A document that other roles sign against.** Developers rely
  on the spec's behaviour commitments; risk engineers use it to
  characterise failure modes; legal uses it to frame acceptable
  use. The design doc this module teaches is the feature-level
  version of the same posture.
- **Explicit decision rules.** The spec writes out what the model
  is expected to do when instructions conflict. The feature-level
  equivalent in section 7 of the design doc ("instruction
  hierarchy posture") inherits the pattern.

Grounds: chapter 06 (risk-engineer collaboration — the hierarchy
posture) and chapter 07 (legal — how a public document grounds
reviewed strings).

## 6. Claude's Constitution

Reference: [anthropic.com/news/claudes-constitution](https://www.anthropic.com/news/claudes-constitution),
with the research grounding in
[Bai et al. — Constitutional AI (arXiv:2212.08073)](https://arxiv.org/abs/2212.08073)
and the extension in
[Collective Constitutional AI](https://www.anthropic.com/news/collective-constitutional-ai-aligning-a-language-model-with-public-input).

Claude's Constitution is Anthropic's published set of principles
used in training. Like the OpenAI Model Spec it is a document
other roles depend on — but with different composition: principles
rather than decision rules.

What it teaches:

- **Principles vs. rules.** The Constitution is principle-based;
  the Model Spec is rule-based. A feature's prompt artifact can
  reference either (or both). Knowing which is the provider's
  posture informs how the prompt text appeals to the authored
  policy.
- **Public input into authored safety.** Collective
  Constitutional AI is an example of a public-input process
  shaping authored policy. For teams whose features touch user
  communities with strong preferences, this is a reference shape
  for how to run the content / design and legal conversations
  more broadly.

Grounds: chapter 07 (how authored policy references upstream
documents).

## 7. OpenAI Preparedness Framework and Anthropic Responsible Scaling Policy

References:
- [openai.com/preparedness](https://openai.com/preparedness/)
- [openai.com/safety](https://openai.com/safety/)
- [anthropic.com/news/anthropics-responsible-scaling-policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)

Both providers publish frameworks for evaluating frontier
capability tiers. These are the documents the risk-engineer peer
grounds the programme in when a feature is near the frontier (see
mod-109 chapter 08 for the escalation path).

What they teach:

- **A tiered risk posture.** Risk posture varies with capability
  tier; the authored prompt-artifact discipline varies with it
  too. Features at standard tier use the chapter-02 template;
  features at higher tiers also require the frontier-safety
  review mod-109 names.
- **Documented decision authority.** Both frameworks name who
  has authority at which tier. The sign-off record (section 12
  of the design doc) is the feature-level analogue.

Grounds: chapter 06 (risk engineer), chapter 08 (escalation
paths).

## 8. Hamel Husain — "Your AI Product Needs Evals"

Reference: [hamel.dev/blog/posts/evals](https://hamel.dev/blog/posts/evals/).

The canonical public writeup on treating evaluation as the
operational heart of a shipping AI product. mod-106 is grounded
in it; chapter 05 of this module cites it as the Prompt
Engineer's required reading before the eval-engineer handoff.

What it teaches:

- **Evals as a shared operational artifact.** The eval is not a
  final deliverable; it is a living document that every person
  on the team can read. This is the stance section 6 of the
  design doc depends on.
- **Scoped success criteria.** The article argues for making
  "quality" operationally measurable, which is the discipline the
  eval engineer requires of the Prompt Engineer in chapter 05.

Grounds: chapter 05 (eval-engineer collaboration).

## 9. Eugene Yan — Task-Specific LLM-Evals and Patterns

References:
- [eugeneyan.com/writing/evals](https://eugeneyan.com/writing/evals/)
- [eugeneyan.com/writing/llm-patterns](https://eugeneyan.com/writing/llm-patterns/)

Eugene Yan writes publicly about operationalising eval for LLM
systems and about LLM-system patterns broadly. Together with
Husain's article, these are the two public writeups on applied
eval craft that every Prompt Engineer should have read.

What they teach:

- **Pattern-level vocabulary for LLM apps.** The patterns post
  gives shared names to common application patterns (retrieval,
  rerank, routing, tool use). Having the vocabulary makes the
  cross-functional conversation shorter.
- **Task-specific eval authoring.** The eval post walks the
  authoring of a task-specific eval end to end — close to what
  exercise 01 of this module asks you to do.

Grounds: chapter 05 (eval), chapter 04 (engineering seam).

## 10. Chip Huyen — AI Engineering (O'Reilly)

Reference: [AI Engineering (O'Reilly, 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/).

Huyen's book takes the full AI-engineering stack and covers
collaboration patterns, evaluation, and deployment at book
length. A chapter-by-chapter read is beyond the scope of this
module; the chapters on evaluation, prompt engineering, and
inference are the ones most relevant to this role.

What it teaches:

- **A cross-functional taxonomy of roles.** The book names roles
  and responsibilities with enough specificity to cross-walk
  against this track's ownership rule. The mapping is close but
  not identical; reading it is useful calibration.
- **End-to-end deployment considerations.** Prompts do not exist
  in isolation; the book connects the authoring work to inference
  cost, latency, monitoring.

Grounds: chapters 04 (engineering seam), 05 (eval), 08 (review).

## 11. Linear — "How we use AI"

Reference: [linear.app/blog/how-we-use-ai-to-help-you-do-more](https://linear.app/blog/how-we-use-ai-to-help-you-do-more).

Linear (a product-development tool) publicly documents how it
uses AI inside its product. The post is short but specific: which
features use AI, how the team decides what to build, how the
features interact with user data.

What it teaches:

- **Public product-practice disclosure.** Writing about AI usage
  for users is itself a prompt-adjacent discipline. The post is a
  reference shape for what a user-facing explanation of AI
  behaviour can look like.
- **Scoped, pragmatic features.** Linear's AI features are
  narrow by design. The product-posture is informative for
  teams building AI features without the resources of a frontier
  lab.

Grounds: chapter 01 (motivation), chapter 03 (PM collaboration).

## 12. Primary provider prompt-engineering docs

The provider prompt-engineering docs are referenced throughout the
module. For this chapter, they are listed as the single most-
dense reference material:

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
  — and the companion
  [Anthropic — Interactive prompt-engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
  (GitHub). The tutorial is a hands-on, graded sequence; read it
  before your first peer review so the provider-idiom choices in
  section 4 are grounded.
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering).
- [Google Gemini — Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies).
- [Cohere — Prompt engineering docs](https://docs.cohere.com/docs/crafting-effective-prompts).
- [Mistral — Prompting capabilities](https://docs.mistral.ai/guides/prompting_capabilities/).

Each is the Prompt Engineer's canonical reference for the
provider's idiom. The cross-provider authoring work mod-104
drilled is grounded in these.

## 13. Open-source prompt-engineering canon

- [DAIR.AI — Prompt Engineering Guide](https://www.promptingguide.ai/).
- [Learn Prompting](https://learnprompting.org/).
- [Lilian Weng — Prompt Engineering (blog post)](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/).
- [Schulhoff et al. — "The Prompt Report" (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608).

These are the broader controlled vocabulary this track's mod-102
was grounded in. They remain useful as a shared reference across
teams; reading them end-to-end is the mod-102 obligation, not
this module's, but a Prompt Engineer who is losing a
cross-functional argument about terminology should cite them.

## 14. Prompt-ops platforms — product documentation

- [Promptfoo](https://www.promptfoo.dev/docs/intro/).
- [PromptLayer](https://docs.promptlayer.com/).
- [Humanloop](https://humanloop.com/docs).
- [Latitude](https://docs.latitude.so/).
- [Langfuse](https://langfuse.com/docs/prompts/get-started).
- [LangSmith](https://docs.smith.langchain.com/).
- [Braintrust](https://www.braintrust.dev/docs).
- [Portkey](https://docs.portkey.ai/).
- [Mirascope](https://mirascope.com/).

Each platform publishes its opinionated workflow — what a prompt
is, where it versions, how it reviews, how it ships. Reading at
least two of these documents side by side is useful calibration
for how your own registry entry should link to the design doc.
mod-105 was the module that required picking one; this chapter
revisits them as collaboration references.

## What to carry forward

By project 103 (the end-to-end package), the Prompt Engineer
should have:

- Read Brex's guide, the Anthropic Prompt Library, and at least
  two OpenAI Cookbook recipes.
- Read Husain's "Your AI Product Needs Evals" and at least one
  of Yan's writeups.
- Read the primary prompt-engineering docs of the three major
  providers they author against.
- Read the OpenAI Model Spec and Claude's Constitution end to
  end, even if the project is not frontier-tier.
- Read the Anthropic engineering writeups on agent authoring if
  any portion of the project is agentic.

That reading list is what exercise 05 of this module catalogues
and annotates. The ledger is your portable reference; keep it
with the design doc template.

## Summary

- A dozen public references describe the collaboration pattern
  this module teaches: Brex's guide, Anthropic Prompt Library,
  OpenAI Cookbook, Anthropic agent-authoring writeups, OpenAI
  Model Spec, Claude's Constitution, OpenAI Preparedness
  Framework / Anthropic RSP, Husain's "Your AI Product Needs
  Evals," Yan's evals and patterns posts, Chip Huyen's AI
  Engineering, Linear's "How we use AI," provider prompt-
  engineering docs, the open-source canon, and prompt-ops
  platform docs.
- Each reference is the public industry record of one slice of
  the collaboration — the design-doc shape, the review discipline,
  the evaluation posture, the frontier-tier escalation.
- The exercises require you to assemble a reading ledger from
  this material; the ledger is a portable reference used in every
  subsequent project.
- The public record is *thin* compared to the private record;
  treat these sources as the ceiling to raise your practice
  toward, not the floor.
