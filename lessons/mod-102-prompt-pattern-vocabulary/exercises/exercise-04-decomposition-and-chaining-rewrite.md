# exercise-04: Decomposition and Chaining Rewrite

**Estimated effort:** 2.5 hours

## Objective

Take an overloaded monolithic prompt — one trying to do three or more things in a single turn — and rewrite it as a decomposed chain. Produce both artifacts (before and after), write the inter-step JSON interface, and defend the latency / observability / reuse tradeoffs against keeping the monolith.

This exercise is less about running the chain and more about *authoring* each slice of a chain correctly. It is the capstone for chapter 04 and the warm-up for the agent-prompt work in mod-109.

Reinforces chapter 04 ("Decomposition Prompts and Prompt Chaining"). Fed forward into project-101 (chain-level prompt artifacts), mod-108 (inter-step schemas), and mod-111 (per-step traces).

## Prerequisites

- Finished chapters 01–04 of this module.
- A monolithic prompt to start from. Options in order of preference:
  1. A prompt you already own that is overdue for decomposition (ideal — a real example you can ship against).
  2. One you can reconstruct from a public write-up: a RAG-augmented QA prompt, a contract-review prompt, a resume-screening prompt, a product-triage prompt. Pick one that has at least three distinct sub-duties bundled in.
  3. Construct one yourself for a plausible feature if (1) and (2) are not available.

## Steps

1. **Capture the monolith.** In `prompts/04-monolith.md`, record the starting prompt verbatim. In `notes/04-chaining-rewrite.md`, open with a two-paragraph diagnosis:
   - What is the feature, what are the inputs, what is the output?
   - What are the *three or more distinct duties* this one prompt is performing today? (E.g., "extract, classify, score risk, write redlines, format output.")

2. **Observe the failure modes.** Run the monolith on 10–20 realistic inputs. Record qualitatively: which duties does it drop, confuse, or produce drift on? Which duty is most reliable? Which is the bottleneck? You do not need numeric accuracy here — just a clear inventory of *where* the prompt fails and *why*.

3. **Pick a chain shape.** Using the four shapes from chapter 04 (pipeline / fan-out+merge / generate+validate / router+specialists), decide which shape fits this feature. Document the choice and the alternative you rejected.

4. **Author the inter-step schema.** Before writing any sub-prompt, write the JSON shape each step produces in `prompts/04-chain-interfaces.md`. Each step gets a block:
   ```
   Step N: <name>
   Input shape: <JSON schema snippet>
   Output shape: <JSON schema snippet>
   Error / degenerate case: <what to emit when upstream is bad>
   ```
   The schema between steps is a contract. Author it first; it will force clarity on where the monolith was ambiguous.

5. **Author the sub-prompts.** Save each as `prompts/04-chain-step-N-<name>.md`. For each:
   - Follow the authoring order from mod-101 chapter 06 / mod-102 chapter 01 (role / task / format / signals / degenerate-case policy).
   - Where the step is a Least-to-Most sub-problem, carry forward prior-step outputs explicitly.
   - Where the step is a Decomposed Prompting sub-op, make it reusable (classify / extract / compare / summarise shape).
   - Where the step is a validator, make it short and schema-first.

6. **Draft the orchestration contract.** In `notes/04-chaining-rewrite.md`, include a sub-section titled "Orchestration contract for `applied-ai-engineer`" with:
   - The call sequence (which step runs after which).
   - The retry / fallback policy for each step.
   - The abort conditions (when does the chain halt and return a degraded response?).
   - The per-step model recommendation (small / big model) and a one-sentence reason.

   This is the handoff artifact. You do not implement the orchestration; you author what the engineer needs to know.

7. **Compare observability.** Write a short section on the trace shape the chain produces (one span per step) and what you can now debug that you could not with the monolith. Preview for mod-111.

8. **Write the tradeoff defense.** 4–5 paragraphs covering:
   - Latency delta (expect: sequential chain adds N × per-step latency; parallel merges hide some; monolith latency is often lower).
   - Cost delta (more calls, often smaller models per call, usually net-lower-or-flat with per-step right-sizing).
   - Observability gain (concretely: which incident scenario becomes debuggable).
   - Reuse argument (which sub-prompts are reusable across features; cite at least one other feature in your product or domain).
   - A scenario in which you would *not* decompose — latency-sensitive user path, one-off feature, no observability requirement.

9. **Pitch it.** Explain the before and after in under 5 minutes to a rubber duck, colleague, or recording. If the chain cannot be pitched cleanly, the decomposition is not clean yet.

## Acceptance criteria

- `prompts/04-monolith.md` contains the starting prompt verbatim.
- `prompts/04-chain-interfaces.md` defines the input/output shape and error case for each step.
- `prompts/04-chain-step-N-*.md` exists for each step in the chain.
- `notes/04-chaining-rewrite.md` contains:
  - Diagnosis of the monolith (duties and failure modes).
  - Chosen chain shape with a rejected alternative.
  - Orchestration contract for `applied-ai-engineer`.
  - Observability comparison.
  - Multi-paragraph tradeoff defense.
- Each sub-prompt is independently readable and does not reference prior steps except through the declared schema.
- The pitch runs under 5 minutes.

## Stretch goals

- **Run both versions** on the 10–20 input set from step 2. Measure which steps in the chain fail (vs. the monolith), and add per-step numbers to the defense.
- **Add a validate-then-refine loop** (chapter 06 preview). Insert a generate+validate stage somewhere in the chain and record whether end-to-end quality improves. Note the loop-cap policy.
- **Share the chain with a peer in an adjacent role.** Walk it through with an applied-AI engineer (or a context engineer if the chain depends on retrieval) and capture their feedback on the schema and orchestration contract. Did the schema survive first contact? Which inter-step error cases did they add? Log these for mod-110.
- **Compare against a self-ask-flavoured rewrite** if the monolith is QA-shaped. Self-ask (chapter 05 / Press et al.) is a specialisation of decomposition for multi-hop QA. Note which rewrite you'd prefer and why.
