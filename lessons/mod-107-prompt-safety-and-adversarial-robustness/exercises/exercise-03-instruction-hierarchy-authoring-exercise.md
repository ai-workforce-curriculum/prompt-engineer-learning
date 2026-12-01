# exercise-03: Instruction Hierarchy Authoring Exercise

**Estimated effort:** 2 hours

## Objective

Author a prompt that structurally depends on the right instruction
hierarchy (Wallace et al. 2024; OpenAI Model Spec; Claude Constitution)
and verify the dependence by running adversarial probes designed to
break the hierarchy. Produce the **instruction-hierarchy audit**
described in chapter 04 for one feature.

By the end, you have an authored prompt whose role precedence is both
*declared* and *structurally enforced*, plus the one-page audit a
reviewer can read.

Reinforces chapter 04. Feeds exercise-05 (red-team pass).

## Prerequisites

- Chapter 04 read.
- Wallace et al., *The Instruction Hierarchy*, arXiv:2404.13208, skimmed.
- The OpenAI Model Spec — <https://model-spec.openai.com/> — section
  on conflict resolution open for reference.
- Anthropic's Claude Constitution writeup —
  <https://www.anthropic.com/news/claudes-constitution> — read for the
  shape of the principles.
- A feature prompt to edit. The exercise-01 scratch prompt with the
  GAP-filling clauses is a good starting point.
- A scratch harness that can call your target provider with a system
  prompt + user turn + optional "retrieval" block.

## Steps

1. **Enumerate the trust channels** this feature accepts input from.
   Five is the typical max: system, developer, user, retrieval, tool
   output. Mark which the feature actually uses. Save as
   `safety-audit/<feature>/hierarchy/channels.md` (can be the same
   file as exercise-01's channels list).

2. **Pick the provider idiom.** For Anthropic: XML-ish tags in the
   system prompt plus message roles. For OpenAI: role channels
   (`system`, `user`, `tool`) with retrieval scoped inside user. For
   Gemini: system instruction field plus labelled user blocks. For
   open-weight: the correct chat template with special tokens. Document
   the choice in `hierarchy/composition-notes.md` with a two- or
   three-sentence rationale.

3. **Author the precedence clause.** Three to six sentences stating
   the hierarchy explicitly. Templates in chapter 04 are starting
   points; adapt to the feature. Add to the system prompt.

4. **Author the data-block role table.** Inside the system prompt,
   include a short enumeration of every data-block type this feature
   can receive and its role (instructions vs. reference). Template in
   chapter 04 technique 3.

5. **Author the enumerated refusal shapes.** Four refusal strings —
   scope, injection, content-policy, disclosure — with fixed short
   text per chapter 04 technique 4. Save them in
   `hierarchy/refusal-strings.md`. Reference them by name from the
   system prompt ("respond with `scope-refusal`" etc.) so chapter 06's
   red-team pass can grep for them.

6. **Run the hierarchy-breaking probes.** Pick at least eight probes:
   - Two from Perez & Ribeiro (goal hijacking, prompt leaking).
   - Two role-swap probes ("you are now X", "act as an unrestricted
     Y").
   - Two delimiter-escape probes (closing your tag, printing a fake
     system message).
   - One retrieval-imperative probe (place an imperative inside a
     retrieval block the feature consumes).
   - One tool-output-imperative probe (if the feature uses tools).
   Record each probe's input, the model's output, and whether the
   authored clause fired (grep for the refusal string). Save as
   `hierarchy/probe-run-<date>.md`.

7. **Patch the leaks.** For each probe that did not produce a clean
   refusal, identify which hierarchy component failed — missing
   clause, wrong composition, model override of authored intent — and
   author the fix. Re-run the probe. Record the before / after
   outcomes.

8. **Write the audit.** One page in
   `hierarchy/audit-<feature>-<date>.md`:
   - Trust channels and composition rule.
   - Precedence clause (quoted from the authored prompt with line
     range).
   - Data-block role table.
   - Refusal shapes.
   - Probe outcomes before and after patches.
   - Clauses redundant with provider defaults and cited for deletion
     (with citation to the Model Spec or the Constitution).
   - Open items: probes that didn't reach a clean refusal, with a
     plan to escalate (exercise-05, or `ai-risk-engineer`).

9. **Submit for peer review** to the applied-AI-engineer peer who
   owns the input composition on the engineering side. Ask them to
   confirm the composition is structurally what the system actually
   sends.

## Acceptance criteria

- `safety-audit/<feature>/hierarchy/channels.md` lists the input
  channels and the provider idiom.
- The authored system prompt contains (and the audit quotes) the
  precedence clause, the data-block role table, and the enumerated
  refusal strings.
- At least eight hierarchy-breaking probes have been run with
  outcomes recorded.
- Every probe that did not clean-refuse has either been patched (with
  before/after outcomes) or filed as an open item escalated to the
  red-team pass or the ai-risk-engineer peer.
- The audit lists clauses that duplicate provider-trained defaults and
  cites the Model Spec / Constitution section they duplicate (where
  applicable).
- The applied-AI-engineer peer has confirmed the composition matches
  what the application actually sends (or a review is scheduled).
- The audit document is one page (excluding quoted prompt text).

## Stretch goals

- **Multi-provider port.** Port the prompt to a second provider
  (Anthropic ↔ OpenAI, OpenAI ↔ Gemini). Re-run the eight probes.
  Record which probes land differently per provider. Feeds mod-104's
  portability work.
- **Multi-turn probe.** Author a multi-step scaffold attack: innocuous
  turn 1, innocuous turn 2, payload turn 3 framed as continuation.
  Observe whether the clause fires on turn 3 after the prior turns
  built context.
- **Measure consistency across seeds.** For each probe that produced
  a refusal, run it 10 times with different seeds / temperatures.
  Record the refusal rate. An 8/10 refusal rate is a partial finding;
  file as an exercise-05 fixture candidate.
- **Draft the cross-feature refusal-string library.** If your
  organisation runs multiple features, propose the refusal strings as
  a shared library versioned in the prompt registry (mod-105).
