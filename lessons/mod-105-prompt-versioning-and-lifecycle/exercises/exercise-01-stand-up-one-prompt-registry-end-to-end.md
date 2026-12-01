# exercise-01: Stand Up One Prompt Registry End to End

**Estimated effort:** 3 hours

## Objective

Stand up one of the nine managed prompt registries covered in chapter 02 (PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Portkey, Vellum, Braintrust, Mirascope) and run one prompt through the full label-promotion → SDK-fetch → label-rollback loop. The outcome is a working single-platform setup you can use for every subsequent exercise in this module and across the track.

Reinforces chapter 02 ("Choosing and Standing Up a Prompt Registry") and chapter 03 ("The Authoring → Review → Staging → Rollout Loop").

## Prerequisites

- Finished chapters 01, 02, 03 of this module.
- One provider API key you already have from mod-101 exercise-04 (Anthropic or OpenAI or Google — whichever you authored the toolchain against).
- Python 3.11+ (or TypeScript if you prefer; adapt the deliverables).
- A free or trial account on the registry you choose. All nine platforms listed in chapter 02 offer a free tier adequate for this exercise.

## Steps

1. **Pick the registry.** Use the five-question decision cascade in chapter 02:
   - Will PMs and content designers on your team actually use the UI?
   - Where is the eval loop living (mod-106 will answer this; pick now)?
   - Self-hosted or SaaS?
   - Observability coupling — buying tracing from the same vendor?
   - Prompt-as-code preference (chapter 07)?
   Write a one-paragraph defence of the choice, *including what you specifically ruled out and why*. Save it to `notes/mod-105/01-registry-choice.md`.

2. **Create a project / workspace on the platform.** Create a `prompt-engineering-sandbox` project (or whatever the platform calls it). Invite one teammate or use a second account to confirm sharing works.

3. **Author one prompt record.** Use the `support-handoff-summary` prompt from chapter 01 as the starting point — or pick any prompt you already use. Populate every field from chapter 01:
   - `prompt_id`, semver `1.0.0`, author, owner, change note.
   - Dependency pins: exact provider, exact model ID (not `-latest`), decoding config.
   - Prompt text (system + user template).

4. **Write a tiny Python (or TypeScript) program** at `prompt-engineering-sandbox/registry_demo/main.py` that:
   - Fetches the prompt from the registry by `(prompt_id, label)` — not by version.
   - Reads the pinned model ID and decoding config from the returned object.
   - Calls the provider SDK with the fetched prompt text and pinned config.
   - Logs the resolved `prompt.version` alongside the request ID.

5. **Run the full label-promotion loop.**
   - Label the version `staging`.
   - In the program, change the label it reads from `staging` to `production`.
   - In the registry, label the same version `production`.
   - Confirm the program fetches successfully under both labels.

6. **Author a second version and promote it.**
   - Edit the prompt in the registry editor (or re-publish from code).
   - Give it semver `1.1.0`. Populate the change note.
   - Label it `staging`.
   - Confirm the program (reading `production`) still returns the old prompt.
   - Move `production` from `1.0.0` to `1.1.0`.
   - Run the program; confirm it now serves `1.1.0`.

7. **Rehearse a rollback.**
   - Move `production` back to `1.0.0`.
   - Confirm the program picks up the rollback *without a code change or redeploy*.
   - Measure how long it takes (seconds / cache TTL) for the program to pick up the label change.

8. **Write a one-page summary** at `notes/mod-105/01-registry-end-to-end.md` describing:
   - Which platform you chose and why.
   - Which fields the platform models as first-class vs which you stored as free-form metadata.
   - How the label-promotion loop worked in practice — screenshots, SDK snippets.
   - What the client-side cache TTL is on your platform and whether you had to override it.
   - What the registry's behaviour would be if it were unreachable (consult the SDK docs; note whether your SDK caches, errors, or falls back).
   - One thing the platform's UI does better than you expected; one thing worse.

## Acceptance criteria

- `notes/mod-105/01-registry-choice.md` names the chosen platform and defends the choice against the ruled-out candidates.
- At least two versions of one prompt exist in the registry, both with populated change notes, authors, owners, and dependency pins.
- The demo program fetches by label (not by version) and calls the provider SDK with the pinned model and decoding config.
- The program has been exercised under three label states: staging-only, production-promoted, and rolled-back.
- `notes/mod-105/01-registry-end-to-end.md` is one page, has at least one screenshot, and answers the six questions above.

## Stretch goals

- Wire a second provider's SDK into the demo so the same program can serve either provider when the registry's dependency pin says so. This previews mod-104 at the registry layer.
- Bundle a fallback prompt string into the program (chapter 03) and simulate a registry outage by pointing the SDK at a non-existent endpoint — confirm the fallback serves and logs the outage.
- Set the client cache TTL explicitly, run the rollback again, and measure the propagation time. Note the tradeoff between cache load and rollback window.
- Invite a non-engineer (PM, designer, support ops) to the project and ask them to author a `1.2.0` draft through the UI. Treat the request literally — do they get stuck? Where?
