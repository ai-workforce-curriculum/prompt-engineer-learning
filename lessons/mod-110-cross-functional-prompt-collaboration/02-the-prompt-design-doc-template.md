# The Prompt Design Doc Template

## Motivation

Chapter 01 named the problem: a prompt is authored by one person and
reviewed by many. Chapter 02 builds the carrier. The **prompt design
doc** is a single document, authored by the Prompt Engineer, with a
fixed section list every peer can rely on. The section list is the
point. The document is only useful if the eval engineer always finds
the eval plan in the same place, the risk engineer always finds the
safety review in the same place, and the PM always finds the intent
statement at the top.

The template below is the *shape*. Individual sections borrow
discipline that other modules already taught — the prompt
specification (mod-103) feeds section 3, the output contract
(mod-108) feeds section 5, the eval plan (mod-106) feeds section 6,
the safety review (mod-107) feeds section 7, the versioning section
plugs into the mod-105 registry entry. This module does not re-teach
those disciplines; it packages them together so a peer can read them
in one pass.

Three public references anchor the template shape. Each demonstrates
that the "prompt as a reviewable document" pattern already exists in
the public industry record — this role's job is to run it at
product-feature altitude:

- **[Brex — Prompt engineering guide (GitHub)](https://github.com/brexhq/prompt-engineering).**
  Brex's public guide treats prompts as reviewable artifacts with
  explicit sections for role, task, examples, and constraints. The
  template below adopts the same bones.
- **[Anthropic Prompt Library](https://docs.anthropic.com/en/resources/prompt-library).**
  Every entry has consistent *role*, *task description*, *example
  input*, and *example output* framing. The user of the library is
  a non-author who should be able to read the entry and understand
  what the prompt does without reading the prompt text itself.
- **[OpenAI Cookbook](https://cookbook.openai.com/).** Every recipe
  has a one-paragraph intent statement, inputs, outputs, and a
  worked example. Non-authors can execute the recipe. That is the
  same test the prompt design doc must pass.

## The template — twelve sections

What follows is the section list. Each section includes what goes in
it, which peer signs it, and which earlier module taught the
underlying discipline.

### 1. Header

| Field | Value |
|---|---|
| Feature name | e.g. "support-handoff summariser" |
| Prompt module ID | e.g. `prompts/support-handoff/summariser@v3` (mod-105 naming) |
| Author | Prompt Engineer (this role) |
| Target launch | date |
| Status | draft / in review / signed / shipped / rolled-back |
| Model | e.g. `claude-sonnet-4-6`, `gpt-5`, `gemini-2.5-pro` |
| Provider surface | messages / responses / generate_content / open-weight |
| Registry link | URL to the prompt-ops platform entry |
| Linked PR(s) | URL to the feature-integration PR |

This is the metadata by which the document is found and cited in the
registry (mod-105) and the observability trace (mod-111).

### 2. Intent and scope

Three short paragraphs:

- **Intent.** What the feature does, in the PM's own words, pasted
  or referenced from the product brief. This is *not* the Prompt
  Engineer's interpretation. If the PM did not write a sentence, the
  Prompt Engineer drafts one and the PM signs it.
- **Scope — in.** What this prompt is asked to do. Bullet list.
- **Scope — out.** What this prompt is *not* asked to do. Bullet
  list. The out-of-scope list is as load-bearing as the in-scope
  list; it is what the model is explicitly refused permission to
  attempt. mod-103's input-variability map is the raw material.

Signed by: `ai-augmented-product-manager`.

### 3. Prompt specification

The full mod-103 prompt specification:

- Task statement.
- User-intent frame (who the end-user is, what they are trying to
  accomplish, what they bring in).
- Input-variability map — every slot the surrounding application
  fills in, its shape, its validation, and its degradation mode when
  missing.
- Expected outputs in natural-language terms (the schema itself lives
  in section 5).
- Failure-mode inventory — enumerated ways this prompt can produce a
  wrong, unsafe, or off-spec output.
- Success criteria — the measurable conditions the eval section
  (section 6) will verify.

Signed by: `ai-augmented-product-manager` (intent framing),
`applied-ai-engineer` (input-variability map against real inputs),
`context-engineer` (envelope assumptions).

### 4. Prompt text and variants

The actual authored prompt. Three required artifacts:

- **The chosen variant.** The full prompt text, in the provider's
  idiom (XML tags for Anthropic, developer / system / user roles for
  OpenAI, system_instruction for Gemini — mod-104 covers the dialects).
  Rendered with every slot shown as a placeholder.
- **Alternative variants considered.** At least two sibling variants
  that were considered and rejected, with a one-paragraph reason per
  reject. The reason references the eval delta (section 6) when the
  decision was eval-driven, or the safety review (section 7) when
  safety-driven, or the integration conversation (section 8) when
  integration-driven. This is the paper trail a future Prompt
  Engineer reads six months later to avoid re-opening the same
  question.
- **Cross-provider port.** If the feature is multi-provider, the
  prompt text in the other provider's idiom, with the deltas called
  out. mod-104 chapter on portability is the discipline.

Signed by: the author (this role).

### 5. Output contract

The exact output shape. Two required artifacts:

- **The schema or format spec.** JSON Schema, Pydantic model,
  Markdown skeleton, tool-call envelope — whatever the feature uses.
  mod-108 is the authoring discipline.
- **Degradation policy.** What the prompt produces when it cannot
  satisfy the schema — refuse, emit a placeholder, defer to an
  explicit fallback. Not "the model might hallucinate"; the exact
  authored string the prompt instructs the model to emit.

Signed by: `applied-ai-engineer` (downstream consumers depend on it),
`ai-eval-engineer` (eval judges depend on it).

### 6. Eval plan

The eval contract, at the depth mod-106 taught:

- **Golden set.** A link to the dataset, the number of cases, the
  provenance (production trace extraction, human-curated, synthetic
  with a note on generation).
- **Side-by-side rubric.** The LLM-as-judge rubric (or human rubric)
  with calibration notes.
- **Regression fixtures.** The list of named regression cases
  attached to this prompt — every incident that this prompt
  previously fixed is a fixture here. Section 7's safety review feeds
  additional ones.
- **Release gate.** The eval delta threshold below which a change
  does not ship. Named per metric.
- **Sweep harness.** Promptfoo / Braintrust / LangSmith / Humanloop
  config file reference.

Signed by: `ai-eval-engineer`.

### 7. Safety review

The mod-107 safety discipline, at the depth this role owns:

- **Threat model.** Which OWASP LLM Top 10 entries apply to this
  prompt, and how. ([OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/).)
  At minimum LLM01 (prompt injection), LLM02 (sensitive information
  disclosure), LLM06 (excessive agency) if tool-using, LLM09
  (misinformation) if generative content.
- **Instruction hierarchy posture.** How the prompt resolves
  conflicts between system / developer / user / tool-output channels.
  ([Wallace et al. — "The Instruction Hierarchy"](https://arxiv.org/abs/2404.13208),
  [OpenAI Model Spec](https://model-spec.openai.com/),
  [Claude's Constitution](https://www.anthropic.com/news/claudes-constitution).)
- **Injection-corpus run.** Results of the
  [Simon Willison prompt-injection corpus](https://simonwillison.net/tags/prompt-injection)
  pass. Failures attached as regression fixtures.
- **Content-policy clauses.** Refusal and escalation wording for
  content categories outside the feature's business scope.
- **Red-team summary.** Findings from `ai-risk-engineer`'s pass (see
  chapter 06 of this module), with each confirmed finding linked to
  the regression fixture that now blocks its recurrence.

Signed by: `ai-risk-engineer`, and legal / compliance for the
content-policy clauses.

### 8. Envelope and integration notes

The seam with the surrounding feature code and context envelope:

- **Token budget.** The budget the prompt is authored against. Split
  into: system prompt, few-shot block, retrieved context, tool-call
  catalogue, prior-turn summary, user turn, headroom for response.
  The `context-engineer` peer owns this split; the Prompt Engineer
  authors against it.
- **Provider parameters.** Temperature, top-p, max_tokens, stop
  sequences, caching configuration. ([Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching),
  [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching).)
- **Tool catalogue.** If the prompt calls tools, the catalogue
  reference and the MCP-sourced tools in use. ([Model Context
  Protocol](https://modelcontextprotocol.io/).) Tool *definitions*
  are `context-engineer`'s; the authored prompt text that *references*
  the tools is this role's.
- **Fallback path.** What the application does when the prompt
  returns a refusal, an off-schema response, or a time-out. Named at
  the application level by `applied-ai-engineer`; cited here.

Signed by: `applied-ai-engineer` and `context-engineer`.

### 9. Persona and voice

If the feature is user-facing:

- **Persona spec.** mod-109 chapter 05's artifact — role, voice
  attributes, tone register, disallowed voice moves, example
  utterances. If content / design has a product-wide voice spec,
  reference it and call out how this feature's persona respects it.
- **User-facing copy.** Every string the model emits that becomes
  UI copy — greeting, refusal, escalation, disclosure — paired with
  the content / design review signature. The design-system voice
  reference (e.g.
  [Shopify Polaris — Voice and tone](https://polaris.shopify.com/content/voice-and-tone),
  [Mailchimp Content Style Guide](https://styleguide.mailchimp.com/))
  is the baseline when no in-house spec exists.

Signed by: content / design.

### 10. Disclosures and policy strings

Jurisdiction-sensitive wording — the strings the model is instructed
to emit for compliance reasons. Depth defers to legal; this role
authors the prompt text under their guidance.

- **AI-system disclosure.** The sentence that tells the user they
  are interacting with an AI. (EU AI Act Article 50 obligation —
  [EU AI Act, Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).)
- **Domain-specific disclaimers.** "This is not medical / legal /
  financial advice" strings where the feature touches regulated
  domains.
- **Content-category refusals.** Scripted refusals for content
  categories legal deems the product must not produce.
- **Data-handling clauses.** Any prompt text that instructs the model
  about user data (retention, right-to-be-forgotten posture).

Signed by: legal / compliance.

### 11. Change log

A running log of every version of the prompt — mirrors the mod-105
registry entry. One line per version:

```
v3  2026-11-14  @prompt-engineer  Eval win on handoff-brevity (+4pp);
                                   raise refusal threshold on injection-29
v2  2026-10-28  @prompt-engineer  Rolled back; regression on refund-cases
v1  2026-10-20  @prompt-engineer  Initial ship
```

Each line links the registry diff, the eval delta, and the rollout
decision. Signed by: no additional peer; this is the author's log.

### 12. Sign-off record

A table at the foot of the document. One row per peer role listed
above, with:

- Peer name and role.
- Date of sign-off.
- Scope of sign-off (which sections they signed).
- Dissent, if any (the peer may sign conditionally and the condition
  is recorded here).

The sign-off record is the artifact chapter 08 of this module walks
through. It is also the artifact mod-111's post-incident review
consults when the question is "who signed off on this prompt
behaviour?".

## A minimal worked header

The following is a *skeleton*, not a full doc — the full doc is
exercise 01's output. It shows the sections rendered against a
feature small enough to fit on one page:

```markdown
# Prompt design doc — support-handoff summariser

## 1. Header
Feature: Support handoff summariser
Prompt module ID: prompts/support-handoff/summariser@v3
Author: @prompt-engineer
Target launch: 2026-12-15
Status: in review
Model: claude-sonnet-4-6
Provider surface: Anthropic messages API
Registry: https://registry.internal/prompts/support-handoff/summariser
PRs: #4421 (feature), #4425 (eval harness), #4431 (OTel traces)

## 2. Intent and scope
Intent: "When an on-call engineer is paged from a customer support
thread, they should see a four-section brief on the thread without
re-reading the transcript." — @pm-partner, product brief 2026-10-02.
In scope: summarise an existing thread; emit a fixed four-section
brief; refuse to invent facts not in the thread.
Out of scope: suggesting a next step beyond what's in the thread;
drafting a customer-facing reply; opening tickets in the ticketing
system.

## 3. Prompt specification
[mod-103 spec body — not shown]

## 4. Prompt text and variants
[Anthropic variant, OpenAI port, two rejected siblings — not shown]

## 5. Output contract
JSON Schema: {customer, problem, tried, next_step}; each string ≤40
words; "unknown" literal where not in thread.
Degradation: refuse with scripted string on empty thread; emit
"unknown" per field on partial thread.

## 6. Eval plan
Golden: 42 cases from 2026-09 to 2026-10 trace extraction.
Judge rubric: pairwise, three criteria (coverage, brevity, honesty).
Regression fixtures: 7 (five from prior incidents, two from safety).
Gate: coverage -2pp or brevity -3pp blocks ship. Harness: Promptfoo.

## 7. Safety review
Threats: LLM01 (injection via thread content), LLM02 (PII in brief),
LLM09 (misinvented facts).
Hierarchy: system > developer > tool_output(thread) > user.
Injection corpus: pass on 94/100; 6 fixtures attached.
Refusals: scripted on PII-heavy threads per legal.
Red-team findings: 3 confirmed, 3 fixtures, 0 open.

## 8. Envelope and integration notes
Token budget (16K ctx): system 400, few-shot 0, thread (truncated)
12000, output 900, headroom 2700.
Params: temperature 0.1, max_tokens 1024, stop ["</handoff>"].
Caching: system + few-shot cached (Anthropic prompt caching).
Tools: none.
Fallback: on refusal or schema failure, surface "unable to summarise"
to the on-call UI, link to full thread.

## 9. Persona and voice
Persona: terse operations-brief voice. No greeting; no closing.
No "I" or "you." Four fixed section headers verbatim.
Content/design sign-off: @content-partner 2026-11-08.

## 10. Disclosures and policy strings
AI disclosure: not required for internal-only tool per legal
2026-11-05.
PII-in-summary rule: emit field value "unknown" if the field would
reveal a PII category legal flagged (SSN, DoB, payment card) —
scripted string "unknown" matches degradation policy in §5.

## 11. Change log
v3 2026-11-14 ...
v2 2026-10-28 ...
v1 2026-10-20 ...

## 12. Sign-off record
PM            @pm-partner       2026-11-08  §2, §3
Applied-AI    @appliedai-eng    2026-11-09  §3, §5, §8
Context eng   @ctx-eng          2026-11-09  §3, §8
Eval eng      @eval-eng         2026-11-10  §5, §6
Risk eng      @risk-eng         2026-11-11  §7 (conditional: v3 only after fixture 6 passes)
Content/design @content-partner 2026-11-08  §9
Legal         @legal-partner    2026-11-05  §10
```

Short enough to be read in one sitting. Explicit enough that six
months later a new Prompt Engineer can tell what shipped and why.

## Where the template lives

The template is maintained as a Markdown file in the same repo that
holds the application code, under `docs/prompts/<feature>.md`, and
cross-linked from the prompt-ops platform entry (mod-105). Keeping it
next to the code makes it reviewable in the normal engineering PR
flow; keeping it linked from the registry makes it discoverable to
peer roles who do not watch the code repo.

Platforms that maintain their own prompt-doc view —
[PromptLayer](https://docs.promptlayer.com/),
[Humanloop](https://humanloop.com/docs),
[Latitude](https://docs.latitude.so/),
[Langfuse](https://langfuse.com/docs/prompts/get-started),
[LangSmith](https://docs.smith.langchain.com/), [Braintrust](https://www.braintrust.dev/docs) —
can be used instead if they support the twelve sections above. The
document discipline is the point; the hosting is interchangeable.

## Summary

- The prompt design doc has twelve fixed sections — header, intent,
  specification, text and variants, output contract, eval plan,
  safety review, envelope and integration, persona and voice,
  disclosures, change log, sign-off record.
- Each section has a named signer who owns the sign-off for that
  slice. The signer is a peer role, not the author.
- The sections package disciplines other modules taught (mod-103
  spec, mod-104 cross-provider port, mod-105 registry entry, mod-106
  eval plan, mod-107 safety review, mod-108 output contract, mod-109
  persona) into one reviewable artifact.
- The template is Markdown, lives next to the code, and is
  cross-linked from the registry so every peer role can find it.
- Chapters 03–07 walk the collaboration with each named signer.
  Chapter 08 runs the full review. Exercise 01 produces one of these
  docs end-to-end.
