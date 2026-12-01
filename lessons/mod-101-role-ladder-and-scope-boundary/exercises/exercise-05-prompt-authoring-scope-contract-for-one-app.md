# exercise-05: Prompt-authoring scope contract for one application

**Estimated effort:** 2 hours

## Objective

Write the one-page prompt-authoring scope contract from chapter 07 against a concrete application you already know — the artifact you will carry into every subsequent module and every subsequent feature in your working life. This is the capstone of mod-101: everything up to here has been about building the vocabulary and framing; this exercise proves you can apply it on an application whose shape you understand.

Reinforces chapter 07 ("The Prompt-Authoring Scope Contract"). Closes mod-101. Fed forward into mod-103 (specifications), mod-110 (collaboration), and every capstone project (101, 102, 103).

## Prerequisites

- Finished all seven chapters of mod-101.
- Have in mind a specific LLM-powered product feature you already understand, well enough to describe the moving parts. Candidates in order of ease:
  1. A feature at your current / recent employer you have worked on or observed closely.
  2. A side project you have shipped or attempted.
  3. A publicly-visible AI feature where the mechanics are well documented (e.g. Linear's AI summariser, Notion AI's doc-Q&A, Shopify's Sidekick, GitHub Copilot Chat). If you pick this option, use only publicly available information.
  4. The refund-assistant example from chapter 03, extended with details of your own invention. Use as fallback only.

## Steps

1. **Fix the application.** In `notes/05-scope-contract.md`, open with a single-sentence description of the feature — what it does, for which user, with which model surface. One sentence; if it takes two, shorten.

2. **Enumerate the artifacts.** List every prompt-shaped artifact the feature contains or will contain. Be exhaustive and concrete:
   - System prompt
   - User-message template
   - Few-shot exemplars
   - Output schema (JSON Schema / Pydantic / Markdown structure / dialogue turn shape)
   - Refusal / safety clauses
   - Tool-call prompt sentences (if any)
   - Agent persona (if agentic)
   - Planner / actor / reflection / replanning prompts (if agentic)
   - Compaction prompts (if long-horizon)
   - Retrieval-grounding instructions (if RAG-shaped)
   - Disclosure strings (EU AI Act Article 50)
   - Golden set
   - Pairwise side-by-side rubric
   - Regression fixtures
   - Prompt-change review template
   - Post-incident retrospective template (prompt slice)

   For each, mark whether it *currently exists* for the feature or *should exist*.

3. **Produce the contract.** Using the six-section template from chapter 07:
   - *Application*
   - *Owned by the Prompt Engineer*
   - *Co-owned with a named peer*
   - *Deferred sideways*
   - *Deferred up / down*
   - *Out of scope*

   Each row names a concrete artifact and an owner (a role name, not a person). Co-owned rows name the exact sub-slice each party carries. Deferral rows name both the artifact and the role it defers to.

4. **Pressure-test the contract against five imaginary bad days.** Append a short section listing five regressions this contract would need to survive, and which row in the contract would catch each. Examples:
   - A red-team run surfaces a new jailbreak that exfiltrates policy text.
   - Retrieval starts returning stale docs after an index migration.
   - A new provider model (Claude / GPT / Gemini) generally-available drops and the feature's prompt needs a portability review.
   - A legal update changes the required disclosure wording.
   - A production incident where the model produces an unsafe output and a human reviewer missed it.

   For each, write one line: *which role resolves this, and which artifact in the contract is the entry point for the fix*.

5. **Self-review.** Read your contract against the "Common mistakes" list at the end of chapter 07:
   - Is every row an artifact, not a role?
   - Are all co-owned rows included (not just the clean I-own / they-own ones)?
   - Are the agentic rows present even if currently empty (if the feature is not agentic today but might be)?
   - Does "out of scope" route, not dismiss?

   Note which pass changes you made in a short changelog at the bottom of the file.

6. **Pitch it.** Explain the contract out loud to a rubber duck, a colleague, or a recording. Target: 3 minutes end-to-end. If it runs long, edit. If it feels too abstract to pitch, the contract isn't concrete enough yet.

## Acceptance criteria

- `notes/05-scope-contract.md` contains:
  - A one-sentence application description.
  - A complete artifact enumeration with current/should-exist marks.
  - The six-section scope contract, each row naming a *concrete artifact* and a *role owner*.
  - The bad-days pressure test with 5 scenarios mapped to contract rows.
  - A self-review changelog.
- The contract fits visibly on one screen (roughly one page of markdown) when rendered.
- Every role mentioned in the contract matches a role named in `CURRICULUM.md` *Ownership rule* — if you add a role, you add it deliberately and note why.
- Every peer referenced is either the Prompt Engineer or a role linked in [resources.md](../resources.md).
- The pitch runs under 3 minutes.

## Stretch goals

- Produce a second scope contract for a *different* application and diff the two. What parts of your first contract were feature-specific and what parts generalised? Surface the generalisable template as `notes/05-scope-contract-template.md` for later reuse.
- Share the contract with someone who works in or near one of the named peer roles — a product manager, an applied-AI engineer, a risk / security peer, a content designer. Capture their reactions in a short note. Does the contract read as they would describe the handoffs? Are there rows they would challenge? Log each disagreement.
- Compare your contract to the implicit contract in a publicly documented AI feature write-up (e.g. [Linear — "How we use AI"](https://linear.app/blog/how-we-use-ai-to-help-you-do-more), the [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) case studies, the [Brex prompt-engineering guide](https://github.com/brexhq/prompt-engineering)). What rows do these public writeups make explicit? Which do they leave implicit? What does that tell you about where the industry contract is still unsettled?
