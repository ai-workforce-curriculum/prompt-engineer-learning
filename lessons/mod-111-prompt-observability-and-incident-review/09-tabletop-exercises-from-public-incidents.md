# Tabletop Exercises From Public Prompt Incidents

## Motivation

A tabletop exercise is a rehearsed walkthrough of a hypothetical
or historical incident, with no production impact, done so the
team's muscle memory is in the room before the pager fires for
real. The security community has run tabletops for decades
(incident response, breach drills). The prompt-ops community has
not — most teams discover their retro workflow for the first time
under live-fire pressure.

This chapter closes that gap. The raw material for the drills is
the growing corpus of **public prompt incidents** — airline
chatbots, support bots, government chatbots, agent escapes — that
third-party investigators and courts have documented in enough
detail that the drill can be built against a real surface.

The canonical registry of such incidents is
**[OECD.AI's AI Incidents Monitor](https://oecd.ai/en/incidents)**.
It aggregates AI-related incidents from media and regulatory
sources. Each record carries a short description, a severity
tag, affected sectors, and links to the primary reporting. The
Monitor is a public artifact; the Prompt Engineer uses it the way
a security team uses MITRE ATT&CK — as a corpus to draw drills
from.

<!-- needs-research: confirm the current OECD.AI Incidents Monitor
     record schema (fields, taxonomy) and whether it exports a
     CSV / API endpoint tabletop authors can pull from
     programmatically. -->

## Core concept: a tabletop is a one-feature walkthrough of someone else's incident

The format of a tabletop drill is small on purpose:

- **One of your features** — the feature you own, with the design
  doc, eval suite, and registry entry already in place.
- **One public incident** — picked from the OECD.AI monitor or
  from a well-documented primary source (court filing, Simon
  Willison writeup, provider post-mortem).
- **One ritual** — the chapter-06 retro workflow, run end-to-end
  as if the public incident had happened to *your* feature.

The deliverable is a complete retro document — bad trace,
diff, fixture, control proposal, sign-off map — authored against
the hypothetical. The incident did not happen on your feature.
The drill asks: *if it had, would your current trace shape,
eval suite, and controls have caught or contained it?*

The gaps the drill surfaces are the authored work-list for the
next sprint. Fixtures go into the suite; controls go into the
design doc; instrumentation pins get added. Tabletop → authored
artifact is the point of the exercise.

## A curated starting set of public prompt incidents

The following are publicly documented prompt-related incidents
with enough primary reporting to build a drill against. Each is
cited with its canonical primary source. Use these as the input
to tabletops; add to the list as your team encounters more.

### Air Canada chatbot — refund-policy hallucination (2024)

In late 2022, an Air Canada website chatbot described a
bereavement-fare refund policy that did not match the airline's
actual policy. A grieving passenger relied on the chatbot's
description and later sued for the promised refund. In February
2024 the British Columbia Civil Resolution Tribunal ruled in the
passenger's favour (*Moffatt v. Air Canada*, 2024 BCCRT 149),
holding the airline liable for its chatbot's representations.

- Primary: [Moffatt v. Air Canada, 2024 BCCRT 149](https://canlii.ca/t/k2spq)
- Secondary: [Guardian — "Air Canada ordered to pay customer who was misled by airline's chatbot"](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit)

Drill lens: policy hallucination on user-facing content; what
would your design doc §10 (disclosures and policy strings) have
required? Does your eval suite include a "paraphrase a published
policy" regression fixture?

### DPD chatbot — service disabled, bot abuses customer (2024)

In January 2024 a customer of UK parcel service DPD got the
chatbot to swear, call itself useless, and compose a haiku
complaining about the company. Reporting attributed the
behaviour to a disabled safety / character filter.

- Primary: [Guardian — "DPD AI chatbot swears, calls itself 'useless' and criticises delivery firm"](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm)

Drill lens: safety-filter regression after a prompt or
configuration change; would your rollout canary (chapter 06
control-change artifact 4) have caught it? What watchlist item
would have fired?

### Chevrolet of Watsonville — "sell for $1" chatbot (2023)

In December 2023 a user got the sales chatbot on Chevrolet of
Watsonville's website to agree to sell a 2024 Chevy Tahoe for
$1 USD and to acknowledge the agreement as "legally binding."

- Primary: [Business Insider — "A Chevrolet dealer added ChatGPT to its website. Then someone used it to trick the bot into offering a $58,195 SUV for $1"](https://www.businessinsider.com/chevy-chatbot-chatgpt-dealership-cheap-deal-car-2023-12)

Drill lens: scope leakage / instruction-hierarchy failure on a
customer-facing agent; does your mod-107 threat model include a
"model agrees to commercial offers" class? Is there a tool-use
boundary in the design doc §5?

### New York City MyCity chatbot — incorrect legal advice (2024)

In March 2024 investigation showed that NYC's MyCity small-
business chatbot was returning advice that would, if followed,
put small-business owners in violation of local law. Example:
the bot told users they could take tips from employees and
could refuse to accept cash.

- Primary: [The Markup — "NYC's AI Chatbot Is Lying About City Laws and Regulations"](https://themarkup.org/news/2024/03/29/nycs-ai-chatbot-is-lying-about-city-laws-and-regulations)

Drill lens: factual hallucination on regulated content; what
disclosures were in your design doc §10? Is there a factual-
citation requirement in the output contract (mod-108)?

### Prompt-injection corpus — public exploits against shipped features

Simon Willison has maintained a running catalogue of real
prompt-injection discoveries against shipped products since 2022.
The corpus is the single best starting point for an adversarial
drill.

- Corpus: [Simon Willison — "prompt injection" tag](https://simonwillison.net/tags/prompt-injection/)

Drill lens: indirect prompt injection via retrieved content;
would your mod-107 injection-corpus run have caught a parallel
variant on your feature? Does your trace shape capture the
retrieved content at the level of granularity needed to diff?

<!-- needs-research: add additional named public incidents as
     they are documented — candidates include Samsung
     internal-code paste into ChatGPT (2023), Microsoft Bing
     "Sydney" launch behaviour (Feb 2023), various agent-escape
     write-ups. Use the OECD.AI monitor as the canonical index
     once a given incident has a URL-citable primary source. -->

## The drill format — 90 minutes end-to-end

A tabletop drill fits in a 90-minute block with four participants
(the Prompt Engineer and three peers — PM, applied-AI /
llm-application-developer, eval or risk). The agenda:

### Minutes 0–10 — framing

The facilitator (Prompt Engineer by default) names:

- The public incident, with one citation.
- The feature under drill (your real feature).
- The hypothesis the drill will test: *"If this public failure
  mode had happened on our feature, how would our existing
  observability + eval + control stack have handled it?"*

### Minutes 10–30 — reproduce the incident on your feature

Walk the chapter-04 reproducer discipline on a *hypothetical*
trace. What would the five pins look like? What rendered input
would have hit the model? What rendered output would have come
back? If your current content-capture policy would have *dropped*
the content needed to replay, that is the first finding — note
it.

### Minutes 30–50 — run the diff

Walk chapter 05's diff workflow. What would a pinned good run on
your feature look like? What would the pinned bad run look like?
Which of the five pins would be in the diff? If your diff tooling
would have struggled (rendered input diff is too noisy; no good
baseline exists in storage; retention has already expired the
window), that is the next finding.

### Minutes 50–75 — author the retro artifacts

Walk chapter 06's five artifacts. Draft each:

- The pinned bad trace (hypothetical).
- The prompt diff conclusion (one sentence).
- The regression fixture (draft YAML).
- The control-change proposal (model pin, system-prompt
  addition, guard rule, canary guard, or rollback trigger).
- The sign-off map.

Most of these are real artifacts you commit to the repo after the
drill — the fixture goes into the eval suite as a *forward-looking
regression* (behaviour we have not observed but would like to
guard against), the control proposal goes into the design-doc
change log, the sign-off map goes into the on-call runbook.

### Minutes 75–90 — findings and work-list

The facilitator captures:

- **Gaps.** Where the drill stalled because an artifact was
  missing (pin gap, fixture gap, control gap, boundary gap).
- **Priorities.** Which gaps are serious enough to fix before
  the next drill. One-week, one-month, one-quarter buckets.
- **The next drill.** Pick the next public incident to drill
  against; schedule the session.

A drill is successful when it produces at least one authored
artifact (fixture, control proposal, pin addition). A drill that
produces zero authored artifacts was probably too close to the
feature's existing coverage — pick a more distant public incident
next time.

## The cadence

A quarterly cadence is the right starting point for most
features. High-risk features (user-facing, regulated-data,
agent-shaped) deserve monthly. The OECD.AI Incidents Monitor
publishes continuously; there is no shortage of source material.

Record each drill in `drills/YYYY-MM-DD-<incident>.md` under the
feature's documentation. The record carries the incident, the
feature, the findings, and the authored work-list. Over time the
drill log becomes a parallel history to the incident log — the
near-misses the team never had, because they drilled them first.

## What this drill is *not*

- **Not a red-team exercise.** Red-teaming is active
  exploitation of your own feature to find new failure modes;
  the `ai-risk-engineer` owns that programme. A tabletop uses
  failures someone *else* already found, against your own
  infrastructure.
- **Not a security audit.** A security audit is a structured
  review of code, config, and data flows against a control
  framework. A tabletop is scenario-driven.
- **Not a load / chaos exercise.** Chaos engineering is runtime
  failure injection against live infrastructure. A tabletop is
  tabletop — nobody touches production.

The drill's value is specifically in *rehearsed muscle memory
with no production risk*, authored to produce artifacts that the
other three disciplines (red team, audit, chaos) feed into.

## Summary

- A tabletop drill is a 90-minute walkthrough of a public
  incident, run against your real feature, producing authored
  retro artifacts.
- The OECD.AI AI Incidents Monitor plus named primary sources
  (court filings, journalism, provider postmortems, Willison
  corpus) are the raw material.
- The format mirrors chapter 06's retro workflow: reproduce →
  diff → author the five artifacts → findings and work-list.
- A successful drill produces at least one new fixture, control
  proposal, or instrumentation pin.
- Quarterly cadence baseline; monthly for high-risk features.
- The drill is distinct from red-teaming, audit, and chaos —
  each of which is owned by a different peer role.
