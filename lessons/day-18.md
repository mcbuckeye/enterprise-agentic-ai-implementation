# Enterprise Agentic AI Implementation — Day 18: Sandboxes, Transaction Boundaries, and Rollback

**Week:** Week 3 — Tool Security, Orchestration & Production Controls
**Theme:** Control blast radius with dry runs, staging, approval queues, rollback, rate limits, and circuit breakers.
**Exercise:** Design safe execution for an agent that modifies business records.

## One-sentence takeaway

An enterprise agent should never jump directly from reasoning to irreversible action; safe production systems force every action through sandboxing, transaction boundaries, rollback paths, and explicit approval gates proportional to risk.

## Why it matters in enterprise AI

The enterprise risk profile changes the moment an agent can alter a system of record. A chatbot that gives a weak answer can be corrected. An agent that updates a clinical trial contact list, changes a CRM opportunity stage, sends a vendor remediation notice, closes an IT ticket, modifies a data-quality rule, or files a regulatory-support task has created operational state. That state now has owners, downstream systems, audit implications, and possible patient, commercial, legal, or compliance consequences.

This is why “agent accuracy” is not enough. Even a mostly accurate agent will occasionally misunderstand intent, retrieve the wrong context, choose the wrong tool, act at the wrong level of abstraction, or execute an action too broadly. In a regulated enterprise, the question is not whether those failures happen. The question is whether the system turns them into contained, reviewable, reversible events or uncontrolled production incidents.

Think about a pharma example: an agent helps a clinical operations team reconcile site startup documentation. It reads site emails, compares required documents to a study checklist, drafts follow-ups, and updates a trial management system. The useful version saves hours. The dangerous version marks sites complete based on incomplete evidence, overwrites a field that drives downstream readiness reporting, or sends an external message that implies approval before quality review. The difference is rarely the model alone. It is the execution architecture around the model.

Safe agent design assumes that reasoning is probabilistic but execution must be governed. The model can propose. The platform must constrain. A tool call is not just an API request; it is a controlled transaction. It needs a permission check, scope check, validation step, preview, execution boundary, monitoring hook, and recovery path.

For a regulated enterprise context, this matters because enterprise AI programs will be judged less by demo quality and more by operational trust. Leaders will ask: Can this agent touch production data? What happens if it is wrong? Can we prove what it did? Can we reverse it? Who approved it? How do we prevent one bad prompt, stale document, or integration bug from producing broad damage? If the answer is hand-waving, the system should not have write access.

## Core concept, expanded in depth

A sandbox is a place where the agent can reason, simulate, and prepare without directly changing production state. A transaction boundary is the line between proposal and committed change. Rollback is the planned path to undo or compensate for a committed change. These are ordinary engineering concepts, but agentic systems make them newly important because the decision logic is less deterministic than conventional business software.

The simplest safe pattern is: **observe, plan, preview, approve, execute, verify, log, and recover.** Each step narrows ambiguity before the system commits an action.

**Observe.** The agent gathers context from systems, documents, user input, and tools. In this phase, tool permissions should usually be read-only. The agent can retrieve, summarize, compare, and identify gaps. It should not write. This is where many enterprises should start: read-only copilots and shadow-mode agents that produce recommendations without altering records.

**Plan.** The agent proposes an action plan in structured form. Not “I'll clean up the records,” but a bounded plan: records affected, fields changed, rationale, evidence, confidence, risk tier, required approvals, and rollback method. Plans should be machine-readable enough for policy engines to inspect.

**Preview.** The system renders a diff or dry-run result. Humans and automated validators should be able to see exactly what would change. For record updates, show old value, new value, source evidence, and affected downstream workflow. For outbound email, show recipients, subject, body, attachments, classification, and source citations. For ticket creation, show project, assignee, severity, and triggering evidence.

**Approve.** Approval is not a generic yes/no button. It should be risk-based. Low-risk actions may be auto-approved after validation. Medium-risk actions may require the authenticated user's confirmation. High-risk actions may require workflow owner or compliance approval. Some actions should be impossible for the agent, regardless of approval, because they exceed its purpose.

**Execute.** Execution should happen through brokered tools, not direct free-form API access. The broker enforces schema, validates arguments, applies rate limits, checks permissions, records idempotency keys, and writes audit logs. The agent requests the action; the broker decides whether and how to perform it.

**Verify.** After execution, the system checks the result independently. Did the record actually update? Did only the expected rows change? Did the email send to the intended recipients? Did the API return a partial failure? Did the downstream system create derived changes that need logging? Verification prevents silent divergence between what the agent thinks happened and what actually happened.

**Log.** The trace should capture user, agent identity, model version, prompt version, retrieved evidence, proposed plan, policy checks, approval events, tool calls, tool results, verification status, and rollback metadata. This is not only for debugging. In regulated environments, it becomes part of the system's control evidence.

**Recover.** Recovery must be designed before launch. Some actions can be undone directly. Some require compensating transactions. Some cannot be reversed and therefore need stricter prevention. A production readiness review should explicitly classify every write action by reversibility.

A useful mental model is to divide actions into four execution classes.

**Class 0: Read-only.** Search, retrieve, summarize, classify, compare, draft locally. These still have confidentiality risks, but they do not alter business state.

**Class 1: Draft-only writes.** Create a draft email, draft ticket, draft SOP comment, draft vendor response, or pending recommendation. Nothing leaves the review surface or updates the official record until a human acts.

**Class 2: Reversible production writes.** Update a non-critical field, add an internal note, create a task, tag a record, or change a workflow status that can be reverted. These can sometimes be agent-executed with strong validation, rate limits, and audit.

**Class 3: Irreversible or externally consequential actions.** Send external communications, approve exceptions, delete records, change validated system configuration, alter regulated evidence, submit regulatory-facing materials, or trigger downstream commercial/clinical actions. These require high-friction controls, and many should remain human-executed even if agent-assisted.

The key is that every tool in the registry should declare its class. Too many agent platforms treat tools as a flat list: `search_docs`, `update_crm`, `send_email`, `create_ticket`, `delete_file`. That is not enough. The runtime needs metadata: action severity, data classification, allowed roles, allowed environments, idempotency behavior, approval requirement, rollback handler, maximum batch size, and whether the tool can call external parties.

For regulated pharma, transaction boundaries also interact with validation. If an agent touches GxP-relevant systems or controlled documents, the execution pattern may need to satisfy computer system validation expectations: defined intended use, access control, change control, audit trails, exception handling, and evidence that the system performs as intended. The agent may be a probabilistic component, but the surrounding workflow can still be controlled and tested.

## Architecture/governance/security pattern

Use a **transactional agent execution gateway** between the model and all write-capable tools. The gateway should make production changes boring, explicit, and reviewable.

```text
User request
  -> authenticate user and agent identity
  -> classify task and action risk
  -> read-only context gathering
  -> agent produces structured action proposal
  -> policy engine validates:
       user entitlement
       agent permission envelope
       data classification
       action class
       batch size
       environment
       approval requirement
       rollback availability
  -> dry-run / diff generated by tool broker
  -> human or automated approval gate
  -> execute with idempotency key and rate limit
  -> verify post-condition
  -> write audit trace and rollback metadata
  -> monitor for downstream anomalies
```

The important governance decision is that the model is not the authority for execution. It is a planner and drafter. The execution gateway is the authority for what can actually happen.

A production tool descriptor should look more like this than a simple function signature:

```text
tool: update_vendor_risk_record
purpose: update non-final vendor risk assessment fields
action_class: reversible_production_write
allowed_agents: vendor-risk-assistant
allowed_roles: vendor-risk-manager, security-reviewer
data_classes: internal, confidential
max_records_per_run: 10
requires_dry_run: true
requires_approval: true for risk_score change, false for internal_note append
rollback: restore previous field values from audit snapshot
rate_limit: 20 writes/hour/agent
blocked_fields: final_approval, exception_grant, external_notification
```

This descriptor gives security, compliance, architecture, and product teams something concrete to review. It also gives developers implementation requirements. The tool broker can reject requests that exceed scope before the API call ever happens.

For a business-record modification agent, I would require five controls at minimum.

First, **sandboxed planning**. The agent can inspect real records but must create proposed changes in an isolated pending-change table or workflow queue. The proposed change includes source evidence and rationale.

Second, **deterministic validation**. Business rules run outside the model: required fields, allowed transitions, duplicate detection, classification checks, geography restrictions, and downstream dependency checks. If the validator rejects the change, the model does not get to argue it into production.

Third, **diff-based approval**. The reviewer sees exactly what will change. For example: “Vendor ABC: residual_risk from Medium to Low; rationale: SOC2 Type II received; evidence: document ID 4812; missing: penetration test attestation.” That is reviewable. “Agent recommends lowering risk” is not.

Fourth, **idempotent execution**. Every write should carry a unique operation ID so retries do not duplicate tasks, notes, emails, or status changes. Agent systems are especially prone to retry behavior because network calls, model calls, and orchestration steps can fail independently.

Fifth, **rollback or compensation**. For field updates, store previous values and restore them. For sent emails, you cannot unsend; the compensating action may be an internal incident note plus follow-up correction. For tickets, close or annotate. For external submissions, prevention is the only acceptable rollback strategy.

A concrete enterprise example: a field medical operations agent triages congress follow-up requests. It can read intake forms, classify request types, match them to approved content, draft response packages, and create pending tasks. It cannot send responses externally without approval. If it creates internal tasks, each task includes source request, classification, confidence, and a link to the controlled content used. If it misclassifies ten requests in a row, a circuit breaker disables further task creation and alerts the workflow owner.

Another example: an AI data-quality agent monitors customer master data. It can identify likely duplicates and propose merges. It can auto-tag suspected duplicates as “review needed,” because that is reversible and low risk. It cannot merge accounts automatically if the merge affects contracts, consent records, medical information history, or sales reporting. The transaction boundary sits exactly where downstream consequence begins.

## Failure mode to watch

The failure mode is **silent broad write amplification**: the agent makes a small reasoning error, and the execution layer turns it into many production changes before anyone notices.

This can happen through batch operations, retries, ambiguous filters, stale retrieval, or poorly scoped tools. An agent is asked to “clean up inactive accounts.” It interprets inactivity from the wrong date field. The tool accepts a broad filter. The job updates 4,000 records. Downstream reports change. Sales operations notices two days later. The model's original mistake was small; the blast radius was architectural.

Watch for these warning signs:

- Tools accept free-form filters instead of bounded IDs.
- The same tool can update one record or ten thousand records with no different approval path.
- Dry-run output is optional or summarized instead of diffed.
- Retry logic can repeat non-idempotent writes.
- Logs capture final answer but not individual tool arguments and results.
- Rollback is described as “restore from backup” rather than a tested operation.
- Human approval asks reviewers to approve intent, not the actual transaction.
- Agents can write to production but cannot write to a staging or pending-change layer.

In regulated environments, another version of this failure is **false audit comfort**. The system logs that “the agent updated records after approval,” but the approval screen did not show the actual changed fields, the evidence was not preserved, and the rollback method was never tested. That is not a control; it is decoration.

## Mini-exercise

Design safe execution for an agent that modifies business records. Use a real workflow if possible: CRM hygiene, vendor risk updates, clinical site startup tracking, medical inquiry task routing, quality event triage, or internal knowledge-base maintenance.

Answer these questions:

1. What exact records can the agent modify?
2. Which fields are read-only, draft-only, reversible, or prohibited?
3. What is the maximum batch size before approval requirements increase?
4. What dry-run or diff must be shown before execution?
5. Who can approve low-, medium-, and high-risk changes?
6. What deterministic validators run outside the model?
7. What is the rollback or compensating action for each write type?
8. What circuit breaker would stop the agent automatically?
9. What evidence must appear in the audit trace?
10. What eval cases prove the transaction boundary works?

A strong answer should produce a tool policy, not just a workflow diagram. If the agent can call `update_record`, define the schema, allowed fields, blocked fields, approval rules, idempotency behavior, rollback handler, and monitoring thresholds.

## Tomorrow preview

Tomorrow: **Orchestration: Workflows vs Agents**. We will separate deterministic workflow automation from agentic judgment, then build a decision tree for when to use a workflow, copilot, or autonomous agent.
