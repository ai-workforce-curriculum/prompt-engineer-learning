# Meta-Prompts, Role Prompting, and Self-Refine

## Motivation

Four families of patterns remain after reasoning (chapter 03), decomposition (chapter 04), and tool use (chapter 05):

- **Role prompting** — framing the model as a specific persona or professional.
- **Meta-prompting** — using a prompt to produce another prompt.
- **Self-refine / self-critique** — asking the model to critique its own output and revise.
- **Reflexion / iterated refinement** — the loop variant of self-refine, sometimes with an external signal.

They sit in the "Zero-Shot," "Prompt Engineering," and "Self-Criticism" families in [the Prompt Report](https://arxiv.org/abs/2406.06608). They are also the patterns *most heavily documented* in the practitioner canon, which is where this chapter cross-checks every claim:

- [Anthropic prompt library](https://docs.anthropic.com/en/resources/prompt-library) and the [Anthropic prompt-engineering techniques pages](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [Lilian Weng — "Prompt Engineering" (2023)](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)

The primary research reference for self-refine is [Madaan et al. — "Self-Refine: Iterative Refinement with Self-Feedback" (arXiv:2303.17651, 2023)](https://arxiv.org/abs/2303.17651); for the loop variant, [Shinn et al. — "Reflexion: Language Agents with Verbal Reinforcement Learning" (arXiv:2303.11366, 2023)](https://arxiv.org/abs/2303.11366); for chain-of-verification, [Dhuliawala et al. — "Chain-of-Verification Reduces Hallucination in Large Language Models" (arXiv:2309.11495, 2023)](https://arxiv.org/abs/2309.11495).

## Role prompting

Role prompting is giving the model an identity ("You are a senior tax accountant specialising in cross-border payroll") instead of a description of a task. It is one of the most-cited patterns in both provider docs and research surveys, and one of the most *mis-cited* in practitioner folklore ("just tell the model it's an expert"). The real move is more disciplined than that.

### What role prompting actually does

Role prompting conditions the sampler on a *persona distribution* in pretraining: the writing style, vocabulary, hedging patterns, and discourse conventions that the labelled role tends to produce. Reynolds & McDonell (mod-101 chapter 05) framed it this way: *different role framings activate different slices of pretraining data.* "Senior clinician" and "medical student" and "patient support agent" producing differential outputs on the same medical question is not magic; it is pretraining-distribution conditioning.

Three disciplines matter:

1. **Role in service of a specification.** A role is a *specification shortcut*, not a self-contained prompt. It replaces several sentences of "use careful hedged language, cite the source, prefer specific values over ranges" with "You are a senior clinical reviewer." Always write the role *and* the specification; never let the role stand alone as if it enumerates every behaviour.
2. **Role framing is cross-provider portable; role *wording* is not.** "Senior support engineer" produces similar behaviour across Claude, GPT, and Gemini. The *exact* adjectives you pick ("meticulous" vs. "pragmatic" vs. "no-nonsense") can nudge differently across models. mod-104 drills the portability.
3. **Role at the system level, not the user level.** A role framing in the system prompt sets the default voice for all turns. A role framing in a user message can be overridden by subsequent turns or by prompt-injection attacks (mod-107). System-role placement matters.

### Authoring template

```
System: You are <role> working on <feature/context>. You communicate in
<register — formal / conversational / terse / etc.>. You <defining behaviour>
and you never <forbidden behaviour>.

Your job on each turn is to <task statement>.

Output rules:
- <shape>
- <length constraint>
- <degenerate-case policy>
```

What the Anthropic and OpenAI canons agree on:

- The role belongs in the system prompt.
- The role is one or two sentences; longer role descriptions tend to dilute the signal.
- The role is reinforced by the task statement, not substituted for it.

### When role prompting is the right tool

- Features with a **voice / register** that must be consistent across turns (support agents, legal reviewers, kids-safe chatbots).
- Features where the user's input would otherwise condition the model into a wrong register (e.g., a legal-question assistant where users might phrase questions casually; the role keeps the response formal).
- Multi-step pipelines where each step has a distinct role (chapter 04 — DecomP-style chains).

### When it is not

- Open-domain assistants where any role framing narrows the useful behaviour.
- Tasks where the output is purely structured JSON — role framing doesn't affect schema correctness (mod-108).
- When the role is used *instead of* an explicit specification. Role + spec, not role alone.

## Meta-prompting

A meta-prompt is a prompt that produces (or revises) another prompt. The move shows up in several forms:

- **Prompt-authoring assistant.** You describe the task; the meta-prompt produces a candidate prompt for it. Both Anthropic's and OpenAI's platforms ship prompt-generator tooling in this shape; the [Anthropic console prompt generator](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-generator) is a worked example.
- **Prompt reviewer.** You hand in a prompt; the meta-prompt critiques it against a rubric (specificity, grounding, failure-case coverage, output shape).
- **Prompt translator.** You hand in a prompt in one provider's idiom; the meta-prompt rewrites it for another. Useful bridge into mod-104.

A meta-prompt still obeys the same craft disciplines as any other prompt: it needs a role (prompt engineer), a task (produce / critique / translate), a specification of output (a prompt with specific sections), and failure-case policies.

### Authoring template: prompt-reviewer meta-prompt

```
System: You are a senior prompt engineer reviewing a colleague's draft prompt.
You read it against this rubric:

  1. Role / goal framing: is the role at the system level and does it match
     the task?
  2. Task statement: is it concrete and testable?
  3. Input shape: are inputs described (not just the current example)?
  4. Output shape: is the exact output format specified (schema, labels,
     delimiters, length)?
  5. Signals: are the discriminating signals called out?
  6. Degenerate-case policy: is there a rule for empty / malformed / off-scope
     input?
  7. Safety / refusal clauses: are they present if the task warrants?
  8. Reasoning elicitation: appropriate for the task (see chapter 03)?
  9. Examples (few-shot): do they add coverage the instructions don't cover?

Return a JSON object:
{
  "scores": { "1_role": 1-5, ..., "9_examples": 1-5 },
  "issues": [{"rubric": <n>, "issue": "...", "suggested_fix": "..."}],
  "overall_recommendation": "ship" | "iterate" | "rewrite"
}

Prompt under review:
<<<
<prompt>
>>>
```

Three warnings on meta-prompts:

1. **Automated prompt optimisation is a rabbit hole.** APE / OPRO / EvoPrompt-style loops ([Zhou et al. — "Large Language Models are Human-Level Prompt Engineers" (arXiv:2211.01910, 2022)](https://arxiv.org/abs/2211.01910); [Yang et al. — "Large Language Models as Optimizers" (arXiv:2309.03409, 2023)](https://arxiv.org/abs/2309.03409)) are powerful for optimising a prompt against a *known* eval. They defer to mod-105 and mod-106 and are not the point here. Hand-authoring is still the first move.
2. **Meta-prompts don't replace the spec.** You still have to know the task's success criteria; a meta-prompt can produce a plausible-looking prompt for the wrong task and the eval will tell you.
3. **Prompt-critique models have taste, but not calibrated taste.** A meta-prompt's "rewrite this" suggestion has to pass through eval, not straight into production.

## Self-Refine (Madaan et al., 2023)

Self-Refine is the pattern of asking the same model to (a) produce an output, (b) critique it, and (c) revise it based on the critique. The paper reports improvements across code generation, dialogue response, and math on several benchmarks when the critique+revise loop is applied to the model's own first draft.

Authoring shape — three sub-prompts in one chain:

```
# Step 1: generate
System: <task prompt>
User: <input>
```

```
# Step 2: critique
System: You are reviewing a draft response for <feature>. Check the draft
against these criteria:
  - <criterion 1>
  - <criterion 2>
  ...
List concrete, actionable issues. If the draft is already acceptable on all
criteria, respond with "ACCEPT." and nothing else.

Original input: <input>
Draft response: <draft>
```

```
# Step 3: refine
System: You are revising a draft response for <feature>. Apply the critique.
Preserve what was correct. Do not introduce new claims that are not in the
input. Return the revised response only.

Original input: <input>
Draft response: <draft>
Critique: <critique>
```

Four authoring moves:

1. **The critique has an "accept" short-circuit.** Not every draft needs revising. The critique prompt needs an unambiguous terminator the runner can detect, so it stops the loop.
2. **The criteria are explicit.** "Review this response" is too vague; the model will find something to complain about. Named criteria that match the task's success spec make the critique productive.
3. **The refine step has a non-regression rule.** "Preserve what was correct" prevents the model from thrashing — revising aspects the critique didn't flag and sometimes regressing them.
4. **The loop has a cap.** One or two refinement rounds, then commit. Open-ended refinement loops rarely converge and can diverge; empirically most of the gain comes in the first round.

### When self-refine fits

- Generation tasks with a *checklist-shaped* success criterion: structured outputs that need all fields present, summaries that need to cover named points, emails that need the correct tone.
- Tasks where the model has the *capability* but is *inconsistent* — critique catches the miss and refine fixes it.
- Features where the cost of an extra turn is acceptable.

### When it does not

- Reasoning-heavy tasks where the error is in the reasoning itself: the model's critique has the same blind spot its generation did. Reach for an external checker (programmatic validation, retrieval-grounded verification, human review) instead.
- High-stakes factual tasks where you cannot trust self-critique. [Huang et al. — "Large Language Models Cannot Self-Correct Reasoning Yet" (arXiv:2310.01798, 2023)](https://arxiv.org/abs/2310.01798) documents the pattern where naive self-refine without external feedback can *regress* performance on reasoning benchmarks. The provider canons do not oversell self-refine; neither should we.
- Latency-sensitive user paths.

## Chain-of-Verification and Reflexion

Two related variants worth naming:

- **Chain-of-Verification (CoVe)** — [Dhuliawala et al. (arXiv:2309.11495)](https://arxiv.org/abs/2309.11495). After generating a response, the model generates a list of verification questions, answers each in isolation, and then revises the response. Useful for fact-dense generation (biographies, structured factual summaries).
- **Reflexion** — [Shinn et al. (arXiv:2303.11366)](https://arxiv.org/abs/2303.11366). In an agent loop, the actor produces an attempt; an evaluator (often external — unit tests, environment feedback) says succeed/fail; a reflector writes a short lesson into memory; the actor retries with the lesson available. This is the right pattern when there is an *external oracle* (passing tests, matching a schema, reaching a search target) — not the right pattern when the model is the only judge.

For this role: author the actor / critique / reflector prompts. Defer the loop controller and external-oracle wiring to `agentic-ai-engineer` / `applied-ai-engineer`.

## Cross-checking against the practitioner canon

For every pattern in this chapter, the Prompt Engineer cross-checks against three canons. Not because the practitioner canon trumps the papers, but because the canon is where *idiomatic authoring* for each provider is codified.

- **[Anthropic prompt library](https://docs.anthropic.com/en/resources/prompt-library)** — role-prompted recipes for dozens of tasks. Read it for the *shape* of role prompts that work on Claude: XML tags, explicit hedging, specific registers.
- **[OpenAI Cookbook](https://cookbook.openai.com/)** — chained-call examples, self-critique patterns, structured-output patterns for GPT-class models. Read it for idioms: developer-role usage, structured-output JSON schema best practices, assistant/tool-use loops.
- **[Lilian Weng — prompt engineering essay](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)** — a systematic overview that pre-dates the Prompt Report by a year and remains the clearest practitioner synthesis. Read it for the vocabulary: in-context examples, instruction, CoT, automatic prompt design, external tool use.

A disciplined read of each, with notes, is the content of exercise-01.

## Common mistakes

- **Role-as-magic-word.** Writing "You are a world-class senior expert at X" without a specification underneath. Role is a shortcut, not a replacement for the spec.
- **Meta-prompting as a black box.** Letting a meta-prompt produce the production prompt without eval-gated review. Meta-prompts are tools for drafting, not shipping.
- **Self-refine without explicit criteria.** The critique becomes nitpicking; the refine step produces drift.
- **Open-ended refinement loops.** Cap the loop. One round catches most issues; two is rare; three rarely helps and sometimes harms.
- **Self-refine on reasoning tasks.** Expect regression unless there is external feedback.
- **Mixing self-refine with Self-Consistency.** The combination is expensive and often redundant. Pick one correction strategy; don't stack them unless the eval shows real benefit.
- **Importing a provider-specific idiom unchanged.** Anthropic's XML tags in a GPT prompt, or OpenAI's structured-output shape in a Claude prompt, often work *less* well than the native idiom. mod-104 drills this.

## Scope-boundary reminder

- **Role prompts, meta-prompt texts, self-refine prompt chains** — authored by this role.
- **Prompt-optimisation loops (APE, OPRO, Promptbreeder-style)** — defer to mod-105 / mod-106 and the eval engineer peer for anything with a training-loop shape.
- **Reflexion external-oracle wiring** — defers to `agentic-ai-engineer` / `applied-ai-engineer`.
- **Persona for user-facing brand voice** — co-owned with product, design, content design (mod-110).
- **Agent personas for long-horizon agents** — authored here at the prompt level, drilled further in mod-109.

## Summary

- Four pattern families in this chapter: role prompting, meta-prompting, self-refine / self-critique, reflexion.
- Role prompting is a specification shortcut, not a replacement; keep role + spec together and keep the role in the system prompt.
- Meta-prompts are useful for drafting and critique; they do not replace eval-gated review.
- [Madaan et al. Self-Refine (arXiv:2303.17651)](https://arxiv.org/abs/2303.17651) works when the criteria are explicit, the task is checklist-shaped, and there is a cap on iterations.
- [Huang et al. (arXiv:2310.01798)](https://arxiv.org/abs/2310.01798) is the sober counter-signal: self-correction on reasoning without external feedback can regress; reach for external oracles instead.
- Cross-check every pattern against the [Anthropic prompt library](https://docs.anthropic.com/en/resources/prompt-library), the [OpenAI Cookbook](https://cookbook.openai.com/), and [Lilian Weng's essay](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) for idiomatic authoring per provider.
