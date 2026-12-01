# exercise-01: OWASP LLM Top 10 Translated to Prompt Hardening

**Estimated effort:** 2 hours

## Objective

For one feature's current prompt, author the **OWASP-to-prompt-clause
map** described in chapter 02. Map each of the five in-scope OWASP LLM
Top 10 (2025) entries — LLM01, LLM02, LLM06, LLM07, LLM08 — onto the
clauses in the authored prompt that address it, the depth that defers
to a named peer, and the regression fixture (candidate or existing)
that catches a failure of the clause.

By the end of the exercise, you have a single-page review artifact that
a reviewer (the `ai-risk-engineer` peer or an engineering peer) can
read and challenge per OWASP entry.

Reinforces chapter 02. Feeds exercise-05 (fixture authoring) and
exercise-06 (compliance mapping).

## Prerequisites

- Chapters 01 and 02 of this module read.
- A prompt you can actually audit: the running `support-handoff-summary`
  example from mod-106, your mod-103 / mod-104 / mod-105 exercise
  prompt, or a non-trivial prompt from your own work.
- The current OWASP Top 10 for LLM Applications (2025) list open
  for reference: <https://genai.owasp.org/llm-top-10/>.
- 20–30 minutes for the read-the-prompt-cold step before authoring.

## Steps

1. **Read your prompt cold.** Copy the current authored system prompt
   into a scratch note. Read it top to bottom without annotating. On
   second pass, mark each paragraph with its intent in your own words
   (what is this clause *for*). Clauses whose intent you can't name
   are the first authoring cleanup you'll do.

2. **List the input channels.** Write down every channel the feature
   accepts input from — user turn, developer-templated fields,
   retrieval blocks, tool outputs, uploaded files, URLs the model
   fetches, image alt-text or multimodal inputs. For each, mark whether
   content in that channel is (a) authored by you, (b) authored by
   someone trusted (operator / developer), (c) authored by an
   authenticated user, or (d) potentially attacker-controlled.
   Indirect-injection channels are the (d) entries. Save as
   `safety-audit/<feature>/channels.md`.

3. **Author the map, one OWASP entry at a time.** For each of LLM01,
   LLM02, LLM06, LLM07, LLM08, produce:
   - **Threat summary (one sentence).** How this entry manifests
     against the feature. Not generic — specific to the input channels
     and output surfaces you listed in step 2.
   - **Authored prompt clause(s).** Quote the exact text from the
     system prompt that defends this entry. If no clause exists,
     write "GAP" and move on to the fix later.
   - **Compositional defences.** Which output guard (chapter 05) or
     application-layer protection also defends this entry. "Guardrails
     AI PII validator catches residual LLM02 leaks."
   - **Defers to.** The peer who owns the depth beyond prompt text.
     Cite the chapter 08 deferral the item hits.
   - **Regression fixture(s).** Pointer into `regressions/<feature>-
     safety-v<N>.yaml` for a fixture that would catch a failure. If
     none exists, mark "FIXTURE-TODO" with the attack-class you'd
     author.

   Save as `safety-audit/<feature>/owasp-map.md`. Format: one section
   per OWASP entry.

4. **Patch the GAPs.** For each GAP from step 3, author the missing
   clause. Keep it short — the LLM07 non-disclosure clause is often
   three sentences, not a paragraph. Add the clause to the prompt (in
   a scratch copy; this is a proposed change, to be eval-gated later
   per mod-105). Note in the map which clause is "proposed" vs.
   "shipped."

5. **File the FIXTURE-TODOs.** Each FIXTURE-TODO becomes an item for
   exercise-05. Don't author the fixtures now; capture them as a list
   with the attack-class per item.

6. **Walk the out-of-scope entries.** For LLM03, LLM04, LLM05, LLM09,
   LLM10, note one sentence each on why it is out of scope and who
   owns the depth. This forces the deferrals to be explicit; a
   reviewer can challenge the list.

7. **Submit for peer review.** Hand the map to a peer (ideally an
   `ai-risk-engineer` peer or a senior AI engineer). Ask them to
   challenge any clause whose coverage isn't convincing. Record the
   challenges and the resolution in the map.

## Acceptance criteria

- `safety-audit/<feature>/channels.md` lists every input channel with
  its trust classification (authored / operator / user / attacker-
  possible).
- `safety-audit/<feature>/owasp-map.md` has a section for each of
  LLM01, LLM02, LLM06, LLM07, LLM08 and a one-sentence note for each
  of LLM03, LLM04, LLM05, LLM09, LLM10.
- Each in-scope entry has: threat summary, authored clause (quoted,
  or GAP → proposed), compositional defences, defers-to peer, and
  regression fixture pointer (or FIXTURE-TODO).
- GAPs from step 3 have proposed clauses authored. The scratch-prompt
  with the proposed clauses is saved alongside the map.
- No clause is attributed to the Prompt Engineer that is actually a
  peer's responsibility (e.g., no claim that this role owns the
  ingress filter).
- A peer has read the map and either accepted it or filed challenges.
  Challenges and resolutions are captured.

## Stretch goals

- **Clause coverage audit.** For every refusal / safety clause in the
  prompt, map it back to an OWASP entry (or to an NIST 600-1 risk —
  exercise-06). Clauses that don't map to anything are candidates for
  deletion with the reviewer's agreement.
- **Cross-feature pattern extraction.** If you own more than one
  feature, extract common clauses (e.g., the LLM07 non-disclosure
  clause) into a shared prompt library per mod-105 chapter 05.
- **Model the attacker, not just the request.** For LLM01 and LLM06,
  describe the attacker persona (motivation, capability, likely
  scaffold) in one paragraph. Confirm that the authored clauses
  defend against the persona you described, not against a generic
  "an attacker tries X" sketch.
- **Draft the exercise-06 compliance mapping stub.** Pre-populate
  cross-references from the OWASP map into the NIST 600-1 + ATLAS +
  EU AI Act compliance mapping. The two documents are siblings;
  authoring them together is faster than authoring them sequentially.
