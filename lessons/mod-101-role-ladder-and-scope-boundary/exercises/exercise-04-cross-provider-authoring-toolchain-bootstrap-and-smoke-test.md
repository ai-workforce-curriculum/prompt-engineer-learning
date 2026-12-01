# exercise-04: Cross-provider authoring toolchain bootstrap and smoke test

**Estimated effort:** 2 hours

## Objective

Stand up the end-to-end prompt-authoring toolchain described in chapter 06 on your working machine, with every component passing a trivial smoke test. From the end of this exercise onwards, every subsequent module can assume the toolchain exists and can rely on it in examples without re-bootstrapping.

Reinforces chapter 06 ("Cross-Provider Authoring Toolchain").

## Prerequisites

- Finished chapter 06.
- API accounts and keys for all three managed providers (free-tier / trial credits are fine for smoke tests).
- Python 3.11+ and Node.js 18+ on your machine.
- At least 5 GB of free disk space for an open-weight model.
- A free-tier or trial account on one of the five prompt-registry platforms.

## Steps

1. **Create the sandbox directory.** Use the shape from chapter 06:

   ```
   prompt-engineering-sandbox/
   ├── .env                # gitignored
   ├── pyproject.toml      # or requirements.txt
   ├── prompts/
   ├── evals/
   ├── fixtures/
   ├── scripts/
   └── notes/              # from exercises 01–03
   ```

   Initialise it as a git repo. Add `.env`, `__pycache__/`, `.venv/`, `node_modules/` to `.gitignore` before anything else.

2. **Install the three managed-provider SDKs** into a Python virtual environment:

   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install anthropic openai google-genai python-dotenv
   ```

   Add your three API keys to `.env` (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`). Confirm `.env` is gitignored.

3. **Write and run the cross-provider smoke test.** Save as `scripts/smoke_test_managed_providers.py`, using the chapter 06 example as the starting point (verify current model IDs in each provider's docs when you run it). Run it; confirm you get three `ok` outputs. Commit the script.

4. **Install one open-weight runtime** of your choice (Ollama, llama.cpp, or vLLM — chapter 06 gives the Ollama quickstart). Pull a small model (e.g. `llama3.2:3b` for Ollama). Write `scripts/smoke_test_open_weight.py` that issues the same `ping -> ok` prompt against the local model via the runtime's HTTP API. Run it; commit the script.

5. **Install [Promptfoo](https://www.promptfoo.dev/docs/intro/)** (`npm install -g promptfoo` or use `npx`). Create `evals/smoke/promptfooconfig.yaml` that compares the three managed providers on the trivial `ping -> ok` task with one `contains: ok` assertion. Run `promptfoo eval`, then `promptfoo view`; confirm the UI opens and all three providers pass. Commit the config and a screenshot of the results UI to `notes/04-promptfoo-smoke.md`.

6. **Pick a prompt registry.** Create a free-tier account on one of: [PromptLayer](https://docs.promptlayer.com/), [Humanloop](https://humanloop.com/docs), [Latitude](https://docs.latitude.so/), [Langfuse](https://langfuse.com/docs/prompts/get-started), [LangSmith](https://docs.smith.langchain.com/). Follow its quickstart to:
   - Create your first prompt in the registry, named `mod-101-smoke`, with content `Reply with exactly 'ok' and nothing else.`.
   - Tag it `v1.0.0`.
   - Write `scripts/smoke_test_registry.py` that fetches the prompt by name and version using the registry's SDK, sends it to one of the managed providers, and prints the result.
   - Commit the script.

7. **Document your toolchain picks.** In `notes/04-toolchain.md`:
   - List the exact version of every SDK, runtime, and CLI you installed. Use `pip freeze`, `npm list -g --depth=0`, `ollama --version`, and so on.
   - Record which open-weight runtime you picked and the model ID you pulled.
   - Record which prompt registry you picked and one sentence on why.
   - Note any installation gotchas you hit, so future-you doesn't repeat them.

## Acceptance criteria

- `scripts/smoke_test_managed_providers.py` runs end-to-end and prints three `ok` lines (one per provider).
- `scripts/smoke_test_open_weight.py` runs end-to-end against a locally-running open-weight model and prints `ok`.
- `promptfoo eval` on `evals/smoke/promptfooconfig.yaml` passes on all three providers; screenshot in `notes/04-promptfoo-smoke.md`.
- `scripts/smoke_test_registry.py` fetches `mod-101-smoke@v1.0.0` from your chosen registry and the roundtrip returns `ok`.
- `notes/04-toolchain.md` records exact versions and picks.
- The sandbox repo is clean: `.env` gitignored, no committed API keys, no `__pycache__` or `node_modules` noise.

## Stretch goals

- Add a `scripts/smoke_test_open_weight_via_promptfoo.py` or extend `evals/smoke/promptfooconfig.yaml` with a fourth provider line pointing at your local open-weight runtime (Promptfoo supports [custom / HTTP providers](https://www.promptfoo.dev/docs/providers)). Confirm the eval UI now shows four columns.
- Add a `justfile` or `Makefile` with targets `smoke-managed`, `smoke-open-weight`, `smoke-promptfoo`, `smoke-registry`, `smoke-all`. Future modules can hang off `smoke-all` as a pre-flight check.
- Write a second eval config `evals/smoke-tone/promptfooconfig.yaml` that tests a *tone* instruction ("reply in a single polite sentence") across the three providers with an `llm-rubric` assertion scored by Claude. Note which provider's output most reliably matches the rubric and form a short hypothesis for why.
