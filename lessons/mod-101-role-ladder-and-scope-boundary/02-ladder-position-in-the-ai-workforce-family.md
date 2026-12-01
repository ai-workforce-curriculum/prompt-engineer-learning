# Ladder Position in the AI Workforce Family

## Motivation

A role label is useful only when it maps to a specific altitude. "Prompt Engineer" without an altitude is ambiguous: it can mean the daily-use co-pilot operator at one company and the Member-of-Technical-Staff running a lab's RLHF prompt program at another. This chapter pins the role to **level 30** in the AI Workforce family and describes who sits above, beside, and below — so that in later modules (104 cross-provider, 105 versioning, 110 collaboration) the handoffs run against known counterparts rather than title-cohort fog.

Levels throughout the curriculum follow the shared ladder convention: level 10 is entry, 20 is practitioner, 30 is specialist / senior-IC, 40 is lead / manager, 50+ is architect / head-of.

## The AI Workforce family in one table

| Level | Role | Primary artifact | Relation to the Prompt Engineer |
|---|---|---|---|
| 15 | `ai-workflow-specialist` | A repeatable AI-assisted workflow for a daily job | Below — prereq craft |
| 20 | `ai-augmented-analyst` | Analyst deliverables produced with AI assistance | Below — adjacent IC craft |
| 30 | `ai-augmented-product-manager` | AI-feature decisions and roadmap | Peer |
| 30 | `ai-augmented-consultant` | Client advisory deliverables with AI assistance | Peer |
| 30 | **`prompt-engineer` (this)** | **The prompt artifact and its lifecycle** | **You are here** |
| 40 | `ai-augmented-team-manager` | A team of AI-augmented ICs and their outcomes | Above — manager scope |

Level 30 in this family is the IC specialist tier. Three roles sit there as peers — product manager, consultant, prompt engineer — because each owns a different *first-class deliverable* inside an AI-augmented product organisation. None of them manages people as their primary job.

## Below: `ai-workflow-specialist` (level 15)

[`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning) teaches the *daily-user craft* every knowledge worker needs: how to brief a co-pilot, verify its output, redesign your own work around AI assistance, and communicate uncertainty honestly. It is a prerequisite for this track (see `PREREQUISITES.md`). A Prompt Engineer who cannot themselves direct a Claude / ChatGPT / Gemini session productively will author prompts for users who likewise cannot.

**Handoff from this role down to the workflow specialist:** when the organisation adopts a new AI feature, the Prompt Engineer ships the prompt artifact; the workflow specialist (or anyone operating at that altitude) ships the *user-facing playbook* that absorbs the feature into daily work. These are two different artifacts that meet at the user.

## Peer: `ai-augmented-product-manager` (level 30)

[`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) owns the *feature decision*: what to build, for whom, why now, with what success metric, inside what roadmap. The PM writes the PRD; the Prompt Engineer translates it into a prompt specification (mod-103) and then into the prompt itself (mod-104+).

**Where the two meet daily:**

- Prompt specifications (mod-103) are co-authored. The PM owns the user-intent and success-criteria rows; the Prompt Engineer owns the input-variability, output-shape, and failure-mode rows.
- The eval-delta in a prompt rollout (mod-105, mod-106) is reviewed by the PM; the eval itself is authored by the Prompt Engineer.
- Prompt-change review (mod-110) requires a PM signature on any user-visible behavioural change — tone, refusal wording, scope expansion.

**Where they do not overlap:**

- Pricing, go-to-market, roadmap politics — PM.
- Prompt text, prompt version, prompt eval authoring — Prompt Engineer.

## Peer: `ai-augmented-consultant` (level 30)

[`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) owns *client-facing advisory work produced with AI assistance*: discovery findings, option assessments, decision memos, delivery packages. The consultant may *commission prompts* from a Prompt Engineer when a client engagement needs a reusable prompt artifact; the consultant does not themselves own the prompt-lifecycle discipline.

**Handoff pattern:** a consultant surfaces that a client's recurring deliverable (a weekly risk summary, a quarterly benchmark report) is AI-automatable. The Prompt Engineer authors the prompt, versions it, evaluates it, and documents it for the client; the consultant keeps the advisory relationship and reports the business outcome.

## Above: `ai-augmented-team-manager` (level 40)

[`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) adds people-manager scope on top of an IC craft: hiring, performance, team outcomes, budget. A Prompt Engineer stepping into this track becomes responsible for a *team* of Prompt Engineers (and adjacent ICs) rather than a prompt library.

**The handoff is directional.** A Prompt Engineer moves up to this role; the manager delegates the prompt-authoring craft back down. A team manager does not usually maintain daily prompt-authoring depth; if they do, it's a bonus, not the job.

## Why "level 30" specifically — not 20, not 40

Three facts justify the level-30 placement:

1. **The Prompt Engineer owns a shippable first-class artifact end-to-end**, not a workflow habit (that would be level 15) and not an organisation of them (that would be level 40). First-class artifact ownership at IC altitude is the level-30 shape.
2. **The role requires peer-level fluency with level-30 specialists in the AI Engineering family** (`context-engineer`, `applied-ai-engineer`, `ai-eval-engineer`). If you cannot hold a peer conversation with those roles, the prompt artifact cannot integrate cleanly into the feature.
3. **The role is not entry-grade.** It assumes AI-assisted daily-user fluency (level 15 prereq), working knowledge of the surrounding application (level-20 prereq), and classical daily-use engineering literacy. See `PREREQUISITES.md`.

A Prompt Engineer at level 20 does not exist as a stable public cohort — early in the craft you are usually an *applied-AI engineer who happens to prompt a lot*, or a *content designer who happens to prompt a lot*, with the prompt-authoring discipline at the practitioner level rather than the specialist level. That drift is why mod-112 (career ladder) spends time on title-cohort fragmentation.

## Where the Prompt Engineer sits in a feature team, day one

Draw this diagram on the whiteboard whenever a new feature kicks off:

```
                       [AI-Augmented Team Manager — L40]
                                        |
            +---------------------------+---------------------------+
            |                           |                           |
  [AI-Augmented PM — L30]    [Prompt Engineer — L30]     [Context Eng / Applied-AI Eng — L30]
            |                           |                           |
            +---------- Prompt Spec (mod-103) ----------+           |
                                        |                           |
                                   Prompt text          <---+       |
                                   Prompt lifecycle         |       |
                                   Prompt eval              +-- Envelope / feature code
                                                                    |
                                                                    v
                                                          [Eval Eng — L30]
                                                          [Risk Eng — L25]
```

The lines going out of the Prompt Engineer in this diagram are the handoff contracts the next three chapters will formalise against each named peer.

## Summary

- The Prompt Engineer sits at **level 30** in the AI Workforce family.
- **Below:** `ai-workflow-specialist` (L15) — daily-user AI-assisted work, prereq.
- **Peers:** `ai-augmented-product-manager` and `ai-augmented-consultant` (both L30) — feature decisions and client advisory, respectively.
- **Above:** `ai-augmented-team-manager` (L40) — people-manager scope for a team of AI-augmented ICs.
- The level-30 placement reflects: end-to-end ownership of a first-class artifact, peer-level dialogue with level-30 AI Engineering specialists, and the assumed level-15 / level-20 foundations.
- Chapters 03 and 04 draw the explicit ownership line against the AI Engineering family and the AI Governance family.
