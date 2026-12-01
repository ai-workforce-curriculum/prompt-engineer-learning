# exercise-02: Role scope and deferral contract vs. named peers

**Estimated effort:** 2 hours

## Objective

Walk the ownership-boundary table in chapter 03 and chapter 04 from abstract description to *named deferral contract* with every peer role the Prompt Engineer touches. This is the warm-up for exercise 05 (the full scope contract against a real application) and the shared vocabulary you will use in every prompt design doc from mod-110 onward.

Reinforces chapter 03 ("Boundary With the AI Engineering Family") and chapter 04 ("Boundary With the AI Governance Family").

## Prerequisites

- Finished chapters 02, 03, and 04.
- Skimmed the linked peer-track READMEs at least enough to know what each role's primary artifact is. The chapter 03 and chapter 04 tables link each peer.

## Steps

1. **Create a deferral-contract working table** in `notes/02-deferral-contract.md` with the following rows (one per peer):
   - `ai-workflow-specialist` (L15)
   - `ai-augmented-product-manager` (L30, peer)
   - `ai-augmented-consultant` (L30, peer)
   - `ai-augmented-team-manager` (L40)
   - `llm-application-developer` (L20)
   - `context-engineer` (L30, peer-up altitude)
   - `applied-ai-engineer` (L30, peer)
   - `ai-eval-engineer` (L30, peer)
   - `rag-engineer` (L30, peer)
   - `agentic-ai-engineer` (L30, peer)
   - `fine-tuning-engineer` (L30, peer, ML Engineering family)
   - `ai-risk-engineer` (L25, peer, AI Governance family)
   - `agentic-safety-engineer` (L40, AI Governance family)

   Columns:
   - *Their primary artifact* — one short noun phrase (e.g. "feature code", "harm model", "retrieval pipeline").
   - *Your primary artifact in the shared space* — the Prompt Engineer's deliverable where you two meet.
   - *What crosses the boundary* — the concrete handoff artifact (prompt module ID, prompt design doc section, regression fixture, eval set, review signature).
   - *One concrete example question the handoff resolves* — a question that, before the contract exists, is ambiguous ("who owns the refusal wording when retrieval is empty?").

2. **For each row, write two "danger lines"** — short descriptions of regressions that happen when the boundary is misread. Write them so a future you reading this in six months would recognise the shape. Example for `context-engineer`:
   - *Danger line (you → them):* I rewrote the retrieval prompt sentence without reviewing the retrieval filter; retrieval now returns empty for a common query pattern.
   - *Danger line (them → you):* They added a new tool to the catalogue without updating my tool-selection prompt sentence; the model never picks it.

3. **Write the "defer out" row separately.** For each of `legal`, `SOC / DFIR`, `procurement / finance`, `applied research / lab`, write one short routing sentence — not "defer to legal" but "disclosure-string wording may be authored by me; the sufficiency judgment belongs to legal counsel." Apply the chapter 04 framing.

4. **Draft a stakeholder map diagram.** A simple ASCII or hand-drawn diagram with yourself in the centre and every peer in a ring around you, with an arrow labelled with the handoff artifact. Save as `notes/02-stakeholder-map.md` (or a photo of the whiteboard under the same name).

5. **Walk the contract out loud.** Verbally explain, start to finish, who owns what and what crosses which line, timing yourself. Target: under 5 minutes. If it's longer, the contract is too verbose. Edit it down.

## Acceptance criteria

- 13 peer rows and 4 "defer out" rows in the table, each with all columns populated.
- Every row names a *concrete artifact* (not an abstraction) in the "what crosses the boundary" column.
- Each row has two danger lines, one per direction of the handoff.
- The stakeholder map is included and labels every arrow with an artifact, not a verb.
- The verbal walk-through takes under 5 minutes.

## Stretch goals

- Compare your deferral contract against the one implicit in `CURRICULUM.md` *Ownership rule* section of this track. Are there peers you added that the curriculum ownership rule leaves out, or vice versa? Note each discrepancy and form a view.
- Compare your deferral contract against the sibling track most adjacent to yours — [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning). If both tracks published their deferral contracts, would the handoff at the prompt/envelope seam be *symmetric* — i.e. every item one side defers out, the other side owns? Any asymmetries you see are a warning worth logging.
- Pick one row where you are least sure of the ownership line. Draft a short message you would send to a hypothetical peer in that role, asking to *agree the handoff explicitly* before the next sprint. Save in `notes/02-pending-handoff-questions.md` — real messages you would send if these peers existed on your current team.
