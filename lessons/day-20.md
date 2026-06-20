# Enterprise Agentic AI Implementation — Day 20: Human-in-the-Loop Design

**Week:** Week 3 — Tool Security, Orchestration & Production Controls
**Theme:** Design review as a control surface, not a failure mode.
**Exercise:** Define approval rules for low-, medium-, and high-risk agent actions.

## One-sentence takeaway

Human-in-the-loop is not a vague safety blanket; it is an explicit control architecture that decides when humans review, what they see, what authority they have, and how their decisions improve the system.

## Why it matters in enterprise AI

Most enterprise AI programs say “we’ll keep a human in the loop” when risk comes up. That phrase is comforting, but it is often underspecified. Who is the human? What are they reviewing? Are they checking the model’s reasoning, the retrieved evidence, the proposed tool call, the final output, or the business consequence? What happens if they are unavailable? What evidence do they need to approve intelligently? How is the approval captured for audit? Does the system learn from the decision, or does every review vanish into operational noise?

In regulated environments, vague human review is almost worse than no review because it creates a false sense of control. A model-generated medical information response that someone “looked at” is not necessarily controlled. A clinical operations agent that queues an update for approval is not necessarily safe. A commercial review assistant that suggests claims is not necessarily compliant because a brand reviewer has an approve button. The control is only real if the review step is designed with clear scope, accountable roles, structured evidence, rejection paths, escalation rules, and traceability.

The enterprise shift is to treat human review as a product and governance design problem, not as a checkbox added after security gets nervous. Human-in-the-loop should be engineered into the agent lifecycle the same way authentication, logging, rate limits, and rollback are engineered. The goal is not to put humans in front of every action. That destroys throughput and teaches teams that AI equals extra work. The goal is to put the right human at the right control point for the right subset of decisions.

For a regulated enterprise context, this matters because the highest-value enterprise agents will operate close to consequential workflows: evidence synthesis, vendor due diligence, clinical document review, regulatory intelligence, field-facing content, scientific Q&A, business development screening, finance exceptions, and operational ticket handling. These workflows need speed, but they also need defensibility. A good human-in-the-loop design lets the organization increase automation while preserving accountability. A bad design either blocks adoption with review fatigue or lets the agent act too freely and then hopes audit logs will save it later.

The design question is not “Should a human review this?” The better question is: **what risk changes when the human reviews, and is the review step strong enough to actually reduce that risk?**

## Core concept, expanded in depth

Human-in-the-loop is a family of control patterns. It is not one pattern.

At the lightest level, the human may simply receive a draft. The agent performs analysis, produces a recommendation or message, and the human decides whether to use it outside the system. This is common for low-risk copilots. The system should still provide citations and caveats, but the human remains the actor of record.

A stronger pattern is **human approval before execution**. The agent proposes an action — updating a CRM field, sending a vendor questionnaire, opening a ticket, routing a document, changing metadata, or triggering a workflow transition — but cannot execute until an authorized human approves. This is useful when the action is reversible but operationally meaningful.

A stronger pattern still is **human verification of evidence**. The human is not merely approving the output; they are checking the source material and the reasoning chain. This is important in RAG-heavy workflows where the main risk is not tool execution but unsupported synthesis. For example, a regulatory intelligence agent may summarize label changes across markets. The reviewer needs to see the exact source documents, jurisdiction, dates, extracted passages, confidence level, and unresolved conflicts.

Another pattern is **exception-based review**. Low-risk, high-confidence cases flow through automatically, while ambiguous, novel, high-impact, or policy-sensitive cases are routed to humans. This is often the right design for scale. The agent does not ask for approval on everything; it asks when risk gates trigger.

There is also **retrospective human audit**. The system acts within a constrained envelope, then samples completed cases for review. This can work for low-risk automation where the cost of delay is high and the cost of a wrong action is low. The audit sample should be risk-weighted, not random only.

Finally, there is **human escalation as a fallback**. The agent hits a confidence threshold, missing-permission condition, conflicting evidence state, policy uncertainty, or tool failure, and escalates rather than guessing. This is where many agent systems fail today. They are optimized to produce an answer, not to know when the correct action is to stop.

A serious enterprise design usually combines several of these patterns. Take a medical information intake assistant as an example. It can automatically classify request type and extract metadata. It can draft a response based on approved content. It should require expert review before external response. It should escalate if the question touches off-label content, adverse event language, product quality complaint indicators, pediatric use, country-specific labeling conflicts, or missing requester context. It should store reviewer edits as structured feedback. It should run retrospective audits on drafts, retrieval quality, escalation accuracy, and reviewer override rates.

The core design principle is **review the decision, not just the text**.

Many systems put a human in front of a generated paragraph and ask: “Approve?” That is weak. The human needs to know what decision the agent is asking them to validate. Did it classify the case correctly? Did it use the right source corpus? Did it exclude unapproved content? Did it respect territory and role permissions? Did it call a tool that changes a record? Did it summarize uncertainty honestly? Did it choose not to escalate when it should have?

A better review interface decomposes the agent’s proposal:

- **Intent:** what the user or system requested.
- **Risk tier:** why the case is low, medium, or high risk.
- **Evidence:** source documents, versions, timestamps, citations, retrieved snippets, and confidence.
- **Proposed action:** exactly what will be sent, saved, changed, or triggered.
- **Policy checks:** which rules passed, failed, or require judgment.
- **Alternatives:** what the agent considered or why escalation was selected.
- **Reviewer controls:** approve, edit, reject, request more evidence, escalate, or mark as unsafe.
- **Audit record:** who reviewed, when, what changed, and why.

This sounds like overhead, but it is the difference between a demo and a production control. It also reduces reviewer cognitive load. The reviewer should not have to reverse-engineer the agent’s work. The system should present the review packet.

There is an important organizational point: human-in-the-loop requires role design. The human may be the requester, the process owner, a domain expert, a compliance reviewer, a data steward, an IT operator, or an accountable business approver. These are not interchangeable. A sales operations user can approve a CRM note correction. They should not approve a medical claim. A data steward can approve metadata normalization. They may not approve external communications. A compliance reviewer can approve content, but they should not be asked to debug an API permission failure.

This is where risk tiering becomes operational. Low-risk actions can be user-confirmed. Medium-risk actions may need owner approval. High-risk actions may need expert review, dual control, or committee-defined policy. Prohibited actions should not be approvable at all. A human approval button should never be used to bypass a hard policy boundary.

Human review also creates a feedback loop. Rejections, edits, escalations, and approvals are among the most valuable training and evaluation data the enterprise will have. But they must be captured structurally. If reviewers simply edit free text in an email draft and send it, the system learns nothing. If the review UI captures “wrong source,” “unsupported claim,” “incorrect classification,” “missing jurisdiction,” “tone issue,” “permission issue,” and “needs escalation,” the AI program gets an eval dataset and a process-improvement signal.

A strong implementation treats reviewer behavior as observability. Monitor approval rates, edit distance, rejection reasons, escalation frequency, average review time, stale approval queues, reviewer disagreement, and post-approval incidents. If a reviewer approves 99.8% of actions in three seconds each, that is not a control; it is theater. If reviewers reject 40% of agent drafts, the agent is not production-ready or the routing thresholds are wrong. If high-risk queues are aging for days, the system is creating hidden operational risk.

## Architecture/governance/security pattern

Use a **risk-tiered approval gateway** between agent proposals and consequential actions. The agent can recommend, draft, and prepare execution payloads, but the approval gateway decides whether the proposal can be auto-executed, user-confirmed, expert-reviewed, dual-approved, escalated, or blocked.

```text
Agent proposes action
  -> classify action type and business impact
  -> evaluate data sensitivity and policy constraints
  -> score confidence and evidence completeness
  -> check user, agent, and reviewer permissions
  -> route by approval policy:
       low risk + high confidence -> auto-execute with audit
       low risk + user-facing -> user confirm
       medium risk -> process owner approval
       high risk -> domain expert or dual approval
       prohibited / unsupported -> block
       uncertain / conflicting evidence -> escalate
  -> reviewer receives structured review packet
  -> decision captured with reason codes
  -> execution performed by tool gateway, not the model
  -> audit event + feedback event written
```

The governance artifact behind this pattern is an **approval matrix**. It should define action classes, risk tiers, allowed autonomy, required reviewer role, evidence requirements, SLA, fallback behavior, and audit retention.

Example matrix:

| Action class | Example | Autonomy | Required control |
|---|---|---:|---|
| Read-only synthesis | Summarize internal SOP | Agent draft | Citations + user-visible uncertainty |
| Metadata update | Tag document domain | Auto or user confirm | Confidence threshold + rollback |
| Business record change | Update account notes | Human approval | Field diff + requester identity |
| External communication | Send approved response | Expert approval | Source pack + final text review |
| Regulated claim / medical content | Draft answer referencing product data | Expert/MLR path | Approved corpus only + full audit |
| Entitlement/security change | Grant system access | Workflow-only or dual approval | Policy engine + IAM audit |
| Prohibited action | Bypass required review | Never allowed | Block + alert |

Security-wise, the human should approve an explicit transaction, not a vague instruction. “Approve this agent’s plan” is too broad. “Approve sending this exact email to this recipient with these attachments and these citations” is much better. “Approve updating these three fields from old values to new values in this system” is better still.

The approval gateway should be integrated with identity. Reviewers must have the right role for the action. The system should prevent self-approval where conflicts matter. It should support delegation but record it. It should expire approvals after a defined time or if the proposed payload changes. It should require re-approval when the agent regenerates material, changes evidence, or modifies the tool call.

For regulated pharma, the review packet should also preserve document versions. If the agent cites a policy, label, study synopsis, SOP, or approved response library entry, the audit trail must know which version was used at approval time. Otherwise a future audit sees an answer but cannot reconstruct the evidence environment that produced it.

## Failure mode to watch

The most common failure mode is **approval theater**: humans are technically in the loop, but the review design does not let them exercise meaningful control.

Symptoms include:

- Reviewers see only the final generated text, not the evidence or tool payload.
- Approval buttons are used for high-risk actions without role-based authority.
- Every case requires review, so reviewers rubber-stamp to keep queues moving.
- The agent can change the payload after approval.
- Rejections are captured as free-text comments no one analyzes.
- Escalation thresholds are tuned to avoid bothering humans rather than to control risk.
- Audit logs show that a human clicked approve, but not what they approved or why.

The second failure mode is **human bottleneck by default**. Teams route everything to experts because they lack confidence in the agent or have not defined risk tiers. This protects the pilot but kills scale. If the agent cannot safely handle any low-risk work without expert review, the architecture is not ready for production. If everything needs review forever, you built a slower workflow with a model in the middle.

The third failure mode is **accountability confusion**. The business thinks IT owns the agent. IT thinks the domain reviewer owns the output. The reviewer thinks the model is responsible. Compliance thinks the process owner approved the control. Nobody owns the residual risk. Human-in-the-loop only works when accountability is explicit: the agent proposes, the system enforces policy, the reviewer approves within their authority, and the business owner owns the process.

A practical test: pull ten approved agent actions from production and ask an independent reviewer to reconstruct what happened. Can they see the user request, retrieved evidence, risk classification, policy checks, proposed action, reviewer identity, reviewer edits, final payload, execution result, and timestamped audit trail? If not, the loop is not audit-grade.

## Mini-exercise

Pick one candidate enterprise agent and define approval rules for three risk levels.

Use this template:

1. **Workflow:** What business process does the agent support?
2. **Agent actions:** What can the agent read, draft, recommend, update, send, or trigger?
3. **Low-risk actions:** Which actions can auto-execute or require only user confirmation? What thresholds apply?
4. **Medium-risk actions:** Which actions require process-owner approval? What evidence packet is required?
5. **High-risk actions:** Which actions require domain expert, compliance, or dual approval?
6. **Blocked actions:** What should the agent never be allowed to do, even with human approval?
7. **Escalation triggers:** What confidence, conflict, policy, or data-sensitivity conditions force escalation?
8. **Audit fields:** What must be captured for every approval?
9. **Feedback labels:** What rejection/edit reason codes should be stored for evals?

For a pharma-friendly example, apply it to an internal scientific literature surveillance agent. Low risk might include clustering papers and drafting internal summaries with citations. Medium risk might include creating watchlist recommendations for a disease area lead. High risk might include drafting externally shareable statements or suggesting changes to medical response content. Blocked actions might include sending external claims, using unapproved sources for promotional content, or suppressing safety-relevant signals.

The deliverable is a one-page approval matrix plus a sample review packet. If the review packet does not give a busy expert enough context to make a defensible decision in under two minutes, redesign it.

## Tomorrow preview

Tomorrow we’ll turn the pieces from tool security, least privilege, prompt-injection defense, rollback, orchestration, and human review into a secure agent production-readiness checklist: the evidence you should demand before any enterprise agent goes live.
