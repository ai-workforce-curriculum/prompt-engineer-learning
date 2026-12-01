# Choosing and Standing Up a Prompt Registry

## Motivation

Chapter 01 pinned down the artifact — a prompt as a versioned record with change notes, approvals, pinned dependencies, and an environment label. A registry is the system of record for that artifact. A team can bootstrap one out of a Git repo plus a config file, and many do when they are small. But every team eventually hits the same ceiling: the non-engineers on the team (product managers, content designers, support ops, domain experts) need to read, propose, and sometimes directly edit prompt text without going through a code deploy. Managed prompt registries exist to serve that shape of work.

This chapter is a pragmatic survey of the landscape and a decision frame for picking one. The learning objective explicitly says *stand up a prompt registry on one platform of choice*. Pick one, use it end-to-end, and defend the choice in the review template. You do not need to have evaluated all nine. You do need to have evaluated the shortlist of two or three that fit your team's shape.

## What a prompt registry gives you that a Git repo does not

A Git repo already gives you storage, history, diffs, pull requests, review, and rollback-by-commit. That is a serviceable floor and some mature teams never leave it. What a managed registry adds on top:

- **A non-engineer-friendly editor.** A UI where a PM or domain expert can read the current production prompt, propose an edit with a diff, attach a change note, and request review without touching the repo. This is the single feature most likely to earn its cost on a cross-functional team.
- **A production-fetch SDK.** Application code asks the registry for `prompt_id="support-handoff-summary", label="production"` at runtime and the registry returns the pinned text, model ID, and decoding config. The application does not hardcode a version. Rollback becomes a label move, not a redeploy.
- **Caching and client-side pinning primitives.** The SDK handles the fetch, caches, and surfaces a stale-fallback behaviour so a registry outage does not take production down.
- **Versioning primitives that travel with the prompt.** Semver, lineage, environment labels — the fields from chapter 01 — modelled as first-class fields instead of a markdown header convention.
- **Eval integration.** A built-in or plug-in path from a prompt version to an eval run against a dataset, with results stored next to the version. mod-106 covers evals at depth; the registry is where the result lives next to the prompt it evaluated.
- **Trace linkage.** Every production call that resolves against a labelled prompt can be logged with the prompt version it used, closing the loop from an incident back to the exact prompt text that served the request. mod-111 picks this up on the observability side.

A Git-only workflow can approximate every one of those with discipline, but the registry's job is to make the disciplined path the easy path.

## The landscape

The platforms the learning objective lists are all real, all active, and all overlap on the core features above. They diverge on emphasis — some lead with evals, some lead with prompt management, some lead with observability, some lead with a typed-code DX. Treat the one-line framings below as entry points to each vendor's own docs. Do not pick a registry from this chapter; pick it by reading the two or three that match your shape.

- **[PromptLayer](https://docs.promptlayer.com/)** — prompt management with a non-engineer-facing editor, a prompt registry, a request log, and eval tooling. Strong fit when the PM and content-design seats are expected to be heavy users of the editor.
- **[Humanloop](https://humanloop.com/docs)** — prompt management, evals, and labeled-dataset workflows, with explicit human-feedback collection as a first-class flow. Strong fit when the team's eval strategy relies on human-rated examples.
- **[Latitude](https://docs.latitude.so/)** — open-source prompt-engineering platform; a prompt registry, PromptL templating language, and evals in one. Strong fit when the team wants a self-hostable registry.
- **[Langfuse — prompt management](https://langfuse.com/docs/prompts/get-started)** — open-source LLM engineering platform; the prompt-management module is a registry with labels (`production`, `staging`, etc.), versioning, and SDK fetch. Pairs tightly with Langfuse tracing. Strong fit when observability and prompt management are being bought together.
- **[LangSmith](https://docs.smith.langchain.com/)** — the LangChain team's platform; includes a prompt hub, evals, and trace-linked debugging. Strong fit when the stack is already LangChain-family.
- **[Portkey](https://portkey.ai/docs)** — AI gateway first, prompt management second; strong on provider-neutral routing, fallback, and governance alongside the registry.
- **[Vellum](https://docs.vellum.ai/)** — prompt + workflow management with evals and side-by-side testing; strong fit when a team wants a single tool for prompt and agentic-workflow management.
- **[Braintrust](https://www.braintrust.dev/docs)** — evals-first platform with a prompt registry attached; strong fit when the team's primary wedge is the eval loop and prompts come along for the ride.
- **[Mirascope](https://mirascope.com/docs/)** — Python-native, prompt-as-code library; prompts are typed Python classes rather than registry records; versioning rides on Git + semver decorators. Strong fit for a Python-heavy engineering team that prefers the artifact to live in the repo and treats "registry" as a thin layer on top of code. Chapter 07 picks this up.

The landscape moves. Check the vendor's own docs for current features and pricing before committing. Do not rely on a comparison matrix written more than six months ago.

## A decision frame

Rather than scoring all nine against twenty axes, resolve the choice with a short cascade.

1. **Can the editor be used by the non-engineers on your team?** If PMs and content designers will not log into the UI, you are essentially buying a storage layer with an SDK — which Git already does. Narrow to platforms whose UI your non-engineers will actually use, and ignore the rest.
2. **Where is the eval loop living?** If the team already has an eval platform (Promptfoo in CI, Braintrust, Humanloop evals), prefer a registry that integrates with it. If the team is choosing evals and registry together, consider the evals-first platforms (Humanloop, Braintrust) or the integrated platforms (Latitude, Langfuse, LangSmith). mod-106 is the authoritative module for this axis.
3. **Self-hosted vs SaaS.** Regulated industries, air-gapped environments, and companies with data-residency constraints often need self-host. Latitude and Langfuse have open-source self-host paths. Most of the others are SaaS-only.
4. **Observability coupling.** If the team is also buying tracing, Langfuse, LangSmith, and Portkey let you buy both from one vendor. mod-111 picks observability up in depth; if that decision is already made, it narrows the shortlist here.
5. **Prompt-as-code preference.** If the team strongly prefers prompts as typed Python/TypeScript artifacts under Git review with the registry acting as a publish target, Mirascope sits on one end of the spectrum. Chapter 07 is where this stance is discussed; this chapter just notes that the choice exists.

Any of the platforms above will support the lifecycle this module teaches. The point of picking is not optimality; it is *end-to-end familiarity on one platform* so you can speak the vocabulary of lifecycle fluently.

## What "stand it up end-to-end" means concretely

For the purpose of this module's exercises, standing up a registry means:

- You have a project / workspace on the platform of choice.
- You have authored at least one prompt record in it, with the fields from chapter 01 populated.
- You have published it under a `staging` label and promoted it to `production` via a label change — not a text re-edit.
- Your application code (a tiny Python or TypeScript program is enough) fetches the prompt by `(prompt_id, label)` at runtime and calls the provider SDK with the returned text and pinned decoding config.
- You can roll back by reverting the `production` label to the previous version, and your application picks up the rollback without a redeploy.
- You have at least one eval run attached to a version.

The specific SDK call varies by platform. The shape across platforms is similar — a client, a fetch-by-label method, a returned object that contains the prompt text and the pinned config. The illustrative Python below uses Langfuse's SDK as one concrete example; consult your chosen platform's documentation for the exact API:

```python
from langfuse import Langfuse
from anthropic import Anthropic

langfuse = Langfuse()
anthropic_client = Anthropic()

prompt = langfuse.get_prompt(
    name="support-handoff-summary",
    label="production",
)

response = anthropic_client.messages.create(
    model=prompt.config["model_id"],
    max_tokens=prompt.config["max_tokens"],
    temperature=prompt.config["temperature"],
    system=prompt.compile(),
    messages=[{"role": "user", "content": f"<thread>\n{thread_text}\n</thread>"}],
)
```

The three lessons in this tiny snippet, in order of importance:

1. The application does not hardcode the prompt text or the model ID. Both come from the registry fetch.
2. The application does not hardcode a version number. It fetches by label (`production`), so the registry controls what is live.
3. The application does not short-circuit the registry even in development. It fetches by `label="development"` instead, so the same code path runs in dev as in prod.

Exercise 01 of this module walks this end-to-end on whichever platform you pick.

## What belongs in the registry and what does not

A registry stores prompt artifacts. It does not store everything that makes up the LLM call. The boundary matches the one mod-104 drew with `context-engineer`:

- **In the registry:** the prompt text (system + user template + few-shot exemplars), the output-format specification, the refusal/safety clauses baked into the prompt, the decoding config, the pinned model ID.
- **Not in the registry:** the retrieved documents that fill the template slots, the tool definitions as executable code, the memory layer, the caching / prompt-cache configuration, the request-routing / fallback logic. Those are `context-engineer` or `applied-ai-engineer` territory and live in application code or configuration.

Some registries will happily store some of the "not in the registry" items (tool specs, for example). That does not mean they should be the source of truth there. Pick one source of truth per artifact and discipline the team to it.

## Summary

- A registry is the system of record for the prompt artifact defined in chapter 01 — the fields are modelled as first-class, non-engineers can read and propose edits, and application code fetches by label at runtime.
- Nine credible platforms exist (PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Portkey, Vellum, Braintrust, Mirascope). Each has its emphasis; the overlap on the core features is wide.
- A short five-question cascade — editor fit for non-engineers, eval integration, self-host, observability coupling, prompt-as-code preference — resolves the choice for most teams.
- "Stand it up end-to-end" means you can author a prompt in it, label-promote it from staging to production, fetch it by label from code, and roll back by label alone.
- The registry stores prompt artifacts. Retrieval, tools, memory, caching, and routing belong to adjacent roles and live elsewhere.
