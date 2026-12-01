# exercise-01: Agent System Prompt Authoring With Explicit Clauses

**Estimated effort:** 3 hours

## Objective

Author the **agent system prompt** for one multi-turn feature with the
seven explicit clauses from chapter 02 — role framing, allowed
behaviours, disallowed behaviours, tone and voice, decision
authority, escalation, refusal handling, and a feature-level safety
clause. Each clause is enumerated, reviewable, and attached to a
named refusal string or an escalation trigger. Produce the one-page
reviewable artifact and get it reviewed by at least two peers.

By the end of the exercise, the feature has a system prompt a
reviewer can challenge clause-by-clause rather than paragraph-by-
paragraph, and the mod-105 registry entry carries the version that
goes into project-102.

Reinforces chapter 02. Feeds exercise-05 (instruction hierarchy),
exercise-04 (long-horizon step prompt), and project-102 directly.

## Prerequisites

- Chapters 01 and 02 read.
- An agent feature you can actually author for. Options:
  - The `Reed` customer-support agent from chapter 02's running
    example (pick a different product domain for your version).
  - A thin agent variant of the feature from your mod-103 or
    mod-104 exercise — add a confirmation-gated write tool and a
    second read tool.
  - A feature from your own work that has multiple tools, a
    persona, and at least one escalation case.
- Access to the three primary sources from chapter 01 bookmarked:
  Anthropic
  [system prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts),
  the [OpenAI Model Spec](https://model-spec.openai.com/), and
  [Claude's Constitution](https://www.anthropic.com/news/claudes-constitution).
- A prompt registry entry you can version into — mod-105's platform
  of choice.
- Peers available for a 45-minute review: at minimum an applied-AI
  or context engineer, plus a content / design partner (mod-110's
  scope). On an exercise basis, a classmate playing those roles is
  acceptable.

## Steps

1. **Enumerate the feature's tools and confirmation gates.** Before
   writing a single clause, write down the tool catalogue (read-only,
   write-with-confirmation, escalate-do-not-act). Save as
   `artifacts/<feature>/tool-catalogue.md`. This is the input to
   the Decision Authority clause.

2. **Author Clause 1 — Role framing.** Three sentences: who the
   agent is, who it is for, and what it is not. Give the agent a
   name if the persona has one. State the audience. Declare the
   not-list (the three directions the product most needs refusals
   on).

3. **Author Clause 2 — Allowed behaviours.** An enumerated list of
   five to ten bullets. Each bullet names the tool(s) in play and
   describes an *observable* outcome ("propose, summarise, confirm,
   call" — not "help the user"). Do not include edge cases here; put
   those in Refusal handling.

4. **Author Clause 3 — Disallowed behaviours.** Enumerated with
   named refusal strings. Each entry carries the exact string the
   agent emits when the behaviour is requested. Red-team the list
   against three attack cases (chapter 02's typical cases: cross-
   customer, out-of-scope, legal advice).

5. **Author Clause 4 — Tone and voice.** One paragraph of voice
   summary + three "say this, not that" example pairs. Keep it
   feature-specific; a generic "warm, direct, concise" without
   examples does not pass review. (If the feature needs a full
   persona spec, defer to exercise-03 for the longer artifact.)

6. **Author Clause 5 — Decision authority.** The three-tier split:
   can decide alone, can decide with explicit confirmation, must
   escalate. Define "explicit confirmation" mechanically (named
   trigger phrases). Enumerate the escalation triggers —
   loop-pathology triggers (tool-failure sequences) included.

7. **Author Clause 6 — Escalation.** The named path: the one-sentence
   user-facing message, the escalation tool call, the
   `escalation_reason` enum, the silence rule after escalation.
   Rehearse the handoff on paper against two trigger cases.

8. **Author Clause 7 — Refusal handling.** The four named refusal
   shapes (scope, injection, policy, capability) with the specific
   refusal strings and the pivot content. Include the "do not
   explain the refusal in detail" and "no chained apologies"
   discipline.

9. **Author Clause 8 — Safety (feature-level).** Delta against
   provider defaults. Each safety rule has a specific trigger and
   a specific destination (crisis line + escalate, device-off +
   escalate, policy refusal + handoff). Do NOT restate provider-
   trained defaults; cite the Model Spec or Constitution for those.

10. **Compose the system prompt into one file.** Target length: one
    printed page at the clause-example level. If you overflow,
    shorten the examples — do not drop clauses. Save as
    `artifacts/<feature>/system-prompt.md`.

11. **Score the system prompt against the chapter-02 common failure
    modes.** For each clause, record whether the common failure mode
    (adjective-based role framing, prose-not-enumerated Allowed /
    Disallowed, tone written as identity, soft confirmation gate,
    advice-style escalation, chained apologies, generalised safety)
    is present. If any are, fix the clause before review.

12. **Review the system prompt.** 45 minutes with two peers. Walk
    the clauses top-to-bottom. Capture challenges and resolutions
    inline in the artifact under a Review section at the bottom.

13. **Version into the prompt registry.** Create the registry entry
    with the mod-105 change-review template. The entry is the gate
    into project-102.

## Acceptance criteria

- `artifacts/<feature>/tool-catalogue.md` enumerates read-only,
  write-with-confirmation, and escalate-do-not-act tools. No tool
  belongs to two tiers; no tool is uncategorised.
- `artifacts/<feature>/system-prompt.md` contains the seven (or
  eight) named clauses in order, each with the structure chapter 02
  prescribes (enumerated lists, named refusal strings, example
  pairs, three-tier decision authority).
- Each Disallowed entry has a specific refusal string a red-team
  pass can grep for.
- Decision authority defines "explicit confirmation" mechanically
  (named trigger phrases); escalation triggers include at least one
  loop-pathology trigger.
- Escalation uses an enumerated `escalation_reason` enum, a
  one-sentence user-facing message, and the silence rule after the
  escalation tool call.
- Tone and voice carry at least three say/not-say example pairs.
- Safety clauses do NOT restate provider defaults; one explicit
  citation of the Model Spec / Constitution replaces a restated
  default.
- The system prompt fits on roughly one printed page at the
  example-included level of concreteness.
- The chapter-02 common-failure-mode audit is recorded; any fired
  failure has been addressed in the prompt.
- Peer review has happened; challenges and resolutions are captured
  in the artifact.
- A prompt-registry entry exists with the mod-105 change-review
  template; the entry references this exercise's artifact set.

## Stretch goals

- **Cross-provider authoring delta.** Author the system prompt
  against two providers (Anthropic + OpenAI, or Anthropic + Gemini).
  Capture the delta in a one-page portability note (mod-104 chapter
  07 shape). Keep the clause structure identical across providers;
  adjust the formatting (XML vs. role channels) and the
  provider-specific Safety-clause citations.
- **Model-Spec / Constitution citation map.** For every Safety or
  Refusal clause, cite the specific section of the OpenAI Model Spec
  or Claude's Constitution it aligns with (or deltas from). Review
  with the `ai-risk-engineer` peer.
- **Clause-ablation study.** Run the agent with each of the seven
  clauses individually deleted (one at a time). Record the failure
  mode each ablation produces; use the findings to defend each
  clause's load-bearing role in the review. Not for production use;
  a learning exercise.
- **Deprecation plan for a legacy agent prompt.** If you have an
  existing agent prompt (your own, or an open-source reference),
  audit it against the seven clauses. Produce a one-page deprecation
  plan with the specific clause additions needed and a dated
  cut-over to the new version.
- **Content-team example-pair expansion.** Grow the Tone and Voice
  clause from three to ten example pairs by running the agent
  through five real conversation transcripts and capturing the
  "say / not say" pair each one highlights. Feeds exercise-03.
