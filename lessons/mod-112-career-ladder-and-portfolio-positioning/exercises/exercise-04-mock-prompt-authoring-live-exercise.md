# exercise-04: Mock Prompt Authoring Live Exercise

**Estimated effort:** 2 hours

## Objective

Run a self-timed mock of the *prompt-authoring live exercise* from chapter 04 — the interview round nearly every Prompt Engineer loop opens with. The goal is not to ace a hypothetical interview; it is to notice where *your own loop pattern* is strong, where it is slow, and which pieces of the mod-102 vocabulary reach you under time pressure vs. which ones you have to go look up.

Reinforces chapter 04, section 1 (prompt-authoring live exercise). Pulls from mod-102 (pattern vocabulary) and mod-103 (prompt spec from a brief). Produces a timed recording / transcript and a reflection.

## Prerequisites

- Finished chapter 04 of this module.
- Fluency with mod-102's pattern vocabulary and mod-103's prompt-spec shape. Re-skim both before starting if it has been a few weeks.
- A quiet 60 minutes.
- Any means of recording audio or capturing screen (phone voice memo is enough).
- One provider SDK installed and working (Anthropic / OpenAI / Google Gemini — pick whichever you'd default to in a live interview).

## Steps

1. **Pick one brief from the brief set below.** Do *not* read all three first — pick blind. (Scroll briefly past until you get to one you have not seen, or have someone else pick for you.)

   **Brief A — Support thread handoff summary.** A B2B SaaS customer support team wants to let agents summarise a resolved support thread into a short handoff for the overnight on-call engineer. The summary must include customer identifier, problem, what was tried, and next step — each under 40 words. The summary must never fabricate; if a section is unknown from the thread, it should say "unknown." Audience for the summary is a senior engineer. Model surface is Claude Sonnet via the Anthropic SDK. Success criterion: structurally valid output in 100% of cases, section accuracy judged correct by a human reviewer in ≥90% of cases on the 20-case golden set.

   **Brief B — RAG-grounded answer prompt.** An internal product-knowledge Q&A tool has a retrieval layer that returns 3–5 chunks per query. You must author the prompt that composes those chunks into an answer with inline citations ("[chunk-id]"). If none of the chunks contain the answer, the prompt should produce a refusal in the shape: "The knowledge base does not currently contain this information." The answer must never cite a chunk whose content it did not use. Model surface is GPT-5 via the OpenAI Responses API. Success criterion: ≥95% citation-faithfulness on a 30-case golden set; ≥90% appropriate-refusal on a 10-case no-answer-exists subset.

   **Brief C — Classifier replacement.** A legacy intent classifier for a chat product routes incoming messages to one of eight intents (`greeting`, `price_question`, `availability_question`, `refund_request`, `bug_report`, `feature_request`, `human_escalation`, `other`). The product team wants to replace it with a prompted model while preserving the output contract. The classifier is called per-message and must return a single JSON object with `intent` (string) and `confidence` (float, 0.0–1.0). Model surface is Gemini 2.5 Flash. Success criterion: top-1 intent accuracy ≥88% on the 100-case holdout, structural validity 100%.

2. **Start the timer for 30 minutes.** Narrate out loud as you work (record it). Follow this phase pattern explicitly:
   - **Minutes 0–5: clarifying questions.** Write down the questions you *would ask* the interviewer before writing any prompt text. For the mock, answer them yourself using the brief above or a reasonable assumption — but *write the question down first*, so you can tell in the review which clarifications you asked vs. which you imputed silently.
   - **Minutes 5–12: output contract and failure modes.** Draft the output contract (schema / structure / format) *before* the system prompt. List at least five failure modes you are designing against.
   - **Minutes 12–25: author the prompt.** Write it. Narrate the pattern you are reaching for (zero-shot / few-shot / CoT / prefill / structured output / XML tags / refusal clause) as you reach for it. Narrate at least one alternative you considered and rejected.
   - **Minutes 25–30: dry-run and critique.** Dry-run the prompt in your head on 2–3 sample inputs. Write down any revisions you would make if the dry-run surfaced a gap.

3. **Run the prompt against the provider SDK.** Once the 30-minute timer stops, actually execute the prompt against 3–5 sample inputs you hand-author. Capture outputs. Do not iterate yet — this is the "live interview result."

4. **Write the self-review.** `notes/04-mock-authoring-review.md`, 400–600 words, addressing:
   - Did you spend the first 5 minutes on clarifying questions, or did you dive into text? Which questions did you *not* ask that you should have?
   - Did you produce an output contract before the prompt? If not, where did it hurt the design?
   - Which mod-102 pattern vocabulary reached you under time pressure? Which did you have to go look up after the clock ran out?
   - How did the actual provider output compare to your dry-run expectation? Where was the model's behaviour surprising?
   - Which alternative did you rehearse narrating, and did it land as a signal in the recording? Play back 60 seconds of the recording at the moment you narrated the alternative — does it sound confident or hesitant?

5. **Score yourself against chapter 04's probes and failure modes.** Produce a 1-paragraph pass/fail per probe:
   - Read the brief for what is missing — ✅ / ⚠️ / ❌
   - Compose from recognisable patterns and name them — ✅ / ⚠️ / ❌
   - Ship with output contract + failure-mode list + eval notion — ✅ / ⚠️ / ❌
   - Narrate alternatives rejected — ✅ / ⚠️ / ❌
   And against each failure mode from the chapter — did you avoid it or hit it?

## Acceptance criteria

- One of the three briefs attempted under a strict 30-minute timer.
- Written artefacts for all four phases (clarifying questions, output contract + failure modes, prompt, dry-run critique).
- The prompt was actually executed against the provider SDK with 3–5 sample inputs captured.
- `notes/04-mock-authoring-review.md` is a 400–600 word self-review covering the five questions above.
- Chapter 04 probes and failure modes are scored honestly (at least one ⚠️ or ❌ is almost always right; a perfect ✅ score usually means the review was too easy on you).
- Recording (audio or screen) exists; it does not have to be shared, but it has to have been played back at least once during the review.

## Stretch goals

- **Do a second brief.** Pick one of the other two briefs and re-run. Compare how your loop pattern changed between the two attempts — did you ask clarifying questions earlier? Did you reach for a different pattern vocabulary? One-paragraph comparison added to the review.
- **Swap providers for the same brief.** Take your chosen brief and re-author the prompt for a different provider (e.g., re-author Brief A for GPT-5 or Gemini after doing Claude). Note which authoring decisions were portable and which changed — this is a direct rehearsal for a cross-provider question in the real loop (mod-104).
- **Ask a peer to run the exercise with you as the interviewer.** You read the brief to them, listen, ask follow-up questions. Then they interview you in reverse. Both of you get mock practice in both roles, and both of you see how the other person's loop pattern differs from your own.
- **Build the mini-eval.** For the chosen brief, build a 10-case golden set and run the prompt against it with Promptfoo (or equivalent). This is a direct rehearsal for the real interview "I would run this against goldens" answer — turning the hypothetical into a demonstrable artefact in under an hour.
