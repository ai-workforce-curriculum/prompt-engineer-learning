# Prompts as First-Class Product Artifacts

## Motivation

The default lifecycle for a prompt on a product team that has not yet adopted this stance looks something like: an engineer pastes a string into a Python module, ships it, discovers it misbehaves in production, opens the same file, edits the string, pushes a hotfix, watches metrics for a day, moves on. There is no record of what the previous string was, why it changed, who approved the change, which eval set the new string was measured against, what the regression surface is, or how to roll back to last week's version if the new one turns out to be worse on a slice of traffic nobody tested.

This is the same failure mode that led software engineering, two decades ago, to treat application code as something that lives in version control, moves through pull requests, gets reviewed, gets tested, gets staged, gets released, gets rolled back. The Prompt Engineer's first job on a feature is to install that same change-management rigour at the prompt-text layer — because the prompt is the layer closest to end-user behaviour, and in-place edits to production prompts produce silent regressions that are expensive to detect and painful to unwind.

mod-101 enumerated the seven artifacts this role owns. This module is about the *lifecycle* around one of them — item 5 on that list, *the prompt's version history*. It is the thinnest-sounding artifact and the one that silently separates a team that ships prompt changes safely from one that does not.

## Core concept: a prompt is a versioned artifact with pinned dependencies

A prompt that is ready to ship is not a single string. It is a record with the following fields, every one of which is load-bearing:

1. **A stable prompt identifier.** A slug like `support-handoff-summary` or `copilot-cell-explainer` that does not change across versions. The identifier is what application code asks the registry for. Versions are what the registry returns.
2. **A semantic version.** The industry convention is [semver.org 2.0.0](https://semver.org/) — `MAJOR.MINOR.PATCH`, with MAJOR reserved for breaking changes to the input or output contract, MINOR for new capability that is additive, and PATCH for edits that do not change the contract. Prompts inherit the same discipline from software versioning because downstream code that depends on the prompt's output shape must know whether it needs to adjust.
3. **The prompt text itself**, including the system prompt, user-message template, any few-shot exemplars, and any output-format specification.
4. **A change note.** One short paragraph that answers: *what changed*, *why it changed*, *what eval evidence supports it*, and *what was explicitly out of scope for this change*. Change notes are the artifact a future incident-responder reads at 3 AM.
5. **A named author and a named owner.** The author is the person who drafted the change; the owner is the person who gets paged if this version of this prompt is the suspect in an incident. On small teams they are often the same person. Named — not "the team" or "the slack channel" — because incident response wants a human to call, not a mailing list.
6. **Review approvals.** The roster of people who reviewed the change before it moved to production, and when. One reviewer at minimum. More on the review template in chapter 06.
7. **Dependency pins** — the configuration the prompt was authored and evaluated against:
   - *Provider* (Anthropic, OpenAI, Google, open-weight runtime).
   - *Model ID* at the exact string level — `claude-sonnet-4-6`, `gpt-5`, `gemini-2.5-pro`, `meta-llama/Llama-3.3-70B-Instruct` — because a prompt that is dialled in on one model will not necessarily behave the same on its sibling (mod-104 taught this at the authoring layer; here we pin it).
   - *Decoding config* — temperature, top-p, max tokens, stop sequences, any reasoning-effort / thinking-budget parameter the provider exposes.
   - *Tool definitions* that are in scope for this prompt, where applicable (mod-108 and mod-109 cover these; they are referenced from here).
8. **A lineage pointer.** The identifier of the previous version this one derives from. A prompt's history is a chain, not a flat list; lineage lets you do side-by-side diffs and lets a rollback target a specific known-good predecessor rather than "something from a week ago."
9. **An environment label.** The version's status in the deployment pipeline — `dev`, `staging`, `canary`, `production`, `retired`. Production code does not reach into version IDs; it reaches into labels, and the registry resolves the label to a version. Chapter 03 pins this discipline down.

A prompt without these fields *is a liability in production*. A prompt with these fields is a product artifact that can be reviewed, shipped, monitored, and rolled back with the same rigour as application code.

## Why in-place edits to production prompts fail

Several patterns of failure recur on teams that have not yet installed this discipline. Each one is an argument for one of the fields above.

- **The "silent regression" failure.** A prompt is edited in place. The new version is slightly worse on a user cohort nobody is holding in their head. Nobody knows what the previous version was, so comparing the new output to the old is impossible except from memory. Addressed by: version history + lineage pointer + eval surface at both versions (chapter 04).
- **The "who owns this prompt" failure.** A prompt is misbehaving. The on-call engineer greps the repo, finds the string, finds no comments, finds no git-blame signal because the string has been edited by five people, and has no one to page. Addressed by: named owner + change-note ledger per version.
- **The "the model changed under us" failure.** The prompt is unchanged, but the provider rolled a model update (Anthropic's `-latest` alias, OpenAI's silent model-version refresh, a retrained Gemini snapshot). Outputs shift. Nobody knows whether the prompt is wrong or the model is different. Addressed by: pinning the exact model ID, not the alias.
- **The "the decoding config drifted" failure.** The prompt is unchanged. The model is pinned. But someone changed `temperature` from 0.2 to 0.7 in the application code six weeks ago and nobody traced the eval delta to it. Addressed by: decoding config pinned to the prompt artifact, not to the surrounding application.
- **The "we can't roll back" failure.** A new prompt version is shipped. It is worse. The old prompt text is in git history somewhere but the exact decoding config it was paired with is not. Rolling back requires archaeology. Addressed by: every version in the registry carries its own full dependency pin, so rollback is a one-field change in the environment label.

Each failure is cheap to prevent with the artifact fields above, and expensive to recover from without them.

## Concrete example: the same prompt as a registry record

Below is one prompt, represented as the kind of record a registry stores. The exact field names vary across registries (Langfuse, PromptLayer, Humanloop, Latitude, LangSmith, Portkey, Vellum, Braintrust, Mirascope) — chapter 02 surveys the landscape — but the fields themselves map almost one-for-one across them.

```yaml
prompt_id: support-handoff-summary
version: 1.4.0
parent_version: 1.3.1
author: jferguson
owner: jferguson
environment_label: production
created_at: 2026-11-18T14:22:04Z
approvals:
  - reviewer: lrivera
    approved_at: 2026-11-18T13:51:11Z
    review_template_ref: prompt-change-review/2026-11-18-support-handoff
change_note: |
  Switch the on-call handoff summariser from free-form paragraphs to the
  four-field structure (Customer, Problem, What's been tried, Next step)
  requested by the support ops team in #handoff-feedback. Rationale:
  on-call engineers were consistently re-parsing paragraphs into those
  four fields by hand. Eval delta: goldens +12 pts pass-rate, no regressions
  on the 86-case regression set, pairwise side-by-side 61/39 in favour of 1.4.0.
  Out of scope for this change: refusal wording, which stays as 1.3.1.
dependencies:
  provider: anthropic
  model_id: claude-sonnet-4-6
  decoding:
    max_tokens: 1024
    temperature: 0.2
    top_p: 1.0
    stop_sequences: []
prompt_text:
  system: |
    You are a support-handoff summariser for an on-call engineer.
    Given a <thread> of customer messages and agent replies, produce
    a <handoff> block with exactly four sections: Customer, Problem,
    What's been tried, Next step. Keep each section under 40 words.
    If a section is unknown from the thread, write "unknown" rather
    than inventing content.
  user_template: |
    <thread>
    {thread_text}
    </thread>
output_contract_ref: contracts/support-handoff/v1.yaml
eval_surface_ref: evals/support-handoff/v1.4.0.yaml
```

The record is self-contained. Anyone reading it a year from now can reproduce exactly what this prompt did against exactly which model with exactly which decoding config, and compare it against version `1.3.1` because that lineage pointer is present. The change note tells them *why*. The approval tells them *who signed off*. The dependency pin tells them *what will drift under them if they re-run against `-latest`*.

## Semver for prompts, specifically

Applying semver to prompts is not mechanical. A few conventions this track uses throughout, grounded in [semver.org 2.0.0](https://semver.org/):

- **MAJOR.** The output contract is now different in a way that a downstream consumer will notice. New required fields in a JSON output, a renamed section header, a changed tool-call envelope, a different refusal format. Also: a change of pinned provider or model family that changes observable behaviour (e.g., Anthropic → OpenAI). MAJOR bumps are the ones that require coordination with the applied-AI engineer (mod-110).
- **MINOR.** New capability that is additive and backward-compatible for downstream consumers. A new optional field in the output. An expanded few-shot pool. A new safety clause that refuses a class of inputs that was previously answered. Downstream consumers of the output can safely ignore the new field; existing fields still behave as before.
- **PATCH.** Wording, clarifications, example rewording, typo fixes, cases where the output contract does not change but the prompt does — e.g., re-ordering few-shot exemplars, tightening a paragraph, splitting a paragraph into bullets without changing instructions.

Two clarifications worth pinning down:

- A model-ID bump within the same family (e.g., `claude-sonnet-4-5` → `claude-sonnet-4-6`) is at least a MINOR, because observable behaviour can and does shift. Rely on eval delta to decide MINOR vs MAJOR.
- A decoding-config change (temperature, top-p) that materially shifts the output distribution is at least a MINOR, for the same reason.

The point of the version number is to let a downstream engineer glance at `1.4.0 → 2.0.0` and *know*, before reading the change note, that they need to re-check their integration.

## Summary

- A production-ready prompt is a record with a stable identifier, a semver, prompt text, a change note, a named owner, review approvals, a lineage pointer, an environment label, and pinned dependencies (provider + model ID + decoding config).
- Each field prevents a recurring class of failure that in-place prompt edits cause.
- Semver for prompts tracks the output contract and the pinned dependencies — MAJOR for breaking changes, MINOR for additive or model-ID / decoding-config shifts, PATCH for non-behavioural edits.
- The rest of this module takes this artifact as given and builds the lifecycle around it: where it lives (chapter 02), how it moves from draft to production (chapter 03), how it is gated on evals (chapter 04), how it is canaried and rolled back (chapter 05), the review template that governs each change (chapter 06), and how prompt-as-code frameworks let the artifact play well with Git review (chapter 07).
