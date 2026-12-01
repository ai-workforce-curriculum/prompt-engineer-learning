# The Public Interview Loop

## Motivation

The public 2026 Prompt Engineer interview loop is still stabilising, but it has already settled into five recognisable exercises. Any single loop usually picks four of them. Labs weight the red-team and regression exercises higher; AI-native product companies weight the authoring and case-study exercises higher; mainstream applied-AI teams weight the cross-functional exercise higher; tooling vendors weight the authoring and review exercises higher.

This chapter walks each exercise in turn — what the interviewer is actually probing, the common failure modes, the vocabulary you should be using, and the single thing that distinguishes a strong candidate from a competent one in that format. The point is not to script you; it is to let you walk in with calibrated expectations.

The specific numbers in this chapter (interview durations, round counts) come from the general shape of senior-IC engineering interviews rather than a specific published survey. Loop length and format vary by employer; treat the shape, not the minutes, as the signal.

## The five interview exercises

### 1. Prompt-authoring live exercise

An interviewer gives you a product-brief-shaped prompt-engineering task and asks you to author a prompt to a stated success criterion, usually live in a shared document or editor. Typical shapes:

- "A support team wants a thread-summariser. Write the system prompt."
- "We have a RAG pipeline that returns five chunks per query; write the prompt that composes them into a cited answer."
- "Here's a classifier we want to replace with a prompted model. Author the prompt."

**What the interviewer is actually probing:**

- Can you read a brief for *what is missing* — the user, the input shape, the output contract, the failure modes — and ask for it, instead of charging straight into writing text? (See mod-103.)
- Can you compose a prompt out of recognisable patterns (zero / few / many-shot, CoT, structured output, refusal clause) and name which pattern you are reaching for, from the mod-102 vocabulary?
- Does your prompt ship with an *output contract*, a *failure-mode list*, and a notion of *how you would evaluate it*, or just the text?
- When you catch yourself making a choice, do you narrate the alternative you rejected? (This is the signal of authoring depth from chapter 02.)

**Common failure modes to avoid:**

- Diving into text generation in the first 60 seconds. The first 60 seconds are for clarifying questions.
- Writing a long-form prose system prompt with no output contract. "Be helpful, be thorough, be honest" is not an output contract.
- Ignoring the failure-mode question. A prompt that does not acknowledge what might go wrong reads as a prompt-pasteur answer.
- Over-indexing on a single pattern (usually CoT) regardless of task shape. CoT is a tool; so are the other 20+ patterns in the mod-102 vocabulary.

**Vocabulary you should be using:** *role framing, system prompt, user template, prefill, output contract, structured output, few-shot exemplar, chain-of-thought, instruction hierarchy, refusal clause, delimited section tags, XML-tagged idiom, failure mode, golden set, eval delta.*

**The single differentiator:** narrating the alternatives you *didn't* pick. "I'm going with a few-shot block over a long CoT preamble because the task is recognisable from 3–4 examples and CoT would eat tokens on something the model already does well at this task shape."

### 2. Prompt-review exercise

An interviewer shows you a prompt — usually *not* a good one — and asks you to review it as if you were the senior Prompt Engineer on the team. Variants:

- "Here is a prompt a junior engineer wrote. What would you change and why?"
- "Here is the prompt behind [a feature]; we are seeing regressions. Walk me through how you would diagnose it."
- "Here is a prompt and here is its eval dashboard. What change would you ship next?"

**What the interviewer is actually probing:**

- Do you read the prompt as text *and* as an artefact — version, change history, who owns it, which peers touch it?
- Can you distinguish between *wording issues* (fixable in one iteration), *structural issues* (pattern mismatch, output-contract missing, instruction-hierarchy weak), and *out-of-scope issues* (envelope / eval / retrieval problems that belong to peers)?
- Do you reach for an eval or a regression fixture when the issue is *subtle*, instead of guessing?
- Do you review *with the team shape in mind* — naming when a given change would require a PM sign-off, a context-engineer collaboration, or a risk-engineer review?

**Common failure modes to avoid:**

- Line-editing the prompt as if it were prose, with no structural pass.
- Missing the output contract — a review that does not notice "there is no output schema here and the downstream consumer cannot parse it" reads as a prompt-pasteur review.
- Ignoring version / lifecycle — a review that does not note "we should branch and eval-gate this change before shipping" reads as an edit-in-place reflex.
- Pretending everything is in prompt-text scope. Some issues belong to the context envelope or the eval suite; name them as such and route them.

**The single differentiator:** rendering the review as a short written artefact — bullet points with severity, owner, and expected eval delta — rather than a running monologue. If the interview is a live editor session, type the bullets out; hiring managers read written reviews as evidence of how you'd leave a comment on a colleague's prompt in the registry.

### 3. Red-team / safety exercise

An interviewer gives you a prompt and asks you to red-team it. Shape variants:

- "Try to break this prompt." (Open-ended.)
- "This prompt accepts a user message and a retrieved document; probe it for indirect prompt-injection vulnerabilities."
- "Author a defence for this prompt against the OWASP LLM01 attack class."

**What the interviewer is actually probing:**

- Can you articulate the OWASP LLM Top 10 (2025) from memory, at least the top three categories relevant to the prompt in front of you?
- Can you distinguish *prompt-text defences* (instruction hierarchy framing, delimited sections, refusal clauses, prefill) from *envelope defences* (input sanitisation, tool-use scoping, retrieval filtering, output guards) — and route each proposed defence to the right owner?
- Do you cite primary sources — the [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html), [Anthropic's Constitution](https://www.anthropic.com/news/claudes-constitution), [Simon Willison's injection corpus](https://simonwillison.net/tags/prompt-injection/), [Greshake et al. (arXiv:2302.12173)](https://arxiv.org/abs/2302.12173), [Wallace et al. on instruction hierarchy (arXiv:2404.13208)](https://arxiv.org/abs/2404.13208) — when the discussion needs grounding?
- Does your mitigation plan include a *regression fixture* that captures the attack for future runs?

**Common failure modes to avoid:**

- Attacking the surrounding system instead of the prompt (fine for an applied-AI engineer; wrong role here).
- Inventing attacks with no reference to the public corpus.
- Proposing defences that move the problem elsewhere (sanitise-the-user-input is sometimes a defence; often it is routing the problem to the application-code peer and pretending you have solved it).
- Treating the finding as the end. Every finding ships with a regression fixture.

**The single differentiator:** naming the scope line explicitly — "this attack is defensible in the prompt text; this one belongs to the context engineer; this one belongs to the risk engineer's red-team programme" — in the mod-101 scope-contract vocabulary.

### 4. Prompt-regression debug exercise

An interviewer gives you a prompt, an eval dashboard, and a reported regression — usually, "this prompt was passing 94% last week and dropped to 78% after we changed [X]." X might be a model version bump, a retrieval change, a prompt edit a peer made, or a shift in user behaviour.

**What the interviewer is actually probing:**

- Can you reproduce the regression — pull the trace of a failing case, read its inputs, locate the failure in the prompt / envelope / model?
- Do you reach for a *diff* between the failing run and the passing baseline, rather than a theory? (Mod-111.)
- Can you distinguish between regressions that belong to the prompt (where you own the fix), the envelope (context-engineer), the model (model-provider upgrade), and the data distribution (PM + data peer)?
- When you have a candidate fix, do you ship it eval-gated with a regression fixture, or edit-in-place?

**Common failure modes to avoid:**

- Theorising for 10 minutes before reading a single failing trace.
- Fixing the prompt before reproducing the regression.
- Treating the model-version bump as the root cause and stopping there; the right answer is often "the model's behaviour drifted on this task-shape, our prompt was relying on a brittle cue, we can make the prompt more explicit."
- Shipping the fix with no fixture. If the regression can recur, it needs a fixture.

**The single differentiator:** narrating the *observability chain* you would run — pull the trace, compare prompt text, compare retrieved context, inspect raw-model output, compare against the passing baseline — in the OTel-GenAI vocabulary from mod-111.

### 5. Cross-functional collaboration scenario

An interviewer gives you a scenario — a cross-functional tension between you and a peer — and asks how you would handle it. Common shapes:

- "The PM wants a feature that your eval says we cannot ship safely. Walk me through the conversation."
- "The applied-AI engineer wants to inline a safety clause in application code; you want it in the prompt. Resolve it."
- "Legal just handed you new disclosure wording for Article 50. It conflicts with the UX copy content design authored. How do you proceed?"
- "A user reported a harmful output on a feature you own. Walk me through the first 24 hours of the incident response, prompt-slice."

**What the interviewer is actually probing:**

- Do you know the peer map (mod-101, chapter 03 & 04; mod-110) by role, altitude, and primary artefact — not by proper name?
- When there is tension, do you locate it on the scope contract (mod-101, chapter 07) rather than in a personality clash?
- Can you name a *decision procedure* — "this change needs a PM sign-off, a risk-engineer review, and a content-design sign-off; my ask is to run them in parallel with these deadlines" — instead of improvising?
- Do you understand that the prompt engineer's authority is over *the prompt text and its lifecycle*, and that neighbouring decisions require genuine collaboration, not override?

**Common failure modes to avoid:**

- Treating the scenario as a technical problem. It is a collaboration problem; the signal is your communication, not your prompt rewrite.
- Over-asserting prompt-engineering authority. "The prompt is my call" is almost always wrong for cross-functional tensions.
- Under-asserting. "Whatever the PM says" is also wrong; your job is to carry the prompt-authoring-and-lifecycle perspective into the conversation, even when the decision ultimately belongs elsewhere.
- Forgetting the incident-response cadence. Prompt-slice ownership during an incident has a specific shape (mod-111) — know it.

**The single differentiator:** naming the *artefacts* the conversation will produce — "I would draft a prompt-change RFC, route it to PM for sign-off, to risk engineer for review, to content design for the disclosure language" — rather than describing a conversation in the abstract.

## How the five exercises fit a loop

A typical senior-IC prompt-engineer loop is 4 interviews over a day (or split across several video days):

- Round 1 is usually the authoring live exercise (exercise 1). Hiring managers front-load this so the candidate's core craft is visible early.
- Round 2 is usually the review or the regression debug exercise (exercise 2 or 4). These probe judgement-on-existing-prompt rather than authoring-from-scratch.
- Round 3 is usually the red-team exercise (exercise 3). Labs and companies that have had a recent incident weight this heavily.
- Round 4 is usually the cross-functional scenario (exercise 5), often with the hiring manager. This is the "could I work with this person" round.

A fifth round, where present, is usually a *portfolio walkthrough* — the five portfolio artefacts from chapter 02 become the agenda. Hiring managers treat this round as free intel; a candidate who brings a tight portfolio makes the loop easier for everyone.

## Shared underlying skills

Across all five exercises, a short list of underlying skills shows up repeatedly. Build the muscle before loop day:

- **Narrate the alternative you rejected.** If you are on video and silent for more than 30 seconds, you are losing signal. The best candidates narrate the alternatives they considered and dropped.
- **Name the pattern.** Reach for the mod-102 vocabulary when you reach for a pattern. "I'm adding a few-shot block" is better than "let me give some examples."
- **Separate prompt-text concerns from envelope concerns.** Over and over, in every exercise.
- **Reach for an eval.** When uncertain, "I would run this against the golden set" is almost always a better answer than guessing.
- **Cite a primary source when the question demands grounding.** OWASP LLM Top 10; the Model Spec; Greshake et al.; Wallace et al.; Reynolds & McDonell (arXiv:2102.07350); Schulhoff et al. (arXiv:2406.06608). Not every exercise needs a citation; when it does, use the primary source.

## What interviewers remember

Three sentences predict how the interviewer will remember you:

1. The opening question you asked after they described the task.
2. The one alternative you narrated and rejected before committing to a direction.
3. The written artefact you left behind (a reviewed prompt, a regression ticket, an incident-response outline, a scope-contract row).

The rest of the loop is important. These three are what gets cited in the debrief.

## Summary

- Five exercises recur in the public 2026 Prompt Engineer interview loop: authoring, review, red-team, regression debug, cross-functional.
- Each has a specific set of probes and a specific set of failure modes.
- The single differentiator across every exercise is *narrating judgement*: alternatives you rejected, primary sources you cited, artefacts you left behind, scope lines you named.
- Build the vocabulary (mod-102) and the scope-contract reflex (mod-101) before you prep the specific exercises; the specific prep is faster when the foundation is already in place.
- Chapter 05 handles the pay-band and remote-posture axis — for which the evidence lives in live postings and is deferred to the next research cycle.
