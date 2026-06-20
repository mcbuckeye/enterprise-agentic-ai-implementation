# Day 4 — Choosing the Right Architecture by Use Case

**One-sentence takeaway:** Choose an agent architecture by matching the workflow's value, action risk, evidence requirements, latency needs, and data sensitivity — not by defaulting every use case to the most autonomous design.

## Why it matters in enterprise AI

Architecture choice is the first real governance decision in an agent program. By the time a team is arguing about model selection, framework preference, or prompt style, they may already have made the most important decision implicitly: how much autonomy the system gets, what evidence it must use, what tools it may call, and where humans intervene.

That implicit choice is dangerous in enterprises because use cases look deceptively similar at the demo layer. A chatbot that summarizes internal policy, an agent that drafts a medical-information response, an assistant that prepares a vendor-risk packet, and a workflow that updates CRM records can all appear to be “ask a question, get useful output.” Underneath, they have very different control requirements. One needs high citation fidelity. Another needs approved-source restrictions and review. Another needs multi-system orchestration. Another crosses into write actions that can affect downstream business records.

If you use the same agent architecture for all of them, you will over-control simple cases and under-control risky ones. Over-control kills adoption: users wait too long, approvals pile up, and the system feels like governance theater. Under-control creates the obvious failure modes: hallucinated answers, inappropriate tool calls, data leakage, uncontrolled changes, and audit gaps. The better approach is to treat architecture as a fit-for-purpose decision.

For regulated pharma, enterprise AI enablement, RAG platforms, workflow automation, and agents that may touch scientific, medical, commercial, and operational data, this matters because the organization needs a portfolio model. Some workflows should remain deterministic automations with a small LLM step. Some should be copilots that draft but do not execute. Some should be supervised agents with tool access and approval gates. A few may justify higher autonomy once they have evidence, evals, monitoring, and rollback.

The enterprise question is not “Can an agent do this?” It is “What is the minimum autonomy architecture that reliably delivers the business outcome with acceptable risk?”

## Core concept, expanded in depth

The core concept is architecture selection by control envelope. A control envelope defines what the system is allowed to know, decide, do, and change. It combines workflow scope, data boundaries, tools, permissions, review points, evaluation gates, and operational monitoring.

A useful selection model has five dimensions.

### 1. Business value and repeatability

Start with value, but separate value from novelty. High-value use cases are not always the best first agent candidates. The best early enterprise candidates are valuable, frequent, bounded, and measurable. If the workflow occurs rarely, depends heavily on tacit executive judgment, or has no measurable completion criteria, agent autonomy will be difficult to justify. If it occurs daily, has clear inputs and outputs, and consumes expensive expert time, it is a better candidate.

Examples:

- Good first candidate: internal policy Q&A with citations and feedback capture.
- Strong but more complex candidate: clinical-trial document comparison across protocols, amendments, and SOPs.
- Poor early autonomy candidate: making final go/no-go portfolio investment decisions.
- Good workflow-agent candidate: preparing draft vendor-risk evidence packets from known repositories.

The architecture should reflect repeatability. Repeated workflows deserve templates, typed state, eval sets, and instrumentation. One-off strategic work may be better served by a copilot experience that helps a human reason, not by an autonomous agent that pretends the judgment can be automated.

### 2. Action risk

Action risk is the degree to which the system can change the world. This is where agent architecture diverges sharply from standard RAG.

A read-only answer engine has output risk: it may say something wrong. A drafting assistant has communication risk: a human may use weak or inappropriate language. A tool-using agent has action risk: it may update records, trigger workflows, send messages, open tickets, change permissions, or move data between systems.

Action risk should drive autonomy level:

- **Answer:** retrieve and generate responses, no persistent changes.
- **Draft:** produce an artifact for human editing.
- **Recommend:** propose a decision or next action.
- **Prepare:** stage a transaction, ticket, or record change but do not submit.
- **Execute with approval:** perform action only after human or policy approval.
- **Execute autonomously:** perform low-risk, reversible actions inside explicit bounds.
- **Monitor and self-correct:** detect conditions, initiate remediations, and escalate exceptions.

Most enterprise agents should live in the middle: prepare, recommend, execute with approval. Full autonomy should be earned through low consequence, reversibility, strong telemetry, and proven eval performance.

### 3. Evidence and provenance requirements

Some use cases can tolerate approximate language. Many enterprise use cases cannot. In pharma, any workflow involving medical, scientific, regulatory, quality, safety, legal, or commercial claims needs provenance discipline. The agent must know which sources are allowed, which are current, which are authoritative, and which are merely contextual.

A lightweight assistant might use broad search across a workspace. A regulated knowledge agent needs source classes, version control, metadata, approval status, jurisdiction, effective dates, document owners, and citations that survive audit. Multi-hop questions raise the bar further because the system must show how evidence from multiple documents was combined.

If the use case requires audit-grade evidence, do not choose an architecture where the model freely blends retrieved passages, memory, web content, and user-provided text. Use a RAG pipeline with explicit retrieval policy, source filtering, reranking, citation requirements, evidence packaging, and answer validation. The model can synthesize; it should not silently decide what evidence class is permissible.

### 4. Latency and interaction pattern

Architecture also depends on how the work is consumed. A user-facing assistant answering a quick policy question needs low latency and predictable interaction. A background agent assembling a due-diligence packet can take minutes, run parallel retrieval, perform validation, and produce a richer artifact. A monitoring agent may run continuously and only interrupt when thresholds are crossed.

Trying to force every use case into a chat interface is a common mistake. Some work should be conversational. Some should be event-driven. Some should be batch. Some should be embedded inside existing systems as a button, queue, or side panel.

Latency tolerance changes the design. If the user expects an answer in five seconds, the architecture should be simple: retrieve, generate, cite, maybe run a small verifier. If the process supports a two-minute wait, you can add planning, multiple retrieval passes, tool calls, critic review, and human approval routing. If the task is asynchronous, the agent can operate as a workflow participant with durable state and alerts.

### 5. Data sensitivity and permission boundaries

Data sensitivity determines identity, isolation, and logging requirements. A general HR policy assistant, a confidential BD opportunity finder, and a clinical operations agent should not share the same retrieval scope, memory, or tool registry. Enterprise agents need least privilege just like services and users.

For a regulated or confidential workflow, ask:

- Which data domains may the agent access?
- Is access inherited from the user, assigned to the agent, or both?
- Can retrieved context cross business-unit, geography, or project boundaries?
- Are prompts, traces, and tool outputs stored? If so, where and for how long?
- Can the model provider or platform process this data under the relevant contractual controls?
- What must be redacted before observability or eval review?

A high-sensitivity use case may still be a strong agent candidate, but only with the right architecture: scoped identity, private retrieval, tool-level authorization, redacted traces, tenant isolation, human review, and clear data retention.

## Architecture/governance/security pattern

A practical decision pattern is the **Value × Risk Architecture Matrix**. Place each use case on two axes: business value and action/regulatory risk. Then choose the simplest architecture that satisfies the quadrant.

```text
Low risk / Low value
  → Do not build, or use standard productivity tools.

Low risk / High value
  → Read-only RAG, drafting copilots, lightweight workflow assists.
  → Optimize for adoption, speed, feedback, and measurable time saved.

High risk / Low value
  → Usually reject, defer, or keep fully manual.
  → If required, use deterministic workflow with strict human control.

High risk / High value
  → Supervised agent architecture.
  → Typed workflow state, policy gateway, source governance, tool sandbox,
     approval gates, eval suite, observability, rollback, and lifecycle owner.
```

For each proposed agent, require an architecture decision record with a short but explicit control envelope:

```text
Use case: Vendor risk packet preparation
Business outcome: Reduce manual evidence collection for security/procurement review
Autonomy level: Prepare + recommend, no autonomous approval
Data domains: contracts, DPA, security questionnaires, vendor inventory
Tools: document search, vendor profile read, draft email, task creation
Denied tools: contract modification, vendor approval, external send without review
Evidence standard: cite source artifact, owner, date, repository, confidence
Human review: required before external communication or risk acceptance
Rollback: delete draft task/email; no committed business decision
Eval gates: extraction accuracy, missing-document detection, policy compliance
Observability: trace retrieval, tool calls, cited evidence, reviewer decision, cycle time
Owner: procurement product owner + security control owner + platform owner
```

The pattern is deliberately bureaucratic in the right place. It prevents teams from smuggling production autonomy through a demo. It also accelerates good ideas because reviewers can see the risk tier, controls, and operational model quickly.

Security should be embedded through a policy gateway rather than scattered across prompts. The model may propose an action, but the gateway decides whether the action is allowed for this user, this agent, this data class, this tool, and this workflow state. That distinction matters. Prompts are instructions; policy gateways are enforcement.

## Failure mode to watch

The failure mode is **architecture inflation**: using a fully agentic design because it is more exciting than the workflow requires.

Architecture inflation shows up as planners where a fixed workflow would work, autonomous tool calls where a draft queue would be safer, broad retrieval where a curated corpus is required, and multi-agent systems where one deterministic service plus one model call would be easier to validate. It increases cost, latency, evaluation complexity, and incident surface area without increasing business value.

The inverse failure also exists: **architecture denial**. That is when a team insists it has “just a chatbot” even though the system is making recommendations, shaping decisions, invoking tools, or moving data. If users rely on it operationally, it needs controls whether or not the team calls it an agent.

A strong review process catches both. Ask: what can the system change, who may rely on it, what evidence does it use, what happens when it is wrong, and how would we reconstruct the event during an audit?

## Mini-exercise

Take ten candidate enterprise AI use cases and place them on a value-vs-action-risk matrix. For each, assign the minimum viable architecture.

Use this table:

```text
Use case:
Primary user:
Business value: low / medium / high
Action risk: none / draft / recommend / prepare / execute
Data sensitivity: low / medium / high / regulated
Evidence requirement: none / useful / citation-grade / audit-grade
Latency pattern: interactive / async / batch / monitoring
Recommended architecture:
Human review point:
Denied capabilities:
Success metric:
```

For a pharma AI portfolio, include a mix such as: SOP Q&A, medical information drafting, CRM update preparation, clinical-trial protocol comparison, vendor risk packet preparation, competitive intelligence summarization, field medical insight clustering, adverse event triage support, internal training recommendation, and executive portfolio briefing.

The point is not to get the matrix perfect. The point is to force architecture decisions into the open before the build starts.

## Tomorrow preview

Tomorrow is Day 5: **Agentic AI in Regulated Environments**. We will go deeper on controlled autonomy: how to design agents that can be useful in regulated workflows without pretending that governance, validation, privacy, and audit obligations disappear just because the interface is conversational.
