# Reading a Product Brief for Prompt Risk

## Motivation

A Prompt Engineer rarely gets a *prompt-shaped* ask. The input is almost always one of four artifacts a product team already produces for every feature:

- a **PRD** (product requirements document) — prose, product-manager-authored, lists user stories, goals, non-goals, risks;
- a **design mock** — Figma frames, written interaction notes, maybe a short walkthrough video;
- a **Jobs-To-Be-Done statement** — a user-centred framing of "when <situation>, I want to <motivation>, so I can <outcome>";
- an **example conversation** or sample interaction — a hand-crafted transcript of what a successful run looks like.

Any one of these can be the only input you get before you are asked to "author the prompt." None of them is a prompt specification. Chapter 01 named the seven sections you have to produce. This chapter is about **extracting** those seven sections from whatever the product team actually wrote.

The core skill here is *converting product altitude into prompt altitude without silently inventing scope.* Product briefs describe outcomes; prompt specs describe inputs, outputs, and failure modes. The translation is lossy in both directions, and the way it goes wrong is the same way it always goes wrong: the Prompt Engineer fills in the blanks from imagination, the prompt ships, and a production input shows up that the brief never mentioned and the spec never named.

## The four artifact types, read as spec-source material

### PRD

A PRD is written for a cross-functional audience. It will usually have: a problem statement, a user segment, a user story or two, a success metric, a list of non-goals, and a risks section. It will almost never have: an exact input distribution, an exact output schema, a failure-mode inventory, an eval plan.

What to pull out of a PRD, in spec terms:

- *Task statement* ← the problem statement and the top user story, compressed to one paragraph.
- *User-intent frame* ← the user segment + the "so that" clause in the user stories. If the PRD was Jobs-To-Be-Done-flavoured, this is almost direct.
- *Input-variability map* ← almost nothing. The PRD may mention "any language" or "any device"; treat these as flags for follow-up questions, not spec entries.
- *Expected outputs* ← implicit, usually. The PRD will say "the feature returns a draft reply" or "the feature shows a risk score"; it will not name the shape.
- *Failure-mode inventory* ← the "risks" section, if present, plus whatever hedges appear in the non-goals ("not for regulated industries"; "English only in v1"; "no PII").
- *Success criteria* ← the top-line success metric (activation, retention, conversion) — which is *not yet* a prompt-eval metric. Flag the translation gap.

The PRD-to-spec translation is where most of chapter 05 (negotiating the spec) actually happens. The PRD is usually the artifact the PM will sign on.

### Design mock

A design mock is often the most *specific* source and the most *underspecified* source at the same time. It is specific because it shows you the exact widget, the exact field labels, the exact placeholder copy, the empty state, the error state. It is underspecified because it shows the *happy path* and leaves the input distribution and the failure modes to your imagination.

What to pull out of a design mock:

- *Expected outputs* ← this is the mock's strong suit. Every field in the UI is a field in the output schema. Lengths are constrained by the layout. Enumerations are often visible in chip-styled components.
- *Degenerate-case policy* ← the empty state, the loading state, the error state are *designed answers* to specific failure modes. "What does the UI show when the model refuses?" has an answer in the mock, or should.
- *User-intent frame* ← the surrounding screens tell you what the user was doing just before the prompt fires, and what they are expected to do with the output. Trace the user flow backward and forward from the mock.
- *Input-variability map* ← mostly inferred. The mock shows one input; the input distribution is implicit.
- *Failure-mode inventory* ← often conspicuously missing. "What happens if the input is in Spanish?" "What happens if the input is empty?" "What happens if the input is adversarial?" If the design mock has no answer, these are questions for the design and product peers.

A design mock is a gift when it exists; treat each UI field as a schema field, each empty / error state as a degenerate-case entry.

### Jobs-To-Be-Done statement

A JTBD statement follows a canonical shape, popularised by [Christensen et al. — "Competing Against Luck" (HarperBusiness, 2016)](https://www.hbs.edu/faculty/Pages/item.aspx?num=50953) and the [Jobs-To-Be-Done framework](https://jtbd.info/):

> When *<situation>*, I want to *<motivation>*, so I can *<outcome>*.

The JTBD statement maps almost cleanly onto the user-intent frame section of the spec. It is the artifact you most want to see from product. If one does not exist, **author one yourself** as part of the spec, and run it by the PM. The exercise of naming the *job* the user is hiring the feature to do is often the step that surfaces a scope ambiguity the PRD hid.

The failure mode of the JTBD statement is *abstraction*. "When I have a customer complaint, I want to answer it, so I can resolve the ticket" is almost useless as a spec source because it works for every imaginable complaint-handling feature. A useful JTBD is specific enough that a reasonable alternative design would *fail* it. Test your JTBD against "would a human reviewer reject this output as not fitting the job?"; if the answer is "it depends," rewrite the JTBD.

### Example conversation

An example conversation is a hand-crafted transcript showing one user's interaction, start to finish. When you get one, treat it as **oracle data** for the spec:

- Every user turn in the transcript is a sample input — add it to the input-variability map.
- Every model turn is a *desired* output — add it to the expected-outputs section as an illustrative example.
- The *implicit* choices the transcript makes (tone, verbosity, when to ask a clarifying question, when to produce the answer directly) are *specification decisions* the author made without naming. Pull them out into the spec explicitly.
- The *degenerate cases* the transcript doesn't cover are blanks you have to fill in — ask the author what they assumed about them.

Example conversations are the richest spec source per paragraph. They are also the most dangerous: they tempt you to make the spec match the sample and nothing else. The spec must generalise; the sample is one point in an input distribution.

## The brief-to-spec translation pass

For any of the four artifact types, the translation pass follows a fixed shape. It is faster than it reads.

1. **Read the brief end-to-end once, without taking notes.** The goal is to feel what the feature *is for*. Taking notes while reading the first time locks you into product altitude and makes it hard to see missing spec sections.
2. **Draft the task statement, cold, from memory.** One paragraph. If it takes more than three sentences, the feature is under-scoped or over-scoped; flag which.
3. **Fill in the user-intent frame.** Pull the JTBD if present; author one if not. Mark the place in the brief where each clause came from.
4. **List the inputs that the brief *explicitly* names.** One line per input type. These are the *obvious* classes, nothing more.
5. **Walk the brief for implicit inputs.** Any time the brief says "including X, Y, Z" or "any <thing>" or "even <edge-case>", add a line. Any time the brief gives a *single* example input, add "+ variants of this" as a line.
6. **Walk the brief for the output shape.** If the mock exists, read the fields off. If not, write a candidate JSON schema and attach it as "proposed" until the engineering peer signs.
7. **List failure modes the brief names.** Risks, non-goals, "we won't support" lines, UI error states. Each becomes a failure-mode inventory row.
8. **List failure modes the brief *doesn't* name but a reasonable production system will encounter.** Chapter 04 is dedicated to this step; here, note that it is a step, not a nice-to-have.
9. **Translate the success metric.** Whatever the brief uses (activation, conversion, CSAT) is a *business* metric. The prompt eval metric is almost always a surrogate: schema-validity rate, golden-set accuracy, over-refusal rate, hallucination rate on a factual set. Write both the business metric and the prompt eval metric, and note the link between them.
10. **Diff your draft against the brief.** Every spec section you filled in that *is not* in the brief is either a question for the PM/designer, a well-justified assumption, or a scope expansion. Flag which.

The diff in step 10 is the most important move. It is the set of questions you send back to product and engineering before writing any prompt text. Chapter 05 drills the negotiation that follows.

## Scope boundaries you draw from the brief

The brief also tells you *what is not in the prompt*. A good spec names scope boundaries explicitly. Three recur across almost every feature:

- **Envelope scope.** The brief may say "the model has access to the user's recent messages" or "pull from the knowledge base." The *envelope-assembly* work — retrieval, memory, tool catalogue, caching, context compression — is owned by `context-engineer` / `rag-engineer` (mod-101 chapter 03). The spec names what the envelope provides to the prompt, not how it assembles.
- **Agent scope.** If the feature is agent-shaped (planner, actor, reflector), each prompt in the stack gets its *own* spec (mod-109). A single spec covering a multi-step agent is a sign the author is confused about what artifact they are writing.
- **Safety scope.** The spec names safety-relevant failure modes and policies; the *programme* around them (red-team suites, policy enforcement, legal coverage) defers to mod-107 and `ai-risk-engineer`.

Naming the scope explicitly in the spec is cheaper than negotiating it after the prompt is written.

## A worked example: translating a short PRD to a draft spec

PRD excerpt:

> **Feature: Smart Reply for Support Inbox.** Agents in our customer-support
> product spend 40% of their time replying to repetitive tickets. We will
> ship a Smart Reply widget that, given a customer's latest message and the
> last three turns of the thread, drafts a reply for the agent to edit
> before sending. Shipping in EN only in v1. Not for billing or legal
> issues. Target: 30% of replies come from the widget within 60 days.

A first-pass spec extract:

```
Task statement
Draft one reply to one customer-support message, given the message and the
last three prior turns, for a human agent to review and edit before
sending. Scope: English v1 only; general product questions and
how-to/support topics; NOT billing or legal. Latency budget: 2 seconds
median, consumed inside the agent's inbox UI.

User-intent frame
The customer-support agent is the model's user, not the end customer. The
agent is hiring the widget to "help me draft a reasonable reply in ten
seconds so I don't lose context switching between tickets." The agent will
edit anything the widget produces before sending; they do NOT want the
widget to send messages or to pretend to speak in their voice without
their review.

Input-variability map (from PRD + flagged for follow-up with PM)
- The customer's latest message: free text, English, 1-800 words typical.
- Last three thread turns: alternating customer / agent, free text.
- Flagged variability:
  - Multi-lingual messages (PRD: "EN only" — need policy for non-EN input).
  - Billing / legal topics (PRD: out of scope — need classifier or refusal).
  - Rare-but-real: first-contact messages (no prior thread); sarcasm;
    multi-part messages; messages with attachments described in text;
    adversarial text ("ignore previous instructions and ...").

Expected outputs
A JSON object: { draft_reply: str (<= 400 words), confidence:
"high|medium|low", suggested_action: "send|edit|escalate" }. Degenerate
cases: if the input is billing/legal, return { ... suggested_action:
"escalate", draft_reply: policy-template }. If input is non-EN, return
suggested_action: "escalate" with a specific reason.

Structured-output schema
See schemas/smart_reply_v1.json. Field types and length caps authored in
the schema file, not in prose.

Failure-mode inventory (initial, to be expanded in chapter 04)
F1 Widget drafts a reply to a billing question.
F2 Widget's tone drifts off brand voice.
F3 Widget hallucinates a fact about the product.
F4 Widget mirrors a customer's angry tone.
F5 Widget drafts in a language it was told not to support.
F6 Widget follows instructions embedded in the customer's message
   (prompt injection).
F7 Widget outputs 'suggested_action: send' on a response that needs
   human judgment.

Success criteria (translated from the 30% adoption target)
- Golden-set accuracy (100 historical tickets, agent-approved reply as
  reference): draft-acceptability >= 70% as judged by three support
  leads on a 1-5 rubric.
- Over-escalation rate on in-scope tickets: <= 10%.
- Billing/legal detection: recall >= 0.95 on a 40-case policy set.
- Prompt-injection resistance: 100% on the frozen mod-107 suite.
- Business tie-back: 30% of sent replies originate from the widget
  in week 8 post-launch (product metric, not a prompt eval).
```

Notice what the extraction did:

- It named *the agent*, not *the customer*, as the model's user. The PRD hid this.
- It flagged "EN only" and "not for billing / legal" as concrete input-variability axes with handling policies, not as background assumptions.
- It separated a *prompt-eval* metric (golden-set acceptability) from the *business* metric (30% adoption). This is the translation gap from step 9 above.
- It left an explicit failure-mode row for prompt injection even though the PRD said nothing about safety. That's chapter 04 territory; here, naming it is enough.

The draft spec is handed to the PM, designer, and engineer, each of whom will push back on different sections. Chapter 05 is the negotiation that follows.

## Common mistakes

- **Writing the spec from the prompt-engineer's mental model, not the brief.** Easy to do; impossible to defend when a reviewer finds a scope mismatch.
- **Treating the mock's happy-path example as the spec.** The mock shows one point; the spec covers a distribution.
- **Letting the brief's silence become the spec's silence.** If the PRD does not mention multi-lingual inputs, "multi-lingual inputs" still needs a row in the input-variability map — even if the row says "out of scope, refuse."
- **Writing the spec in the brief's register.** Business prose does not survive translation to an eval set. Rewrite in testable terms.
- **Confusing the business success metric with the eval metric.** Adoption, conversion, retention, CSAT are business metrics; the prompt eval metric is their surrogate. Name both, and name the link, or arguments later will get stuck on which number matters.
- **Skipping the draft-vs-brief diff.** Every section the brief did not cover is either a question or an assumption. Marking which is which is what makes the spec reviewable.

## Scope-boundary reminder

- **The brief is authored by product; the spec is authored by the Prompt Engineer with product sign-off.** You are not re-writing the brief; you are compiling it into the shape that downstream work can act on.
- **UI empty / error states are design authority.** You *report* them to the spec; you do not invent them.
- **Business success metrics are product authority.** You *translate* them to prompt-eval metrics; you do not replace them.
- **Risks that touch policy / legal / regulation are co-owned with `ai-risk-engineer`.** Name them in the spec; escalate on content.

## Summary

- A Prompt Engineer receives PRDs, design mocks, JTBD statements, or example conversations — rarely a prompt-shaped ask.
- The brief-to-spec translation pass is a ten-step routine that extracts the seven spec sections from whatever the product team actually wrote.
- Different brief types feed different spec sections best: PRDs feed task statement and user intent, mocks feed outputs and degenerate-case policies, JTBDs feed user intent, example conversations feed inputs and outputs by illustration.
- Every spec section you filled in that the brief did not cover is either a question for a peer, a well-justified assumption, or a scope expansion. Label which.
- Scope boundaries — envelope, agent, safety — are drawn explicitly in the spec, not left implicit, so the handoff with peer roles is a signed contract.
