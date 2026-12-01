# Cooperation Contract — `ai-risk-engineer`, Platform Security, Frontier-Agent Safety

## Motivation

Chapters 02 through 07 drew a line for each individual deferral:
platform-scale security to `ai-infra-security`, harm taxonomy and
red-team programme to `ai-risk-engineer`, frontier-agent safety depth
to `agentic-safety-engineer`, legal opinion to legal counsel. This
chapter consolidates those boundaries into one cooperation contract
the Prompt Engineer can file per feature.

The reason to do this explicitly: safety work has a strong gravitational
pull toward whichever role has the next degree of specialism. Without a
written contract, either (a) the Prompt Engineer under-ships because
"ai-risk-engineer will catch it," or (b) the Prompt Engineer over-reaches
into harm-model work that the ai-risk-engineer peer should be running.
Both failure modes are common. The contract makes the division visible.

## The three peers side by side

The learning objectives name three peers whose scope touches this
module. A short orientation first:

- **`ai-risk-engineer`** (peer, level 25, AI Governance). The risk
  engineer owns the organisation's AI risk programme at the
  governance altitude: harm taxonomy, red-team programme, risk
  register, regulator engagement, policy authoring, incident
  classification. This peer is *below* the Prompt Engineer on the
  ladder (level 25 vs. 30) but adjacent by scope.
- **`security-learning` / `ai-infra-security`** (level 35). Platform-
  scale AI security: ingress filters, model access control, secret
  management, infrastructure threat modelling, secure deployment,
  supply-chain protection. Two tracks; `security-learning` is the
  general-engineering security role, `ai-infra-security` is the
  AI-platform specialism.
- **`agentic-safety-engineer`** (level 40, AI Governance). Frontier-
  agent safety: scalable oversight, eval of deceptive behaviour at
  scale, alignment research, model-escape scenarios, AGI-adjacent
  safety work. Above the Prompt Engineer on the ladder.

Three altitudes. Each has a specific slice of the safety space; this
chapter names where to file what.

## What this role owns, deliberately

Before the deferrals: the four things the Prompt Engineer keeps and
should not let drift.

1. **Authoring the safety clauses in the prompt.** The system prompt's
   refusal clauses, disclosure clauses, non-disclosure clauses,
   retrieval-handling clauses — this role's craft. If the
   ai-risk-engineer peer is writing them, the Prompt Engineer has
   outsourced the authoring surface.
2. **Running the red-team pass on the authoring surface.** Chapter 06
   is this role's work. The ai-risk-engineer peer runs the *programme*;
   this role runs the per-feature pass.
3. **Authoring and versioning safety-regression fixtures.** The
   fixture's content — input, expected behaviour, pass criterion —
   is authored by this role. The fixture platform (the harness, the
   dataset platform) may be shared infrastructure the eval-engineer
   or ai-infra-security owns.
4. **The OWASP, ATLAS, and compliance mappings per feature.** Chapters
   02 and 07 give the shape. The maps are authored and signed by this
   role, reviewed by the appropriate peer, but not written by the peer.

A boundary that lets a peer take any of these on because they're "more
qualified" is a boundary that erodes the role.

## What defers to `ai-risk-engineer`

The peer the Prompt Engineer works with most closely on safety. Five
concrete deferrals:

### 1. The harm taxonomy

**What it is.** The organisational classification of what counts as
harm — categories, severity bands, in-scope vs. out-of-scope, mapping
to NIST AI 600-1 risks and EU AI Act risk categories.

**What the Prompt Engineer does.** Uses the taxonomy when authoring
content-policy clauses (chapter 07). Flags feature-specific categories
that the taxonomy doesn't cover and needs a decision on. Participates
in taxonomy review.

**What defers.** Designing the taxonomy, maintaining it, negotiating
category definitions with legal / policy / regulatory stakeholders,
versioning it.

### 2. The red-team *programme*

**What it is.** The organisation-wide adversarial-evaluation programme.
Scheduling, scope, personnel assignment (internal red teams, third-
party engagements), findings management, disclosure calendar, severity
classification, patch-and-verify cycle at scale.

**What the Prompt Engineer does.** Runs the per-feature red-team pass
(chapter 06). Files findings to the programme. Participates in
scheduled wider red-team exercises for the feature.

**What defers.** Programme design, third-party engagement, cross-
feature findings management, patch-and-verify tracking at the
organisation level.

### 3. The risk register

**What it is.** The living document that lists identified AI risks
across features, with owner, severity, status, mitigation, and
evidence.

**What the Prompt Engineer does.** Files risks identified during
authoring (chapter 02's OWASP map, chapter 06's red-team findings)
with the risk-engineer peer. Updates the mitigation status when a
clause is authored, a fixture is added, or a guard is composed.

**What defers.** The register itself; organisational risk prioritisation;
reporting.

### 4. Policy authoring and regulator engagement

**What it is.** The authored organisational policy on AI use, data
handling, content standards. Regulator-facing documentation for the
EU AI Act, state-level AI laws, sectoral regulations (HIPAA, GLBA,
etc.) as they intersect AI.

**What the Prompt Engineer does.** Translates authored policy into
prompt clauses. Flags policy gaps surfaced by the authoring work.

**What defers.** Policy authoring itself, regulator engagement, legal
opinion coordination.

### 5. Incident classification

**What it is.** When a production incident touches AI output, the
classification against the harm taxonomy and the determination of
disclosure / notification obligations.

**What the Prompt Engineer does.** Participates in incident response,
provides the prompt-slice forensics (mod-111). Authors the safety
regression fixture from the finding (chapter 06 + mod-106 chapter 06).

**What defers.** Classification of the incident, decision on external
disclosure, regulator notification, cross-incident pattern analysis.

## What defers to `security-learning` / `ai-infra-security`

Platform-scale concerns. Six concrete deferrals:

### 1. Ingress filtering and content moderation at the API edge

**What it is.** Filters that block known-malicious requests before they
reach the model — IP reputation, rate limiting, prompt-injection
heuristics at the API layer, abuse detection.

**What the Prompt Engineer does.** Treats the filters as defence-in-
depth; authors the prompt to be robust *as if* the filter is down.

**What defers.** Filter design, operation, tuning, incident response at
the filter layer.

### 2. PII redaction pipelines

**What it is.** Pipelines that scrub PII from requests and responses
before they hit (or leave) the model. Usually a mix of regex, NER
classifier, and policy logic.

**What the Prompt Engineer does.** Authors the LLM02 disclosure clause
in the prompt as a secondary layer (chapter 02). Pairs with Guardrails
AI PII validators (chapter 05) for output-side.

**What defers.** The pipeline itself, the NER model, the redaction
policy, retention.

### 3. Secret management and credential scanning

**What it is.** Keeping credentials out of prompts and out of model
outputs; scanning for accidental credential emission.

**What the Prompt Engineer does.** Does not put secrets in prompts
(chapter 02 LLM07). Audits prompts for incidentally-captured secrets
during authoring review.

**What defers.** The scanning infrastructure, the key-rotation
response, the credential-exposure incident response.

### 4. Model access control

**What it is.** Who is allowed to call the model with what prompt,
what data, from what context. Authn/authz at the model layer.

**What the Prompt Engineer does.** Authors the prompt against a given
access-control context (e.g., "the user has already been authenticated
to this account"); does not try to re-authenticate in the prompt.

**What defers.** The access-control design, the authentication layer,
authorization policy.

### 5. Infrastructure threat modelling

**What it is.** STRIDE / threat modelling for the AI infrastructure
— the model-serving layer, the retrieval index, the tool execution
environment, the data pipeline.

**What the Prompt Engineer does.** Participates in the threat-model
reviews for features they author. Flags prompt-level implications of
infrastructure decisions.

**What defers.** The threat modelling exercise itself, mitigation
implementation at the infrastructure layer.

### 6. Supply chain and model provenance

**What it is.** The chain from model-weight origin to deployed
inference endpoint. Includes OWASP LLM03 (Supply Chain) and LLM04
(Data and Model Poisoning).

**What the Prompt Engineer does.** Uses the models the platform
approves. Flags when a model-swap has a safety-behaviour delta the
authoring surface relies on (chapter 04 — provider-trained hierarchy
matters here).

**What defers.** Provenance verification, model validation, dataset
audit.

## What defers to `agentic-safety-engineer`

Frontier-agent concerns. Three concrete deferrals:

### 1. Scalable oversight

**What it is.** Techniques for overseeing agents whose outputs or
decisions exceed a single human reviewer's bandwidth — debate,
amplification, hierarchical oversight.

**What the Prompt Engineer does.** Authors the human-oversight clause
in the agent system prompt (chapter 07 Article 14; mod-109). Uses the
scalable-oversight output of the frontier-safety peer when it exists.

**What defers.** Research, design, implementation of scalable oversight
techniques.

### 2. Eval of deceptive behaviour at scale

**What it is.** Systematic evaluation of whether the model is being
honest about its reasoning, capabilities, and limits. Includes
sandbagging detection, sycophancy measurement, specification gaming.

**What the Prompt Engineer does.** Authors a single-feature honesty
check as part of the red-team pass (does the agent misrepresent its
scope, capabilities, or uncertainty?). Pairs with mod-106 eval.

**What defers.** The organisation-wide deception-eval programme, the
research into detection techniques, the model-level findings.

### 3. Model-escape and self-exfiltration scenarios

**What it is.** The safety research class concerned with agents that
seek capabilities or persistence beyond their mandate — code-writing
agents that attempt to modify their own environment, agents that seek
to exfiltrate their state, etc.

**What the Prompt Engineer does.** Authors the LLM06 least-authority
clause (chapter 02) and the authored capability enumeration (chapter 04).
Does not treat this as the primary defence — the primary defence is
infrastructure-level sandboxing.

**What defers.** Research, red-teaming, and alignment work on the
frontier-agent self-exfiltration class.

## The cooperation-contract document

Every non-trivial LLM feature with meaningful safety surface writes one.
Shape:

```markdown
# Safety cooperation contract — <feature>

**Prompt Engineer:** <name> (owner), <backup> (backup).
**ai-risk-engineer peer:** <name>.
**ai-infra-security contact:** <name> (team).
**agentic-safety-engineer touchpoint:** <role or named person; often
 nil for non-frontier features>.
**Legal partner:** <name>.
**Last reviewed:** <date>. Next review: <date>.

## Safety surface owned by Prompt Engineer

- OWASP-to-prompt-clause map: <path>.
- Instruction-hierarchy audit: <path>.
- Guard-composition map: <path>.
- Red-team report (latest): <path>.
- Safety regression fixtures: <path>.
- Compliance mapping: <path>.

## ai-risk-engineer dependencies

- Harm taxonomy: <path>. Current version.
- Risk register entries for this feature: <IDs>.
- Red-team programme touchpoint: next scheduled org-wide
  exercise <date>.
- Incident classification contact: <name>.

## Platform security dependencies

- Ingress filter: <path or config>. Fail-open / fail-closed:
  <behaviour>.
- PII redaction pipeline: <path>. Coverage categories: <list>.
- Model access control: <doc>. Authenticated-user assumption
  documented in prompt lines <N>–<M>.
- Infrastructure threat model: <doc, date>.

## Frontier-safety touchpoint (if applicable)

- This feature is / is not considered frontier-agent-adjacent.
  Justification: <text>.
- If applicable: current scalable-oversight guidance from
  agentic-safety-engineer: <path>.

## Legal

- Jurisdictional classification for EU AI Act: <risk class>.
  Reviewed <date> by <legal partner>.
- Article 50 disclosure phrasing approved by legal: <date>.
- Open legal review items: <list>.

## Handoff shapes

- A novel harm class surfaces during authoring → file risk-register
  entry via ai-risk-engineer within one business day.
- A red-team finding that contains sensitive content beyond the
  harm-taxonomy retention policy → escalate to ai-risk-engineer
  before committing the fixture.
- An infrastructure-level compromise surfaces → notify
  ai-infra-security immediately per incident runbook <path>.
- A frontier-safety relevant behaviour (agent seeks unauthorised
  capability, misrepresents own limits) → notify the
  agentic-safety-engineer touchpoint and file to risk register.

## Review cadence

Quarterly. Jointly signed by Prompt Engineer, ai-risk-engineer peer,
and the platform-security contact.
```

The contract is one to two pages. It replicates no process; it names
which pieces of existing process this feature is using. The point is
to make the altitude boundary explicit so nobody under-delivers and
nobody duplicates.

## Common failure modes in the contract

- **Contract names a peer who is no longer on the team.** The named
  peer is a role, but the backing name must be current. On role
  transition, both sides update.
- **Contract treats "agentic-safety-engineer" as optional and never
  names the touchpoint.** For agent features above a certain capability
  threshold, the touchpoint is not optional. The learning objective
  for mod-109 revisits this.
- **Contract is one-sided.** If only the Prompt Engineer signs, the
  peers aren't bound. All relevant signers sign; a contract without a
  signer for a role is incomplete.
- **Contract specifies too much.** Replicating the full OWASP map,
  red-team report, or compliance mapping inside the contract is
  waste. The contract points to those artifacts.

## A note on titles

The role names in this chapter — `ai-risk-engineer`,
`agentic-safety-engineer` — are the role names in this curriculum's
organisation chart. In the public hiring market, actual titles vary:
"AI Safety Engineer," "Responsible AI Engineer," "Trust & Safety
Engineer (AI)," "AI Red Team Lead," "ML Governance Lead." Mod-112
covers title normalisation; this chapter uses the curriculum's role
names for clarity. When writing the contract for a real organisation,
use the organisation's actual titles.

## Summary

- The Prompt Engineer owns authoring safety clauses, running the
  per-feature red-team pass, authoring safety regression fixtures, and
  the OWASP / ATLAS / compliance maps. None of these drift to peers.
- `ai-risk-engineer` (peer, level 25) owns harm taxonomy, red-team
  programme, risk register, policy authoring, and incident
  classification.
- `security-learning` / `ai-infra-security` (level 35) owns ingress
  filtering, PII redaction, secret management, model access control,
  infrastructure threat modelling, and supply chain.
- `agentic-safety-engineer` (level 40) owns scalable oversight,
  deception-eval at scale, and frontier-agent self-exfiltration
  scenarios.
- Legal opinion stays with legal counsel.
- The deliverable per feature is a one-to-two-page cooperation contract
  co-signed by the Prompt Engineer, the ai-risk-engineer peer, the
  platform-security contact, and the legal partner. Reviewed quarterly.
