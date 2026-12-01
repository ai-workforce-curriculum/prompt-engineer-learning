# exercise-01: Prompt Design Doc Template and Peer Review

**Estimated effort:** 3 hours

## Objective

Author a complete **prompt design doc** against the twelve-section
template in [chapter 02](../02-the-prompt-design-doc-template.md),
and run it through a peer review following the ritual in
[chapter 08](../08-running-the-peer-review-and-sign-off.md). The
exercise exists to make the template concrete — on a real feature
you pick, with real sections populated, with real sign-off
conversations you drive end-to-end. It is the shape of every
project deliverable from project 101 onward.

The exercise is also the warm-up for project 103's end-to-end
prompt-engineering package, where the design doc you build here
is the pattern repeated for a production-shape feature.

## Prerequisites

- Finished chapters 01–08 of this module.
- A feature to author against. Pick one from the shortlist:
  - A feature you have shipped (or shipped a draft of) in a
    previous project in this track — the project-101 shipped-
    shape-prompt feature is ideal; mod-109 project work is also
    fine.
    Re-authoring an existing feature as a full design doc is the
    fastest path.
  - A feature from a current employer's product, scoped to a
    *public* slice you can write about without leaking
    proprietary detail. Rename as needed.
  - A hypothetical feature from the module examples (the support-
    handoff summariser used in chapter 02 is workable). If you
    pick this path, treat it as a thought exercise against the
    public description.
- A note taker — yourself. The review discussions live in the
  design doc; keep every decision captured.

## Materials

- The twelve-section template from chapter 02. Copy the skeleton
  into `work/exercise-01/<feature>/prompt-design-doc.md` before
  starting.
- The provider idiom choice from mod-104 (which provider the
  prompt is authored against primarily; cross-provider port
  optional for this exercise).
- A prompt-ops registry entry from mod-105 (link only; you are
  not actually shipping).
- A golden set from mod-106 (at least 15 cases; if you built one
  in an earlier module, reuse it; if not, author fresh).
- A safety-review slice from mod-107 (threat model, injection-
  corpus run, instruction-hierarchy posture).
- A persona spec from mod-109 chapter 05 if the feature is
  user-facing.

## Steps

### Part A — author (90 minutes)

1. **Populate sections 1–4.** Header, intent and scope, prompt
   specification, prompt text and variants. If you are re-
   authoring an existing feature, bring in the existing
   specification and update to the chapter-02 shape.
2. **Populate section 5 — output contract.** Explicit schema (or
   format spec) and the degradation policy. Not "the model might
   fail"; the authored degradation string the prompt emits.
3. **Populate section 6 — eval plan.** Link the golden set,
   document the judge rubric, list named regression fixtures (at
   least two), and commit to a per-criterion release gate.
4. **Populate section 7 — safety review.** Threat model against
   OWASP LLM Top 10 scoped to this feature, instruction-hierarchy
   posture, injection-corpus run results, and at least two red-
   team findings (real if you have them; adapted from the
   Willison corpus if not). Each confirmed finding links to a
   fixture in section 6.
5. **Populate section 8 — envelope and integration notes.** The
   token budget split (even if the feature is small), the
   provider params, and the fallback behaviour. If the feature
   calls tools or retrieves, co-author with your imagined
   `context-engineer` peer.
6. **Populate section 9 — persona and voice.** If the feature is
   user-facing, the persona spec; if the feature is internal and
   content / design is not a signer, say so in the section and
   skip the sign.
7. **Populate section 10 — disclosures and policy strings.**
   Enumerate the disclosure obligations that apply. If none apply
   (small internal feature), state the assessment and the
   reasoning.
8. **Populate section 11 — change log.** At least the v1 line;
   add v2 and v3 if you have real iteration history.
9. **Leave section 12 — sign-off record — empty for now.** Part B
   fills it.

### Part B — review (60 minutes)

The review is your rehearsal. The peers are role-played (unless
you have access to real peers; if so, run the review with them).
Play each peer explicitly from their chapter in this module and
capture decisions in the shared doc.

1. **Schedule the review.** Even in rehearsal, pick a
   90-minute block. The time-boxing is the point.
2. **Walk the agenda from chapter 08 section 2** — section by
   section, with the agenda timings.
3. **At each section, ask yourself (playing the named peer) the
   one question that peer would ask.**  Chapters 03–07 give the
   pattern per peer. Example questions:
   - PM (§2): "Is the intent sentence actually mine? Would I
     recognise it?"
   - Applied-AI (§5, §8): "Would this parser handle the
     degradation string without crashing?"
   - Context eng (§8): "Would this budget hold with retrieval
     turned on?"
   - Eval eng (§6): "Is the gate numeric? Is the judge
     calibrated?"
   - Risk eng (§7): "Does every confirmed finding have a
     fixture?"
   - Content / design (§9): "Does the persona pass the voice
     spec's known-bad list?"
   - Legal (§10): "Is the disclosure string mandated verbatim?
     Is the triggering condition unambiguous?"
4. **Vote per peer** — one of sign, sign-conditionally, dissent,
   defer. Capture in section 12.
5. **Capture every conditional as a tracked task** at the foot of
   the doc. Owners, due dates, blocks-launch flag.

### Part C — write the retrospective (30 minutes)

Append a short retrospective to the doc file, below section 12:

- **Which section was hardest to populate?** Which peer role
  were you weakest at playing?
- **What assumption would collapse on first contact with a
  real peer?** The design doc has to survive real peers, not
  imagined ones.
- **What would change if you repeated the exercise on a
  higher-stakes feature?** Higher stakes → more rigour on
  sections 7 and 10 specifically.
- **What single ambiguity remained at the close of the
  review?** Name it in one sentence; this is the ambiguity you
  would schedule a pairwise 1:1 to resolve if the peer existed.

The retrospective is not a self-assessment. It is the input into
exercise 05's reading ledger — the gaps you felt here are the
reading that fills them.

## Acceptance criteria

- The prompt design doc file is populated end-to-end across all
  twelve sections. No section carries "TBD" except by explicit
  assessment (e.g. "section 9 not applicable: internal feature").
- Every signer in section 12 has a position and (if signing
  conditionally) a captured condition.
- Section 6 has at least one measurable release gate with a
  numeric threshold.
- Section 7 lists at least two red-team findings that link to
  fixtures in section 6.
- Section 10 either enumerates disclosures or carries a written
  assessment explaining why none apply.
- The retrospective is appended; it names at least one assumption
  that would collapse on first contact with a real peer.

## Stretch goals

- **Second-pass review.** After your first review, swap signer
  roles — if you role-played the PM primarily in the review, now
  play the risk engineer primarily in a second pass. The design
  doc will surface different gaps. Capture the delta.
- **Real-peer review.** If you have access to even one real peer
  in any of the chapter-03-to-07 roles (a PM colleague, a staff
  engineer, a design partner, legal counsel), ask them to review
  the section they would own. Most will do it in 20 minutes and
  the feedback is disproportionately valuable.
- **Cross-provider port.** If your feature is authored against
  one provider in section 4, add the mod-104 cross-provider port
  as a sibling file. Note where the port changes a sign-off (did
  anything change in the output contract or the hierarchy
  posture?).
- **Registry link-out.** If you have a prompt-ops platform
  account (mod-105), create a draft registry entry and link the
  design doc from it. The handoff between document and registry
  is what the mod-111 trace-review consults.
- **A six-month renewal pass.** Pretend six months have passed.
  The provider model has been upgraded; a new regulation has
  landed. Walk the design doc and mark every section that
  requires a re-review. This is the maintenance posture the
  shipped artifact needs.
