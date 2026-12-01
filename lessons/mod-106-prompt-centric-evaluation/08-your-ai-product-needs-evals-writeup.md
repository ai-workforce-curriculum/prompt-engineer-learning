# The "Your AI Product Needs Evals" Write-Up

## Motivation

Chapters 02 through 06 produced artifacts. Chapter 07 named the altitude boundary. This chapter is about the *narrative* — the single document a Prompt Engineer publishes at the end of one feature cycle that tells the story of the eval surface they built for that feature. It is modelled on [Hamel Husain's "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/), which is the practitioner essay the module objective cites by name.

The write-up is not documentation. Documentation lives in the repo and is maintained as code. The write-up is a *reflection artifact*: it takes one shipped feature, summarises what the eval loop caught and what it still cannot catch, and publishes that honestly to the team (or externally, if the team's publishing policy permits).

Three reasons the artifact matters:

1. **Honest uncertainty.** Writing down what the eval cannot catch is more useful than claiming full coverage. Teams that believe their eval is comprehensive ship regressions silently; teams that have articulated the gap patch the gap deliberately.
2. **Internal alignment.** The write-up is what a product manager, an engineering manager, or an on-call rotation reads to understand what signal the eval surface produces. It replaces the eval becoming "a thing Alex knows about."
3. **Career-portfolio altitude.** mod-112 revisits this — a Prompt Engineer's portfolio *is* their body of shipped evaluated features and the write-ups that describe them. One write-up per feature is the compounding portfolio artifact.

## Core concept: the five-section write-up

The template below is taken from the structure of the Husain essay and adapted to the specific scope of one feature's prompt-centric eval. Five sections, no appendices, roughly 1,500–3,000 words.

### Section 1 — the feature and the success criterion

What is the feature, in two or three paragraphs. What does a user see; what did the product team ask the model to do; what is the success criterion at product altitude (mod-103's language). The section ends with a one-line restatement of the product-altitude success claim, verbatim, as it appeared in the spec.

This section is the *why* of the whole write-up. A reader who does not internalise what the feature is supposed to do cannot evaluate whether the eval surface measures the right thing.

### Section 2 — what the eval surface measures

The four eval artifacts (chapters 02 / 03 / 06 / 05) walked through as *this feature's* instances:

- The golden set: how it was sourced, how many cases, what the stratification tags look like, what representative cases look like. Use two or three actual cases (redacted) as examples.
- The pairwise rubric: show the actual rubric text or link to it. Call out the specific bias defences chapter 03 asked for (position randomisation, length clause, tie definition, model-family defence).
- The regression fixture set: how it has grown. One or two fixtures described verbatim, including the incident that produced them.
- The sweep harness and configuration: which harness, which models in the sweep, which decoding configs, how the CI integration works.

A reader should be able to come away with an accurate mental model of *what* this eval surface actually consists of. Reading this section cold, without having seen the repo.

### Section 3 — what the eval caught

The section Husain's essay makes the case for and that teams underweight. Narrate, with specific examples, the failures the eval surface has caught during the feature's lifetime. Each example has three beats:

- **What broke.** The input, the wrong output, how it was discovered (by the golden set, by the pairwise rubric, by a regression fixture, by a production incident).
- **How the eval caught it (or didn't, initially).** Which case failed; what the pass rate looked like before and after; whether the catch was on the first run or whether the eval had to grow first.
- **What was fixed.** The prompt change (version suffix), the fix the author shipped, the delta report that gated the merge (reference by ID).

Three to six examples is the right density. Each example is a paragraph or two. Together they demonstrate the eval loop *working* on this feature, with specifics; abstractions do not convince readers.

### Section 4 — what the eval still cannot catch

The harder section. Equally important. Enumerate the failure modes the current eval surface does *not* reliably detect. For each, name:

- **What the failure mode is**, as concretely as possible.
- **Why the current eval misses it** — the golden set doesn't cover it, the rubric doesn't grade it, the regression fixture that would catch it doesn't exist yet, the signal is too noisy at current sample size.
- **What would need to change** — a larger golden set with specific cohorts, a rubric revision, a dependency on the eval-engineer peer (chapter 07) for an infrastructure capability, user studies the user-research team would run.

This section is where the write-up earns the reader's trust. A write-up with no gaps is dishonest; the gaps exist, they should be named. A reader who sees three or four thoughtfully-named gaps understands both the eval's current reach and its current ceiling.

### Section 5 — the next six months

What is planned. What incidents are expected to grow the regression set. What cohorts the golden set is expected to expand into. What rubric revisions are pending. What judge-model swaps are coming. The section's purpose is to turn section 4's gaps into a plan.

This section also names the cooperation-contract items from chapter 07 — which pieces of platform capability the feature is expecting the eval-engineer peer to deliver or expand, and which the Prompt Engineer is on the hook for.

## Voice: the Husain register

Four specific things the Husain essay does that a good write-up imitates:

- **First-person.** "We built X; it caught Y; it missed Z." Not "the team built." Owning the authorship is what makes the honesty section (4) credible.
- **Specific over abstract.** Named failures, specific pass rates, specific dates, specific model IDs. If a sentence could appear in any eval write-up, replace it with a sentence that could only appear in this one.
- **Opinion with reasoning.** Not "it depends"; write down what you think is right, name the reasoning. A reader can disagree with a stated opinion; they can't disagree with a hedge.
- **Short.** Husain's essay is ~3,000 words and not padded. Edit aggressively; a 5,000-word write-up is a 3,000-word write-up that nobody finished reading.

## A page-one example (opening paragraphs)

A concrete sense of the register; not the full write-up, just the opening to show the tone.

> # support-handoff-summary — an eval write-up, 2026-Q4
>
> This is the sixth month `support-handoff-summary` has been in
> production. It converts a customer support thread into a four-section
> handoff for the on-call engineer who picks up the ticket after a
> shift change. The product-altitude success criterion is the one the
> spec wrote down in March: *"the on-call engineer can read the
> summary in under 60 seconds and act without opening the original
> thread."*
>
> The feature has shipped eight prompt versions in six months.
> Every one of them passed through the eval gate this write-up
> describes. One of them regressed in production anyway. This write-up
> is honest about both.
>
> The eval surface has four artifacts: a 42-case golden set, an
> 8-fixture regression set, a one-page pairwise rubric, and a
> Promptfoo sweep config that CI runs on every PR touching the prompt.
> The three sections below walk through what the eval has caught, what
> it has not, and what the next six months look like.

The opening does three things at once: it names the feature in a sentence, it restates the product-altitude success criterion verbatim, and it signals the honesty of section 4 before section 4 arrives. The reader now knows what kind of document they are reading.

## Publishing

Three audiences, three decisions:

- **Internal to the feature team.** Always. The write-up lives in the feature's repo (next to the eval config) or in the team's internal engineering doc store. One per feature per cycle.
- **Cross-team at the organisation.** Usually. The write-up is useful context for any peer role touching the feature (applied-AI engineer, context engineer, eval engineer, risk engineer). mod-110 covers the cross-functional loop.
- **External (blog post, conference talk).** Sometimes. Depends on the team's publishing policy, the sensitivity of the data referenced, and the maturity of the eval surface. The Husain essay itself is an argument for publishing more of these externally; the practice benefits from circulating.

If publishing externally, redact production trace content, name model versions by family not customer-identifiable key, and run the draft past the organisation's security / legal / comms review. The write-up's value is not diminished by redaction; it is diminished by inaccuracy.

## Cadence: quarterly, per feature

A feature with active development warrants a new write-up roughly quarterly. A feature in steady state warrants a shorter *delta* write-up — one page updating sections 3, 4, 5 against the previous version.

One write-up per feature per year is the floor. Below that cadence, section 3 (what the eval caught) is unreadable because the examples are too stale, and section 4 (what it cannot catch) is inaccurate because the surface has shifted.

## Common failure modes

- **A write-up with no section 4.** The most common failure. Author lists what the eval catches and declares victory. A reviewer's first question should be "what does your eval *miss*?" If the author cannot answer it, section 4 is not written yet.
- **A write-up that is a repo tour.** File paths and function names, no narrative. The reader learns nothing a `tree` command would not have shown them. Replace file-listings with the *story* of what the eval loop produced.
- **A write-up that over-claims.** Pass rates reported without the noise floor; "the eval catches regressions" without specifics; "this is a robust surface" without examples. The eval loop is a probabilistic defence; the write-up should read like one.
- **A write-up that does not name the gaps.** See section 4 above. Chapters 02 through 07 all specified places the loop defers or grows. The write-up names where this specific feature is deferring today.

## Summary

- The write-up is a reflection artifact: five sections, roughly 1,500–3,000 words, published per feature per quarter.
- Section 1 restates the product-altitude success criterion verbatim.
- Section 2 shows the four eval artifacts as instantiated for this feature.
- Section 3 tells the story of what the eval has caught, with three to six specific examples.
- Section 4 names what the eval still cannot catch and what would need to change to catch it.
- Section 5 names the six-month plan — regression growth, cohort expansion, rubric revision, judge swap, cooperation-contract asks.
- The Husain register: first-person, specific over abstract, opinion with reasoning, short.
- Publishing: always internal-to-team, usually cross-team, sometimes external (with redaction and review).
- The write-up is part of a Prompt Engineer's compounding portfolio (mod-112). One per feature per quarter is the cadence that keeps it readable.
