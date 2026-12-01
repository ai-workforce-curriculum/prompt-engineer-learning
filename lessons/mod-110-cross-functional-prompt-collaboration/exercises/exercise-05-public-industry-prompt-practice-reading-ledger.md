# exercise-05: Public Industry Prompt-Practice Reading Ledger

**Estimated effort:** 2 hours

## Objective

Read a curated set of public prompt-engineering sources and build
a **reading ledger** — a short, opinionated document that
summarises each source, names what it teaches, and routes future
Prompt Engineer work back to the right source when a specific
question arises. The ledger is a portable reference you will keep
for the rest of this track and bring into every project.

The exercise exists because the public record is thin and
scattered. Most of what a Prompt Engineer needs to know about
cross-functional collaboration is *not* published. The sources
that *are* published are disproportionately valuable; reading
them once without a ledger means re-reading them when a question
lands on your desk. The ledger fixes that.

## Prerequisites

- Finished chapter 09 of this module.
- About two hours of reading time. The reading is the exercise;
  skim-reading defeats the point.

## Materials

The reading list (same as chapter 09; grouped here for the
exercise shape):

### Tier 1 — read in full, non-optional

1. **[Brex — Prompt engineering guide (GitHub)](https://github.com/brexhq/prompt-engineering).**
   Treat as a prompt-doc template reference.
2. **[Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)**
   and **[Anthropic — Interactive prompt-engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial).**
   The interactive tutorial is the single most compact hands-on
   provider reference; expect ~45 minutes.
3. **[Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/).**
   The eval posture this role defers into the eval engineer's
   platform.
4. **[OpenAI Model Spec](https://model-spec.openai.com/).** A
   document other roles sign against — the shape chapter 06
   depends on.

### Tier 2 — read for pattern recognition

5. **[Anthropic Prompt Library](https://docs.anthropic.com/en/resources/prompt-library)**
   — skim six prompt entries; pick ones adjacent to your feature.
6. **[OpenAI Cookbook](https://cookbook.openai.com/)** — skim
   three recipes; pick ones adjacent to the structured-output
   and tool-call work in mod-108.
7. **[Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)**
   and **[Anthropic — How we built our multi-agent research
   system](https://www.anthropic.com/engineering/built-multi-agent-research-system).**
   Full read if your target project is agentic; skim otherwise.
8. **[Claude's Constitution (announcement)](https://www.anthropic.com/news/claudes-constitution).**
   The principles-based counterpart to the Model Spec.
9. **[Eugene Yan — Task-Specific LLM-Evals](https://eugeneyan.com/writing/evals/)**
   and **[Eugene Yan — Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/).**
   Shared vocabulary.
10. **[Linear — How we use AI](https://linear.app/blog/how-we-use-ai-to-help-you-do-more).**
    Short, specific, worth the ten minutes.

### Tier 3 — reference-level, read only the sections you need

11. **[OpenAI Preparedness Framework](https://openai.com/preparedness/)**
    and **[Anthropic Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy).**
    Read the top-level framing; drop in later when a feature
    nears the frontier (mod-109 chapter 08).
12. **At least two prompt-ops platform docs** from the mod-105
    list (pick the one your team uses, plus one other for
    contrast). Promptfoo and Braintrust are a common pairing.
13. **Primary provider prompt-engineering docs** — the one for
    the provider you author against most, and a cross-check
    skim of the other two majors.

## Steps

### Part A — read (90 minutes)

Work the reading list in tier order. Set a timer per source if
you tend to over-read (the Model Spec will absorb hours; keep to
the shape and defer the detail).

As you read, keep a scratch note. For each source, two bullet
points:

- One short description of **what the source teaches** in the
  context of cross-functional collaboration. Not a summary of
  the source overall — just the slice that bears on this
  module's objectives.
- One concrete **question the source helps you answer in future
  work** — a question you have asked before, or expect to ask.

The scratch note is the raw material for the ledger.

### Part B — assemble the ledger (25 minutes)

Write at `work/exercise-05/reading-ledger.md`. Use the shape:

```markdown
# Prompt Engineer — Public Practice Reading Ledger

<!-- Maintained by @<handle>. Last reviewed: <date>. -->

## Working principles
- The public record is thin. Sources below are the ceiling, not
  the floor.
- Each source lives at a specific altitude; don't reach for the
  Model Spec when the Brex guide is the right reference.
- Revisit on provider-version changes, regulation changes, or
  major project kick-offs.

## Tier 1 — read in full
1. **Brex — Prompt engineering guide.** URL. Teaches: <1 line>.
   Answers: <the specific future question>.
2. **Anthropic — Prompt engineering overview + interactive
   tutorial.** URL. Teaches: <1 line>. Answers: <...>.
3. **Hamel Husain — Your AI Product Needs Evals.** URL.
   Teaches: <...>. Answers: <...>.
4. **OpenAI Model Spec.** URL. Teaches: <...>. Answers: <...>.

## Tier 2 — pattern recognition
[Same shape, one line per source.]

## Tier 3 — reference-level
[Same shape, one line per source.]

## Decision rubric — which source for which question
A short lookup table. Rows are questions this role asks; columns
are the source(s) to consult. Example rows:

| Question | First source | Backup |
|---|---|---|
| "How do I structure a prompt design doc?" | Brex guide | mod-110 ch 02 |
| "How do I specify an output contract that an eval can judge?" | Husain evals | mod-106 |
| "How does the model resolve conflicting instructions?" | OpenAI Model Spec | Claude's Constitution |
| "What voice moves does the brand permit?" | internal design-system spec | Shopify Polaris / Mailchimp |
| "How do I phrase a frontier-capability refusal?" | Anthropic RSP | OpenAI Preparedness |

## Reading plan — next refresh
When should the ledger be refreshed next, and by what trigger?
Options:
- Provider model-version change (the next time the primary
  provider ships a new model).
- Quarterly cadence.
- Project-kickoff trigger (every time I start a project 10x-
  sized or larger).
```

The decision rubric is the point of the ledger. Without it, the
summary bullets are a book report; with it, the ledger is a
lookup table you reach for during work.

### Part C — pin a canonical question to each source (5 minutes)

Append a short list to the bottom of the ledger: the three
questions you are *most* likely to re-ask yourself in the next
six months, with the single source you would consult first. If
any question does not have an obvious source match, flag it —
that is a gap in the public record and either (a) the right
answer is internal to your team, or (b) the right answer is in
a non-public source you have not found yet.

## Acceptance criteria

- `work/exercise-05/reading-ledger.md` exists and is populated.
- Every Tier 1 source has a one-line "teaches" and a one-line
  "answers" entry.
- Every Tier 2 source has the same shape; Tier 3 may be shorter.
- The decision rubric has at least six rows, each with a
  specific question and a named source.
- The ledger names a refresh trigger (date or event).
- The canonical-questions list at the foot of the ledger has at
  least three questions, each matched to a source or flagged as
  a gap.

## Stretch goals

- **Add internal sources.** If your organisation has an internal
  prompt-engineering wiki, a style guide, a safety-review
  procedure, or an incident archive, add a Tier 0 section to the
  ledger pointing at them. The decision rubric then has "first
  source" entries that resolve to your internal docs; the
  public sources become the backup.
- **Cross-reference with the module chapters.** For each
  chapter 03–08 of this module, name the source that most
  reinforces its claims. If a chapter has no public source, note
  the gap — the module's recommendation is standing on this
  track's authority alone, which is useful calibration for how
  much weight to place on it.
- **Author a provider-comparison memo.** Pick one specific
  concern (e.g. "how does each provider handle instruction
  hierarchy under adversarial tool output?") and write a
  three-column memo comparing Anthropic / OpenAI / Google
  documentation on it. The exercise reveals where the public
  record is specific and where it is vague.
- **Share the ledger.** If the ledger is useful enough, post it
  as a gist or a blog post (anonymised as needed). Contributing
  to the public record is a career-visible signal; mod-112
  revisits this.
- **Schedule the refresh.** Add a calendar entry at the chosen
  cadence (quarterly is the default). A ledger that is not
  refreshed decays within a year as the provider documentation
  changes.
