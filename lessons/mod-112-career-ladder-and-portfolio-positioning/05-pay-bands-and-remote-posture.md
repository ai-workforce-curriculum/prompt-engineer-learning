# Pay Bands and Remote Posture — A Research Framework

## Motivation

The two axes that candidates routinely most want pinned down — compensation and remote posture — are the two axes that change the fastest in the public market. By the time a static curriculum writes a number down, the number is stale. This chapter deliberately does *not* assert specific pay bands for 2026. Instead it gives you the framework to resolve both axes against **live postings on the next research cycle**, so that the resolution is current when you do it rather than frozen at authoring time.

The learning objective wording for this module is explicit on this point: *"Reconcile pay bands and remote posture using the live-posting evidence surfaced on the next research cycle; this cycle leaves pay-band claims to live research."* This chapter respects that constraint.

## Why this cycle leaves pay-band claims to live research

Three reasons:

1. **Pay bands move faster than curriculum cycles.** Bands shifted sharply in 2023–2024 as the AI-talent market inflated, again in 2025 as companies reset expectations, and will shift again by the time you read this. A printed number loses relevance in months.
2. **Dispersion is enormous.** The same titled role at two companies in the same city can differ by 2× or more on total compensation. A single point estimate hides the dispersion, which is where the decision-relevant information lives.
3. **Jurisdiction and disclosure rules differ.** Several US states (California, Colorado, New York, Washington, Illinois among others, with wider adoption by 2026) require disclosed pay bands on job postings; most other jurisdictions do not. The right data source and the right band shape depend on where the job is.

The curriculum therefore teaches the *method* for resolving compensation and remote posture, not the *numbers*.

## The research framework

Follow the five steps in order. Each step is reusable each time you re-run the research (quarterly if actively looking, yearly as a maintenance habit).

### Step 1 — Fix the cohort

Decide which cohort of postings your target role sits in. Reusing chapter 01's classifier:

- Which segment (A/B/C/D — frontier labs / AI-native product / mainstream applied-AI / prompt-ops vendor)?
- Which title shape (Prompt Engineer, Senior / Staff Prompt Engineer, Prompt & Context, Applied AI (Prompting), AI Content Engineer, MTS — Prompting)?
- Which level (30 specialist, 35+ senior/staff, 40+ lead/principal)?
- Which geography / remote posture (US-only in-office; US remote; EMEA; APAC; global remote)?

Without a fixed cohort, the pay-band question is meaningless — you are asking "what does the market pay" for a role that spans 4× in compensation.

### Step 2 — Collect the postings

Pull a sample of 20–40 live postings matching the cohort. Sources to consider:

- Company careers pages directly (the gold standard — no intermediary).
- [LinkedIn Jobs](https://www.linkedin.com/jobs/).
- [Hacker News "Who's Hiring" threads](https://news.ycombinator.com/submitted?id=whoishiring).
- [AI-specific job boards](https://www.aijobs.ai/) — treat as leads, verify against the company page.
- [Levels.fyi](https://www.levels.fyi/) — useful for level mapping at larger companies but biased toward tech-dense roles.

For each posting, capture:

- Company name, team name.
- Posted title and any level qualifier (senior / staff / principal / MTS).
- Posted pay band if disclosed; otherwise record "not disclosed."
- Remote posture: fully remote, hybrid (days / week), in-office (city), remote within a country, globally remote.
- Named peer roles (which usually appear in the "you'll work with" section).
- Disclosed year-of-experience band (often 3+ / 5+ / 8+).
- Equity posture when disclosed (RSUs, options, token comp, none mentioned).

Keep the sample as a CSV / spreadsheet; the downstream analysis is much easier with structured data than with free text.

### Step 3 — Normalise titles and levels

Different companies use different level names. Normalise to a common frame before averaging anything:

- "Senior Prompt Engineer" at one company may map to L30+ ("senior IC") or L35 ("staff-adjacent IC") depending on the company's internal ladder.
- "Staff Prompt Engineer" usually maps to L35–40; "Principal" or "Distinguished" to L40+.
- "Prompt Engineer" without a qualifier usually maps to L25–30 at larger companies and L30 at AI-native companies.
- Lab titles ("Member of Technical Staff") are internally flat — a lab's MTS can be anywhere from L30 to L45+ depending on tenure and the lab's compensation philosophy.

Levels.fyi is one external reference for company-specific ladders where published; use it as a *lead*, confirm against the posting itself.

### Step 4 — Read the dispersion, not the midpoint

Once normalised, resist the urge to report a single number. Report the *dispersion* — the 10th, 50th, and 90th percentile — and the *shape of the distribution*. Dispersion-relevant signals:

- Pay bands at frontier labs tend to be top-of-market and relatively flat within a level.
- Pay bands at AI-native product companies vary heavily by the company's funding stage and burn.
- Pay bands at mainstream applied-AI teams are usually anchored to the company's existing senior-IC engineering band, with a modest premium.
- Pay bands at tooling vendors are usually anchored to the company's product-engineering band, with an equity-upside focus at early stage.

A narrow dispersion with a high midpoint signals a specific employer segment paying strongly; a wide dispersion signals the cohort mixes sub-segments and your real decision is where *inside* the cohort you target.

### Step 5 — Separate base, equity, and total

In the AI job market, the *equity* fraction of total compensation is often the dispersion-driver — especially at AI-native companies and labs where the equity posture (private stock, tender offers, RSUs with strong refresh cycles, token comp) varies widely.

For each posting that discloses, record base and equity separately. For each that does not disclose, mark total comp as "unknown" rather than estimating. The temptation to fill in a guess is what makes aggregate numbers unreliable; abstain.

Equity liquidity is also segment-dependent:

- Frontier labs: typically RSUs or variants thereof, with tender offers as the primary liquidity path where present.
- AI-native product companies: private stock options (ISOs / NSOs) or RSUs depending on stage; liquidity is uncertain until an exit.
- Mainstream applied-AI teams at public companies: standard public-company RSUs.
- Prompt-ops vendors: private stock options at early stage, transitioning as the company scales.

## Remote posture: a parallel framework

Remote posture has shifted faster than pay bands and is similarly volatile. Research it with the same five-step framework, substituting "remote posture" for "pay band":

### Step 1 — Fix the posture cohort

Decide what you need:

- Fully remote (no office anywhere).
- Remote within a country or region.
- Hybrid at a specific days-per-week policy.
- In-office at a specific city.
- Travel-tolerant vs. no-travel.

### Step 2 — Collect

Scrape the "location" and "remote policy" fields from the same posting sample as pay. Many postings now state the remote policy explicitly in the body ("3 days / week in-office at our SF HQ"; "this role is open to remote candidates in the US, UK, Germany, and Canada").

### Step 3 — Normalise

Translate each posting's stated policy into a short code: `R` (fully remote), `R-REG <region>` (remote within a region), `H-N` (hybrid N days / week), `O-CITY <city>` (in-office at a city). This lets you count distributions cleanly.

### Step 4 — Read the dispersion

Read the posture distribution per employer segment. Segment-level observations to expect (verify against your sample, don't assume):

- Frontier labs tend to cluster around in-office or hybrid at their HQ city.
- AI-native product companies vary widely — some are fully remote, some are in-office-first.
- Mainstream applied-AI teams usually inherit the parent company's existing remote policy.
- Prompt-ops vendors trend remote-first, with hiring often advertised globally.

### Step 5 — Factor the second-order effects

Remote posture interacts with pay in two durable ways:

- **Geography-adjusted pay bands.** Several companies adjust bands by the candidate's location. The headline number is misleading if the employer's policy reduces it for lower-cost-of-living locations.
- **Office-attached benefits.** Signing bonuses, relocation support, in-office perks (meals, commute, housing stipends in a few cases). These do not show in pay bands and can be material.

## What to do with the research output

The point of this research is not to publish an industry report; it is to shape *your* decision. Two concrete uses:

1. **Negotiation posture.** Walk into a compensation conversation with the normalised dispersion for your cohort — not a scraped number but a defensible band you can describe. "My cohort — senior prompt engineer at an AI-native product company, US remote — reads as [10th / 50th / 90th] from my sample of N recent postings; my ask sits at the 60th–70th."
2. **Cohort selection.** If pay dispersion is wide, your choice of which sub-segment to target is where real compensation decisions live, not within-segment negotiation. Research also informs lateral timing — if segment B is paying substantially above segment C for the same craft, that is a data point for chapter 03's lateral decision.

## Auditing your own research

Three tests every time you re-run this:

- **Can you reproduce your sample?** Save the raw postings (PDF or screenshot if the posting is likely to expire) alongside your normalised data.
- **Does the dispersion look stable across re-samples?** If re-pulling a fresh 10 postings shifts the numbers meaningfully, your sample is too small.
- **Are you consistent on base-vs-equity accounting?** The most common analysis error is comparing one posting's base to another posting's total.

## Needs-research markers

Specific numbers for 2026 — median base, median equity, median total, remote-posture distribution per segment — are not written into this chapter by design.

<!-- needs-research: pull live-posting evidence for 2026 pay bands and remote posture for each (title × segment) cohort identified in chapter 01, using the five-step framework above. Produce a normalised dispersion table (10th / 50th / 90th) with a dated snapshot and a link to the raw sample. -->

Exercise-01 of this module asks you to run the research live, which produces this evidence as a learning artefact.

## Summary

- Pay bands and remote posture are the two fastest-moving axes in the Prompt Engineer market; specific numbers for 2026 are intentionally deferred to the next research cycle.
- The method is a five-step framework: fix the cohort → collect postings → normalise titles / levels → read the dispersion, not the midpoint → separate base and equity.
- Remote posture uses a parallel framework; posture and pay interact through geography-adjusted bands and office-attached benefits.
- Use the research output to shape *negotiation posture* and *cohort selection*, not to produce a public report.
- Re-run the research quarterly if active, yearly as a maintenance habit.
