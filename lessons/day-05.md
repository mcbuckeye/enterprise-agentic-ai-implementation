# Day 5 — Agentic AI in Regulated Environments

**One-sentence takeaway:** In regulated environments, the winning pattern is not “no autonomy”; it is controlled autonomy with explicit evidence, bounded tools, human accountability, and audit-ready traces.

## Why it matters in enterprise AI

Regulated organizations tend to make one of two mistakes with agentic AI. The first mistake is blanket prohibition: because the technology can hallucinate, leak context, or take inappropriate action, the organization blocks meaningful use and leaves productivity, quality, and learning on the table. The second mistake is uncontrolled enthusiasm: teams deploy agent-like systems under the label of “assistant,” “copilot,” or “workflow automation” without admitting that the system is shaping regulated decisions or touching governed records.

Neither posture works. Prohibition pushes work into unmanaged consumer tools, isolated pilots, spreadsheets, and shadow automations. Recklessness fails because regulated environments have memory: decisions need lineage, claims need substantiation, records need retention, access needs justification, and actions need review.

For pharma and biotech, this is not an abstract concern. An agent may summarize clinical-trial documents, draft medical-information responses, triage adverse-event signals, prepare regulatory evidence packets, support commercial field teams, classify SOP deviations, or compare competitive data. Some of those workflows are read-only. Some are advisory. Some touch quality, safety, privacy, legal, or promotional-review boundaries. The same technical pattern cannot be applied uniformly across them.

The strategic move is to design agents as controlled systems of record-facing judgment, not as free-form chatbots. That means the model is only one component. The production system needs identity, policy enforcement, source governance, evals, approval workflows, observability, incident handling, and lifecycle ownership. The agent may be probabilistic inside its reasoning step, but the environment around it should be deterministic where risk matters.

The enterprise question becomes: how do we let the agent help without letting it silently become the decision owner? In a regulated setting, humans, process owners, system owners, and compliance frameworks still own outcomes. You do not need perfect models; you need an architecture that assumes imperfect models and still produces controlled, reviewable work.

## Core concept, expanded in depth

The core concept is **controlled autonomy**. Controlled autonomy means the agent has enough freedom to reason through a bounded task, select appropriate steps, and use approved tools, but not enough freedom to define its own mandate, expand its own permissions, choose unapproved evidence, or commit high-risk actions without review.

A regulated agent should be understood through six control layers.

### 1. Intended use and risk tier

Every regulated AI system needs a declared intended use. This is more than a product description. It is the boundary condition for validation, monitoring, user training, and acceptable failure. A system that “helps employees find SOPs” is different from one that “recommends whether a deviation is reportable.” A system that “drafts a response for human review” is different from one that “sends the response.”

For each agent, define the supported process, user population, accessible data domains, influenced decisions, allowed actions, explicitly denied actions, required human review point, success metric, and unacceptable failure modes.

This sounds bureaucratic, but it is the fastest path to safe deployment. Without intended use, every later debate becomes vague. With intended use, security, compliance, product, and engineering can make concrete tradeoffs.

Risk tiering should reflect both **output risk** and **action risk**. A read-only agent answering policy questions may be medium risk if users might rely on it for compliance-sensitive behavior. A drafting agent may be higher risk if the draft could become external promotional, medical, or regulatory communication. A tool-using agent may be high risk even if its language is harmless, because it can modify records or trigger workflows.

### 2. Approved evidence, not generic context

Regulated agents should not treat all context equally. A policy PDF, a draft memo, a Slack comment, a meeting transcript, a vendor webpage, an expired SOP, and a validated knowledge article are not interchangeable evidence. The model may not understand those distinctions reliably unless the retrieval layer encodes them.

This is why RAG governance becomes part of regulated agent design. Sources need metadata: owner, effective date, approval status, document type, jurisdiction, product, study, version, confidentiality class, retention rule, and intended-use relevance. The retrieval layer should enforce source eligibility before the model sees the text.

For example, a medical-information drafting assistant should retrieve from approved response documents, labels, publications, and sanctioned medical content — not random internal notes or old slide decks. A clinical-operations agent comparing protocol amendments should know which protocol version is current and which amendment supersedes prior language. A commercial enablement assistant should distinguish approved claims from background scientific context.

The agent’s answer should carry an evidence package, not just citations pasted at the end: source title, repository, owner, version or effective date, retrieved section, eligibility rationale, confidence caveat, and conflicts or gaps detected. This lets a reviewer evaluate the work without re-running the agent mentally.

### 3. Policy enforcement outside the prompt

Prompts are not controls. They are instructions to a model. They are useful, but they are not sufficient for regulated environments. If the prompt says “do not use unapproved sources,” but the retrieval tool returns unapproved sources, the control has already failed. If the prompt says “do not send external email,” but the tool registry exposes an email-send function without approval enforcement, the system is depending on model obedience for a regulated boundary.

Controls should live in enforceable layers:

- identity and access management;
- retrieval filters;
- tool allowlists and denylists;
- policy gateways;
- transaction state machines;
- approval queues;
- rate limits and circuit breakers;
- immutable logs.

The model can propose. The policy layer decides what is allowed. This separation matters because it keeps the agent from becoming its own regulator.

A simple example: an agent preparing a vendor-risk packet may be allowed to search contracts, retrieve security questionnaires, summarize gaps, draft a follow-up email, and create an internal review task. It should not be allowed to approve the vendor, modify contract language, send the external email without review, or accept risk on behalf of security. Those restrictions should be enforced by the tool layer, not merely described in the system prompt.

### 4. Human accountability by design

Human-in-the-loop is often implemented badly. Teams add a generic approval button at the end and call the workflow compliant. In regulated environments, review must be specific enough to be meaningful.

A reviewer should see what the agent is proposing, what evidence it used, what it did not find, what assumptions it made, which policy checks passed or failed, what action approval will trigger, what record will change, and how to reject, edit, or escalate.

The human should not be forced to inspect raw traces unless necessary. The system should produce a review artifact designed for the decision: claims and references for a medical draft; before/after values and rollback path for a CRM update; trigger language and escalation rationale for adverse-event triage support.

Good review design also avoids approval fatigue. Low-risk reversible actions can be batched or auto-approved within policy. Medium-risk actions may require sampling or role-based approval. High-risk actions require explicit review. The control should match the risk, not treat every button click as equally consequential.

### 5. Validation and monitoring as lifecycle controls

Regulated agent deployment is not a one-time model test. The system changes over time: prompts change, tools change, documents change, permissions change, models change, and user behavior changes. Validation needs to cover the workflow, not just the model.

Before launch, define an eval suite that reflects intended use. For a RAG-heavy agent, test retrieval eligibility, citation accuracy, answer faithfulness, refusal behavior, conflict detection, and handling of expired documents. For a tool-using agent, test plan quality, tool selection, transaction preparation, permission enforcement, approval routing, rollback behavior, and safe failure. For a drafting agent, test style, claims discipline, evidence support, and reviewer burden.

After launch, monitor drift. Regulated environments are full of quiet failure modes. A source repository changes permissions. A new SOP supersedes an old one. A tool API begins returning a subtly different schema. A prompt update improves fluency but weakens refusals. A model routing change reduces cost but changes behavior on edge cases. Users learn to phrase requests in ways that bypass intended use.

Operational monitoring should track unsupported-answer rate, citation and source-eligibility failures, human edit rate, rejection reasons, tool-call failure patterns, latency and cost per completed task, policy-denied action attempts, and incident categories. The point is not a dashboard for its own sake; it is knowing whether the agent remains fit for its declared use.

### 6. Audit-ready traceability

If an agent influences a regulated workflow, the organization needs to reconstruct the event. That does not mean storing every token forever. It means deciding what trace data is required, where it lives, who can access it, how long it is retained, and how sensitive data is protected.

A useful regulated-agent trace includes:

- user identity and role;
- agent identity and version;
- model and prompt version;
- input request classification;
- retrieved source IDs and versions;
- policy decisions;
- tool calls and parameters;
- intermediate state transitions;
- final output or proposed action;
- reviewer decision;
- committed transaction ID;
- rollback or correction event if applicable.

Traceability is especially important for agents because the failure may not be a single bad answer. It may be a flawed chain: retrieved the wrong source, made a plausible but unsupported inference, selected the wrong tool, staged a risky action, and received a rushed approval. Without trace structure, post-hoc review becomes guesswork.

## Architecture/governance/security pattern

Use a **regulated autonomy envelope** for each agent. The envelope is a short architecture and governance artifact that travels with the system from intake through production.

```text
Regulated Autonomy Envelope

1. Intended use
   - Supported workflow:
   - User population:
   - Explicit non-uses:

2. Risk tier
   - Output risk:
   - Action risk:
   - Data sensitivity:
   - Regulatory / quality / privacy implications:

3. Evidence policy
   - Approved source classes:
   - Disallowed source classes:
   - Required metadata:
   - Citation / evidence package standard:

4. Tool policy
   - Allowed read tools:
   - Allowed write tools:
   - Denied tools:
   - Approval thresholds:
   - Rate limits / circuit breakers:

5. Human review
   - Review trigger:
   - Reviewer role:
   - Review artifact:
   - Edit / reject / escalate path:

6. Validation
   - Golden test set:
   - Adversarial tests:
   - Acceptance thresholds:
   - Regression cadence:

7. Observability and audit
   - Trace schema:
   - Retention policy:
   - Redaction policy:
   - Incident response owner:
```

Architecturally, this usually maps to a layered system:

```text
User / Workflow UI
   ↓
Intent + risk classifier
   ↓
Policy gateway ── identity, role, intended-use, data class
   ↓
Approved retrieval layer ── metadata filters, versioning, source eligibility
   ↓
Agent runtime ── planner / worker / critic within bounded task state
   ↓
Tool gateway ── allowlist, approval rules, transaction staging
   ↓
Human review queue ── evidence package, proposed action, audit context
   ↓
System of record ── committed change, transaction ID, rollback path
   ↓
Observability store ── trace, metrics, eval feedback, incident signals
```

The important pattern is that the agent runtime is surrounded. It is not the top-level authority. It receives a bounded task, approved evidence, constrained tools, and policy decisions. It produces a proposal or staged action. The surrounding system decides what can be committed.

For a pharma example, consider an agent that drafts a response to an internal medical question. The architecture should not simply let the model search everything and write confidently. It should classify the request, restrict retrieval to approved medical and scientific sources, cite source passages, detect whether the request is outside intended use, draft with required caveats, route to the right reviewer when needed, and log the evidence package. If the same agent is later extended to external communications, that is a new intended use and likely a higher risk tier — not a minor prompt update.

## Failure mode to watch

**Watch for compliance theater: controls that look reassuring but do not actually constrain the agent.**

Common examples:

- a prompt says “only use approved sources,” but retrieval is not filtered;
- an approval button exists, but the reviewer cannot see evidence or assumptions;
- logs exist, but they omit source versions, tool parameters, or prompt versions;
- access is checked at the UI, but tools run under a broad shared service account;
- the system is described as “draft only,” but users copy outputs directly into regulated workflows;
- evals test happy-path questions, but not expired documents, conflicting evidence, prompt injection, or permission boundaries;
- a low-risk pilot quietly accumulates more tools and data domains without a new review.

The regulated environment does not care what the demo was called. If the system influences regulated work, the controls need to match the actual use. This is why architecture review must revisit agents when their scope changes. Agent risk is not static; it increases as users trust the system, as more tools are connected, and as outputs move closer to decisions.

A practical test: if an auditor, quality leader, privacy officer, or medical/legal reviewer asked “why did the system do that?” could you answer from the trace without reconstructing tribal knowledge from Slack messages and Git commits? If not, the control set is not mature enough.

## Mini-exercise

Mark which workflow steps need audit-grade logging and human approval for one regulated AI use case.

Use this template:

```text
Use case:
Intended user:
Intended use:
Explicit non-use:

Workflow step | Agent role | Evidence required | Human approval? | Audit trace required?
--------------|------------|-------------------|-----------------|----------------------
Classify request |           |                   |                 |
Retrieve sources |           |                   |                 |
Summarize evidence |         |                   |                 |
Draft recommendation |       |                   |                 |
Stage system update |        |                   |                 |
Commit action |              |                   |                 |
Notify stakeholder |         |                   |                 |
Monitor outcome |            |                   |                 |
```

Do this for a concrete workflow, not a generic assistant. Good candidates: medical-information drafting, SOP deviation support, vendor-risk evidence preparation, clinical-trial protocol comparison, or CRM update preparation.

For each step, ask four questions:

1. Would a wrong output create regulatory, privacy, quality, safety, legal, or commercial risk?
2. Is the step using authoritative evidence, contextual evidence, or untrusted context?
3. Does the step change a system of record or trigger an external communication?
4. Could we reconstruct the event six months later?

If the answer to question 3 is yes, assume human approval or strong deterministic policy enforcement is required. If the answer to question 4 is no, the trace design is insufficient.

## Tomorrow preview

Tomorrow we move from regulated-use design to the build-or-buy decision: when to use enterprise platforms, vendor agents, open-source frameworks, or custom builds — and how to avoid buying a demo that cannot survive your security, data, and workflow requirements.
