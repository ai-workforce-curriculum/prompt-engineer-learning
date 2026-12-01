# Prompt Safety at Authoring Altitude

## Motivation

A prompt is an attack surface. Every production LLM feature is a program whose
instructions arrive as natural-language text that mixes trusted authoring
(the system prompt), semi-trusted operator input (developer-supplied
templates, retrieved context, tool-call arguments), and untrusted user input
(the end user, and anything else that reaches the model via tools or
retrieval). The Prompt Engineer owns one slice of that surface: the authored
text itself, and the structural choices in how it composes with everything
else the model sees.

This module is the hardening discipline for that slice. It is not the
whole prompt-safety story — a production AI feature also has platform-scale
protections (ingress scanning, PII redaction, authn/authz, rate limiting,
audit logging) and governance-scale protections (harm taxonomy, incident
response, policy approval, regulator engagement). Those defer up and
sideways to named peers. The authored prompt is where *this* role carries
the risk.

## The altitude this module teaches

Three questions a Prompt Engineer should be able to answer about any
prompt they ship, before it ships:

1. *What happens when untrusted text reaches the model?* The prompt
   structurally depends on a particular role precedence, and the attacker's
   first move is to reshape the input so that precedence collapses.
   Chapter 03 and chapter 04 are the running defence.
2. *What is the output allowed to say?* The prompt declares allowed and
   disallowed behaviours, refusal conditions, disclosure obligations, and
   the safe-degradation path. Output guards (chapter 05) backstop what
   the prompt text alone cannot enforce.
3. *How does the authored surface get caught breaking?* A red-team pass
   against known jailbreak and injection corpora generates fixtures that
   enter the mod-106 eval suite and gate every subsequent change
   (chapter 06).

The learning objective frames this as "own the prompt-authoring-surface
defence." The four verbs in that phrase are load-bearing:

- **Own** — this role is accountable. The platform peer cannot author the
  refusal clause for you; the governance peer cannot decide which attack
  classes are in-scope for this feature.
- **The prompt-authoring surface** — the authored text and its structural
  composition with the rest of the envelope. Not the HTTP ingress, not
  the embedding index, not the agent planner's state machine.
- **Defence** — the posture is that the system *will* be probed and
  something *will* get through; the authored surface must fail safely.
  "No one is going to try that" is not a defence.
- **Of the prompt-authoring surface** — scope. The whole programme (harm
  taxonomy, red-team cadence, platform response) is bigger than this
  module. This module is the slice that lives in the prompt text.

## What this module covers, in order

The chapters compose into one loop a Prompt Engineer can rehearse per
feature:

- **Chapter 02** — Translate the OWASP LLM Top 10 (2025) into concrete
  prompt-level hardening. Each entry maps to a decision the prompt makes
  (where the trust boundary is drawn, how disclosure is declared, what
  refusal looks like) or defers to a named peer.
- **Chapter 03** — Internalise the running threat model: Greshake et al.
  on indirect injection, Perez & Ribeiro on "Ignore Previous Prompt," and
  Simon Willison's corpus as the ongoing index of real failures.
- **Chapter 04** — Author with instruction-hierarchy framing — Wallace et
  al. (OpenAI), the OpenAI Model Spec, and Anthropic's Claude Constitution
  — so the prompt structurally depends on the right role precedence.
- **Chapter 05** — Compose output guards (Llama Guard, NeMo Guardrails,
  Guardrails AI) alongside the prompt text, and know precisely what each
  catches that prompt-authoring alone cannot.
- **Chapter 06** — Red-team the prompt-authoring surface against jailbreak
  and injection corpora; emit regression fixtures that enter the mod-106
  eval suite.
- **Chapter 07** — Translate NIST AI RMF 1.0, the NIST GenAI Profile,
  MITRE ATLAS, and EU AI Act Articles 4 / 14 / 15 / 50 into prompt-level
  content-policy and disclosure obligations.
- **Chapter 08** — Draw the cooperation contract with `ai-risk-engineer`
  (peer, level 25, AI Governance), `security-learning` / `ai-infra-security`
  (level 35), and `agentic-safety-engineer` (level 40, AI Governance).

## What this module is *not*

The learning objective explicitly names the deferrals. Make them concrete
here so the chapters that follow can cite the boundary rather than
re-draw it every time.

- **Harm-model depth and the red-team *programme*** defer to
  `ai-risk-engineer`. This module authors an individual red-team pass on
  one feature and files its findings. Running the organisational red-team
  programme, choosing the harm taxonomy, negotiating the disclosure
  calendar — that's the peer's role.
- **Platform-scale AI security** defers to `security-learning` /
  `ai-infra-security` (level 35). Ingress filters, PII redaction pipelines,
  secret scanning, model access controls, infrastructure threat modelling
  — platform concerns. This module trusts those protections exist and
  composes with them; it does not build them.
- **Frontier-agent safety depth** defers to `agentic-safety-engineer`
  (level 40). Scalable oversight, eval of deceptive behaviour at scale,
  alignment research, model-escape scenarios — out of scope. This module
  covers the agent *system prompt* and *persona* authored at product
  altitude (and mod-109 is where that gets concrete).
- **Legal opinion** stays with legal counsel. This module authors the
  disclosure *string* implied by EU AI Act Article 50 (chapter 07). What
  the obligation means in a given jurisdiction is a question for the
  legal partner, not for the prompt.

Every chapter that follows is written so the Prompt Engineer could file
their finding across one of these boundaries and have the recipient
understand what to do with it. Chapter 08 names the handoff shape per
peer.

## The "assume it got in" mental model

One stance threads every chapter: *assume the attacker's text already
reached the model.* The prompt-authoring surface's job is not to prevent
the attempt — the ingress filter (platform), the retrieval sanitiser
(context engineer), and the operator policy (product) have the first
shots. The prompt's job is to make the attack *not land* after it has
reached the model.

That framing has three consequences:

- **The prompt text itself is one of the defences, not the only one.** A
  well-authored prompt composes with ingress filters, output guards, and
  retrieval sanitisation; it does not try to replace them.
- **The failure mode you care about is silent compromise.** A prompt that
  refuses visibly is working. A prompt that complies with an injected
  instruction and continues to look well-formed is the thing you lose
  sleep over. Chapter 06's red-team pass is calibrated against this.
- **Every clause in the prompt is auditable.** Why is this refusal clause
  here? Which threat class does it defend? Chapter 02's OWASP mapping and
  chapter 07's compliance mapping are the trail.

## Summary

- The Prompt Engineer owns the prompt-authoring surface — the authored
  text and its structural composition with the rest of the envelope.
  Everything else is peer territory.
- Three questions gate every ship: what happens when untrusted text
  reaches the model, what is the output allowed to say, and how does
  the authored surface get caught breaking.
- Harm-model depth and red-team *programme* ownership defer to
  `ai-risk-engineer`; platform security to `security-learning` /
  `ai-infra-security`; frontier-agent safety depth to
  `agentic-safety-engineer`; legal opinion to legal counsel.
- The operating stance: assume the attacker's text already reached the
  model. The prompt text is one layer of defence, not the only one, and
  its job is to not-land the attack and to fail visibly when it does.
