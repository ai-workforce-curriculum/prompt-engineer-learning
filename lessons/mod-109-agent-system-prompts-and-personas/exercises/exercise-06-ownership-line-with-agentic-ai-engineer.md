# exercise-06: Ownership Line With Agentic AI Engineer

**Estimated effort:** 1 hour

## Objective

For one agent feature, author the **delegation contract** that
names the ownership line between the Prompt Engineer and the
`agentic-ai-engineer` peer line by line. Walk the contract with the
peer and reconcile any disputes. The contract is one page; it is
versioned with the feature's prompt artifact set; it is the entry
the project-102 cross-functional delegation document reads from.

By the end of the exercise, every artifact in the feature's agent-
prompt bundle has exactly one owner and a named co-reviewer, and the
Prompt Engineer and the `agentic-ai-engineer` peer agree on who is
responsible for what.

Reinforces chapter 06 (ownership split table) and chapter 08
(peer boundaries). Composes with exercise-04 (long-horizon bundle).
Feeds project-102's delegation contract directly.

## Prerequisites

- Chapter 06 read, specifically the "What stays here vs. what
  defers" table and the "Ownership split, concretely" section.
- Chapter 08 skimmed for the frontier-safety-engineer boundary;
  the agentic-safety-engineer line is out of scope for this
  exercise (see project-102 for that handoff).
- A specific agent feature with at least:
  - A system prompt (exercise-01).
  - A scratchpad spec (exercise-02).
  - A long-horizon bundle (exercise-04), if the feature runs
    multi-phase. If not, just the first two.
- The `agentic-ai-engineer` peer available for a 30-minute review.
  Classmate playing the role acceptable.

## Steps

1. **Start from the chapter-06 table.** Copy chapter 06's
   "What stays here vs. what defers" ownership table into a fresh
   file. Save as `artifacts/<feature>/delegation-contract.md`.

2. **Fill in each row for the specific feature.** Where the table
   says "planner shape," name the feature's actual planner (single-
   agent loop? orchestrator-subagent? LangGraph DAG?). Where it
   says "scratchpad shape," reference the feature's spec file.
   Where it says "subagent handoff envelope," name the feature's
   envelope data types (or "N/A — single agent"). The row survives
   only if it names a concrete artifact for the feature; drop rows
   that are N/A.

3. **Add feature-specific rows the table doesn't cover.**
   Examples:
   - The feature uses a specific memory service (Letta, Mem0,
     or similar). Row: "Memory service integration — owned by
     context-engineer; prompt text that reads memory tool results
     authored by this role."
   - The feature's loop termination uses a dedicated LLM-as-judge
     prompt. Row: "Termination judge prompt — authored by this
     role; invocation policy by agentic-ai-engineer."
   - The feature uses a handcrafted budget tracker in the
     scratchpad's Known field. Row: "Budget-tracker field in
     Known — shape authored here; envelope reconciles against
     actual spend by applied-AI-engineer."

4. **Ambiguity hunt.** For each row, ask: *if this row broke in
   production, which role would be paged?* If both roles would be
   paged, the row is ambiguous — rewrite the row to split the
   decision explicitly (e.g., "the planner selected the wrong
   tool" is agentic-AI-engineer; "the tool description misled the
   planner" is this role).

5. **Review with `agentic-ai-engineer`.** 30 minutes. Walk the
   contract row by row. The peer may:
   - Reclaim a row (e.g., "step policy is mine, not co-reviewed —
     delete the co-review entry"). Capture the move.
   - Split a row (e.g., "the loop-termination predicate has a prompt
     side and a code side; separate them"). Capture the split.
   - Add a row (e.g., "the subagent-dispatch cost tracking is
     mine, you don't touch it"). Capture the addition.
   - Challenge an assumption (e.g., "you call this a scratchpad-
     shape change but it affects my step policy — co-review
     required"). Capture the challenge.

6. **Record the review.** Challenges, resolutions, and additions
   go into the contract under a Review section at the bottom.
   Date the sign-off.

7. **Cross-reference the delegation contract from the feature's
   system prompt artifact.** Add a one-line reference in the
   mod-105 registry entry: "Delegation contract:
   `artifacts/<feature>/delegation-contract.md`, signed
   YYYY-MM-DD."

8. **Agree on the escalation path.** The last section of the
   contract: "When ownership is unclear mid-incident, this role
   calls the other within N minutes; the contract is the first
   artifact consulted; if the artifact doesn't cover the case, the
   next scheduled review adds the row." Sign off.

## Acceptance criteria

- `artifacts/<feature>/delegation-contract.md` exists.
- The contract covers every artifact in the feature's prompt
  bundle — system prompt, meta-prompt, scratchpad, persona (if
  any), compaction prompt (if any), failed-step shape (if any),
  tool descriptions, subagent prompts (if any).
- Each row names exactly one owner and zero or more co-reviewers.
- No row is ambiguous: a reviewer can say "if this row breaks,
  X is paged first."
- `agentic-ai-engineer` peer has reviewed and signed off; the
  review record captures any reclaimed / split / added rows.
- A short escalation-path section exists at the end of the
  contract.
- The feature's prompt-registry entry cross-references the
  contract with a dated sign-off.

## Stretch goals

- **Context-engineer tri-party contract.** Extend the contract
  with the `context-engineer` peer. Chapter 06's table has rows
  specifically for them (cross-step continuity, subagent handoff
  envelope, tool definitions as code). Review with that peer too.
- **Project-102 contract composition.** If you are running
  project-102 in parallel, use this contract as the direct input
  to the project's cross-functional delegation document. The
  contract names the agentic-AI-engineer axis; project-102 adds
  the applied-AI-engineer, ai-eval-engineer, ai-risk-engineer,
  content, design, and legal axes.
- **Precedent captures.** For each row in the contract, link to
  a specific decision or incident in the team's past that
  motivated the ownership split. ("We decided scratchpad shape
  is ours after the 2026-01-15 false-completion incident.")
  Produces a defensible record for new team members.
- **Deprecated ownership map.** If the team has an existing
  (informal) ownership arrangement that this exercise's contract
  replaces, write a short migration note: what the old
  arrangement was, what the new contract changes, how to handle
  in-flight work during the transition.
- **Frontier-safety row stub.** Add a placeholder row covering
  `agentic-safety-engineer` for completeness (chapter 08). On a
  feature that doesn't defer up, the row is "N/A — this feature
  does not cross the frontier-safety boundary; see chapter 08 for
  the signals that would change this." Future-proofs the
  contract.
