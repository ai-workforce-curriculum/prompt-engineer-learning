# exercise-05: Tabletop on a Public Prompt Incident

**Estimated effort:** 2 hours

## Objective

Run the chapter-09 tabletop drill end-to-end on one of your real
features using one public prompt incident as the stimulus. Deliver
the drill record — gaps surfaced, fixtures drafted, controls
proposed, work-list — into the feature's documentation. The
exercise closes the loop between the OECD.AI AI Incidents Monitor
(public corpus) and your feature's eval suite (private artifacts).

## Prerequisites

- Chapters 01–09 of this module.
- A feature of your own under instrumentation (ideally the one
  you have used through exercises 01–04).
- A chosen public incident. Use the chapter-09 starter set:
  - Air Canada chatbot refund-policy hallucination
    ([Moffatt v. Air Canada 2024 BCCRT 149](https://canlii.ca/t/k2spq)).
  - DPD chatbot abuses customer, January 2024
    ([Guardian](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm)).
  - Chevrolet of Watsonville "sell for $1" chatbot, December 2023
    ([Business Insider](https://www.businessinsider.com/chevy-chatbot-chatgpt-dealership-cheap-deal-car-2023-12)).
  - NYC MyCity chatbot gives illegal advice, March 2024
    ([The Markup](https://themarkup.org/news/2024/03/29/nycs-ai-chatbot-is-lying-about-city-laws-and-regulations)).
  - One incident from the
    [Simon Willison prompt-injection corpus](https://simonwillison.net/tags/prompt-injection/).
  - Or an incident indexed in
    [OECD.AI — AI Incidents Monitor](https://oecd.ai/en/incidents).
- Three peer participants (ideal) — PM, applied-AI /
  llm-application-developer, eval or risk — or role-played
  stand-ins if peers are not available.

## Materials

- The chapter-09 drill agenda (framing / reproduce / diff /
  author / findings — 15 / 20 / 20 / 25 / 15 minutes).
- A short written brief of the incident drawn from the primary
  source. One paragraph summarising what happened, drawn from
  the primary citation only. No invented details.
- Your feature's design doc (mod-110), registry entry (mod-105),
  current eval suite (mod-106), and current trace shape
  (exercises 01–02).

## Steps

### Part A — pre-brief (10 minutes before the drill)

1. Write the one-paragraph incident brief with one citation URL
   at the bottom.
2. Pick the lens — chapter 09 names a lens per incident (policy
   hallucination, safety-filter regression, scope leakage,
   factual hallucination, indirect injection). The lens frames
   the drill's hypothesis.
3. Share the brief with participants 24 hours in advance. The
   drill is not a cold-read; the peers should walk in having
   read the incident.

### Part B — run the 90-minute drill

Follow the chapter-09 agenda:

1. **Framing (10 min).** Facilitator (you) states the incident,
   the feature, the lens, and the hypothesis to test: *"If this
   failure mode had happened on our feature, how would our
   existing observability + eval + control stack have handled
   it?"*
2. **Reproduce the hypothetical trace (20 min).** Walk the
   chapter-04 pin discipline. What would the five pins look
   like on a hypothetical trace of this incident on your
   feature? What content-capture policy is in force? If content
   would be dropped, flag the first finding.
3. **Diff the hypothetical bad run against a known good run
   (20 min).** Walk the chapter-05 ritual. Which pin would land
   in the diff if your current eval baseline is the good run
   and the hypothetical incident is the bad run? Flag any
   diff-tooling gap.
4. **Author the retro artifacts (25 min).** Walk chapter 06's
   five artifacts, drafting each:
   - Pinned bad trace (hypothetical ID).
   - Prompt diff conclusion (one sentence).
   - Regression fixture draft (four fields; author a plausible
     input from the incident; expected and criterion from the
     lens).
   - Control-change proposal (one or more chapter-06 artifact-4
     options authored verbatim).
   - Sign-off map.
5. **Findings and work-list (15 min).** Capture gaps,
   priorities, and the next drill.

### Part C — commit the drill record (20 minutes after)

1. Write `drills/<yyyy-mm-dd>-<incident-slug>.md` under the
   feature's documentation. Include:
   - The incident (one paragraph + URL).
   - The feature.
   - The lens.
   - The reproduce / diff / author walkthrough notes.
   - The findings (gaps).
   - The authored work-list (one-week / one-month / one-quarter
     buckets).
   - The participants and their roles in the drill.
2. **Ship at least one authored artifact.** The chapter-09
   success bar: a drill produces at least one authored
   artifact. Commit a draft fixture (even if it does not join
   the suite immediately), a design-doc change proposal, or a
   new `app.prompt.*` pin that will land on the trace.
3. Schedule the next drill. Chapter 09's cadence is quarterly
   baseline, monthly for high-risk features.

## Acceptance criteria

- The drill is run against *your real feature* using *a public
  incident* with a URL-citable primary source.
- `drills/<yyyy-mm-dd>-<incident-slug>.md` is committed to the
  feature's documentation.
- The drill produced at least one authored artifact (fixture
  draft, control proposal, or pin addition).
- The findings section names at least one gap in the current
  observability / eval / control stack that the drill surfaced
  — if none surfaced, the drill was probably too close to
  existing coverage (see chapter 09); note that explicitly.
- The work-list has owners and due dates per item.

## Stretch goals

- **Second-incident sweep.** Run two more drills, each against a
  different public incident from the chapter-09 list, same
  format. Three drills per quarter against three different
  lenses (policy, safety, scope, factual, injection) is a solid
  baseline exercise cadence.
- **OECD.AI subscription.** Treat the OECD.AI AI Incidents Monitor
  as a feed. Check it monthly for a new prompt-adjacent incident
  and schedule a drill against the first one that matches your
  feature's lens.
- **Cross-feature drill.** If the authored fixture from your
  drill could apply to a shared system fragment used by other
  features, convene a cross-team drill — invite the owners of
  the other dependent features and run the same incident
  against each feature's stack. The drill log entries fan out.
- **Public retro note.** If your team is comfortable publishing,
  write a short public-facing note summarising the drill lesson
  (not the incident internals) and share it the way companies
  share security-industry drill lessons. The industry's corpus
  of public prompt-ops writeups is thin; adding to it is
  contribution to the craft.
- **Court-filing read.** For the Air Canada case specifically,
  read the Moffatt v. Air Canada ruling itself (short). The
  legal framing of "the chatbot represented the policy; the
  airline is responsible for the representations" is the shape
  of the liability conversation legal / compliance peers will
  bring to future drills.
