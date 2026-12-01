# Defending the Schema to Downstream Consumers

## Motivation

By the end of chapter 06, the Prompt Engineer can author a prompt that
produces a reliably-shaped structured output, calls tools under policy,
and reflects between actions. The remaining question is one most
authoring guides skip: *who is reading this output?* The answer is
almost never "a human reading on a screen." The answer is a mix of
application code, analytics pipelines, policy exhibits, oncall
dashboards, and sometimes legal counsel.

This chapter is about defending the schema to those consumers. Two
goals:

1. **The schema serves the actual consumers.** Every field in the
   schema has a known reader. Every reader gets what they need. Every
   field that no reader wants comes out of the schema.
2. **Free-form is used where free-form is cheaper.** A schema has
   authoring, review, versioning, and cost overhead. Not every output
   earns it. The default answer in some corners of the industry is
   "always use Structured Outputs"; this role's answer is "use it when
   it pays for itself."

The chapter closes with the per-feature artifact set the module
produces: enforcement memo, tool-use bundle, MCP bundle, multi-turn
pack, and the consumer map. The artifact set is what project-102 and
project-103 (in the track's projects folder) consume.

## Who reads structured output

Five downstream-consumer classes. A feature may have one, several, or
all five. The schema is reviewable to the degree it serves each class
the feature actually has.

### Application code

The default reader. Application code parses the output and dispatches
on fields. Its needs are prosaic and non-negotiable:

- **Stable field names.** The code was written against `category`; a
  rename to `label` breaks it. Changes go through a schema-version
  migration, not a prompt swap.
- **Stable value vocabularies.** Enum values are a contract; adding
  a new value is a minor change; renaming or removing one is a
  breaking change. mod-105's versioning story (chapter 03 and 04)
  carries this.
- **Explicit `null` or sentinel semantics.** "What does an absent
  value mean?" is a question the schema should answer at authoring
  time, not a thing the code gets to guess.
- **Field-order independence.** JSON objects are unordered; the code
  should not break if the model emits fields in a different order.
  Easy to miss on handwritten parsers; use the schema-bound parser.
- **Predictable types.** Integer vs. float vs. string; `null` vs.
  empty string; `[]` vs. `null`. Pick one per field and stick to it.

Review check: walk the schema with the application-code reviewer
(`applied-ai-engineer`). For each field, ask: what does the code do
with it? Fields with no answer come out of the schema; fields with
*different* answers across callers may need to be split.

### Analytics and warehouses

A model output that ends up in a data warehouse (BigQuery, Snowflake,
Redshift) or an analytics event stream (Segment, Mixpanel, Amplitude)
has additional constraints:

- **Values should be enumerable at aggregation time.** Free-form
  strings become low-cardinality fields when possible. `urgency:
  Literal[...]` is a histogram; `urgency: str` is a text search.
- **Numeric fields should be of consistent scale and unit.**
  `amount_usd` as float with two decimals is readable; `amount` as
  "sometimes dollars, sometimes cents" is a landmine.
- **Timestamps are ISO-8601 UTC with the `Z` suffix.** No local time,
  no timezone-offsets-as-strings, no "N hours ago." Validator-catchable.
- **Backfill behaviour for new fields is specified.** When you add a
  field to the schema, old rows in the warehouse don't have it. The
  analytics owner wants to know what "absent" means — pre-existence
  vs. model-emitted-null.

Review check: the data engineer or analyst who runs the aggregation.
If the output is being aggregated but nobody has seen the schema,
that is a review gap, not a schema gap — surface it.

### Policy exhibits and audit records

In regulated domains (health, finance, HR, legal, EU AI Act Article
50 / Article 15 / Article 14 contexts — mod-107 chapter 07), the
structured output becomes an audit artifact. An auditor or regulator
may read it, months or years later.

- **Field names match the policy document.** If the policy says
  "basis for decision," the schema should not call the field
  `rationale`. The audit lives or dies on the correspondence.
- **Every content-policy-relevant decision is a field.** "Did the
  model refuse under policy X?" is a schema field, not an inferred
  property of the prose.
- **Unknown / low-confidence is a schema value, not a guess.** The
  audit needs to distinguish "the model classified this as high
  risk" from "the model wasn't sure." Nullable or explicit "unknown"
  enum variants carry it.
- **Provenance is captured.** Model ID, prompt version, timestamp,
  retrieval-source IDs — these fields belong on every audited
  output. Usually added by the envelope, but the Prompt Engineer
  names the requirement.

Review check: for features with an audit surface, the `ai-risk-engineer`
peer and (where applicable) legal counsel review the schema. mod-107
chapter 08's cooperation contract names the handoff.

### Human reviewers (QA, pairwise eval, side-by-side)

mod-106 chapter 03's pairwise side-by-side rubric is a human reader.
Fixed-shape outputs make side-by-side cheap: the reviewer scans the
same fields in both variants and compares. Prose outputs are harder
to compare because the reviewer has to re-read for shape before
reading for content.

Authoring consequence: if the feature has a meaningful human-review
step (eval, QA sampling, moderation), pay the schema overhead for it
even when the downstream code wouldn't force it on its own.

### Oncall and observability

mod-111 takes this on in depth. Short version: a structured output
makes production debugging tractable. "`category` was `bug` on the
incident input" is a one-line log entry; "the model said something
about a bug" is not. Fields that are useful to filter on in logs
(`error_tier`, `tool_calls_fired`, `refusal_reason`) are worth
authoring even when no application code reads them.

## When free-form is cheaper

Three cases, developed on from chapter 01:

### 1. The output is prose and the consumer renders it

A chat response, a product-description generator, a long-form
summary. The consumer's parser is "render this as markdown and show
it to the user." Wrapping the one thing that matters in
`{"response": "..."}` adds schema cost without benefit.

Signal that free-form is right: the schema would have one `content`
field and nothing else. If that's the shape, drop the schema.

### 2. The feature is exploratory

Before the product shape is fixed, the schema is a cage. Add the
schema when you'd otherwise stop changing it. The eval set and
regression fixtures *do* benefit from structure early; the
production output can stay prose until the pattern emerges.

Signal: the product owner is still saying "what if we also showed…"
each week. Hold the schema until that cadence slows.

### 3. The output is dominated by one free-text field

The classic failure mode: a schema with five metadata fields and a
`body: str` field that contains 95% of the useful content. The
schema isn't carrying weight; the body is. Two options:

- Flatten: emit the body as the primary output; capture metadata via
  the envelope (logging, span tags) rather than in the model's output.
- Split: run the body-generation as one prompt (free-form) and the
  metadata-tagging as a second prompt (structured). Two cheap calls
  often beat one all-in-one call under contention.

The decision is architectural; the Prompt Engineer flags the
pattern. mod-109 picks up multi-call designs.

## The reviewable consumer map

The chapter 07 deliverable: a **consumer map** per feature. One
page. Columns:

| Field | Type / enum | Consumer(s) | What they do with it | Sentinel / unknown |
| --- | --- | --- | --- | --- |
| `category` | Literal[bug, feature, praise, support] | router (app code), weekly dashboard (analytics), on-call filter (obs) | dispatch / aggregate / filter | `null` = model declined |
| `urgency` | Literal[low, medium, high] | router (app code), on-call pager (ops), SLA dashboard | dispatch / page / aggregate | — (required) |
| `one_line_summary` | str, max 120 | human review (eval), help-desk ticket body | display / audit | — (required) |
| `citation_ids` | list[str] | audit record (`ai-risk-engineer`), obs dashboard | provenance | `[]` = model unaided |
| `refused_under_policy` | optional[str] | audit record, mod-107 red-team fixtures | audit | absent = normal path |

Every field has a column. Every column has a value. Fields where the
"consumer" column is empty are candidates for deletion. Fields where
the "unknown" column is empty need a decision — what happens when the
model can't fill the field? *Then* the schema is defensible.

## The full module artifact set

The chapters compose into a per-feature artifact set. The set is the
module's deliverable:

1. **Enforcement memo** (chapter 02) — which mechanism pulls the
   weight, which validators are on, retry policy.
2. **Schema or Pydantic model** (chapter 03) — the canonical shape,
   portable across providers.
3. **Dialect block** (chapter 03) — per-provider registration deltas.
4. **Tool-use authoring bundle** (chapter 04) — tool descriptions,
   system-prompt tool-use policy, argument-construction prose, error-
   recovery clause.
5. **MCP catalogue authoring bundle** (chapter 05, if the feature
   meets MCP) — catalogue-aware system prompt, trust clauses,
   sanctioned-server list reference, namespace discipline.
6. **Multi-turn authoring pack** (chapter 06, if the feature runs
   multi-turn or parallel) — parallel-tool-use clause, reflection
   scaffold, fan-out error recovery.
7. **Consumer map** (this chapter) — field-by-consumer table.
8. **Regression fixtures** — references into mod-106's fixture set,
   with the per-chapter coverage noted.

The set is one directory per feature in the prompt artifact repo.
mod-105's prompt-change review template is the gate; mod-106's
regression ratchet is the runtime defence.

## Defending the schema in review

When the schema is challenged — by application code, by analytics,
by policy, by a frustrated engineer — the Prompt Engineer defends it
with the artifacts above, not with "the schema catches errors."

Three things a good defence sounds like:

- **"This field has a reader."** Point at the consumer map. "The
  router dispatches on `category`; without it we parse prose."
- **"This enum value has a reason."** Point at a regression fixture
  or an eval case. "`policy_exception` was added when case #412
  broke; here's the fixture that gates it."
- **"This sentinel is how the audit stays honest."** Point at the
  policy exhibit. "An absent `refused_under_policy` means normal
  path; a present value is what the auditor reads."

Three things a bad defence sounds like:

- **"The schema catches errors."** Too vague. Which errors? Which
  consumer notices? If nobody downstream notices the schema being
  wrong, the schema isn't paying for itself.
- **"Structured Outputs is what we do here."** Not a reason; a
  habit. Match the authoring choice to the feature's actual needs.
- **"We might need it later."** The YAGNI counter-argument applies;
  add fields when a consumer appears, not before. Features that
  evolve in schema terms should evolve via mod-105's versioning
  story — not by over-authoring up front.

## When to deprecate a schema (or a field)

The map goes stale. Consumers leave; new consumers arrive; the
feature scope changes. Deprecations and removals are normal and go
through the mod-105 change-review gate.

Three triggers:

- **The field has no consumer in the map for N consecutive reviews.**
  Candidate for deletion. The deletion is a breaking change (any
  consumer not in the map but in production catches it).
- **Two fields do the same job.** One lost the vote. mod-105 chapter
  04's deprecation window applies.
- **The provider deprecates a schema feature the field depends on.**
  The provider's release notes drive a schema migration; the
  Prompt Engineer co-authors with `context-engineer` and the
  `applied-ai-engineer`.

Deprecations without a plan for the stale fields are how production
schemas end up with 40 fields and 12 readers.

## Common failure modes

- **Schema without a consumer map.** The schema is "for the model";
  nobody downstream can say what they use. The schema accretes.
  Author the map at design time.
- **Schema that mirrors prose.** A `response_text` field containing
  the entire answer, surrounded by metadata nobody reads. Prose was
  the answer; the schema is ceremony. Drop the schema or split the
  call.
- **Enum value creep.** Each time a new case appears, an enum gets a
  new value. After a year, the enum has 17 values with overlap.
  Periodic clean-up via mod-105 chapter 04 (deprecation window).
- **Policy field that is actually three fields.** A single
  `policy_status: str` that smuggles "refused / allowed / escalated"
  plus the reason plus the confidence into one string. Split; make
  each a field; the audit record gets cleaner.
- **Sentinel semantics not declared.** The code treats `null` and
  absent as the same; the audit treats them as different. Agreement
  belongs in the schema and the map.
- **Provenance fields authored on the model side.** Model ID, prompt
  version, timestamp are envelope-authored; authoring them in the
  prompt invites the model to fabricate. The prompt names the
  requirement; the envelope fills the field.
- **"Structured Outputs always" as a reflex.** The schema costs
  real tokens, real latency, real review effort. Pay when it pays
  back; stay prose where prose is enough.

## Summary

- Structured outputs serve downstream consumers: application code,
  analytics, policy exhibits, human reviewers, oncall / observability.
- The schema has to be paying for itself; the consumer map is the
  reviewable evidence. Fields without a reader come out of the schema.
- Free-form is cheaper when the output is rendered prose, the feature
  is exploratory, or one free-text field dominates the useful content.
- The full module artifact set per feature: enforcement memo, schema,
  dialect block, tool-use bundle, MCP bundle (if any), multi-turn
  pack (if any), consumer map, regression fixtures.
- Defending the schema in review means pointing at artifacts, not at
  habits. Good defences name a reader, a regression, or an audit.
- Common failure modes: no consumer map, prose-mirroring schema,
  enum-value creep, overloaded policy field, undeclared sentinels,
  model-authored provenance, Structured-Outputs-as-reflex.
