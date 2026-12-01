# The Signalling Portfolio

## Motivation

Hiring managers for this role face a legibility problem: the work you did inside proprietary systems — the prompt that cut hallucination by half, the red-team pass that caught the jailbreak the day before launch, the migration from one provider to another without a regression — is work they *cannot see*. Resumes convert this experience into verbs ("authored," "led," "shipped"); none of those verbs survive a sceptical interview.

A **signalling portfolio** solves the legibility problem. It is a public set of artefacts that lets a hiring manager read your prompt-authoring judgement the same way a backend engineer's open-source commits reveal their code judgement, without exposing proprietary prompts or data.

This chapter describes the five-artifact portfolio this track expects you to graduate with. Four of them get built across the earlier modules and projects anyway; the fifth — the `why-this-prompt` design memo — is the new artefact that this module introduces and exercise-02 turns into a public plan.

## The five artifacts

A hiring-manager-legible portfolio has exactly five pieces. Fewer and the signal is thin; more and you have padded the portfolio and diluted the strong signals.

### 1. A prompt library with written patterns

A public repository (GitHub, your own site, Gist collection) containing prompts you have written, organised by pattern, with each pattern documented.

**What goes in it:**

- A README that indexes the library by pattern and by task-shape.
- One prompt per directory. Each directory contains: the prompt text itself (as a `.md` or `.jinja` file), a short `README.md` for that prompt, and — where legal — a sample input and the expected output shape.
- Cross-provider variants where meaningful. The mod-104 work produces these for free.
- A `patterns/` index that groups prompts by the mod-102 pattern vocabulary (zero / few / many-shot, CoT, ReAct, decomposition, structured-output, persona, refusal-shape).

**What makes it legible to a hiring manager:**

- Every prompt has a **written justification** — one or two paragraphs explaining why the prompt is shaped the way it is. This is the legibility step: a hiring manager reads the justification, not just the prompt.
- Every prompt names **which failure modes it is defending against**. "This prompt uses a prefill because without it the model inlines a markdown preamble that breaks downstream JSON parsing" is the kind of sentence that distinguishes a prompt-author from a prompt-pasteur.
- Every prompt names **what it does not handle**. Explicit limits read as judgement; unlimited claims read as naïveté.

**What is explicitly not in it:**

- Prompts from your employer unless you have explicit written permission. The default is: all portfolio prompts are either from your own projects, from public examples you have re-authored, or from demo features you have built against public data.
- Model-provider-licensed exemplars without attribution. Re-using a few-shot example from a provider cookbook is fine *if* the cookbook licence allows it and you attribute it.
- Speculative prompts you have never run. The library is prompts that have *been through at least one iteration cycle*.

### 2. One eval dashboard

A public evaluation run — a Promptfoo or Braintrust-style dashboard — for at least one prompt in the library, showing goldens, side-by-side comparisons, and a regression fixture.

**What goes in it:**

- The eval configuration file (Promptfoo `promptfooconfig.yaml`, Braintrust `eval.ts`, or equivalent) checked into the repo.
- The golden set (20+ cases) with cases labelled for the behaviours they exercise.
- At least one side-by-side comparison (e.g., Claude Sonnet vs. GPT-5 vs. Gemini 2.5 Pro on the same goldens, or baseline-prompt vs. revised-prompt).
- At least one regression fixture that captures a failure mode you discovered and fixed, with the failing input and the current pass.
- A results dump — a committed HTML / JSON report, or a hosted Promptfoo-viewer link, or screenshots of the dashboard.

**What makes it legible:**

- A reader can see what you considered a success criterion for *this specific prompt*, in your own words — not just "the model worked."
- The side-by-side shows you thought about cross-provider behaviour.
- The regression fixture shows you treat prompt-change as an eval-gated process (mod-105, mod-106), not an edit-in-place reflex.

**Common failure mode:** publishing the eval harness without the goldens. An eval dashboard with no cases is a scaffolding demo, not evidence of judgement.

### 3. One red-team writeup

A public writeup of a red-team pass against one of your own prompts, with findings and the mitigations you applied.

**What goes in it:**

- The target prompt (same one from the library and eval dashboard above — the three artefacts reinforce each other).
- The threat model you worked from — which OWASP LLM categories (2025) you treated as in-scope, which were out-of-scope and why.
- The attack corpus you ran — Simon Willison's injection corpus, a hand-authored list, a subset of a published red-team benchmark. Cite exactly which sources you used.
- The findings — each finding with a reproduction, a severity call, and a mitigation (either a prompt-text change or a note that the mitigation belongs to the surrounding envelope and is owned by the context / risk peer, per mod-107).
- The *delta*: after mitigation, the same attack corpus run again. The signal is not "zero findings"; the signal is "I ran the pass, I saw N findings, I resolved M in the prompt and the rest were out of scope for prompt-text, and here is the current state."

**What makes it legible:**

- Hiring managers for segments A (labs) and B/C (product companies that have hit an incident) have internalised that shipping an LLM feature *without* a red-team pass is a liability. A public pass against your own prompt is direct evidence you can run that discipline.
- The scope statement ("prompt-text defences only; retrieval poisoning defers to context-engineer peer") is the clearest signal of the mod-101 scope-contract discipline a public artefact can carry.

**Guardrail:** never run or publish attacks that would help someone jailbreak a *live production system* belonging to a third party. Red-team your own prompts; treat public red-team benchmarks as read-only reference material.

### 4. One feature case study with the before / after eval delta

A written case study for one AI feature you built or could plausibly build publicly — the shipped-shape artefact that project-101 produces.

**What goes in it:**

- The feature, described in two paragraphs: user, task, model surface, the minimum-viable success criterion.
- The initial prompt (`v0` or `v1`), with the eval result against your golden set.
- The authoring decisions that drove the revisions: what you changed, why, and what failure mode drove the change.
- The final prompt with the final eval result — the *before / after delta*, as a single table or chart.
- A short lessons-learned section: what you would do differently with the benefit of hindsight. Hiring managers read this section closely; it is where judgement separates from execution.

**What makes it legible:**

- A quantified delta — "pass rate 62% → 89% across the 24-case golden set, structured-output validity 71% → 100%" — is the single most portable piece of signal from this role, because it lets a hiring manager see that your prompt revisions *moved a measurement*. Whatever units you use, name the units, and show the shift.
- Narrating *why each revision happened* turns the case study from a demo into evidence of reasoning. "I added the prefill because the model was prepending a markdown preamble in 7 of 24 cases" beats "I added a prefill for better output format."

### 5. One `why-this-prompt` design memo

The newest artefact in the portfolio: a short (2–3 page) design memo for one prompt, written in the shape your future company's engineers would recognise as a design doc.

**What goes in it:**

- *Context:* one paragraph on the feature, the user, the task shape.
- *Decision:* which authoring pattern(s) you picked from the mod-102 vocabulary, and why — zero vs. few-shot, CoT or not, structured-output format, refusal clause presence.
- *Alternatives considered:* the prompt shapes you rejected, and why. (This section is often the strongest signal; anyone can write what they did, but writing what they *didn't do and why* is harder.)
- *Risks and open questions:* what might go wrong, what you would want to measure in production, what you would defer to a peer.
- *Rollout plan:* how you would ship this prompt — canary, eval gate, rollback plan — straight from mod-105.

**What makes it legible:**

- Hiring managers at segment-C companies (mainstream applied-AI teams) read design memos natively; this artefact lets them evaluate your work in the medium they already trust.
- The "alternatives considered" section is a tell — it is extremely hard to fake, because it requires you to know prompt-pattern alternatives well enough to articulate why each one is a worse fit.
- The rollout-plan section connects prompt-text judgement to the lifecycle work mod-105 teaches. A portfolio that stops at "here is a prompt" without naming how it would be rolled out reads as a prompt-pasteur portfolio.

## Interlocking: all five on the same feature

The portfolio compounds when all five artefacts are built on the *same underlying feature*:

- The prompt library includes the feature's prompt, labelled by its mod-102 pattern vocabulary.
- The eval dashboard scores that same prompt.
- The red-team writeup attacks that same prompt.
- The feature case study tells the end-to-end story — including the eval delta the dashboard shows.
- The design memo documents the authoring decisions and alternatives, grounded in the same evidence.

A hiring manager can click through and see one prompt, five artefacts, each reinforcing the other. This is a different quality of signal from five *different* prompts each with one artefact — much richer evidence of depth on one thing than breadth across many.

project-103 is deliberately scoped so that its deliverable set is *exactly this portfolio* for one feature. The portfolio that gets you hired is the one you have already built as a capstone, not a parallel effort.

## What to cut

A common portfolio failure mode is overcapacity — too many prompts, too many dashboards, no written justification, no interlocking story. Cut:

- **Prompt collections with no written patterns.** A list of prompts without patterns reads as a catalog; a pattern-indexed library reads as judgement.
- **Eval dashboards without goldens.** See above.
- **Red-team writeups against public frontier models.** Attacking someone else's deployed system does not demonstrate your prompt-authoring skill and may invite a worse reaction.
- **Case studies with no eval delta.** A case study that says "we shipped it" without a measurement is a blog post, not a case study.
- **Design memos for prompts you never ran.** The memo must be anchored in evidence; a speculative memo looks like homework.

## Hosting and discoverability

The portfolio does not help if no one can find it:

- A README on your GitHub profile that links to the five artefacts, in order.
- A short personal site (plain HTML / Astro / Hugo / any static site is fine — the content is the point) with the same five links, each with a 1-paragraph summary.
- The case study and the design memo linked on your LinkedIn / equivalent profile, either as attached documents or inline posts.

Do not gate the artefacts behind a login, a mailing list signup, or a paid Substack. Hiring managers triage portfolios quickly; anything that adds friction gets skipped.

## What the portfolio proves (and what it does not)

The signalling portfolio proves:

- You can author a prompt, revise it under eval pressure, red-team it, and document the decision — the four discipline moves of this role.
- You can work on a prompt with the lifecycle discipline of a shippable artefact — not an edit-in-place experimentation habit.
- You can communicate the above to an audience that was not in the room when you built it.

It does not prove:

- You have shipped at scale. (That has to come from your resume, references, or a live-product link.)
- You can navigate cross-functional politics in a specific org shape. (The interview loop in chapter 04 probes this.)
- You know the latest model behaviours. (Models change faster than your portfolio; this is signal from *process*, not from *models du jour*.)

A well-built portfolio *does* make every other signal much easier to evaluate, so it compounds the value of a good resume and a good reference. It does not replace them.

## Summary

- A signalling portfolio solves the legibility problem by making your prompt-authoring judgement visible without exposing proprietary artifacts.
- Five artefacts: a pattern-indexed prompt library, an eval dashboard, a red-team writeup, a feature case study with a before / after eval delta, a `why-this-prompt` design memo.
- The strongest portfolios interlock all five on the same underlying feature — project-103 is scoped to exactly this.
- Avoid padding: no un-patterned prompt collections, no un-golden eval dashboards, no attacks against third-party production systems, no undisplayed eval deltas, no speculative memos.
- Chapter 03 looks at where you might carry this portfolio next — the lateral paths out of this role.
