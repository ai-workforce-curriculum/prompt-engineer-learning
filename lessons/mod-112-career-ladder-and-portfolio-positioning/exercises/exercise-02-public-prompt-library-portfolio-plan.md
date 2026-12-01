# exercise-02: Public Prompt Library Portfolio Plan

**Estimated effort:** 3 hours

## Objective

Produce a concrete *plan* (not yet the finished portfolio) for the five-artifact signalling portfolio from chapter 02. The plan names the feature the portfolio will centre on, enumerates each of the five artefacts, locates each piece of existing material you can reuse from earlier modules and projects, and schedules the delivery of everything that is still missing.

Reinforces chapter 02 (the signalling portfolio). Produces `notes/02-portfolio-plan.md` and a repository scaffold under `portfolio/` that you will fill out across the remaining weeks of this track or during job-search prep.

## Prerequisites

- Finished chapter 02 of this module.
- Ideally, completed the market map from exercise-01 so you know which segment-shape your portfolio is targeting.
- A GitHub (or equivalent) account under which the public repository will live.
- A feature identified for the portfolio — ideally the same feature your project-103 (or project-101 / project-102) is built on. If you have not run those projects yet, pick a candidate feature now.

## Steps

1. **Fix the feature.** Open `notes/02-portfolio-plan.md` with a one-paragraph feature description: user, task, model surface, success criterion. This is the *interlocking anchor* — all five artefacts will reference it. Reusing the feature from project-103 is strongly encouraged; the double-use is intentional.

2. **Scaffold the public repository.** Create `portfolio/` with the following structure:
   ```
   portfolio/
     README.md                     # the index page
     prompts/                      # artifact 1: prompt library
       README.md                   # patterns index
       <prompt-name>/
         README.md
         prompt.md
         sample-input.md
         expected-output.md
     evals/                        # artifact 2: eval dashboard
       promptfooconfig.yaml        # or braintrust / langsmith equivalent
       goldens/
       results/
     redteam/                      # artifact 3: red-team writeup
       README.md
       threat-model.md
       findings/
       regression-fixtures/
     case-study/                   # artifact 4: feature case study
       README.md
       before-after.md
       lessons-learned.md
     design-memo/                  # artifact 5: why-this-prompt memo
       README.md
   ```
   Each folder's `README.md` should be a one-paragraph "what is in here" note at this stage, not the finished content.

3. **Inventory the existing material.** For each of the five artefacts, locate the material in earlier modules / projects you can reuse and the material you still need to produce. Fill in a table in `notes/02-portfolio-plan.md`:
   | Artefact | Existing material (and where it lives) | Gap to close | Effort estimate |
   | --- | --- | --- | --- |
   | Prompt library | ... | ... | ...h |
   | Eval dashboard | ... | ... | ...h |
   | Red-team writeup | ... | ... | ...h |
   | Feature case study | ... | ... | ...h |
   | `why-this-prompt` memo | ... | ... | ...h |

   Expect at least half the artefacts to have substantial existing material if you have run earlier modules / projects. Flag any artefact with no existing material as a write-from-scratch item.

4. **Write the index page.** Draft `portfolio/README.md` as it will appear to a hiring manager — five sections, one per artefact, each with a one-paragraph summary and a link into the subfolder. Write the page as if the portfolio were complete, even where the links currently point to empty folders. This is a forcing function: it makes you specify, concretely, what each artefact *will say* when finished, not just what folder it will live in.

5. **Pressure-test the interlock.** Chapter 02 argued that the strongest portfolios interlock all five artefacts on *one* feature. In `notes/02-portfolio-plan.md` write one sentence per artefact describing how it references the shared feature, and flag any artefact that currently does not. If any artefact fails the interlock test, decide: re-anchor it to the shared feature, or drop it from the plan.

6. **Schedule the delivery.** Each gap identified in step 3 becomes a dated task with an effort estimate. Produce a one-page schedule in `notes/02-portfolio-plan.md` mapping each gap to a week (or sprint) between now and your target launch date. If the schedule exceeds four weeks of elapsed effort, revisit scope — the portfolio should ship, not be perpetually in progress.

7. **Define "done".** List the acceptance criteria you will use to decide the portfolio is launch-ready — one checklist entry per artefact. Example entries: "prompt library README has a patterns index with at least 6 patterns indexed," "eval dashboard has 20+ goldens and at least one side-by-side comparison," "red-team writeup cites at least three primary sources," etc.

## Acceptance criteria

- `portfolio/` scaffold exists with the five artefact folders, each containing at least a placeholder README.
- `portfolio/README.md` reads as a hiring-manager-facing index page even where the sub-pages are stubs.
- `notes/02-portfolio-plan.md` contains: feature paragraph, existing-material table, interlock pressure-test, delivery schedule, done definition.
- Every artefact is explicitly anchored to the shared feature (or explicitly dropped from the plan).
- The delivery schedule fits in four weeks of elapsed effort or the scope has been revisited.

## Stretch goals

- **Commit the scaffold to a public repo today.** Publishing the scaffold forces you to treat the plan as externally visible, which shapes the writing. A README that says "coming soon" is acceptable; an empty private repo is not.
- **Share the index page with someone in your target segment** (from exercise-01). What do they want to click first? Is it the artefact you thought was strongest? Capture their reaction as a short note in `notes/02-portfolio-plan.md`.
- **Compare your planned portfolio to two public prompt-engineering portfolios** (public prompt libraries on GitHub, published case studies — e.g., the [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook), the [OpenAI Cookbook](https://github.com/openai/openai-cookbook), the [Brex prompt-engineering repo](https://github.com/brexhq/prompt-engineering), a published Humanloop or Promptfoo case study). Where is your plan weaker? Where is it stronger? Decide which gaps are worth closing before launch.
- **Write a second interlock test.** Imagine a hiring manager asks, in an interview, "walk me through your portfolio in three minutes." Rehearse the walk-through. If it runs long or feels thin at any artefact, revisit the plan.
