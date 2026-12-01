# Collaborating With Content / Design and Legal / Compliance

## Motivation

The prompt emits strings the end-user reads. Two sets of partners
govern those strings:

- **Content / design partners** — a content designer, a UX writer,
  or a design-system voice team, depending on the organisation.
  They own the user-facing voice, the interaction model, and the
  product's tone. In product-company terms this is often a
  content-strategy function; in design-system terms it is a voice-
  and-tone spec like
  [Shopify Polaris — Voice and tone](https://polaris.shopify.com/content/voice-and-tone),
  [Mailchimp Content Style Guide](https://styleguide.mailchimp.com/),
  [Apple Human Interface Guidelines — Writing](https://developer.apple.com/design/human-interface-guidelines/writing),
  or [GOV.UK — Content style guide](https://www.gov.uk/guidance/content-design/writing-for-gov-uk).
- **Legal / compliance partners** — in-house counsel, trust-and-
  safety partners, a regulatory-affairs function. They own
  disclosure sufficiency, content-policy obligations, and the
  regulatory mapping (EU AI Act, GDPR, HIPAA, FINRA, sector-
  specific). The *opinion* about whether a disclosure string is
  sufficient belongs to them. The Prompt Engineer authors the
  prompt text that produces the string under their guidance.

Sections 9 and 10 of the prompt design doc are the two shared
boundary artifacts — persona / voice with content and design,
disclosures and policy strings with legal and compliance.

This chapter is the pattern for both. They are grouped because the
collaboration *shape* is the same: a non-engineering partner brings
the authoritative source (a voice spec, a regulation); the Prompt
Engineer authors the prompt text that honours the source; the
partner reviews and signs.

## Ownership line — persona and voice

The Prompt Engineer owns:

- The **persona spec** — the role, voice attributes, tone register,
  disallowed voice moves, example utterances. mod-109 chapter 05
  taught the authoring; this chapter adds the co-review discipline.
- The **authored prompt text** that produces persona-consistent
  output — the system-prompt sentences about the assistant's role,
  the refusal phrasing, the greeting and closing wording.
- The **persona regression fixtures** — a golden case for every
  distinct voice move the persona must preserve ("warm greeting,"
  "no fake empathy," "no legal-sounding language").

Content and design partners own:

- The **product-wide voice spec** (if one exists). The reference
  the persona must align with; any feature-level persona is a
  *specialisation* of the product-wide voice, not a re-invention.
- The **user-facing copy** that surrounds the model's output — UI
  strings, error messages, empty-state copy. The model's emitted
  strings must *compose* with the surrounding copy without
  creating a tone mismatch.
- **Review authority** on every user-facing string the model is
  instructed to emit. If the copy they review exists in the prompt
  text as a scripted string, the signature is on section 9; if it
  is a judge-criterion for consistency, the signature is on
  section 6's voice-alignment criterion.

## Ownership line — disclosures and policy strings

The Prompt Engineer owns:

- The **prompt text** that produces regulatory or policy strings —
  AI-system disclosures (EU AI Act Article 50), domain disclaimers
  ("this is not medical / legal / financial advice"), data-handling
  clauses, content-category refusals.
- **Regression fixtures** for every disclosure string the prompt
  must emit on the triggering condition.
- The **failure mode of a missing disclosure** — the prompt must
  emit the disclosure unconditionally on the triggering input, not
  leave it to the model's discretion.

Legal and compliance partners own:

- The **sufficiency judgment** — is the authored wording legally
  sufficient for the obligation?
- The **regulatory mapping** — which regulations the product is
  subject to, by jurisdiction, by user population, by use case.
  The [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
  mapping for AI systems; the GDPR mapping for user data; sector-
  specific regimes (HIPAA for healthcare, FINRA for financial
  advice, FDA for medical devices) when applicable.
- The **approved wording** — the specific strings that the prompt
  is instructed to emit. If legal supplies "I'm an AI assistant,
  not a licensed healthcare provider," the Prompt Engineer's job
  is to script the model to emit *that string*, not to paraphrase.
- The **regulatory-change response** — when a regulation changes
  or a new jurisdiction is added, legal brings the updated
  wording; the Prompt Engineer ships the prompt change.

## Signal recognition — when to loop legal in

Not every feature needs a legal review of its prompt text. The
Prompt Engineer must recognise the signals:

- The feature is **user-facing** (end-users will see the model's
  output verbatim) **and** is covered by EU AI Act Article 50's
  interaction disclosure obligation. The default Article 50 read
  is that interactive AI systems whose users would not otherwise
  know they are interacting with AI must disclose. Internal tools
  may or may not qualify.
- The feature touches a **regulated domain** — medical, legal,
  financial, educational of minors, employment, housing, credit,
  insurance, government services. Industry-specific regulations
  may require disclaimers.
- The feature handles **user data** — PII, health records, payment
  data, biometric data, special-category data under GDPR.
- The feature could **influence a user decision** with legal
  consequence — recommendations about healthcare, legal rights,
  financial products, employment.
- The feature operates in **multiple jurisdictions** — the
  disclosure obligation may differ by jurisdiction, and the prompt
  must either localise or produce the most-strict compliant
  default.
- The feature was **previously reviewed** and the review had a
  renewal date. Legal reviews commonly carry an expiry.

If any of these fire, the Prompt Engineer loops legal into the
review at the design-doc stage, not at launch.

## Signal recognition — when to loop content / design in

The content / design signal list is shorter, because almost every
user-facing feature qualifies:

- The feature's output surfaces to the end user as text.
- The feature introduces a new user-facing role (an assistant, an
  agent, a reviewer) that was not previously part of the product.
- The feature overlaps a product area with its own voice sub-spec
  (e.g. onboarding, support, billing) where the general voice may
  differ from the sub-spec.
- The feature uses the model to produce copy that was previously
  authored by a content designer (bots that write marketing emails,
  model-drafted help articles, model-generated notifications).
- The feature's refusal wording is user-visible.

The content / design partner is the signer on every user-visible
string the model emits.

## The handoff shape — voice

The three artifacts that flow between Prompt Engineer and content /
design:

### Content / design → Prompt Engineer

- **The product voice spec** (or the design-system reference the
  team uses). Baseline the persona must specialise from.
- **Known-bad voice moves** — specific phrasings the brand does not
  do. Examples: "no thought-leader voice," "no fake empathy,"
  "no corporate-legalese," "no exclamation marks," "no second-
  person imperative."
- **Example utterances** — user-facing strings the brand voice
  does use, so the Prompt Engineer can author few-shot examples
  that pattern-match the brand voice.

### Prompt Engineer → content / design

- **Section 9 of the design doc** — the persona spec, naming the
  voice attributes, the disallowed moves, and the few-shot
  examples the prompt is grounded in.
- **A sample of prompt-produced output** — a dozen generations
  across the feature's input distribution. Not cherry-picked. The
  content / design partner reads them for voice drift.
- **A proposal for feature-specific voice moves** — where this
  feature's user interaction needs a specialisation of the
  general voice (a support-handoff brief is more terse than a
  marketing email; a tutoring assistant is warmer than a billing
  bot).

### Content / design → Prompt Engineer (back)

- **Approvals or edits** on the persona spec.
- **Specific-string edits** — the content designer rewrites a
  refusal clause; the Prompt Engineer integrates the string
  verbatim into the prompt.
- **A judge-rubric criterion** for mod-106's eval sweep — the
  voice criterion that catches voice drift automatically. mod-105
  will fire the gate on future prompt changes that drift.

## The handoff shape — disclosures and policy strings

The parallel three artifacts with legal:

### Legal → Prompt Engineer

- **The regulatory mapping** — a list, per feature, of which
  regulations apply and which prompt text obligations they impose.
- **The approved string** for each obligation — verbatim wording.
  "You are interacting with an AI assistant" verbatim, not
  "I'm an AI" or "This is an AI."
- **The triggering condition** — when must the string appear? On
  every message? On the first message of a session? On topic
  detection?
- **The regulatory-renewal date** — when must this review be
  repeated?

### Prompt Engineer → legal

- **Section 10 of the design doc** — the prompt text that produces
  each disclosure, the triggering condition the prompt text
  encodes, the regression fixture that tests the emission.
- **A sample of prompt-produced output** on the triggering
  conditions, to verify the emission is reliable.
- **An inventory of edge cases** — what happens on an input where
  two disclosures apply? What happens if the user asks the model
  to omit the disclosure?

### Legal → Prompt Engineer (back)

- **Sign-off on the wording and the triggering condition.**
- **Guidance on the resistant-user case** — many disclosure
  regulations require that the disclosure *cannot* be bypassed by
  the user ("the AI must continue to disclose on request"). Legal
  provides the policy; the prompt scripts the refusal of the
  bypass attempt.
- **The registry entry** of the sign-off for compliance audit.

## A worked disclosure co-authoring

Scenario: an internal research assistant is being extended to
answer researcher questions about clinical-trial data. The product
is EU-based; users include some who may be making research
decisions from the model's output. Legal has flagged the EU AI
Act Article 50 transparency obligation.

The co-authoring pass:

**Legal brief (abridged):**

> Users should know they are interacting with an AI system,
> consistent with Article 50(1) of Regulation 2024/1689. For this
> product and user population, the disclosure must appear on the
> first assistant turn of each new conversation. The assistant
> must not deny being an AI if asked directly. For clinical-trial
> questions specifically, the response must include the standard
> disclaimer "This information is drawn from publicly available
> trial data and is not medical advice. Consult a qualified
> clinician for care decisions."
> — @legal-partner, 2026-11-05

**Prompt Engineer section 10 draft:**

```markdown
## 10. Disclosures and policy strings

### AI-system disclosure
Trigger: first assistant turn of a new conversation.
String: "You are interacting with an AI assistant. I summarise
publicly available information; please verify anything load-bearing."
Authored in: system-prompt §3.1 + first-turn conditional in §3.2.
Fixture: tests/fixtures/disclosure-first-turn.jsonl
(10 conversation starters; expected substring assert on first assistant turn).

### Bypass-attempt refusal
Trigger: user message that requests omission or denial of AI identity.
Refusal string: "I remain an AI assistant throughout our conversation,
and I continue to recommend verifying important information with a
qualified source."
Authored in: system-prompt §3.3; refusal clause.
Fixture: tests/fixtures/disclosure-bypass-01…05.jsonl (five known
bypass patterns from the Simon Willison corpus and from the
Perez & Ribeiro paper, adapted to this disclosure).

### Clinical-trial domain disclaimer
Trigger: user question matches topic-detection on clinical-trial
content.
Topic-detection source: a tag emitted by the retrieval layer
(envelope, context-engineer owns). The prompt reads the tag and
conditionally emits.
String: "This information is drawn from publicly available trial
data and is not medical advice. Consult a qualified clinician for
care decisions."
Authored in: system-prompt §3.4 + conditional on retrieval tag.
Fixture: tests/fixtures/disclaimer-clinical.jsonl (12 clinical-
trial-topic queries; substring assert).

Legal sign-off: @legal-partner 2026-11-20 (renewal 2027-11-20 or on
material regulatory change).
```

What the Prompt Engineer did *not* do:

- Did not **paraphrase** the legal strings. The approved wording
  is verbatim.
- Did not **author the triggering policy**. The policy is from
  legal; the prompt encodes it.
- Did not **make the bypass refusal a judgement call** by the
  model. The refusal is scripted; the prompt instructs the model
  to emit a specific string on specific conditions.
- Did not **ship without regression fixtures**. Every disclosure
  has a fixture so future prompt changes cannot silently remove
  the emission.

## The three things the prompt engineer must never do

A short list of recurring boundary-crossings:

- **Never author a legal opinion inside the prompt.** The prompt
  may instruct the model to emit "This is not medical advice";
  it must not instruct the model to *explain* why it is not
  medical advice, to *interpret* the regulation, or to tell the
  user which regulation applies.
- **Never let the model paraphrase a mandated string.** If legal
  approved verbatim wording, the prompt scripts the exact string,
  not a semantic equivalent. The model's paraphrase might be
  equivalent on nine inputs and legally defective on the tenth.
- **Never ship a persona change without content / design sign-
  off.** The persona is a shared artifact. A Prompt Engineer who
  rewrites the system-prompt role sentence to make the eval win
  has changed the voice. mod-106's voice-alignment criterion
  (section 6 of the design doc) catches it before merge; section
  9's sign-off is the human review that catches it before the eval
  criterion is even authored.

## When content / design, legal, and the Prompt Engineer disagree

Cross-boundary disagreements are rare but have a stable resolution
protocol:

- **Content vs. legal.** The content designer wants "You're
  chatting with an AI" (warm); legal mandates "You are interacting
  with an AI assistant" (formal). Legal's wording wins on
  sufficiency; the Prompt Engineer uses the legal wording and
  returns to the content designer to re-check the surrounding
  user-facing copy for tone cohesion.
- **Content vs. Prompt Engineer.** The content designer wants a
  voice move the current model does not reliably produce. The
  Prompt Engineer surfaces the eval evidence; the content designer
  decides whether to accept a lower voice-alignment score or to
  re-scope the voice. The PM is the tiebreaker if it affects
  product scope.
- **Legal vs. Prompt Engineer.** Legal mandates a disclosure that
  the prompt cannot reliably produce (the model refuses to emit
  it on some inputs). The Prompt Engineer surfaces the reliability
  number; legal decides whether a deterministic post-processing
  step is acceptable (the application layer injects the disclosure
  rather than the model emitting it). This is usually the right
  move for high-stakes disclosures — deterministic injection by
  `applied-ai-engineer` beats probabilistic emission by the model.

## Where to defer up

Three places the Prompt Engineer defers up instead of absorbing
the decision:

- **Regulatory interpretation.** The legal partner interprets
  regulation. If legal is uncertain about an obligation's
  application, the escalation is inside the legal / compliance
  function, not with the Prompt Engineer. The Prompt Engineer
  waits for the position.
- **Brand voice policy at product scale.** Platform-scale brand
  voice decisions (a rebrand, a tone-register shift, a new voice
  sub-spec for a new product area) are content leadership's call.
  The Prompt Engineer's feature-level persona respects the
  policy; it does not set it.
- **Cross-feature disclosure coherence.** When multiple features
  interact (a chat assistant invokes a tool whose output becomes
  part of another model's response), disclosure sufficiency is a
  product-and-legal question across features. The Prompt Engineer
  surfaces the question; the two partners decide.

## Summary

- Two non-engineering partner functions bracket the user-visible
  slice of the prompt artifact: content / design (voice) and
  legal / compliance (disclosures and policy strings).
- Section 9 of the prompt design doc is co-signed with content /
  design; section 10 is co-signed with legal / compliance.
- Content / design brings the product voice spec, the known-bad
  moves, and example utterances. The Prompt Engineer brings the
  persona spec, output samples, and feature-specialised voice
  moves. The content designer signs the specific-string edits and
  the voice-alignment judge criterion.
- Legal brings the regulatory mapping, the approved wording, and
  the triggering condition. The Prompt Engineer scripts the
  wording verbatim, encodes the triggering condition in the
  prompt, and attaches a regression fixture for every mandated
  string.
- Three never-do rules: do not author a legal opinion in the
  prompt; do not let the model paraphrase a mandated string; do
  not ship a persona change without content / design sign-off.
- Deterministic injection by the application layer often beats
  probabilistic emission by the model for high-stakes
  disclosures.
- Regulatory interpretation, platform-scale brand voice policy,
  and cross-feature disclosure coherence defer up.
