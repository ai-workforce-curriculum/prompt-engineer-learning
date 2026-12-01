# Prompting as Programming

## Motivation

Two foundational pieces of writing frame the mental model this track operates from:

- [Andrej Karpathy — "State of GPT" (Microsoft Build, 2023)](https://www.youtube.com/watch?v=bZQun8Y4L2A) — the keynote that cast prompting as "programming an LLM brain" at scale and introduced the system-1 / system-2 framing to the mainstream engineering audience.
- [Reynolds & McDonell — "Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350, 2021)](https://arxiv.org/abs/2102.07350) — the paper that argued prompting is a *programming discipline*, not a *configuration hack*, and introduced the term *prompt programming*.

Internalising both is what separates a Prompt Engineer who treats prompts as *strings they tweak* from one who treats prompts as *programs they design, version, test, and reason about*. Everything downstream in this track — spec authoring (mod-103), cross-provider authoring (mod-104), versioning (mod-105), evaluation (mod-106), safety (mod-107) — operates inside that framing.

## Karpathy's framing in one page

The "State of GPT" talk builds up to a view of the LLM as a *document completion engine* whose behaviour is shaped by three overlapping disciplines:

- **Pretraining** — exposing the model to a vast corpus so that *completing next tokens* implicitly learns world knowledge, syntax, reasoning templates
- **Supervised fine-tuning (SFT)** — teaching the model to prefer helpful completions on paired instruction/response data
- **RLHF / preference training** — shaping the model with a reward signal that reflects human preference between completions

What the Prompt Engineer sees at inference time is a model that has been *programmed three times*: once by pretraining, once by SFT, once by RLHF. The prompt is the *fourth programming layer* — the only one the Prompt Engineer controls at runtime.

From this view Karpathy draws several working principles the track repeatedly uses:

1. **The LLM is a token-level simulator.** It does not "know" things in the way a database knows; it samples the next token conditioned on all prior tokens. Prompting is *conditioning*.
2. **Prompts bias the sampler, they do not command a computer.** Instruction-following is a *trained behaviour*, not an architectural guarantee. The Prompt Engineer's job is to *bias* the sampler toward the completion they want, not to issue imperatives to it.
3. **"System 2" reasoning has to be elicited.** Models default to shallow, system-1-style continuations. Chain-of-thought, scratchpads, tool-use loops, self-consistency — these are *prompt-authoring moves* that make the model *do work* before committing to an answer. Mod-102 catalogues them as patterns.
4. **Prompting is a workforce-management problem.** The talk frames the LLM as a "colleague with uneven skills" — fast, broad, unreliable, occasionally brilliant, sometimes confidently wrong. Managing a team of such colleagues looks a lot like good engineering management: clear briefs, examples, decomposition, review.
5. **Tools and retrieval are an extension of prompting.** Giving the model access to a calculator, a search tool, or a document store *moves work out of the model's weights into the context window the Prompt Engineer controls.* This is the handoff point with the context engineer peer (chapter 03).

Karpathy's practical advice slides translate 1:1 to the seven duties catalogued in chapter 01:

| Karpathy slide bullet | Chapter 01 duty |
|---|---|
| "Give it time to think" (CoT) | Reasoning elicitation |
| "Use external tools heavily" | Tool-call prompt authoring (mod-108) |
| "Experiment with few-shot" | Examples |
| "Specify desired output format" | Output shaping |
| "Retrieve and ground" | Context grounding |
| "Finetune only if you really have to" | The prompt-vs-train escalation decision |

## Reynolds & McDonell's framing in one page

The 2021 paper argues two things most people treat prompting as:

- *A configuration operation* — turning a knob on a model
- *Few-shot learning* — showing the model enough examples that it generalises

...are too narrow a view. The real practice is **prompt programming**: writing a program whose instructions are natural-language text, whose "variables" are context slots, whose "control flow" is implemented by discourse and scaffolding, and whose "debugger" is iteration against expected outputs.

Four of the paper's framings are worth internalising verbatim:

1. **"The prompt is the task description, not the training set."** The model is *not* learning your task from few-shot examples; it is being *reminded* of related patterns from pretraining. Few-shot is a conditioning technique, not an on-the-fly training procedure. This re-orients the question from "how many examples do I need" to "what cues from pretraining am I activating."
2. **"The prompt is a program whose semantics is defined by the model."** Just as a Python program's semantics is defined by CPython, a prompt's semantics is defined by Claude / GPT / Gemini / Llama. Different interpreters, different semantics, different idioms — this is the formal justification for cross-provider authoring (mod-104).
3. **"Prompt engineering is the design of task framings."** A task can be framed as classification, as rewriting, as completion, as dialogue, as code — and each framing activates different behaviours from pretraining. Reframing the same underlying problem (Mishra et al.'s "Reframing Instructional Prompts" paper, cited next door in mod-103, builds on this directly) is often more useful than tweaking wording within one framing.
4. **"Prompt programs have semantics beyond the literal instructions."** Tone, register, persona, discourse convention all condition the sampler. Writing "You are a senior medical reviewer" versus "Pretend to be a doctor" versus "Act as an experienced clinician" produces measurably different outputs because each phrase activates a different slice of pretraining data. Mod-109 revisits this directly for persona work.

## Why the two framings matter for this track

Together, Karpathy and Reynolds & McDonell give the Prompt Engineer a *vocabulary* and a *stance* that holds across the rest of the curriculum:

- **Vocabulary:** prompt-as-program, task-framing, discourse-level control flow, conditioning (not commanding), eliciting (not demanding) reasoning, tool-use as programmable context.
- **Stance:** treat prompts as *artifacts under test* with the same engineering rigour as code — version them, run them against a suite of expected outputs, review them before merge, canary them in production, roll them back on regression. This stance is operationalised in mod-105 and mod-106.

Without both: the Prompt Engineer writes prompt text that works for a demo, cannot explain why it works, cannot predict when it will fail, cannot reason across providers, cannot compose it into an agent, and cannot defend it under adversarial input. With both: the role has a working theory of the artifact.

## Concrete example: the same task, two framings

Task: "classify customer feedback into one of {bug, feature-request, praise, support-question}."

**Framing A — direct instruction (shallow prompt program):**

```
System: You are a feedback classifier. Classify the input into exactly
one of: bug, feature-request, praise, support-question.
User: The app crashed when I opened the calendar.
```

**Framing B — task-reframing per Reynolds & McDonell, with a reasoning trace per Karpathy:**

```
System: You are triaging customer feedback for a mobile-app team.
Your job is to read one feedback message and produce a short triage note
in exactly this shape:

  Reasoning: <2-3 sentences on what the message is about and which
             category best fits — use these signals: unexpected behaviour
             -> bug, requested new capability -> feature-request, positive
             sentiment with no ask -> praise, question about how to do
             something -> support-question>
  Category: <bug | feature-request | praise | support-question>

If the message mixes categories, pick the dominant one and note the
secondary in reasoning.

User: The app crashed when I opened the calendar.
```

Framing B is not longer for its own sake. It:

- Reframes the task from "classify" (a label-production task) to "triage" (a human-reviewer task) — a framing more heavily represented in pretraining
- Names the signals that discriminate categories — a scaffolded discourse move
- Elicits a system-2 reasoning step before the category — a Karpathy-style "give it time to think"
- Specifies the structure of the output and the degenerate-case policy — a Reynolds-McDonell semantics contract

These are *programming moves*. They are not "better wording"; they change the program's semantics.

Mod-102 drills this at the level of the Prompt Report's full pattern vocabulary.

## Implications for how you work day-to-day

Ten practical consequences of adopting this stance, in no particular order:

1. You *never* ship a prompt change without an eval delta (mod-105, mod-106) — because a prompt is a program and programs need tests.
2. You *name* each prompt variant you try — not "v3" but "v3-cot-with-fewshot-and-refusal-clause" — because named variants let you reason about the design space.
3. You *decompose* long prompts into reusable blocks (persona block, task block, output block, safety block) — because prompt programs benefit from modularity the same way code does.
4. You *write the expected output format down* before writing the prompt — because you can't write a program without knowing what it should return.
5. You *write failure-mode cases* alongside success cases — because programs are defined by what they refuse as much as what they produce.
6. You *keep provider-specific wording in a thin layer* (mod-104) — because the prompt program is the same; the interpreter dialect differs.
7. You *reframe before you tweak* — reaching for Mishra et al.-style reframes before trying another adjective, because a reframe can unlock more gain than ten adjective swaps.
8. You *elicit reasoning explicitly* when the task benefits — adding a `Reasoning:` field is a programming move, not a prompt-engineering trick.
9. You *compose tools into the prompt as context* (mod-108) — because tools are a programmable extension of the model's effective surface.
10. You *version the prompt in a registry* (mod-105) — because every program under change management needs a version history.

Each of these behaviours falls directly out of treating prompts as programs. The rest of the track is the operationalisation.

## Summary

- [Karpathy "State of GPT"](https://www.youtube.com/watch?v=bZQun8Y4L2A) frames the LLM as a token-level simulator that has been programmed three times before you see it; your prompt is the fourth programming layer.
- [Reynolds & McDonell (arXiv:2102.07350)](https://arxiv.org/abs/2102.07350) frames prompting as a *programming discipline* — task framings, discourse-level control flow, interpreter semantics specific to each model.
- The two framings together give the Prompt Engineer the vocabulary and the stance that the rest of the track operationalises.
- Ten day-to-day behaviours fall out of the stance; each is picked up explicitly in a later module.
