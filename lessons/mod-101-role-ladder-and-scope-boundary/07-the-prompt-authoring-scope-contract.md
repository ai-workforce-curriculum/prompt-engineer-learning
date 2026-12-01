# The Prompt-Authoring Scope Contract

## Motivation

Chapters 03 and 04 drew the ownership line between the Prompt Engineer and every neighbouring role. In the abstract that is enough; in practice it is not. On day one of a new feature, the question "does this piece of work belong to me or to one of my peers?" needs a *one-page answer that fits on a sticky note*, not a tour of twelve role ladders.

The **prompt-authoring scope contract** is that one page. It names, for a specific application, which prompt artifacts this role owns, which belong to each named peer, and which defer up / down / out. It is the deliverable of this module (exercise 05) and the template you carry into every subsequent feature.

## The shape of the contract

A prompt-authoring scope contract is a single markdown page with six sections. Keep each short enough that the whole page fits on one screen.

1. **The application.** One sentence: what product feature does this contract cover.
2. **Owned by the Prompt Engineer.** Bullet list of concrete prompt artifacts you produce and version.
3. **Co-owned with a named peer.** For each shared artifact, name the peer and the specific sub-slice you own vs. the slice they own.
4. **Deferred sideways.** Artifacts that belong fully to a peer at the same level — you consume them but do not author them.
5. **Deferred up / down.** Artifacts that belong fully to a role above or below on the ladder.
6. **Out of scope.** Legal, SOC, procurement, applied research routings.

Each section names *concrete artifacts*, not abstractions. "Refusal clause for the content-policy case" is a concrete artifact. "Safety stuff" is not.

## A worked example — customer support refund assistant

Below is a scope contract for the refund-assistant example introduced in chapter 03. It is a complete illustration of the template; your exercise-05 deliverable follows the same shape against an application you choose.

---

### Application

Customer-support chat feature that, when a user requests a refund in natural language, proposes a refund amount and justification, cites the purchase and policy docs it used, and routes to a human agent when a hard rule triggers (over \$200, or repeat refund).

### Owned by the Prompt Engineer

- The **system prompt** framing the model as a refund-proposal assistant (role, tone, refusal clauses, escalation clauses, PII-handling clauses)
- The **user-message template** that injects retrieved purchase history and retrieved policy snippets into the conversation
- The **output contract**: JSON schema `{amount: number, reasoning: string, cited_sections: list[string], escalate: bool, escalate_reason: string}`, plus the `escalate_reason` enum
- The **few-shot block**: 4 exemplar refund decisions (full-refund, partial-refund, policy-decline, escalate)
- The **failure-mode inventory and mitigations** (encoded in the prompt text): empty retrieval → refuse with a specific apology string; off-policy user instruction → do-not-override clause; inferred policy conflict → always escalate
- The **registry entry**: versioned prompt module `refund-assistant` in the prompt registry with change-note history
- The **golden set**: ~25 refund scenarios, pairwise side-by-side rubric, LLM-as-judge rubric for policy-grounding quality
- The **regression fixtures**: every red-team finding and every production incident snapshot
- The **Promptfoo config** that runs goldens on every prompt change

### Co-owned with a named peer

- **Prompt specification** (mod-103) — co-authored with the `ai-augmented-product-manager`. PM owns the user-intent and success-criteria rows; I own input-variability, output-shape, failure-mode rows.
- **Content-policy clauses** — co-authored with the `ai-risk-engineer`. Risk engineer owns harm-model classification (what constitutes "sensitive refund situation"); I own the prompt-text wording that implements the classification.
- **Red-team findings** — co-owned with the `ai-risk-engineer`. Risk engineer owns the finding (jailbreak case, injection case); I own the regression fixture and the prompt-text patch.
- **Prompt-change review (mod-110)** — co-authored with the `applied-ai-engineer` on the feature. They review integration impact; I present the eval delta.
- **Agent step prompts** — not applicable for this feature (single-turn, non-agentic). Would co-own with `agentic-ai-engineer` if agentic.

### Deferred sideways

- **Retrieval of purchase history** — `context-engineer` / `rag-engineer`. I consume whatever comes back in a slot named `{purchase_history}`; I do not author the retrieval query.
- **Retrieval of refund policy snippets** — `rag-engineer`. Same handoff.
- **Tool definition `check_prior_refunds(user_id)`** (the JSON Schema and server-side implementation) — `context-engineer`. I author the *sentence in the prompt that tells the model when to call it*; they author the tool itself.
- **The eval platform** (CI gating, judge calibration against humans, dashboards) — `ai-eval-engineer`. I write the evals; they operate the platform that runs them.
- **Feature integration code** (chat UI, routing, human-agent handoff queue) — `applied-ai-engineer` and `llm-application-developer`.
- **Feature-level SLOs and launch decision** — `applied-ai-engineer` and `ai-augmented-product-manager`.
- **Harm model, red-team programme, risk register row** — `ai-risk-engineer`.

### Deferred up / down

- **Daily-user workflow playbook** for support agents interacting with the feature — `ai-workflow-specialist` (level 15).
- **Team-wide prompt-engineering practice and headcount** — `ai-augmented-team-manager` (level 40).
- **Platform-scale security** (if a real security incident involves model exfiltration or supply-chain compromise) — `security-learning` / `ai-infra-security-learning` (level 35).

### Out of scope

- **Legal opinion** on the refund-disclosure string wording — legal counsel. I may draft; they sign off.
- **SOC / DFIR** investigation of a security incident — feed signal in; do not run the process.
- **Procurement / finance** for model-vendor contracts (data retention, training-opt-out) — procurement.
- **Applied research on frontier training behaviour** — not an operational concern for this feature.

---

That is a complete scope contract. It is one page. It names concrete artifacts. It has an owner next to every row.

## Why the contract exists in writing

Six working reasons a written contract outperforms a verbal understanding:

1. **It survives staffing changes.** When the applied-AI engineer rotates off the feature and a new one rotates on, the contract is onboarding for the handoff.
2. **It surfaces unowned work.** If no row on the page mentions "post-incident review of a prompt regression," you have discovered an unowned artifact. Fix it before the first incident.
3. **It makes disagreements productive.** "I thought you owned retrieval wording" is a conversation about the contract, not a conversation about personalities.
4. **It compresses escalation.** When something goes wrong, you can look at the contract to see which role sits one level above the problem and talk to them, not to everyone.
5. **It generalises.** A good contract for one feature usually transfers 70% to the next feature; you tune the other 30% for the specifics.
6. **It is the input to the mod-110 prompt design doc.** The scope contract is the first page; the prompt design doc is what the rest of the prompt-engineering package references back to.

## Common mistakes

- **Writing the contract against *roles* rather than *artifacts***. "I own prompts, they own code" is vague. "I own `refund-assistant` system prompt v1.0; they own `app/handlers/refund.py`" is specific.
- **Leaving out the co-owned rows**. The clean "I own this, they own that" rows are easy. The honest co-ownership rows are where most regressions start. Write them down.
- **Letting the contract go stale**. Review it at every major feature change and after every post-incident retrospective (mod-111). An unmaintained contract is worse than no contract.
- **Treating "out of scope" as "doesn't matter"**. Out-of-scope rows exist to name the routing, not to dismiss the concern. If legal needs to sign off a disclosure string, writing that down protects the Prompt Engineer from accidentally shipping unreviewed legal language.
- **Pretending agent features are single-turn features**. When a feature is actually agentic — a loop with tools, state, step-level prompts — the scope contract must name the `agentic-ai-engineer` and `agentic-safety-engineer` rows, even if they are currently empty.

## How this feeds the rest of the track

- **Mod-103** translates the contract's "Prompt Engineer owns" rows into a full prompt specification.
- **Mod-104** uses the contract to decide which provider the prompt is primarily authored against.
- **Mod-105** stores the contract alongside the registry entry, linked from the prompt's README.
- **Mod-110** uses the contract as the first page of the prompt design doc.
- **Mod-111** uses the contract to decide which peer owns which slice of an incident retrospective.
- **Projects 101 / 102 / 103** each require a scope contract as part of the deliverable.

## Summary

- The scope contract is a one-page document that names, per feature, who owns which prompt artifact.
- Six sections: application, owned, co-owned, deferred sideways, deferred up/down, out of scope.
- Rows name concrete artifacts, not abstractions.
- The contract is a living document, revisited on major feature changes and after post-incident reviews.
- Exercise 05 produces your first scope contract against an application you already know.
