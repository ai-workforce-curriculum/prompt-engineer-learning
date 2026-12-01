# Title Cohort and Employer Segments

## Motivation

"Prompt Engineer" is a single search term that resolves to a dozen different jobs. Two postings with the same title at two different companies can be as different as "author the system prompts that ship in a consumer chat product" and "run RLHF-style data pipelines against a frontier base model." Two postings with *different* titles at two different companies can be the same job described in each company's local vocabulary.

Before you build a portfolio (chapter 02) or run a lateral-move decision (chapter 03) you have to be able to read a posting and classify it: what the title *actually* means at that employer, which employer segment the team sits in, and whether your prompt-authoring specialist altitude maps to what the hiring manager is buying. This chapter builds that classifier.

The claim is narrow: these are the title shapes and employer segments that recur in the public 2026 market. The exact title mix at a given company — and the pay band — is a live-posting question that chapter 05 hands to the next research cycle rather than inventing here.

## The title cohort

The public market uses at least eight distinct titles for the same underlying craft, each attaching to a slightly different team shape. Learn to read the title as a *signal of where the role sits inside the company*, not as a description of the work.

| Title | Where you tend to see it | What it usually means in practice |
|---|---|---|
| **Prompt Engineer** | AI-native product companies, prompt-ops tooling vendors | The canonical form of this role: prompt authoring, prompt lifecycle, prompt-centric eval |
| **AI Prompt Engineer** | Mainstream product companies adopting AI | Same as "Prompt Engineer"; the "AI" prefix often signals the title was added recently and sits inside an older org chart |
| **Senior Prompt Engineer** / **Staff Prompt Engineer** | Larger AI-native product companies, labs | Level 30+ shape — adds leading other prompt engineers, ownership of a prompt library across features, cross-team review calls |
| **Prompt & Context Engineer** | Teams that collapse the prompt-authoring and context-engineering peers into one role | Expect envelope ownership (retrieval, tool catalogue, memory) to come with the prompt artifact — closer to the `context-engineer` peer than the pure prompt-authoring shape |
| **Applied AI Engineer (Prompting)** | Applied-AI teams at mainstream product companies | A prompting-tilted applied-AI engineer; the surrounding application code is part of the job — closer to the `applied-ai-engineer` peer with prompt-authoring depth |
| **AI Content Engineer** | Content-heavy product companies (support, marketing, docs, content ops) | Prompt-authoring for content-producing features, often reporting into a content or content-design organisation rather than engineering |
| **MTS — Prompting** / **Member of Technical Staff** | Frontier labs, research-adjacent teams | Lab shape: prompting as part of data / eval / behaviour-shaping workflow for a base model, often sitting next to post-training |
| **Prompt Engineer (contract / short-term)** | Prompt-ops vendors, agencies, consultancies | Delivery-shaped engagements rather than feature ownership; useful as a bridge, not a career anchor |

Three observations that will save you time:

- **The title does not tell you the altitude.** A "Prompt Engineer" at one company can be a level-20 workflow-specialist-plus role; at another it is a level-30 specialist; at a lab, a level-40 MTS. Read the responsibilities, the compensation band (when disclosed), and the peer list before you believe the title.
- **"Prompt & Context Engineer" is the single biggest shape-mismatch risk.** If the posting combines prompt-authoring and context-engineering duties, you are applying for the peer-up role (peer altitude, broader envelope), not this role. Decide whether you want that scope *before* you prep for the interview (chapter 03 handles the lateral).
- **"MTS — Prompting" at a lab is a different career** than Prompt Engineer at a product company. Lab prompting work tends to sit alongside RLHF, data curation, red-team ops, or behaviour evals, feeding model training rather than shipping features. The craft overlaps; the career trajectory is different.

## The employer segments

The second axis is *who is hiring you*. The four segments below each change what the day job looks like, who your peers are, and what parts of this curriculum matter most.

### Segment A — Frontier labs

Anthropic, OpenAI, Google DeepMind, Meta FAIR/GenAI, Mistral, Cohere, xAI, and smaller research labs. Public role pages for these organisations surface titles like "Member of Technical Staff," "Applied AI," "AI Policy Engineer," "Technical Staff, Prompting," and increasingly "Research Engineer, Behavioral Evaluations."

- **What the job looks like:** prompt-authoring work sits *next to* the model — behaviour evals, red-team ops, constitution / spec drafting, prompt-shaped data pipelines for post-training, demo / cookbook content, developer-advocacy-adjacent prompt libraries.
- **Who your peers are:** research engineers, policy / alignment staff, safety engineers, post-training engineers, red-team leads. The product-side peer set (PM, applied-AI, content design) is sometimes absent or lives in a separate product organisation.
- **What matters most from this track:** mod-107 (safety, OWASP, instruction hierarchy, model specs), mod-109 (agent system prompts, constitutions), mod-111 (observability, incident review), mod-106 (eval authoring at the behaviour-not-feature altitude).
- **Signalling that lands here:** red-team writeups against public corpora, thoughtful engagement with lab-published specs (the [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html), [Anthropic's Constitution](https://www.anthropic.com/news/claudes-constitution), [Meta Llama Guard](https://github.com/meta-llama/PurpleLlama)), eval dashboards that look like research artefacts.

### Segment B — AI-native product companies

Companies whose entire product is an AI feature or whose core product has an AI product at its centre. Perplexity, Harvey, Glean, Cursor, Codeium, Elicit, Replit (AI products), Notion (AI products), Replicate, LangChain, Pinecone, Writer, Jasper, etc. (Named as examples of the segment shape — specific titles and compensation defer to live postings in chapter 05.)

- **What the job looks like:** feature-shaped prompt ownership for a product users pay for. Prompt library maintenance, prompt-centric eval (mod-106), prompt-safety work (mod-107), collaboration with a small cross-functional team.
- **Who your peers are:** applied-AI engineers, PMs, content / content-design, usually an eval engineer or an informal eval owner, sometimes a context engineer, usually *no* dedicated risk engineer (that work may fold into a security lead or an applied-AI lead).
- **What matters most from this track:** the full stack — mod-103 (specs from briefs), mod-104 (cross-provider), mod-105 (versioning / lifecycle), mod-106 (eval), mod-108 (structured outputs), mod-110 (collaboration), and mod-111 (observability).
- **Signalling that lands here:** a prompt library with change notes, a feature case study with an eval delta, a `why-this-prompt` memo for one shipped feature — exactly the portfolio chapter 02 builds.

### Segment C — Applied-AI teams at mainstream product companies

Mainstream SaaS / consumer product companies with a newly-formed applied-AI team: Linear, Shopify, Intercom, Zendesk, GitHub, Atlassian, Figma, Stripe, Datadog, Slack, HubSpot, etc. (Illustrative of segment shape, not an endorsement of current hiring for any specific company.) The team usually shipped its first AI feature in 2023–2024 and is scaling to several more.

- **What the job looks like:** embedding prompt-authoring discipline into an org that was not designed around LLM features. You spend real time setting up a prompt registry, writing the first prompt-change review template, authoring the first eval golden set, and negotiating ownership with incumbent roles (content design, security, legal) that did not previously carry prompt-shaped work.
- **Who your peers are:** PM, applied-AI engineer, platform engineer, content design, security, legal, sometimes an "AI program manager" at the organisational altitude.
- **What matters most from this track:** mod-101 (the scope contract), mod-105 (lifecycle — the registry you will stand up), mod-107 (safety — the review structure you will author), mod-110 (collaboration — the hardest part of the job), mod-111 (observability — operationalising incident review inside an org that already has an SRE practice).
- **Signalling that lands here:** evidence you can *work with existing engineering orgs* — a design memo (chapter 02) that reads like a design doc at their company, a scope contract (mod-101) that names real peer roles, a case study that reads as a project retrospective.

### Segment D — Prompt-ops tooling vendors

Vendors selling the toolchain the other three segments buy: prompt registries, eval platforms, observability, red-team tooling. PromptLayer, Humanloop, Latitude, Langfuse, LangSmith, Braintrust, Arize, Portkey, Vellum, Mirascope, Guardrails AI, etc.

- **What the job looks like:** a mix of being your own user (dogfooding your product's prompt-authoring workflow on internal features), designing prompt-authoring primitives (templates, variables, versioning schemes, eval shapes) that other companies will use, running developer-advocacy-flavoured prompt engineering (cookbooks, sample notebooks, customer-facing authoring guides), and partner / pre-sales support.
- **Who your peers are:** product engineers, developer advocates, solutions engineers, PM, sometimes a customer-facing "AI engineering" team.
- **What matters most from this track:** mod-104 (cross-provider — your customers all use every provider), mod-105 (lifecycle — this *is* the product), mod-106 (eval — likewise), mod-110 (collaboration — the vocabulary of other roles is the vocabulary of your customers).
- **Signalling that lands here:** a public prompt library (chapter 02), a compelling cross-provider authoring writeup, contributions to Promptfoo / Langfuse / Latitude / similar open-source tools, cookbook / blog-post evidence.

## How to classify a posting

Given a job posting with a title, you can usually place it in the 2D grid of (title shape × employer segment) in under five minutes. Work the steps in order:

1. **Which segment is the employer in?** (Lab / AI-native product / mainstream product applied-AI team / tooling vendor.) Most of the ambiguity disappears here.
2. **What is the posted title, and which title-cohort row above does it match?** If multiple match, the posting is usually in the "Prompt & Context" or "Applied AI (Prompting)" overlap zones.
3. **What is the primary deliverable the posting names?** Match it against the seven artifacts a Prompt Engineer owns (mod-101, chapter 01). If the primary deliverable is a *prompt* and its lifecycle, this is the role. If it is a *feature*, this is the applied-AI engineer peer. If it is an *eval suite*, this is the eval engineer peer. If it is a *context envelope*, this is the context-engineer peer.
4. **Who are the named peer roles on the team?** The posting usually lists the team: "you'll work with our PM, our applied-AI engineers, our content design lead." That peer list reveals your real scope.
5. **What is explicitly out of scope?** Many postings are honest about this. "You will not own the retrieval pipeline" is a clear signal the context-engineer peer exists; "you will not run the red-team programme" is a clear signal the risk-engineer peer exists.

If the posting is thin on steps 3–5, treat that as a signal in itself: the company has not yet separated prompt-authoring from the surrounding roles, which is both a risk (ambiguous scope) and an opportunity (you may get to draw the lines yourself).

## Why this matters for the rest of the module

The next four chapters all depend on this classifier:

- Chapter 02 (portfolio): a portfolio that signals strongly to *one* segment can signal weakly to another. You pick the segment first, then shape the portfolio.
- Chapter 03 (lateral paths): several of the lateral paths (into applied-AI, context, fine-tuning) are easier out of certain employer segments than others.
- Chapter 04 (interview loop): the five interview exercises are universal in shape, but the *weight* varies — labs stress safety and behaviour evals; AI-native product companies stress feature case studies; mainstream applied-AI teams stress cross-functional collaboration; vendors stress cross-provider breadth.
- Chapter 05 (pay bands, remote posture): both differ sharply by segment and need live-posting evidence to resolve.

## Summary

- The public market uses at least eight title shapes for this role; title alone does not reveal the altitude or the scope — read the responsibilities and peer list.
- There are four durable employer segments: frontier labs, AI-native product companies, applied-AI teams at mainstream product companies, prompt-ops tooling vendors. Each changes which parts of the curriculum matter most and what portfolio signals land.
- Classify any posting by segment → title row → primary deliverable → peer list → out-of-scope statements, in that order.
- Pay bands and remote posture vary sharply across segments; the specific numbers defer to live-posting evidence (chapter 05).
