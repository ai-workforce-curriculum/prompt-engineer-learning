# The Authoring → Review → Staging → Rollout Loop

## Motivation

The artifact fields from chapter 01 and the registry from chapter 02 are passive. They describe *what a prompt is* and *where it lives*. This chapter is about *how it moves* — the end-to-end loop a prompt change travels from a draft in an editor to a labelled production artifact, and back out to retirement.

The loop is the deliverable for the learning objective: *run a complete authoring → review → staging → rollout loop*. Every step exists because a specific class of silent regression would slip through without it. The step order is not arbitrary.

## The loop at a glance

```
draft         →  eval         →  review        →  staging        →  canary         →  production      →  retire
(author)         (gating:         (gating:          (label:           (label:            (label:            (label:
                  mod-106)         chapter 06)       staging)          canary)            production)        retired)
```

Each arrow is a gate, not a transition. A prompt can only move right when the gate's criteria are met. Moving left (rollback) is cheap by design — it is a label change, not a redeploy, and chapter 05 covers it in depth.

The seven states map to explicit environment labels in the registry:

- **draft.** The author's working version. Not labelled; visible only to the author (and the reviewer, when the author shares the link).
- **eval.** An unlabelled candidate version that has passed its eval delta vs the previous production version. mod-106 is the authoritative module for what an eval delta looks like; chapter 04 of this module is about the gating protocol.
- **staging.** Labelled `staging`. The internal / dogfood population reads this label. Behaviour is observable by the team but not by end users.
- **canary.** Labelled `canary`. A controlled slice of real production traffic reads this label. Chapter 05 is the authoritative chapter.
- **production.** Labelled `production`. The full population reads this label.
- **retired.** The version is still in the registry (so history is preserved) but no label points at it. It cannot be served.

A given version can hold multiple labels at once. On a healthy team, `staging`, `canary`, and `production` frequently all point at different versions on the way through a rollout.

## State 1: draft

The author opens the registry editor (or a prompt-as-code file in a feature branch; chapter 07 covers the code path) and drafts the change. Three habits earn their keep here:

- **Branch from the current production version, not from `main`.** The draft's `parent_version` field becomes the current `production`-labelled version, regardless of what has merged elsewhere. Lineage is a chain back to what is actually serving traffic.
- **Author the change note first.** Before writing the new prompt text, write the change-note paragraph for the version you intend to produce. If you cannot articulate *what will change and why* in two sentences, you are not ready to edit the prompt. Chapter 06 picks this up as a review-template discipline.
- **Keep the change scoped.** One change per version. Refusal wording and few-shot exemplars changing in the same version make the eval delta unreadable. If both need to move, version them separately.

The draft state produces an unlabelled version with a parent pointer, a change note, and the new prompt text / dependency pins.

## State 2: eval

Before the draft moves anywhere a reviewer looks at it, it meets the eval surface. The learning objective is explicit: *no eval, no merge; regression fixtures only ever grow*. Chapter 04 is the authoritative chapter for the gating protocol; what matters here is the state transition.

- The draft is run against the golden set, the regression fixtures, and (where applicable) the pairwise side-by-side rubric against the current `production`-labelled version.
- The output is a *delta report* that attaches to the version in the registry: golden pass-rate at both versions, regressions caught, pairwise wins/losses/ties.
- A draft with a negative delta on goldens or any new regression does not move past this state. It goes back to draft.

Many registries store the eval delta as a first-class attachment on the version; Git-native workflows attach it as a CI artifact or as a comment on the pull request. Either way, the review template in chapter 06 references it.

## State 3: review

The draft, together with its eval delta, is sent to review. One reviewer at minimum; two for MAJOR versions (chapter 01) or for prompts tagged as higher-risk (mod-107's safety work feeds into the risk assessment).

The review template (chapter 06) is the deliverable of the review state. It records:

- the change and its motivation (the author's change note)
- the eval delta (goldens, regressions, side-by-side; linked from the registry)
- the risk assessment (new failure modes introduced)
- the rollout plan (canary slice, rollback trigger, owner)

The reviewer's signature (the `approvals` field in the artifact) is the promotion gate. A version without an approval does not move past this state.

## State 4: staging

The reviewed version is labelled `staging` in the registry. Application code configured for the staging environment fetches by label. Internal dogfood / QA population exercises the new version against real-ish inputs that may not have been in the eval set — the "long tail that a golden set cannot cover" argument from mod-106.

Two disciplines here:

- **Fixed-duration minimum.** Set a baseline floor on how long a prompt sits in `staging` before it can be promoted — a day, a week, whatever the team agrees. Shorter than that and dogfood signal has not accumulated. Longer and the roadmap stalls. The exact number depends on traffic rate; the point is to pick one and defend it.
- **Watch the same signals you will watch in canary.** The monitoring signals from chapter 05 (refusal rate, output-length distribution, structured-output validity, user-visible errors) get wired up in staging first. A monitoring surface that cannot distinguish staging from production is not a monitoring surface; it is a dashboard.

A version that misbehaves in staging does not cross the gate to canary. It goes back to draft with a new change note describing the staging-caught failure.

## State 5: canary

The staging-validated version is labelled `canary`. A controlled slice of real production traffic reads this label, selected by the mechanism chapter 05 describes (percentage ramp, cohort, feature flag). The rest of production continues to read `production` — i.e., the old version.

Canary is the state in which real-user outputs from both versions can be compared on the same traffic distribution. Side-by-side eval sampled from live traffic (mod-106) is the work that happens here. The delta on real traffic almost always differs from the delta on the pre-canary eval set.

Chapter 05 covers the exit criteria from canary — either promotion to `production` or rollback to the previous version.

## State 6: production

The `production` label is moved from the old version to the new one. The canary label stays on the new version for a cooldown period, then is cleared. The old version is kept in the registry (it is the next rollback target) but is unlabelled.

A promotion to production is not a one-way door. Chapter 05's rollback mechanics work in exactly the same direction — reverting the production label to the previous version — and are rehearsed, not improvised.

## State 7: retire

A prompt version retires when it has been superseded for long enough that nobody will roll back to it, and when any downstream integration that pinned to it has been updated. In practice, "long enough" is bounded by the longest regression fixture window the team maintains — the prompt version that was in production when those regression fixtures were collected is the one that gets to reproduce them.

Retired versions stay in the registry for provenance. Labels never point at them again.

## Example: one version's path through the states

Taking the record from chapter 01 (`support-handoff-summary@1.4.0`) as the subject, a typical path:

| Step | Date | State | Labels | Action |
|---|---|---|---|---|
| 1 | 2026-11-16 | draft | — | Author drafts `1.4.0` branched from `1.3.1` (the then-production version). Change note written. |
| 2 | 2026-11-17 | eval | — | Promptfoo run against goldens + regression fixtures; pairwise side-by-side vs `1.3.1`. Delta attached. |
| 3 | 2026-11-18 | review | — | Review template filled; `lrivera` approves. |
| 4 | 2026-11-18 | staging | `staging` | Dogfood traffic from internal support team hits `1.4.0`; monitoring dashboards wired. |
| 5 | 2026-11-25 | canary | `staging`, `canary` | 10% of real production support threads hit `1.4.0`. Side-by-side on live traffic. |
| 6 | 2026-11-27 | canary | `staging`, `canary` | Canary slice ramped to 50% after 48h with no regression signal. |
| 7 | 2026-11-28 | production | `staging`, `canary`, `production` | `production` label moved from `1.3.1` to `1.4.0`. |
| 8 | 2026-12-05 | production | `production` | Cooldown over; `canary` and `staging` labels cleared from `1.4.0`. |
| 9 | 2027-02-12 | retired | — | `1.4.0` has been superseded by `1.5.x` and `1.6.x`; retired from label eligibility. Record remains in registry. |

The table is deliberately boring. That is the job. A prompt change that produces an interesting table has usually gone wrong somewhere, and the interesting rows should be in the incident retrospective (mod-111), not the normal path.

## What the application code looks like

The application does not know about any of this. It fetches by label at runtime:

```python
prompt = registry.get("support-handoff-summary", label="production")
response = provider_client.messages.create(
    model=prompt.model_id,
    max_tokens=prompt.max_tokens,
    temperature=prompt.temperature,
    system=prompt.system,
    messages=[{"role": "user", "content": prompt.render_user(thread=thread_text)}],
)
log.info("served", prompt_id=prompt.id, version=prompt.version)
```

Two guarantees the loop provides to this code:

- The code path does not change when a label moves. A rollback does not require a redeploy; a promotion does not require a redeploy. The code reads the label; the registry resolves it.
- The call is observable back to the exact prompt version. `log.info(...)` logs the resolved `prompt.version`. Chapter 05 and mod-111 use that log to attribute production signals to the prompt version that produced them.

## Caching, staleness, and the registry outage

Three operational concerns worth addressing before you take this loop to production.

- **Client-side cache.** The SDK caches the resolved prompt for a short TTL (10s–60s is typical; consult the platform's docs for the default). A label move takes effect after the TTL expires on each client. For most prompts this is fine. For prompts where the label move needs to take effect instantly — a rollback during an incident — the client either pushes a cache-bust or sets the TTL lower for that prompt.
- **Staleness tradeoff.** A longer TTL reduces registry load and tail latency; a shorter TTL shortens the rollback window. Pick deliberately per prompt; do not inherit the vendor default without thought.
- **Registry outage behaviour.** When the registry is unreachable, the SDK serves the cached version. If no cache exists (cold start during an outage), the call fails. Guard against this by shipping a *fallback prompt version* bundled with the application — the known-good prompt the application falls back to when the registry is unreachable. This is the one place the application code holds a prompt string. Treat the bundled fallback as a release-managed artifact on its own schedule.

## Summary

- The lifecycle is a seven-state loop: draft → eval → review → staging → canary → production → retired. Each arrow is a gate.
- States map to explicit registry labels. Labels, not versions, are what application code resolves against.
- Each state has a specific exit criterion and a specific signal it is listening for. A version that fails a gate goes back to draft with a change note.
- The example table is deliberately boring. Interesting rows belong in incident retrospectives, not in the normal path.
- Application code is thin and oblivious: it fetches by label, calls the provider, and logs the resolved version. Rollback and promotion require no redeploy.
- Operational concerns — cache TTL, staleness tradeoff, bundled fallback — are explicit decisions, not vendor defaults.
