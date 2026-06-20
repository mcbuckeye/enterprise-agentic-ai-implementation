# Day 2 — The Enterprise Agent Reference Architecture

**One-sentence takeaway:** A production enterprise agent is not a model endpoint; it is a governed system of identity, policy, context, orchestration, tools, evaluation, observability, and human-control planes wrapped around model reasoning.

## Why it matters in enterprise AI

Yesterday’s lesson separated answer-generating LLM applications from agents that observe, decide, act, and inspect outcomes. Today is the architecture layer that makes that distinction operational. The most common enterprise failure pattern is to treat the model as the architecture: pick a foundation model, connect it to a vector database, add a few tools, and call it an agent. That can work for demos. It does not survive production review in a regulated enterprise.

The reference architecture matters because agency moves risk out of the chat window and into business systems. If the agent can retrieve controlled content, call internal APIs, update workflow state, draft regulated communications, or trigger downstream automation, then the surrounding controls determine whether the system is acceptable. Model quality still matters, but it is not enough. You need to know who invoked the agent, what data the agent was allowed to see, why a tool call was permitted, what evidence supported the response, what changed in a system of record, whether the action required approval, and how the whole trajectory can be audited later.

In pharma, biotech, and other regulated environments, this is not bureaucracy for its own sake. It is how you make useful autonomy possible. The alternative is either blanket prohibition — no agents anywhere near meaningful workflows — or uncontrolled local experimentation, where teams quietly wire LLMs into process gaps without enterprise-grade controls. A reference architecture gives the organization a reusable path: teams can move faster because the policy, logging, eval, and security primitives are already defined.

## Core concept, expanded in depth

The simplest useful definition of an enterprise agent reference architecture is this: a repeatable pattern for turning a business goal into a bounded, observable, policy-compliant sequence of model-mediated decisions and tool interactions. It is not one product. It is a system blueprint.

A production agent typically needs ten layers around the model.

### 1. Entry point and intent boundary

The agent starts with an entry point: a chat interface, workflow trigger, ticket queue, email inbox, scheduled job, event stream, or API call from another enterprise system. The entry point determines the first boundary: what kind of request is this agent even allowed to consider?

A medical information intake assistant, for example, should not accept arbitrary instructions to update CRM fields, summarize competitor strategy, or generate sales materials. Its entry point should enforce scope before the request reaches the planning loop. Good architecture rejects out-of-domain work early.

This is a subtle but important design choice. If every agent starts as a universal assistant and then tries to police itself through prompting, the system will be fragile. Scope should be represented in code, policy, routing, and eval cases — not only in the system prompt.

### 2. Identity and session context

The agent needs to know who or what invoked it. Is the caller an individual user? A clinical operations user? A service account? A scheduled monitor? A workflow event from n8n? The identity layer maps the request to enterprise authorization: user role, group membership, geography, system permissions, data entitlements, and delegated authority.

This also creates the distinction between user identity and agent identity. A human user may be able to read a document, but that does not automatically mean the agent can use that document for any purpose. Similarly, an agent may have its own service identity with narrower permissions than the user. That is usually the safer design. The agent should get the minimum rights needed for the workflow, not the full rights of every human who invokes it.

### 3. Policy and governance engine

Policy is the control plane that decides what is allowed. It can include static rules, risk tiers, data classification constraints, tool permissions, rate limits, approval requirements, retention rules, and escalation thresholds.

Do not think of policy as a PDF. In an agent architecture, policy needs an executable representation. For example:

- If source documents are classified confidential, external tool calls are prohibited.
- If an action modifies a system of record, human approval is required unless the action is low-risk and reversible.
- If the request references patient-level data, only approved retrieval sources are available and logging must preserve traceability without overexposing sensitive content.
- If the agent confidence score or eval proxy is below threshold, the agent must abstain or escalate.

This is where regulated-enterprise implementation diverges sharply from consumer agent demos. A prompt instruction like “be careful with confidential information” is not a policy engine. It is a weak hint.

### 4. Context assembly

The model should not receive a random blob of everything available. Context assembly is a deliberate pipeline: classify the task, identify required evidence, retrieve governed content, apply permissions, rank and compress evidence, attach metadata, and mark provenance.

In enterprise RAG systems, context assembly is often where quality is won or lost. The architecture should preserve source identity, document version, section location, owner, freshness, classification, and confidence. If the agent answers a regulatory-process question from an outdated SOP, that is not a model failure alone. It is a context governance failure.

For agentic systems, context also includes operational state: open tickets, workflow status, prior actions, API responses, tool availability, user preferences, and recent failures. The agent is reasoning over a stateful environment, not just documents.

### 5. Model reasoning and planning

Only now does the model become central. The reasoning layer interprets the user goal, decomposes it into steps, chooses whether more information is needed, drafts intermediate plans, and decides whether a tool call is appropriate.

The architectural question is how much planning freedom the model gets. For many enterprise workflows, the safest pattern is constrained planning: the model can choose among approved next steps, but the workflow skeleton is deterministic. For example, an intake-routing agent may classify request type, extract missing fields, retrieve policy, and recommend routing, but it does not invent new routing destinations or bypass required review.

The more open-ended the planning space, the more you need trajectory evals, tool-call constraints, and runtime monitoring.

### 6. Tool registry and action gateway

Tools are where agents become operationally real. A tool might search documents, query a database, create a ticket, update a CRM record, send a message, run code, call an API, or trigger an automation.

The reference architecture should include a tool registry with metadata for each tool: description, owner, permissions required, input schema, output schema, data classification, action severity, idempotency, rate limits, rollback path, and approval requirements. The agent should not directly call arbitrary APIs. It should request actions through an action gateway that validates schema, checks policy, records the proposed action, and either executes, denies, or routes for approval.

This is the cleanest way to separate model reasoning from enterprise authority. The model may propose an action. The action gateway decides whether that action is permitted.

### 7. Human review and approval plane

Human-in-the-loop is not a patch for low confidence. It is a control surface. The architecture should define when humans review, what evidence they see, what exactly they approve, how approvals are logged, and how approval fatigue is avoided.

A good approval card should show: requested action, business rationale, source evidence, expected system change, risk tier, affected records, reversibility, and alternatives. A bad approval card says, “The AI wants to proceed. Approve?” That is not governance; it is theater.

For regulated workflows, approval design matters as much as model design. If the human cannot efficiently understand what the agent is doing, the review step becomes rubber-stamping or rejection-by-default.

### 8. Execution, transaction boundaries, and rollback

The architecture should define what happens when an action executes. Is it a dry run? A staged change? A queued update? A reversible transaction? A direct write? What happens if step three of five fails? Can the system roll back? Does it leave a compensating task?

Agents are especially vulnerable to partial-completion failures because they work across multiple systems. Updating a ticket but failing to notify the owner may be acceptable. Updating a regulated record but failing to attach the evidence trail may not be.

For serious deployments, transaction boundaries should be explicit. The agent should not improvise operational semantics at runtime.

### 9. Observability and audit trail

If you cannot reconstruct what happened, you cannot govern the agent. Observability should capture the full trajectory: input, identity, policy decisions, retrieved sources, model prompts or prompt references, model outputs, tool-call proposals, tool-call results, approvals, errors, retries, final outcome, latency, cost, and user feedback.

The audit requirement is not merely “log everything.” You need logs that are useful, secure, and reviewable. Sensitive context may need redaction or separate storage. Trace IDs should connect agent events to enterprise systems. Evaluation datasets should be generated from real failure patterns without leaking restricted content.

For a regulated enterprise context, this is where Langfuse-style tracing, app telemetry, governance reporting, and quality review intersect. Agent operations need the equivalent of application observability plus decision traceability.

### 10. Evaluation and continuous improvement

The reference architecture closes the loop with evaluation. Every agent should have offline evals before release and online monitoring after release. For RAG-heavy agents, test retrieval quality, citation faithfulness, answer correctness, abstention behavior, and permission boundaries. For tool-using agents, test plan quality, tool selection, argument correctness, recovery from failed tools, escalation behavior, and final business outcome.

This is the difference between a pilot and a production capability. A pilot asks, “Did users like it?” A production agent asks, “Can we measure whether it completed the right task, used the right evidence, followed policy, avoided prohibited actions, and improved over time?”

## Architecture/governance/security pattern

Here is the core reference pattern in text form:

```text
User / Event / Workflow Trigger
        |
        v
Intent Boundary + Agent Router
        |
        v
Identity + Entitlement Resolution
        |
        v
Policy Engine -----------------------------+
        |                                  |
        v                                  |
Context Assembly                            |
(RAG, memory, system state, provenance)     |
        |                                  |
        v                                  |
Model Reasoning / Bounded Planner           |
        |                                  |
        v                                  |
Tool Proposal -----------------------> Action Gateway
        |                                  |
        |                           schema validation
        |                           permission check
        |                           risk tiering
        |                           approval routing
        |                                  |
        v                                  v
Human Review <---------------------- Execute / Deny / Queue
        |                                  |
        v                                  v
Final Response / Workflow Update ----> Trace + Audit + Metrics
                                           |
                                           v
                               Eval Harness + Quality Review
```

A few design principles make this pattern work:

1. **Separate reasoning from authority.** The model can recommend or request. The policy and action layers authorize.
2. **Make context governed by default.** Retrieval should enforce permissions, provenance, freshness, and classification before content reaches the model.
3. **Constrain tools with schemas.** Tool calls should be typed, validated, logged, and owned. Free-form tool access is an incident waiting to happen.
4. **Use deterministic workflow where judgment is not needed.** The agent should not decide steps that ordinary software can enforce.
5. **Treat every action as a record.** Proposed action, approval, execution result, and rollback status should be traceable.
6. **Build evals into the lifecycle.** Do not wait for production complaints to discover that the agent cannot handle edge cases.

In a regulated pharma context, this pattern also supports audit readiness. It lets you answer questions like: Which source version supported this answer? Did the user have access? Did the agent see only approved content? Who approved the action? What exactly changed? What was the validation evidence before launch? What monitoring exists after launch?

## Failure mode to watch

The failure mode to watch is **architecture collapse into a prompt**.

It happens gradually. The team starts with a broad system prompt: “You are an enterprise agent. Follow policies. Use tools carefully. Ask for approval for sensitive actions.” Then new requirements get added as more prompt instructions: do not expose confidential data, prefer current SOPs, escalate medical questions, use the CRM carefully, cite sources, never send external emails without permission, classify risk, validate inputs, and so on.

At some point, the prompt is pretending to be identity management, policy enforcement, access control, workflow orchestration, approval routing, and audit logging. That is not sustainable.

The model can help interpret ambiguous intent. It should not be the sole enforcement mechanism for enterprise controls. If a requirement must always hold, encode it outside the model. Use prompts for behavior shaping; use architecture for guarantees.

A practical test: ask, “If the model ignored this instruction, would the system still prevent the bad outcome?” If the answer is no, the control is probably in the wrong layer.

## Mini-exercise

Sketch a one-page reference architecture for an internal knowledge-and-action agent.

Use a workflow that is realistic but bounded. For example: an internal GTS AI enablement agent that answers questions about approved AI tools, recommends the right automation pattern, creates a draft intake ticket, and routes the request to the right team.

Include these boxes:

1. Entry point: chat, form, ticket, or workflow trigger.
2. Identity: how the user and agent permissions are resolved.
3. Policy: what data classes, actions, and approval thresholds apply.
4. Context: which knowledge sources are retrieved and how provenance is preserved.
5. Planner: what decisions the model is allowed to make.
6. Tools: what systems the agent can query or update.
7. Action gateway: how tool calls are validated and authorized.
8. Human review: what requires approval and what evidence is shown.
9. Observability: what trace fields are captured.
10. Evals: five test cases that would block production release if they fail.

Then mark each action as one of three categories:

- **Allowed automatically:** low-risk, reversible, fully governed.
- **Allowed with approval:** moderate-risk or business-impacting.
- **Never allowed:** external communication, restricted data exposure, regulated decision, or system-of-record write outside policy.

The exercise should force a useful architecture conversation: not “which model do we use?” but “what are we allowing this system to know, decide, and do?”

## Tomorrow preview

Tomorrow we will break agents into predictable composition patterns: router, planner, worker, critic, and supervisor. The point is to avoid the “one heroic agent” anti-pattern by designing bounded components with clear responsibilities, narrower eval surfaces, and better operational control.
