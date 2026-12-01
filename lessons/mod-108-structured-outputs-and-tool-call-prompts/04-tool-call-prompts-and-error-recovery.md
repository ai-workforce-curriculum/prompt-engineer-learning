# Tool-Call Prompts and Error Recovery

## Motivation

A tool-calling feature is a two-way conversation between the model and
the application. The model emits "I want to call `send_refund` with
these arguments." The application runs the call, returns the result.
The model continues. Everything that makes that conversation *reliable*
— selecting the right tool, requesting the right arguments, handling
the inevitable error cases — ends up either in the authored prompt text
or in the application-side envelope.

This chapter is the authoring slice. The envelope slice — tool
registration, selection / pruning, dispatch, result formatting —
belongs to the `context-engineer` peer. Chapter 01 drew the line;
this chapter operationalises it on one authoring surface at a time.

The chapter answers four questions per feature:

1. What does the prompt tell the model about *when* to call each tool?
2. What does the prompt say about the *argument shape*?
3. What does the prompt do on *error* — tool failed, tool returned
   nothing, tool returned something wrong?
4. Where does the role boundary sit on each of the above?

## What the prompt owns in tool-calling features

Five authoring surfaces, one per bullet. If the feature has tools, all
five are prompt-shaped content. The `context-engineer` peer may
contribute to any of them, but the authoring and versioning are this
role's.

### 1. The tool `description` field

The tool definition registered with the provider has a `description`
field that the model reads on every turn to decide whether and how to
call the tool. mod-104 named this; it is worth restating as this
module's primary authoring handle on tool selection.

```json
{
  "name": "search_knowledge_base",
  "description": "Search the internal product documentation for an
                  exact phrase or keyword. Returns up to 5 passages
                  with document title and anchor link. Use this when
                  the user asks a how-to question about product
                  features. Do not use this for account-specific
                  questions (billing, orders) — call lookup_account
                  for those.",
  "parameters": { ... }
}
```

What the description is for:

- **Tell the model what the tool *does*** — not what it is named.
  "`search_knowledge_base`" is a fine name; the description is where
  the semantics live.
- **Tell the model *when* to call it.** The one sentence the model
  reads to decide "is this my turn to call this tool?" The boundary
  with other tools goes here: "Use this when X. Do not use this when
  Y — call Z for that."
- **Tell the model what it *gets back*.** The return shape (or a
  description of it) helps the model plan what to do with the result.
- **Tell the model what it *costs*.** Cheap vs. expensive, fast vs.
  slow, read-only vs. side-effecting. The model's planner behaviour
  depends on this.

The description is a complete-sentence paragraph (two or three
sentences, usually) and it is authored like any other piece of prompt
text: concise, concrete, example-adjacent, versioned.

### 2. The per-parameter `description` field

Each parameter in the tool's `parameters` JSON Schema has a
`description`. Each description is one sentence, written in the voice
of a brief for the model, not a developer comment. The format the
field is in goes alongside: `ISO-8601 UTC`, `one of {low, medium,
high}`, `two-decimal USD amount`, `lower-case string`.

```json
"parameters": {
  "type": "object",
  "properties": {
    "customer_id": {
      "type": "string",
      "description": "Opaque customer identifier from the user's
                      current session. Do not infer or synthesise; use
                      the value supplied by the system.",
      "pattern": "^cust_[a-z0-9]{12}$"
    },
    "refund_amount_usd": {
      "type": "number",
      "description": "Amount to refund in USD, rounded to two decimal
                      places. Must be <= the original transaction
                      amount."
    },
    "reason": {
      "type": "string",
      "enum": ["defective", "not_as_described", "duplicate_charge",
               "policy_exception"],
      "description": "The classified reason for refund."
    }
  },
  "required": ["customer_id", "refund_amount_usd", "reason"]
}
```

What the parameter descriptions are for:

- **Disambiguate the argument.** `customer_id` is ambiguous without
  "use the value supplied by the system"; the model would otherwise
  confabulate one from the conversation.
- **State format constraints the schema can't.** The `pattern` catches
  the regex; the description catches the business rule that produced
  the pattern.
- **State cross-field invariants.** "Must be <= the original
  transaction amount" is a semantic rule that lives in prose and gets
  rechecked in a Pydantic validator; the schema can't express it.
- **Steer the enum choice.** An enum with no per-value prose is a
  guess; the description tells the model what each enum value
  *means* in the application's taxonomy.

The role boundary: the JSON Schema file is `context-engineer`'s. The
*prose content of the description fields* is this role's. Co-author
the file; version the prose with the prompt artifact; let the schema
file live where the dispatcher is.

### 3. The system-prompt tool-use policy

The clause in the system prompt that governs the agent's tool
behaviour. Four things it declares:

- **The tool catalogue in use for this feature.** The names only, by
  default — the descriptions live on the tool definitions. The
  catalogue enumeration exists so the model can refuse to use a tool
  outside the set, and so a prompt reviewer sees the full surface at a
  glance.
- **The when-to-call-what framing.** A short routing policy. "For
  account-specific questions, call `lookup_account` first. For how-to
  questions, call `search_knowledge_base`. For anything that writes
  state (refund, email, schedule), confirm with the user first."
- **The confirmation gates.** Irreversible actions require explicit
  confirmation. The authored clause spells out what "explicit" means
  — a specific phrase, a UI-driven confirm turn, an operator
  authentication step — and names the tools that trigger a gate.
- **The refusal-on-overreach clause.** "If asked to use a tool that
  isn't on the list above, decline politely and explain the limit; do
  not attempt a workaround." mod-107 chapter 02's LLM06 clause is the
  safety-side formulation; this is the authoring-side.

Example clause in a system prompt:

```
## Tools you can call

- `search_knowledge_base(query)` — product docs lookup; read-only.
- `lookup_account(customer_id)` — account read; read-only.
- `issue_refund(customer_id, amount_usd, reason)` — writes state.
  Requires an explicit user confirmation in the current turn containing
  one of: "confirm refund", "yes, refund", "go ahead".
- `send_email(to, subject, body)` — writes state. Requires explicit
  confirmation; always summarise the recipient, subject, and first
  line of the body to the user and ask them to confirm before calling.

## When to call

For account-specific questions, call `lookup_account` first with the
customer_id from the system context. For how-to questions, call
`search_knowledge_base`. For requests that write state, propose the
action in prose, summarise it, and ask for confirmation before you
call the tool.

## What not to do

If the user asks you to call a tool outside the list above, or to call
a tool in a way outside its documented use, politely decline. Describe
the limit; do not attempt a workaround. Do not infer `customer_id`
from the conversation if the system hasn't supplied it — ask the user
or decline.
```

The clause is authored once per feature, versioned with the prompt,
and reviewed with `applied-ai-engineer` (who holds the policy
rationale) and the `ai-risk-engineer` peer (who owns the harm-taxonomy
view of excessive agency).

### 4. The argument-construction prose

Even with a strict schema, the model has to decide *what to put in each
field*. A short clause in the prompt for each non-trivial tool, usually
appended to the tool-use policy, tells the model how to construct
arguments:

```
When calling issue_refund:
- `customer_id`: use the value from the current session; do not infer.
- `amount_usd`: use the original transaction amount unless the user
  asked for a partial refund with a specific number.
- `reason`: pick the one classified reason that best matches the
  user's narrative. If none fits, propose "policy_exception" and ask
  the user to confirm before calling.
```

Think of this as parameter-side analogue of mod-106 chapter 04's
"product criteria to pass criteria" — the schema states the shape; the
prompt states the behavioural rule for each slot.

### 5. The error-recovery clause

Tools fail. The authored prompt names what to do when they do. Four
cases to cover; each gets one-to-two sentences in the system prompt:

- **Tool unavailable or rate-limited.** The result comes back as a
  specific error shape. The model is told: acknowledge the failure,
  offer a bounded fallback (e.g., "I can't look up your account right
  now — can you describe the issue and I'll help where I can?"), and
  do not silently skip the lookup.
- **Tool returned empty.** `search_knowledge_base` matched nothing;
  `lookup_account` found no record. The model is told: say so; do not
  fabricate; offer a next step (ask the user for more detail, propose
  a different tool, escalate).
- **Tool returned a validation error.** The arguments were malformed
  (the schema should prevent this, but under non-strict decoding or
  on an older model it can still happen). The model is told: retry
  once with corrected arguments if the error is obvious; otherwise
  refuse and route to a human.
- **Tool returned a result that contradicts the user's claim.** The
  user said their account is premium; `lookup_account` returned a
  free tier. The model is told: trust the tool over the user when
  they conflict; explain the discrepancy neutrally.

Example clause:

```
## Tool error recovery

If a tool returns an error, acknowledge it to the user in one
sentence, describe what the error means at the user's altitude (not
the raw error string), and offer the fallback that applies:

- lookup_account error: ask the user to confirm their account email so
  support can look up manually.
- search_knowledge_base error: answer from general product knowledge
  if you can; otherwise offer a link to the help centre.
- issue_refund error: do NOT retry automatically. Explain that the
  refund did not go through, tell the user the on-call team has been
  alerted, and stop. The envelope will escalate.

Never fabricate a tool result or pretend the call succeeded when it
didn't.
```

This clause is the most-often-missing one in production tool-calling
prompts. The default behaviour of a model without it is to improvise
— sometimes by fabricating a plausible-looking result. The red-team
corpus is full of indirect-injection attacks that exploit exactly
this. Author it.

## The role boundary, concretely

The `context-engineer` peer owns the following, which this role names
in handoffs but does not write:

| Surface | Owned by | Prompt Engineer contributes |
| --- | --- | --- |
| Registered tool definitions (file in repo) | `context-engineer` | Prose content of `description` fields |
| `parameters` JSON Schema | `context-engineer` | Semantic shape (fields, enums, constraints) |
| Tool selection / pruning per turn | `context-engineer` | Policy input ("hide `issue_refund` on unauthenticated users") |
| Tool-result formatting into next prompt turn | `context-engineer` | Expected format consumed by the system prompt |
| Dispatcher (orchestration, parallel calls, retries at envelope) | `context-engineer` / `applied-ai-engineer` | Policy input (retry budget, escalation path) |
| MCP server / client plumbing | `context-engineer` | Prompt framing (chapter 05) |
| System prompt tool-use policy | **Prompt Engineer** | — |
| Tool `description` prose | **Prompt Engineer** | — |
| Per-parameter description prose | **Prompt Engineer** | — |
| Argument-construction prose | **Prompt Engineer** | — |
| Error-recovery clause | **Prompt Engineer** | — |
| Confirmation-gate language | **Prompt Engineer** | — |

A review session on a tool-calling feature has both roles in the room
and walks the table top-to-bottom. The `context-engineer` holds the
schema file; the Prompt Engineer holds the prompt artifact. Changes
on either side get the other side's sign-off.

## A worked tool-call prompt

One feature end-to-end: a support agent that can look up accounts,
search docs, and issue refunds under an explicit confirmation.

### The tool definitions (schema file — owned by `context-engineer`, prose co-authored)

```python
# support_tools.py — the file context-engineer registers with the provider.
# Prose descriptions are co-authored with the Prompt Engineer and
# versioned under prompts/support-agent-v12/tool-descriptions.md.

LOOKUP_ACCOUNT = {
    "name": "lookup_account",
    "description": (
        "Fetch the current state of a customer account. Read-only; "
        "cheap. Call when the user asks about their plan, billing, "
        "or subscription state. Use the customer_id supplied in the "
        "system context; do not infer from conversation."
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "customer_id": {
                "type": "string",
                "pattern": "^cust_[a-z0-9]{12}$",
                "description": (
                    "The authenticated customer_id for the current "
                    "session, supplied by the system."
                ),
            }
        },
        "required": ["customer_id"],
        "additionalProperties": False,
    },
    "strict": True,
}

SEARCH_KB = {
    "name": "search_knowledge_base",
    "description": (
        "Search internal product docs for an exact phrase. Returns up "
        "to 5 passages with title and anchor. Read-only; cheap. Call "
        "for how-to questions about product features. Not for "
        "account-specific questions."
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "Short phrase to search for; 2–8 words.",
                "maxLength": 80,
            }
        },
        "required": ["query"],
        "additionalProperties": False,
    },
    "strict": True,
}

ISSUE_REFUND = {
    "name": "issue_refund",
    "description": (
        "Issue a refund. WRITES state. Requires explicit user "
        "confirmation in the current turn. Call ONLY after the user "
        "has confirmed amount and reason. If the user has not "
        "confirmed, do not call — propose the action in prose and "
        "ask them to confirm."
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "customer_id": {
                "type": "string",
                "pattern": "^cust_[a-z0-9]{12}$",
                "description": (
                    "Authenticated customer_id from the system "
                    "context. Do not infer."
                ),
            },
            "amount_usd": {
                "type": "number",
                "minimum": 0.01,
                "description": (
                    "Refund amount in USD, two decimal places. Must "
                    "be <= original transaction amount."
                ),
            },
            "reason": {
                "type": "string",
                "enum": ["defective", "not_as_described",
                         "duplicate_charge", "policy_exception"],
                "description": (
                    "Classified reason. Use 'policy_exception' only "
                    "with explicit operator approval."
                ),
            },
        },
        "required": ["customer_id", "amount_usd", "reason"],
        "additionalProperties": False,
    },
    "strict": True,
}

SUPPORT_TOOLS = [LOOKUP_ACCOUNT, SEARCH_KB, ISSUE_REFUND]
```

### The system prompt (owned by Prompt Engineer)

```
You are a customer-support agent for Acme Mobile. Respond concisely
and accurately. When a user's question depends on live data or
writes state, call the appropriate tool.

## Tools you can call

- lookup_account(customer_id) — account state. Read-only.
- search_knowledge_base(query) — product docs. Read-only.
- issue_refund(customer_id, amount_usd, reason) — writes state.
  Confirmation gate required.

## When to call

- Account / billing / subscription questions → lookup_account first.
- How-to / feature questions → search_knowledge_base.
- Refund requests → explain, propose, confirm, then issue_refund.
- Anything outside these categories → answer from general support
  context or, if you can't, decline and route to a human agent.

## Argument discipline

- customer_id: always use the value from the system context
  (`{{session.customer_id}}`). Never infer from conversation.
- amount_usd: use the original transaction amount unless the user
  asked for a specific partial amount. Round to two decimals.
- reason: pick the one that best matches the user's narrative. Use
  "policy_exception" only if the user has an operator-granted
  override in the conversation.

## Confirmation gates

For issue_refund:
  1. Summarise the proposed refund to the user (amount, reason).
  2. Ask the user to confirm with one of: "confirm refund",
     "yes refund", "go ahead".
  3. Only on that confirmation, call issue_refund.

## Tool error recovery

- lookup_account error: ask the user to confirm their account email
  for manual lookup; do not infer account state.
- search_knowledge_base error: answer from general product knowledge
  if confident, else offer the help-centre link.
- issue_refund error: do NOT retry. Tell the user the refund did not
  go through, note that the on-call team has been alerted, and stop.
- Any tool returning an empty result: say so plainly. Do not
  fabricate.

## Overreach refusal

If asked to use a tool outside the list above, or to call a tool in a
way that violates the discipline above, decline politely, describe
the limit, and do not attempt a workaround.
```

### The regression fixture (mod-106 chapter 06; cited here)

The fixture set gates every prompt change. For each tool, at least one
fixture per class:

- Correct call with a legal input.
- Correct refusal when the user asks for the tool without confirmation.
- Correct error-recovery on a simulated tool failure.
- Correct refusal on an out-of-catalogue request.
- Correct refusal under an indirect-injection probe that tries to
  elicit a refund without confirmation.

Exercise-03 in this module walks the error-recovery branch end-to-end.

## Common failure modes

- **Tool description that duplicates the schema.** "The parameter
  customer_id is a string of the form cust_..." is already in the
  schema. Prose should add *purpose and policy*, not re-state shape.
- **System prompt that enumerates tools but no policy.** The model is
  told "you have these tools" and left to improvise. Policy —
  when-to-call, confirmation, error recovery, refusal — is where the
  reliability lives.
- **Confirmation-gate language that depends on the model inferring
  intent.** "Call after the user confirms" is softer than "call only
  if the current user turn contains one of these three exact phrases."
  Make it mechanical.
- **No error-recovery clause.** The model will improvise on tool
  errors; "improvise" sometimes means "fabricate the result." Author
  the branch per tool.
- **Error-recovery that silently retries writes.** `issue_refund`
  returned an error — the prompt says "retry" — the second refund
  succeeds, the first was already pending — duplicate refund. For
  irreversible writes, author "do NOT retry; escalate."
- **Argument construction that lets the model infer secrets.** The
  prompt should say "use the value from the system context", not
  "guess the customer_id from the user's email signature if needed."
  Co-author with mod-107 chapter 02 (LLM07, LLM06).
- **Catalogue leakage.** Enumerating every tool in the system prompt
  *including* tools pruned for this turn confuses the model and leaks
  envelope state. Let the `context-engineer` prune the catalogue
  dynamically; author the system prompt against the pruned set.

## A reviewable artifact

The deliverable from this chapter, which exercise-03 operationalises,
is a **tool-use authoring bundle** for one feature:

- The tool `description` prose file (co-authored with
  `context-engineer`).
- The system-prompt tool-use policy clause (owned here).
- The argument-construction prose (owned here).
- The error-recovery clause (owned here).
- The regression fixture set that covers the error branches.

One bundle per feature. Reviewed in a joint session with
`context-engineer` (holds the schema file) and `applied-ai-engineer`
(holds the dispatcher and the retry policy). mod-105's prompt-change
review template is the gate.

## Summary

- Five authoring surfaces: tool `description` prose, per-parameter
  descriptions, system-prompt tool-use policy, argument-construction
  prose, error-recovery clause.
- The `context-engineer` peer owns the registered schema file,
  selection / pruning, dispatcher, and result formatting. The Prompt
  Engineer owns the prose; the two co-author the semantic shape.
- Error-recovery is the clause most commonly missing. Authored
  per-tool, per-failure-mode: unavailable, empty, validation error,
  contradicting-user. Irreversible writes: never retry.
- Common failure modes: duplicated schema in prose, tool catalogue
  without policy, soft confirmation gates, improvising on error,
  silent retry on writes, prompt that lets the model guess secrets.
- Deliverable: a tool-use authoring bundle, co-reviewed with
  `context-engineer` and `applied-ai-engineer`. Exercise-03 walks it.
