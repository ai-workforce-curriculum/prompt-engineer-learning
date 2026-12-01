# exercise-02: Collaboration Script with the AI-Augmented Product Manager

**Estimated effort:** 2 hours

## Objective

Walk the PM intake end to end — from first conversation to signed
section 2 of a prompt design doc — using the scripted first-pass
pattern in [chapter 03](../03-collaborating-with-product-management.md).
The output is a three-artifact packet you could hand a real PM
tomorrow: an intake meeting memo, a restated-intent section for
the design doc, and a feasibility read with explicit caveats.

The exercise is deliberately not a prompt-authoring exercise. The
PM handoff lives upstream of prompt text. Getting it right is the
leverage point that prevents almost all intent-drift failures the
module warned about in chapter 01.

## Prerequisites

- Finished chapters 01 and 03 of this module.
- A feature brief to work against. Three options:
  - **Preferred:** a real product brief from a current or past
    project, re-anonymised. The exercise is most valuable against
    a brief you did not write yourself.
  - **Public-sourced:** pick a feature described in a public
    product writeup (Linear's "How we use AI," Shopify's
    engineering blog, a Figma AI-features post, a Notion AI
    announcement). Treat the public description as the PM's brief.
  - **Hypothetical:** a 1–2 paragraph brief you write for
    yourself for a feature you understand (or the module's
    support-handoff summariser from chapter 02). Weaker because
    you cannot be surprised by the brief, but acceptable for the
    first pass.

## Materials

- The brief, in whatever shape you have it.
- The intake script from chapter 03 ("The intake conversation — a
  scripted first pass"), reproduced here for convenience:

```
1. Playback: "In my words: X / Y users / invoked when Z / measured
   by M. Correct?"
2. Intent sentence: "What one sentence would you want on the top
   of the prompt design doc describing this feature's intent?"
3. Boundary: "Walk me through a case this feature should not
   handle. What should the user see?"
4. Failure tolerance: "If wrong on 5% of cases, bug or acceptable?
   What about 20%?"
5. Reversibility: "If we ship and metric moves against us, how
   fast can we roll back?"
6. Dependencies: "Who else needs to agree before this ships —
   content, design, legal, risk, compliance? Name them?"
```

- The feasibility-read framing from chapter 03 ("yes, but …"
  bullet list).

## Steps

### Part A — simulate the intake (40 minutes)

If you do not have a real PM to sit with, role-play. Set a
30-minute timer; play both yourself and the PM, answering as the
brief would plausibly answer. The time-box forces you to make the
PM-side answers concise.

1. **Write the brief down** in your work directory at
   `work/exercise-02/<feature>/brief.md`. This is your fixed
   input — do not change it as the intake surfaces gaps.
2. **Run the six-step script.** Capture each answer in a running
   transcript at `work/exercise-02/<feature>/intake-transcript.md`.
3. **Flag every ambiguity in real time.** As you hear an answer
   the brief does not actually support, mark the transcript with
   a `[AMBIGUITY]` tag. These are the open questions for the
   follow-up.
4. **Note every peer the PM names.** The dependencies step
   produces the roster for chapters 04–07's collaborations.

### Part B — write the restated-intent memo (30 minutes)

The memo is the first artifact the Prompt Engineer sends back to
the PM. Its purpose is to *force the PM to confirm or correct*
your interpretation before any prompt text is written.

Write at `work/exercise-02/<feature>/restated-intent-memo.md`.
Required shape:

```markdown
# Feature intent — <feature name>, restated

Hi @pm,

Below is my interpretation of the feature we discussed. Section 2
of the prompt design doc will use these words verbatim once you
confirm.

## Intent (your words)
[The one sentence the PM gave in step 2 of the intake.]

## In scope
- [Bullet list, your interpretation of what the feature is asked
  to do. 4–8 bullets.]

## Out of scope
- [Bullet list, your interpretation of what the feature is NOT
  asked to do. 3–6 bullets. The out-of-scope list is as
  load-bearing as the in-scope list.]

## Target user and population boundary
[One paragraph. Who the user is, who they are not, what
segment/tier gets the feature first if a staged launch.]

## Success criteria
- [Named metric, direction, and threshold if given. If not given,
  flag with `[NEEDS-INPUT]`.]

## Open questions
- [AMBIGUITY-1] [The first ambiguity you captured in intake.]
- [AMBIGUITY-2] [The second.]
- [...]

Reply with either "yes, that's right" or an edit. I'll block on
the open questions above before drafting the prompt.

— @prompt-engineer
```

Keep the memo under a page. A longer memo means you have not
compressed the PM's input; keep going.

### Part C — write the feasibility read (30 minutes)

The feasibility read is the Prompt Engineer's honest assessment
of whether the feature as scoped is implementable with a prompt.
It is distinct from the restated intent — the restated intent is
the PM's words; the feasibility read is yours.

Write at `work/exercise-02/<feature>/feasibility-read.md`.
Required sections:

- **Verdict.** One of: "feasible," "feasible with caveats,"
  "re-scope required," "not feasible with current models."
- **Caveats.** The "yes, but …" list — latency, cost, refusal
  rates, output-reliability, eval-set availability, data
  availability, provider model-tier limits.
- **Pattern choice.** Which mod-102 pattern (zero-shot, few-shot,
  CoT, decomposition, tool-use) you expect to use, and why.
- **Provider choice.** Which provider you would author against
  first, and why (reliability on this task shape, cost, latency,
  output-structure support from mod-108, caching behaviour).
  Reference mod-104's cross-provider reasoning.
- **Negotiation moves.** If the verdict is "feasible with
  caveats" or "re-scope required," which of chapter 03's three
  negotiation moves (re-scope output, re-scope input, re-scope
  user population) you would propose.

The feasibility read is what makes you a peer and not a scribe.
If this section is weak, re-read chapter 03.

### Part D — assemble the packet (20 minutes)

Put the three artifacts in one directory with a short README
that explains the ordering and the next step. Shape:

```
work/exercise-02/<feature>/
├── README.md                     ← you write this
├── brief.md                      ← the PM's input
├── intake-transcript.md          ← the simulated conversation
├── restated-intent-memo.md       ← what you'd send to the PM
└── feasibility-read.md           ← your assessment
```

The README should have one paragraph and one bullet list:

- Paragraph: what the packet is, who it is for.
- Bullets: the next three concrete actions ("send the memo to
  PM," "schedule the applied-AI handoff — see exercise 03," "pull
  risk engineer in for safety scoping once intent is signed").

## Acceptance criteria

- All four files exist and are populated. No placeholders remain.
- The restated-intent memo is under a page.
- The feasibility read has a verdict, at least three caveats
  (even on a "feasible" verdict there are almost always caveats
  worth naming), and an explicit pattern + provider choice with
  reasoning.
- Every `[AMBIGUITY]` in the transcript appears as an open
  question in the memo. No ambiguity is left unmentioned.
- The packet names at least one peer from chapters 04–07 the PM
  mentioned as a dependency.

## Stretch goals

- **Real-PM pass.** If you have access to a product-manager
  colleague, run the script with them (even a 15-minute
  conversation works). The gap between your role-played PM and
  a real PM is the exercise's most important teaching.
- **Playback catches drift.** Rewrite step 1 ("Playback") as if
  the PM gave a brief that *drifts from* their written brief in
  one specific way. Practise catching the drift in real time and
  annotating it in the transcript. Drift between the written
  brief and the said intent is the most common failure mode of
  the intake.
- **Impossible feature.** Pick a feature you suspect is *not*
  feasible with current models (a factually-hard question-
  answering feature at low latency, a multimodal capability the
  provider does not yet offer). Write the feasibility read that
  surfaces the gap *without* dismissing the feature. The right
  read proposes the re-scope the PM can act on.
- **Metric-proxy negotiation.** The PM's success metric is
  "user retention over 30 days" — not something an eval set can
  observe. Write the proxy conversation — what measurable eval
  criterion best approximates the retention goal, and how you
  would frame the trade-off.
- **Cross-functional roster.** Expand the memo's "open questions"
  into a draft roster for the chapter-08 peer review. Who is
  signing which section? Where are the gaps on the current team
  that would need a stand-in?
