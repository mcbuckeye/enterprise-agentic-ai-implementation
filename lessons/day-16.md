# Enterprise Agentic AI Implementation — Day 16: Agent Identity, Permissions, and Least Privilege

**Week:** Week 3 — Tool Security, Orchestration & Production Controls
**Theme:** Govern agent identities like users, services, and applications.
**Exercise:** Create an agent identity and permission checklist.

## One-sentence takeaway

An enterprise agent should never be “just the model with access”; it needs a named identity, explicit delegated authority, least-privilege permissions, policy-gated tools, and audit trails that show which human, agent, data, and system participated in every action.

## Why it matters in enterprise AI

Yesterday’s lesson framed tool use as the security boundary. Today is the other half of that boundary: identity. Once an agent can retrieve restricted information, call APIs, draft records, open tickets, update systems, or trigger workflows, the question becomes: **who is acting?**

That question sounds simple, but in production agent systems it gets slippery quickly. Is the agent acting as the user who asked the question? As a shared service account? As an application identity? As a vendor-managed bot? As a workflow step inside another platform? If the answer is ambiguous, the governance model is already weak.

Enterprise software learned this lesson a long time ago. Humans have user accounts. Applications have service principals. APIs have scopes. Databases have roles. Workflows have execution identities. Privileged actions require stronger controls. Agentic AI does not eliminate those patterns; it makes them more important because the agent introduces probabilistic planning between the requester and the action.

In a regulated pharma environment, identity is not bookkeeping. It is part of the evidence chain. If an agent retrieves a policy, summarizes clinical operations data, drafts a vendor response, updates a quality record, or routes a potential safety signal, the organization must be able to reconstruct what happened. Which user requested the action? Which agent interpreted the request? Which model version ran? Which tools were called? Which data entitlements were used? Which approval was obtained? Which system of record changed?

The wrong identity model creates both security and compliance failure modes. A shared agent account with broad access can silently bypass user entitlements. A user-delegated agent with no separate agent identity can make it hard to distinguish human actions from AI-mediated actions. A vendor-hosted agent can create data residency, cross-tenant, and contractual ambiguity. An over-permissioned service principal can turn a prompt-injection incident into an enterprise incident.

The practical principle: **agents need first-class identities**. Treat them like a hybrid of service accounts, enterprise applications, and delegated assistants. They need registration, owners, purpose statements, risk tiering, scopes, expiration, monitoring, and periodic access review. If an agent cannot be represented cleanly in your identity and access-management architecture, it is not production-ready.

## Core concept, expanded in depth

Agent identity has three layers: the **human requester**, the **agent identity**, and the **execution identity** used to call specific tools. Good architecture keeps all three visible instead of collapsing them into one opaque token.

The human requester is the person or role initiating the work. This matters because the agent should usually inherit some aspect of the requester’s intent and entitlement. A commercial operations user, medical affairs user, clinical operations user, and legal reviewer may ask similar questions but should not have the same data access or action rights. In pharma, region, role, product, study, and function often matter as much as employee status.

The agent identity is the named system performing reasoning and orchestration. Examples: `medical-content-draft-agent-prod`, `vendor-risk-review-agent`, `clinical-trial-site-startup-agent`, or `service-desk-resolution-agent`. The identity should map to an owner, business purpose, approved environment, risk tier, tool registry, logging policy, and lifecycle status. This is the identity you inventory, review, monitor, and retire.

The execution identity is what the tool adapter uses against a downstream system. Sometimes the agent calls a tool using the requester’s delegated token. Sometimes it uses a constrained application identity. Sometimes it creates a draft under the agent identity and routes it to a human for approval. Each pattern is legitimate, but each has different controls.

There are four common identity patterns.

**1. User-delegated execution.** The agent acts using the user’s existing permissions. This is attractive for read-heavy knowledge systems because it preserves entitlements: if a user cannot access a document, the agent cannot access it on his behalf. It also aligns with zero-trust principles because the agent does not receive a magical superset of enterprise data.

The downside is operational complexity. Delegated tokens expire. Tool calls must respect conditional access. Long-running workflows may fail when the user session ends. More importantly, user-delegated execution can blur attribution unless every action records both `requested_by=user` and `executed_via=agent`. If a CRM field changes, the audit log should not imply that the human manually edited it if the agent proposed and performed the update.

**2. Agent-managed application identity.** The agent has its own service principal or managed identity with specific scopes. This works well for tools that need stable integration access: ticket creation, workflow initiation, retrieval from a governed index, logging to an observability system, or creating drafts in a controlled workspace.

The danger is overbreadth. Teams often start with broad application permissions because they are easier to wire up. “Read all SharePoint sites” or “write all records in this object” may get a demo working, but it creates a poor production boundary. The right design is narrow capability-based access: read only approved indexes, write only draft objects, update only approved fields, create only specific ticket types, and never send externally without a separate approval control.

**3. Brokered policy execution.** The agent calls a platform control plane, and the control plane decides whether to execute the downstream action. The agent does not hold direct credentials for the system of record. Instead, it submits a structured request: action, target object, requester, agent identity, evidence references, risk tier, and proposed change. A policy engine returns allow, deny, require approval, require stronger authentication, or route to a human queue.

This is usually the best enterprise pattern for higher-risk actions. It separates reasoning from authorization. The model may recommend an action, but a deterministic policy layer decides whether that action can happen. It also gives security, compliance, and platform teams one place to enforce standards across many agents.

**4. Human-approved execution.** The agent prepares a draft or proposed transaction, then a human approves it before commitment. This is not a primitive fallback; it is a production control pattern. It is especially useful for external communications, regulated records, safety-adjacent workflows, quality events, legal commitments, access changes, and anything where business accountability cannot be delegated to a model.

Good human approval is structured. The reviewer should see the proposed action, source evidence, confidence or uncertainty signals, policy checks passed, policy checks failed, data classification, affected systems, and rollback plan. A bare “Approve?” button attached to a generated paragraph is weak control.

Least privilege applies across all four patterns. The agent should have only the permissions required for the approved use case, in the approved environment, for the approved tools, for the approved data domains, during the approved lifecycle window. That sounds obvious, but agent projects often accumulate permissions during prototyping and never shed them before launch.

A useful mental model is to define an **agent permission envelope**:

```text
Agent: vendor-risk-review-agent-prod
Purpose: summarize vendor security responses and create remediation drafts
Requester scope: procurement, security, vendor management
Data scope: approved vendor records, submitted questionnaires, security policy corpus
Tool scope: retrieve_vendor_docs, classify_risk_findings, create_remediation_draft, open_review_ticket
Action ceiling: draft/propose only; no vendor emails; no exception approvals
Approval: human required for risk score changes and external communication
Logging: full trace, evidence references, policy decision, reviewer outcome
Review cycle: access recertification every 90 days
```

This envelope should be reviewed like any other production access grant. It should be represented in an inventory, linked to the agent’s architecture decision record, and tested in evals. The eval suite should include negative permission tests: users outside the function, documents outside scope, records in restricted geographies, attempts to call non-approved tools, attempts to escalate from draft to execute, and prompt-injection attempts that request privileged actions.

A particularly important distinction is **read privilege versus action privilege**. Many organizations are relatively comfortable with read-only RAG systems if entitlements are preserved. Action privileges deserve a much higher bar. Reading a vendor record is not the same as changing its risk tier. Retrieving approved medical content is not the same as sending a response. Summarizing clinical trial startup blockers is not the same as changing milestone dates. An agent may be allowed to observe broadly and act narrowly, but that split must be explicit.

Another distinction is **environment privilege**. Sandbox agents should not have production credentials. Development prompts should not run against live regulated systems. Test users should not be able to retrieve real patient, employee, clinical, financial, or confidential business data unless the environment has been approved for that purpose. This is basic application security, but agent prototypes routinely violate it because teams are optimizing for demo speed.

Finally, agent identity should be visible to downstream systems and humans. If an agent drafts a ticket, the ticket should say it was drafted by the agent for a named requester. If it updates a record after approval, the audit trail should capture the agent, reviewer, and policy decision. If it retrieves documents, the retrieval logs should show the agent identity and user context. Invisible agents are ungovernable agents.

## Architecture/governance/security pattern

Use an **agent identity control plane**: a standard layer that registers agents, binds them to approved tools, enforces policy, and emits audit-grade traces.

```text
User Request
  -> Agent Runtime
       - user identity
       - agent identity
       - model/prompt version
       - session context
  -> Tool Request Broker
       - tool name + schema validation
       - action risk tier
       - requester entitlement check
       - agent permission envelope check
       - data classification check
       - approval requirement check
  -> Policy Decision Point
       - allow / deny / require approval / step-up auth
  -> Tool Adapter
       - constrained downstream credentials
       - idempotency key
       - transaction log
  -> System of Record
  -> Observability + Audit Store
```

The key design choice is that the agent runtime does not directly hold broad enterprise credentials. It asks for actions through a broker that can enforce deterministic controls. This pattern is reusable across RAG agents, workflow agents, service agents, and knowledge assistants.

For governance, require every production agent to have an identity record containing:

- business owner and technical owner
- approved purpose and prohibited uses
- environment: dev, test, prod
- requester populations allowed to invoke it
- data domains and classifications allowed
- tools allowed and maximum action tier
- downstream scopes and credentials used
- approval rules and segregation-of-duties constraints
- retention and audit requirements
- eval suite, red-team results, and last access review date
- retirement or recertification date

For security, integrate the control plane with existing IAM where possible: SSO, groups, service principals, secrets management, conditional access, privileged access management, and centralized logging. Do not invent a parallel AI-only access universe unless you absolutely have to. The AI platform should extend enterprise IAM, not bypass it.

For regulated environments, add evidence discipline. Every consequential action should be explainable after the fact without replaying the model mentally. You need structured records: requester, agent, model, prompt version, tool, input object, output object, evidence references, policy decision, approver, timestamp, and result. This is not just for compliance. It is how you debug failures and earn trust.

## Failure mode to watch

The biggest failure mode is the **overprivileged helpful agent**. It starts as a productivity demo with a broad service account because broad access is convenient. Users love it because it can “just handle things.” Then the use case expands: it reads more repositories, updates more records, sends more drafts, and integrates with more workflows. Nobody revisits the original permissions because the agent is already useful.

Eventually, one of three things happens. It retrieves data the requester should not have seen. It changes a record outside its intended scope. Or it is manipulated by untrusted context into calling a tool it should never have had. The postmortem then reveals that the agent did not fail because the model was uniquely reckless. It failed because the architecture gave a probabilistic system a standing pool of excessive authority.

Watch for these warning signs:

- shared service accounts with broad read/write access
- tools described by system names instead of narrow capabilities
- no distinction between user identity and agent identity
- audit logs that only show a bot account, not the requester and approver
- prompts used as authorization controls
- agents that can both recommend and approve the same action
- production credentials in prototype environments
- no access recertification or owner for the agent identity

If you see these patterns, the fix is not “write a safer prompt.” The fix is to shrink the permission envelope, broker tool calls through policy, separate draft from execute, and make attribution explicit.

## Mini-exercise

Create an agent identity and permission checklist for one proposed enterprise agent. Use a real candidate if possible: medical content assistant, clinical operations tracker, vendor-risk reviewer, service desk resolver, contract intake assistant, or business-development scout.

Fill in this template:

```text
Agent name:
Business owner:
Technical owner:
Approved purpose:
Explicit non-goals:
Requester groups allowed:
Data domains allowed:
Data domains prohibited:
Allowed tools:
Maximum action tier: read / draft / propose / reversible execute / consequential execute
Execution identity pattern: user-delegated / managed agent / brokered / human-approved
Approval requirements:
Downstream systems touched:
Audit fields required:
Negative permission tests:
Access review cadence:
Retirement trigger:
```

Then answer one hard question: **What is the most damaging thing this agent could do if its current permissions were misused?** If that answer is uncomfortable, good. It means you have found the design pressure that should shape the permission envelope.

## Tomorrow preview

Tomorrow we go after the most important adversarial pattern in agent systems: **prompt injection and untrusted context**. The core lesson: documents, emails, webpages, tickets, and tool outputs are not instructions. They are data, and the runtime has to treat them that way.
