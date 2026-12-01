# exercise-01: Title Cohort And Employer Segment Map

**Estimated effort:** 2 hours

## Objective

Produce a classified map of the public 2026 Prompt Engineer market using *live evidence*: a sample of real postings, each placed in the (title shape × employer segment) grid from chapter 01, with normalised pay / remote data per the five-step framework from chapter 05. The output is the research base you will carry into exercise-03 (lateral path decision tree) and into any real job search.

Reinforces chapter 01 (title cohort and employer segments) and chapter 05 (pay bands and remote posture — research framework). Produces one durable artefact — `notes/01-market-map.md` plus a structured `notes/01-market-map.csv` — that you re-run every time the market shifts.

## Prerequisites

- Finished chapter 01 and chapter 05 of this module.
- A shared-document or spreadsheet tool for the CSV.
- ~90 minutes of uninterrupted job-posting reading time.

## Steps

1. **Fix your cohort.** Open `notes/01-market-map.md` with a one-paragraph statement of the cohort you care about: title shapes (from the chapter 01 table), employer segments (A/B/C/D), level range, geography, and remote posture. If you are undecided between two cohorts, write both; the exercise still works on a wider sample.

2. **Collect a sample of 20–40 live postings.** Pull from at least three distinct sources:
   - Company careers pages for named companies in each of the four segments (chapter 01).
   - A public job board (LinkedIn Jobs, [aijobs.ai](https://www.aijobs.ai/), a Hacker News "Who's Hiring" thread).
   - Direct referrals from your own network if available.

   Save each posting as a PDF or screenshot in `notes/01-postings/`. These will expire; the archived copy is the primary evidence.

3. **Build a structured table.** `notes/01-market-map.csv` with one row per posting and the following columns:
   - `source` (URL + date pulled).
   - `company`.
   - `title` (as posted).
   - `segment` (A/B/C/D using chapter 01's classifier).
   - `title_row` (which row of the chapter 01 title-cohort table it maps to).
   - `level_estimate` (25 / 30 / 35 / 40+).
   - `remote_posture` (`R` / `R-REG` / `H-N` / `O-CITY`).
   - `pay_base_disclosed` (band or empty).
   - `pay_equity_disclosed` (band or empty).
   - `named_peers` (shortlist of peer roles referenced in the posting).
   - `scope_lines_called_out` (what the posting *explicitly* says is out of scope).
   - `primary_deliverable` (the main artefact the role owns, per the five-step classifier in chapter 01).

4. **Classify each row.** Use the chapter 01 five-step classifier: segment → title row → primary deliverable → peer list → out-of-scope. For each posting, write *one line* of reasoning in `notes/01-market-map.md` justifying your `segment` and `title_row` call. Flag any posting you could not confidently classify and note which step failed.

5. **Read the dispersion, not the midpoint.** In `notes/01-market-map.md` produce three small tables:
   - **Title × Segment count table** (how many postings in each cell).
   - **Pay dispersion table** — 10th / 50th / 90th percentile for base and total, *per segment*, computed only over rows where both were disclosed. Note sample size for each cell and abstain where N < 3.
   - **Remote posture distribution table** — counts of `R` / `R-REG` / `H-N` / `O-CITY` per segment.

6. **Write the one-page synthesis.** `notes/01-market-map.md` closes with a 300–500 word synthesis addressing:
   - Which segment-and-title combinations are most active for your cohort?
   - Where is the dispersion widest — and what does that tell you about where real choices live?
   - What is the modal remote posture per segment?
   - Which two cells on the title × segment grid look most mismatched with your chapter-02 portfolio — i.e. where would the portfolio need re-shaping?

## Acceptance criteria

- `notes/01-market-map.md` with the cohort statement, 20–40 postings classified with one-line reasoning, three dispersion tables, and a 300–500 word synthesis.
- `notes/01-market-map.csv` with all 11 columns populated per posting.
- `notes/01-postings/` directory with archived copies (PDF or screenshot) of every posting cited.
- At least one `needs-research` or `uncertain` marker where a posting could not be cleanly classified — treating uncertainty honestly rather than guessing.
- Every number that appears in a dispersion table has an N= next to it, and no cell with N < 3 reports a percentile.

## Stretch goals

- **Re-run the same classification two weeks later** against a fresh sample of 10 postings and compare the dispersion stability. If the numbers shift materially, your sample size was too small; note what sample size felt stable.
- **Compare your sample's dispersion against a published external source** — Levels.fyi for company-level data where available, a published salary survey, or a public industry writeup. Where does your sample agree and where does it diverge? Which source do you trust and why?
- **Produce a one-paragraph brief per segment** (A–D) summarising what a hiring manager at that segment seems to be buying, based on the "named peers" and "primary deliverable" columns of your sample. This feeds exercise-02.
- **Share the market map with one person who is currently hiring for a prompt engineer** (a former colleague, a connection, anyone you trust to react honestly). Capture their reaction — especially what they would push back on in your classification — as a short reflection.
