# exercise-06: Boundary Contract With Context Engineer

**Estimated effort:** 1 hour

## Objective

Write — and ideally negotiate with a counterpart — the one-page boundary contract from chapter 07 for the feature you have been working on in exercises 01–05. The contract is the artifact that keeps the Prompt Engineer / Context Engineer handoff clean in a cross-provider world.

By the end you have:

- A signed (or at least drafted) one-page contract in `docs/06-boundary-contract.md`.
- A short reflection on where the negotiation would be frictional in a real team and how you would resolve it.

Reinforces chapter 01 (scope with context-engineer) and chapter 07 (boundary contract one-pager). Final exercise of the module.

## Prerequisites

- Finished chapter 07.
- Finished exercises 01–05 — you have a feature with a specification, *N* provider variants, and a portability note.
- Ideally, a counterpart to negotiate with. Options, best-first:
  1. A real teammate who is playing (or does play) the `context-engineer` role.
  2. A colleague from a different track (applied-AI, RAG, or a software engineer who writes the envelope-side code).
  3. A role-play — you argue from both sides in writing.
  4. A paired-review with another learner working through this track.
- A whiteboard / shared doc for the negotiation, and 30–40 minutes of focused time if negotiating live.

## Steps

1. **Draft the Prompt Engineer column from your side.** Before engaging the counterpart, fill in sections 1–3 and section 6 (Prompt Engineer half) of the chapter-07 contract template for your feature. Be specific: name the artifact paths, the provider variants, the modality parts, the response-schema fields. Save as `docs/06-boundary-contract-draft.md`.

2. **Hand it across.** Give the draft to your counterpart. Ask them to redline it — add the `context-engineer` column (sections 4, 5, 6-envelope-half), challenge any assumption in your column, flag anything missing.

3. **Negotiate the frictional parts.** The three places this contract usually frictions:
    - **Tool / function schema ownership.** The Prompt Engineer thinks the tool description is prompt text; the Context Engineer thinks the schema file is their artifact. Both are right. The contract names *the English description sentences* as Prompt Engineer-owned content stored *in the schema file* owned by Context Engineer.
    - **Retrieved-document shape.** The Prompt Engineer wants the shape to be stable (so the prompt text's XML tags or Markdown headings match); the Context Engineer wants freedom to change chunker behaviour. The contract names the *observable shape* as the stable interface, with notification required before changes.
    - **Prompt-cache layout.** The Prompt Engineer authors "stable prefix first, dynamic last"; the Context Engineer owns cache keys, TTLs, and invalidation. The contract names the *ordering discipline* as a prompt-authoring responsibility and the *caching behaviour* as an envelope responsibility.
    Work through each friction point. Revise the contract to make the resolution explicit.

4. **Add the dispute-resolution section.** Section 7 of the chapter-07 template. Who owns the investigation when a regression is observed? What is the shared evidence surface (usually the portability eval from exercise-05)? How are cross-cutting changes (e.g., a new provider) escalated?

5. **Sign and date.** Both counterparts sign the contract in `docs/06-boundary-contract.md`. In the role-play case, sign both roles yourself with your own name and the date, and name the role you were playing.

6. **Write the reflection.** In `notes/06-boundary-contract.md`, write 1–2 pages reflecting on:
    - **Where the contract made the next conversation easier.** One or two concrete anticipated scenarios in which the contract pays off (an incident, a model upgrade, a provider addition).
    - **Where the contract will not help.** Scenarios it is silent on (e.g., a cost spike that neither owner is clearly accountable for; a disagreement over provider choice that is really a product decision).
    - **Where you had to push back in the negotiation.** Specific claims the counterpart challenged that you defended, or your own claims you ceded on reflection.
    - **One decision you would revisit in a quarter.** No contract is forever; pick one line that is most likely to need renegotiation.

## Acceptance criteria

- `docs/06-boundary-contract.md` is a complete one-page contract following the chapter-07 template, with every section filled in for *your* feature. Artifact paths, provider variants, modality specifics, and dispute-resolution ownership are all named concretely.
- The contract is signed (or dual-signed in the role-play case) and dated.
- `notes/06-boundary-contract.md` contains the four reflection sections.
- If the exercise was negotiated with a counterpart, the notes name them and what they pushed back on.
- You can name, out loud, three things that live on your side of the line and three that live on the other side.

## Stretch goals

- **Pair across tracks.** If you have a counterpart in the `context-engineer-learning` track, exchange contracts — read theirs as the "Context Engineer column" with authority, and revise your contract accordingly. The exercise is strongest when the counterpart's track knowledge is as deep as yours.
- **Dry-run an incident.** Pretend a regression appeared in production — say, the primary provider's latency doubled, or the retrieved-document shape changed and the prompt's XML tags started mismatching. Walk through the contract. Did it tell you who owns the investigation? Who notifies whom? What is the evidence surface? Update the contract if gaps appeared.
- **Repeat for a different feature.** The second time you write one of these, the shape should take 30 minutes and the content should be different. If the content looks identical to a prior contract, you are templatising instead of specifying.
- **Share the contract with the broader role-play group / cohort.** If you are working through this track with peers, pool contracts and compare. The frictions that appear repeatedly across contracts are the ones most worth standardising in your organisation.
