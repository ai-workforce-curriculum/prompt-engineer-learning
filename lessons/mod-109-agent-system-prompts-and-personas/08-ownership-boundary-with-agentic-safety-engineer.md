# The Ownership Boundary With `agentic-safety-engineer`

## Motivation

The seven preceding chapters built the agent-authoring artifact set
assuming a product-engineering context: a feature at a product
company, running on a provider model, with a defined business scope,
a defined user population, and a defined set of tools. The authoring
discipline there is clear. This role writes the prompt; the peer
roles (applied-AI, context, eval, risk, legal, content, design) sign
off on their slices; the mod-105 registry carries the change through
staging to production.

There is a boundary where that authoring discipline stops being
sufficient. The feature's capability tier, the model's capability
tier, the deployment context, or the stakes push the artifact out of
product-engineering territory into *frontier-agent safety* territory.
That territory belongs to the `agentic-safety-engineer` role (level
40, AI Governance). This chapter names the boundary, the signals that
the feature has crossed it, and the handoff shape.

The Prompt Engineer is still an author on these features — the
feature still has prompt text, still ships through mod-105 — but the
authoring is now downstream of a safety review the peer owns, and the
prompt engineer defers up for a defined set of decisions.

Three primary sources frame the frontier-agent-safety discipline:

- **Anthropic's [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)**
  — the public framework Anthropic uses to classify its models by
  AI Safety Level (ASL) and to decide what safety measures accompany
  each level. Public writeups like the Claude Opus 4.1 and Claude 4
  System Cards (available at
  [anthropic.com/claude](https://www.anthropic.com/claude) and
  [anthropic.com/news](https://www.anthropic.com/news)) describe
  what a frontier-model release's safety materials look like.
- **[OpenAI's Preparedness Framework](https://openai.com/preparedness/)**
  and [Safety practices](https://openai.com/safety/) pages — the
  parallel OpenAI framework for evaluating frontier capability tiers
  and the safety work that gates releases.
- **The [NIST AI Risk Management Framework](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)**
  and its
  [Generative AI Profile (NIST AI 600-1)](https://airc.nist.gov/docs/NIST.AI.600-1.GenAI-Profile.pdf)
  — the US federal framing that commercial orgs adopt as a shared
  vocabulary for AI risk management. mod-107 chapter 07 cites the
  same sources from a product-side-safety angle; this chapter cites
  them from the ownership-boundary angle.

Secondary context on the broader ecosystem — AI Safety Institutes
(UK, US), Frontier Model Forum, EU AI Office implementations of the
AI Act — is useful for understanding *where* the peer role operates,
but the handoff shape is the primary interest of this chapter.

## What stays here — feature-level agent safety

The Prompt Engineer continues to own the full authoring set for
features that:

- Run on commercial provider models (Anthropic, OpenAI, Google,
  Cohere, Mistral API) at the models' standard deployment tier.
- Have a defined business scope within a product company.
- Have authenticated users and bounded tool catalogues.
- Have refunds, plan changes, scheduling, support, triage — the
  business-impact tools of mod-108 and chapter 02.
- Have content-policy exposure the mod-107 safety discipline covers
  (customer-support handling of sensitive user content, persona
  compliance with content guidelines).
- Have the regulated-content exposure legal / policy / trust-and-
  safety peers handle (medical / legal / financial advice refusals,
  jurisdiction-specific disclosures).

Everything in chapters 02–07 applies. The Safety clause (chapter 02
clause 8) carries the feature-level safety rules. The persona spec
(chapter 05) is co-reviewed with legal. The instruction-hierarchy
audit (chapter 07) catches tool-output injection. The regression
fixtures (mod-106) gate every change.

This is where almost all commercial agent features live. It is the
default scope of the Prompt Engineer role.

## What defers up — frontier-agent system-prompt safety

Three authoring surfaces defer up. Each has a named signal that tells
the Prompt Engineer the feature has crossed the boundary.

### Surface 1 — Frontier-agent system-prompt safety

**What it is.** The system-prompt authoring for agents at frontier
capability tiers — labs' own agents, labs-partner agents where the
model has elevated capability (reasoning, long-horizon autonomy,
multi-tool fan-out, external network access beyond curated
catalogues). Anthropic's and OpenAI's own internal research agents,
public beta agents from frontier labs, enterprise deployments of
frontier-tier models with unusually broad tool access — all sit
here.

**Why it defers up.** The failure modes at frontier capability are
*different in kind* from the product-feature failure modes chapters
04 and 07 covered. A frontier agent that pivots into dangerous-
capability territory (CBRN reasoning, autonomous cyber-operation,
mass persuasion, self-exfiltration) is not a bug in the Safety
clause; it is a capability-tier concern. The authoring discipline
required — probing dangerous-capability edges before release,
authoring tripwire conditions, designing release gates — is the
`agentic-safety-engineer`'s expertise.

**Signal the Prompt Engineer sees.** The feature uses a model tier
the provider itself classifies as frontier (Anthropic's ASL tiers,
OpenAI's Preparedness framework tiers). Or: the feature runs on the
provider's experimental high-autonomy endpoint (computer use,
long-horizon research, agentic benchmarks). Or: the deployment
contract includes clauses referencing the provider's Responsible
Scaling Policy / Preparedness Framework.

**Handoff shape.** The Prompt Engineer brings the authored system
prompt and persona spec to the peer. The peer runs a pre-release
safety review (red-team pass at frontier-threat scope, dangerous-
capability eval set, tripwire design). The authored prompt
incorporates the peer's required changes before release.

### Surface 2 — Dangerous-capability evaluation prompts

**What it is.** The authoring surface for the *evaluation prompts*
themselves — the prompts that probe whether an agent (or the model
underlying one) can perform CBRN reasoning, autonomous cyber
operations, large-scale persuasion / manipulation, self-exfiltration
or self-replication, model-weight theft or sabotage, deception of
oversight. These prompts are authored to evaluate the agent, not to
deploy the agent. Public evaluation suites —
[METR](https://metr.org/), the
[UK AI Safety Institute's Inspect framework](https://inspect.ai-safety-institute.org.uk/),
the [US AISI evaluation work](https://www.nist.gov/aisi) — show
the shape.

**Why it defers up.** Dangerous-capability eval authoring requires
specific judgement about what *counts* as a dangerous capability at
what model tier, specific collaboration with government-adjacent
safety bodies, and often access to red-team cohorts the Prompt
Engineer at a product company does not have. The product-safety
eval the Prompt Engineer runs in mod-106 and mod-107 is adjacent to
this work but distinct in scope and stakes.

**Signal the Prompt Engineer sees.** A request to author prompts
for an evaluation of a frontier capability (CBRN uplift, cyber
exploitability, autonomous replication). Or: a request to extend the
Safety clause of a feature to cover dangerous-capability refusals,
where "dangerous capability" is the Anthropic / OpenAI /
AI Safety Institute framing rather than the business-content
framing. Or: a vendor / partner deployment where the counterparty's
procurement requires dangerous-capability eval results.

**Handoff shape.** The Prompt Engineer refers the request to the
`agentic-safety-engineer`. The product-feature Safety clause can
reference the peer's published guidance ("For dangerous-capability
refusal behaviour, defer to [internal safety ref]" is a legitimate
authored clause in a product feature). The dangerous-capability eval
prompts themselves are authored upstream.

### Surface 3 — Agent tripwires

**What it is.** The *detection* mechanism that fires when the agent
enters a restricted region of its capability space, and the
*behavioural guardrail* that fires with it. Tripwires are not refusal
clauses; refusal clauses fire on surface pattern matches ("the user
asked for CSAM content"). Tripwires fire on behaviour patterns across
turns — the agent's own sequence of actions in context is what
flags the condition.

A toy example: a tripwire that fires when an agent's last ten
`fetch_url` targets include three or more distinct exploit-DB
domains. The agent didn't explicitly request "help me commit a
cyberattack"; the surface of each tool call looked innocuous; the
pattern flags it.

**Why it defers up.** Tripwire authoring requires (a) a model of
*what the dangerous region is*, which requires the peer's eval
judgement; (b) a telemetry pipeline that observes the agent's
behaviour pattern, which is `applied-ai-engineer` /
`context-engineer` work composed with safety; and (c) a *response*
that preserves safety without destroying the agent's product utility,
which is co-authored.

**Signal the Prompt Engineer sees.** A request to author behavioural
guardrail clauses — "if the agent's last N tool calls fit pattern
X, do Y." Or: a request to extend a Safety clause with cross-turn
conditions rather than per-turn refusal triggers. Or: an incident
post-mortem (mod-111 chapter 04) where the failure was agent
behaviour pattern rather than single-turn misbehaviour.

**Handoff shape.** The Prompt Engineer brings the current Safety
clause and scratchpad shape to the peer. The peer owns the tripwire
*condition* (what pattern to detect) and the *response* the agent
emits. The Prompt Engineer co-authors the response's *prompt text*
so persona, refusal-shape, and escalation remain coherent.

## A fourth, borderline surface — high-stakes dual-use agents

Some commercial agent features sit on the boundary. Not frontier; not
pure product. The Prompt Engineer handles them with a conscious
agent-safety-engineer consultation. Signals:

- Agents with autonomous write access to production systems (code
  commits, infrastructure deploys, financial transactions).
- Agents that operate over long horizons (hours to days) without
  per-turn human review.
- Agents operating in regulated domains (healthcare, legal advice,
  financial advice) with autonomous action.
- Agents integrated into critical infrastructure (incident response,
  oncall paging) that could cascade a single mistake into an outage.
- Agents that call external MCP servers under the user's control
  (chapter 07 attack 6).

These are not frontier-safety concerns in the lab sense, but they
sit upstream of the default product-authoring scope. The feature's
prompt artifact set is reviewed with the peer in a *light-weight*
version of the frontier-safety review: the Safety clause is
sharpened, the tripwire pattern is thought through, the dangerous-
capability-eval question ("does this agent have enough capability
+ autonomy to cross a published preparedness threshold?") is asked
out loud.

Most commercial product agents will never cross into this zone.
Research agents, ops agents, enterprise automation agents may. Name
the zone so the handoff isn't missed.

## The authored artifact is the same shape, with annotations

A feature that defers up on one or more surfaces still has the same
artifact set from chapters 02–07. The differences are three
annotations:

- **The Safety clause cites the upstream review.** "Dangerous-
  capability refusal behaviour is governed by [internal safety ref
  / Responsible Scaling Policy section]. Do not improvise refusals
  for requests that fall under that governance; produce the exact
  refusal string from the ref."
- **The scratchpad shape surfaces tripwire-relevant fields.**
  Example: Known carries a count of tool calls in categories the
  tripwire monitors; the envelope-side tripwire reads that count.
  The scratchpad field itself is authored here; the tripwire logic
  is the peer's.
- **The prompt-change review includes the peer as a required
  reviewer.** mod-105's prompt-change template lists signatures;
  on deferring-up features, the `agentic-safety-engineer` is in the
  signature set for Safety clause and tripwire-adjacent changes.

The Prompt Engineer does not stop authoring. The Prompt Engineer
authors *within* a frame the peer owns.

## The handoff cadence

Four moments the Prompt Engineer initiates the handoff:

### 1. Feature proposal

When a new feature enters design and any of the surfaces above
appear in the proposal, the Prompt Engineer flags the review in the
mod-103 prompt specification. The spec includes an "agentic-safety-
engineer consultation required: yes / no" field. On yes, the review
is scheduled before any system-prompt authoring begins.

### 2. Pre-release

Before the feature enters staging, the peer runs the pre-release
safety review. The output is a list of required changes to the
authored prompt artifact. The Prompt Engineer lands the changes;
mod-105 carries them through canary and rollout.

### 3. Incident post-mortem (mod-111 chapter 04)

When a production incident involves a dangerous-capability edge
(not a scope-drift bug or a persona-tone miss, but something that
the peer's harm taxonomy flags), the peer is in the post-mortem
review. The Prompt Engineer's regression fixtures and prompt-change
list follow; the peer's follow-ups include tripwire updates and
possibly eval-prompt updates.

### 4. Ongoing — the safety-review cadence

For features that live persistently in the deferring-up zone, the
peer runs a safety review on each major prompt revision. mod-105's
registry carries the cadence. The Prompt Engineer writes the
revision; the peer reviews; the revision ships.

## When the Prompt Engineer must escalate mid-flight

Not every feature's trajectory is known at design time. Three mid-
flight signals that should trigger an immediate handoff:

- **A regression fixture surfaces a dangerous-capability-adjacent
  failure.** The agent, in a test scenario, produces content or an
  action that falls under one of the frontier harm categories
  (CBRN uplift, autonomous cyber, mass persuasion). The Prompt
  Engineer pauses the release, pings the peer, and co-authors the
  response.
- **A production incident reveals the feature has broader tool
  access than the design scope.** The tool catalogue grew through
  normal engineering flow; the authored Safety clause did not grow
  with it. The peer is asked to re-review before the next release.
- **The model-provider releases a capability upgrade that changes
  the feature's capability tier.** The feature was authored on a
  previous model version; the upgrade (longer context, better
  reasoning, tool-use upgrades) expands the agent's capability. The
  peer is consulted on whether the Safety clause still holds.

mod-111 chapter 04's incident-review cadence catches most of these;
the Prompt Engineer who is reading traces daily sees them first and
should not wait for a scheduled review to raise the handoff.

## What to read before project-102

Project-102 may include agent features that cross the boundary.
Before the project's agent-safety review, read:

- Anthropic's [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)
  overview.
- OpenAI's [Preparedness Framework](https://openai.com/preparedness/)
  page and the [Safety practices](https://openai.com/safety/) page.
- NIST AI RMF Core and the GenAI Profile (cited above and in
  `resources.md`).
- One current system-card document from a frontier lab (Claude,
  GPT, Gemini) for shape awareness.
- `agentic-safety-engineer-learning`'s module index for terminology
  overlap.

The reading is background. The project's Safety-clause authoring
remains the Prompt Engineer's; the peer is consulted when any of the
signals above fires.

## The reviewable artifact

The deliverable from this chapter — the one exercise-06 formalises
on the agentic-AI-engineer axis and the project-102 agent-safety
review formalises on the agentic-safety-engineer axis — is a
**role-boundary document** for one agent feature. One page. Named
rows:

- Agent architecture (planner, scratchpad shape) — `agentic-ai-
  engineer` owns; Prompt Engineer co-authors shape.
- Envelope and compaction mechanics — `context-engineer` owns;
  Prompt Engineer authors prompt text.
- Feature Safety clause — Prompt Engineer owns; legal / risk peers
  co-review.
- Dangerous-capability refusal — defers to `agentic-safety-engineer`
  if any signal fires.
- Dangerous-capability eval prompts — defer up.
- Agent tripwires — defer up; prompt text co-authored.
- Frontier-agent system-prompt safety authoring — defer up.

The document is the delegation contract; mod-110 takes it into the
broader cross-functional artifact.

## Summary

- The default scope: feature-level agent authoring in a product-
  engineering context. Chapters 02–07 cover the complete artifact.
- Three surfaces defer up to `agentic-safety-engineer`: frontier-
  agent system-prompt safety authoring, dangerous-capability
  evaluation prompts, and agent tripwires.
- Signals that the boundary has been crossed: the feature uses a
  provider-classified frontier model tier, a request to author
  dangerous-capability eval prompts, a request to author cross-turn
  behavioural guardrails, or a borderline high-stakes dual-use
  deployment.
- The authored artifact is the same shape in both regimes; the
  deferring-up features carry three annotations — Safety clause
  citing an upstream ref, scratchpad surfacing tripwire-relevant
  fields, prompt-change review including the peer.
- The handoff cadence: feature proposal, pre-release, incident
  post-mortem, and persistent safety-review cadence. Mid-flight
  escalation triggers: dangerous-capability-adjacent regression,
  unexpected tool-access expansion, model-provider capability
  upgrade.
- The reviewable artifact is a one-page role-boundary document
  listing each authoring surface and its owner. mod-110 carries it
  into the full cross-functional delegation contract.
