# Day 27: Operating Model: Who Owns the Agent?

**One-sentence takeaway:** A production agent is not owned by “AI” or “IT” in the abstract; it needs explicit product, process, data, tool, security, compliance, support, and lifecycle owners before it is allowed to affect real enterprise work.

## Why it matters in enterprise AI

Most failed enterprise agent programs do not fail because the model is incapable. They fail because ownership is ambiguous. The pilot has an enthusiastic sponsor, a clever prompt, a demo workflow, and maybe even a working integration. Then the system moves toward production and basic questions become surprisingly hard: who approves a new tool? Who investigates a bad answer? Who owns the source documents? Who decides whether the agent can move from draft mode to execution mode? Who responds when a business user says the agent’s output is wrong? Who signs off that the control evidence is sufficient for a regulated process?

Traditional software ownership is already complex, but agents add two complications. First, they cross boundaries. A clinical operations agent might read SOPs, retrieve trial documents, call CTMS APIs, draft site communications, and summarize quality issues. That touches process, data, systems, compliance, security, legal, and frontline operations. Second, agents behave probabilistically. Even when controls are deterministic, the plan and reasoning path may vary. That means ownership cannot stop at “the application works.” Someone must own the behavior envelope: what the agent is allowed to know, decide, recommend, and do.

In regulated pharma, vague ownership is not just an operating inconvenience. It creates audit exposure. If an agent contributes to a GxP-adjacent workflow, inspection readiness depends on being able to explain intended use, validation scope, change control, training, access control, monitoring, deviation handling, and retirement criteria. Even for non-GxP workflows, the same logic applies commercially: medical, regulatory, privacy, intellectual property, and cyber risks need named accountable humans.

The practical takeaway: every production agent needs an operating model, not just an architecture diagram. The operating model defines who owns the agent as a product, who owns the business process it participates in, who owns each critical dependency, and who has authority to change autonomy level over time.

## Core concept, expanded in depth

Think of an enterprise agent as a managed digital worker plus a software product plus an integration surface. That framing is useful because each part implies different ownership.

As a managed digital worker, the agent needs a role definition. What job is it doing? What work is explicitly outside its scope? What training materials define acceptable performance? Who supervises it? How is its work reviewed? What happens when it makes a mistake? You would not place a human contractor into a regulated workflow without role boundaries, training expectations, and escalation paths. The same discipline should apply here.

As a software product, the agent needs a roadmap, backlog, release process, support model, incident process, and lifecycle plan. Prompts, retrieval configuration, tools, model routing rules, policies, and evaluation sets are product assets. They change over time. If nobody owns the backlog, the agent slowly becomes a fragile artifact: useful enough that people depend on it, but unmanaged enough that nobody can safely improve it.

As an integration surface, the agent needs dependency ownership. Tool connectors, API permissions, identity, secrets, data contracts, retrieval indexes, and logging pipelines all have owners. A model output may look like the visible intelligence, but the operational risk often lives in dependencies. A stale knowledge source, overbroad permission, broken API schema, or missing audit event can create more enterprise risk than the prompt itself.

A good operating model separates accountability from contribution. Many teams contribute to an agent; fewer should be accountable. A typical production agent should have at least these named roles:

- **Business process owner:** accountable for the workflow outcome and process fit. This person decides whether the agent is solving the right problem and whether the redesigned workflow is acceptable.
- **Agent product owner:** accountable for the agent as a managed product: roadmap, backlog, adoption, releases, metrics, user feedback, and benefit realization.
- **Technical owner:** accountable for implementation quality, integration design, deployment, reliability, and maintainability.
- **Data/content owner:** accountable for source content quality, permissions, freshness, provenance, retention, and domain-specific metadata.
- **Tool owner:** accountable for each system action exposed to the agent, including API behavior, rate limits, permission model, rollback, and change notifications.
- **Security owner:** accountable for identity, access, secrets, threat model, prompt-injection controls, logging, and abuse detection.
- **Compliance/quality owner:** accountable for intended use classification, validation expectations, SOP impact, audit evidence, and deviation handling.
- **Support owner:** accountable for user support, triage, incident routing, known issues, and communication during degradation.
- **Model/platform owner:** accountable for shared model gateways, routing, observability, cost controls, platform standards, and reusable components.

The exact titles can vary. The key is that the responsibilities cannot be left implicit.

The most important distinction is between **workflow accountability** and **agent accountability**. The business process owner owns the business result. The agent product owner owns the agent capability. Security owns security controls. Compliance owns compliance interpretation. No single person can responsibly own all of that in a large enterprise. But one person must be clearly accountable for the agent’s overall product lifecycle, otherwise every incident becomes a committee meeting.

The operating model also needs decision rights. Not every owner gets to approve every change. Define who can make these decisions:

1. Move the agent from read-only to draft mode.
2. Move the agent from draft mode to supervised execution.
3. Add a new data source.
4. Add or modify a tool.
5. Change model, prompt, retrieval strategy, or routing policy.
6. Approve exceptions to policy.
7. Declare an incident or suspend the agent.
8. Retire the agent or merge it into a platform capability.

Decision rights should scale with risk tier. A low-risk internal FAQ assistant may only need product and platform approval for routine changes. A regulated workflow agent that drafts quality investigation summaries or touches trial operations data needs formal change control, validation evidence, and compliance sign-off.

## Architecture/governance/security pattern

Use an **Agent Ownership and RACI Pack** as a mandatory production-readiness artifact. It should sit alongside the architecture diagram, eval pack, threat model, and rollout plan.

A practical pack includes five artifacts.

### 1. Agent charter

The charter defines the agent’s intended use in plain language:

```text
Agent name: Clinical Site Query Triage Assistant
Business outcome: Reduce site-query triage time while preserving human accountability.
Primary users: Clinical operations managers and study team leads.
Autonomy level: Draft + recommend; no autonomous external communications.
In scope: classify incoming site questions, retrieve relevant SOP/protocol sections, draft suggested response, flag potential escalation.
Out of scope: final medical judgment, regulatory commitments, protocol deviations, direct site email sending.
Production owner: Clinical Ops Digital Product Owner.
Process owner: Head of Study Operations Process Excellence.
```

The charter prevents scope drift. Without it, users and sponsors will gradually ask the agent to do adjacent work, and the control model will lag behind actual use.

### 2. RACI matrix

Use RACI to separate responsible, accountable, consulted, and informed roles. For agents, avoid huge matrices that nobody reads. Focus on recurring decisions and incidents.

```text
Decision / Activity                         Product  Process  Tech  Data  Security  Compliance  Support
Define intended use                         A/R      A/R      C     C     C         C           I
Approve new retrieval source                A        C        R     A/R   C         C           I
Approve new write-capable tool              A        C        R     C     A/R       C           I
Move from draft to supervised execution     A        A/R      R     C     C         A/R         I
Review monthly quality dashboard            A/R      R        C     C     C         C           I
Handle incorrect recommendation incident    A/R      R        R     C     C         C           A/R
Suspend agent for safety issue              A        C        R     C     A/R       A/R         A/R
```

The point is not bureaucratic neatness. The point is speed under stress. When something goes wrong, the organization should already know who decides, who investigates, and who communicates.

### 3. Dependency ownership map

Every agent depends on assets outside the prompt. Map them explicitly:

```text
Knowledge sources:
- Global SOP repository — owner: Quality Systems; freshness SLA: 30 days after SOP effective date.
- Protocol documents — owner: Study team document control; access inherited from trial team membership.
- Internal FAQs — owner: Clinical Ops enablement; reviewed monthly.

Tools:
- CTMS read API — owner: Clinical platform team; read-only scope; schema-change notice required.
- Ticketing create API — owner: ITSM platform team; low-risk write action; rollback by ticket closure.

Controls:
- Agent identity — owner: IAM team; service account reviewed quarterly.
- Trace store — owner: AI platform team; retention 18 months.
- Eval suite — owner: agent product owner plus process SMEs; refreshed after major SOP/process changes.
```

This map is especially important in pharma because ownership often follows regulated document or system boundaries. The AI team may operate the agent, but it does not own protocol truth, SOP truth, or system-of-record semantics.

### 4. Change-control policy

Not every change needs the same process. Define change classes:

- **Class 0: operational tuning** — dashboards, labels, non-behavioral UI text. Product owner approval.
- **Class 1: prompt/retrieval tuning within approved intended use** — requires regression eval pass and product approval.
- **Class 2: new data source or model route** — requires data owner, security, and eval review.
- **Class 3: new write-capable tool or autonomy increase** — requires security, compliance, process owner, and production-readiness review.
- **Class 4: regulated intended-use expansion** — requires formal change control, validation impact assessment, training update, and potentially SOP revision.

This is the pattern that keeps governance from becoming an approval swamp. Low-risk changes move fast. Risk-changing changes receive adult supervision.

### 5. Runbook and escalation path

A production agent needs a runbook before launch. Include:

- how to disable the agent or a specific tool;
- who receives quality, safety, cost, and latency alerts;
- severity definitions;
- incident response steps;
- communication templates;
- rollback procedure;
- evidence to preserve;
- support routing for user complaints;
- post-incident review cadence.

For higher-risk agents, add a “kill switch owner” and a maximum response time. A system that can act must also be easy to stop.

## Failure mode to watch

The common failure mode is **orphaned accountability after pilot success**.

During the pilot, ownership feels obvious because the founding team is close to the work. The business sponsor, AI builder, and a handful of SMEs sit in the same meetings. Issues get fixed informally. Users know whom to message. The agent’s limits are socially understood.

Then adoption expands. New teams use the agent without the original context. Data sources change. A platform team updates the model gateway. A business system modifies an API. The compliance reviewer who understood the pilot moves on. Nobody is malicious; the ownership model simply never matured. The agent becomes production-critical while still governed like a demo.

Symptoms include:

- no single owner can explain the current intended use;
- eval failures are seen but not assigned;
- source-document freshness is assumed, not measured;
- tool permissions accumulate over time;
- prompts are changed without regression testing;
- users cannot tell whether output is advisory or approved;
- support tickets bounce between AI, IT, and business teams;
- incidents trigger blame-oriented meetings instead of a rehearsed runbook.

In regulated environments, this can become especially ugly because informal pilot assumptions are hard to defend after the fact. If the agent materially influenced a decision, an auditor or internal quality reviewer will expect evidence: who approved it, what controls were active, what training users received, what logs exist, and how deviations were handled.

The prevention is simple but not optional: do not graduate a pilot to production until ownership is explicit, decision rights are written down, and dependency owners have accepted their responsibilities.

## Mini-exercise

Create a one-page RACI for an agent you might actually deploy at BeOne. Pick something realistic, such as:

- a clinical trial document Q&A and drafting assistant;
- a regulatory intelligence monitoring agent;
- an internal AI training recommendation agent;
- a business development opportunity triage agent;
- an IT ticket classification and resolution assistant.

For the chosen agent, fill in:

1. **Production owner:** who owns the agent as a product?
2. **Business process owner:** who owns the workflow outcome?
3. **Data/content owners:** who owns each major source of truth?
4. **Tool owners:** who owns each system the agent can call?
5. **Security owner:** who signs off on identity, access, and threat model?
6. **Compliance/quality owner:** who determines validation, SOP, and evidence requirements?
7. **Support owner:** who receives user issues and incidents?
8. **Decision rights:** who can approve autonomy increases, new tools, and emergency suspension?

Then add one row for each of these lifecycle moments:

- launch to pilot;
- pilot to production;
- new data source;
- new write-capable tool;
- monthly quality review;
- incident response;
- retirement.

If you cannot name an accountable owner for a row, that is not an administrative gap. It is a production-readiness gap.

## Tomorrow preview

Tomorrow we move from ownership of individual agents to governance across the portfolio: the enterprise agent governance board, agent inventory, risk tiering, approval paths, and how to accelerate reuse without turning governance into a swamp.
