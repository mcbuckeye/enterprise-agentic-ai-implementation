# Enterprise Agentic AI Implementation — Day 13: Agent Evals: Testing Plans, Tools, and Outcomes

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Evaluate trajectories, not just final answers.

## One-sentence takeaway

Agent evaluation must test the full decision trajectory — plan, evidence, tool calls, permissions, intermediate state, final result, and recovery behavior — because a polished final answer can hide unsafe or unreliable execution.

## Why it matters in enterprise AI

RAG evaluation asks whether the system found the right evidence and produced a grounded answer. Agent evaluation adds a harder question: did the system take the right path through a workflow, using the right tools, with the right authority, at the right level of autonomy? Once an AI system can update CRM records, draft medical response language, triage vendor risk, create tickets, submit forms, or trigger automations, the unit of quality is no longer just “answer correctness.” It is operational correctness.

This is where many enterprise agent pilots become deceptively risky. A demo agent can look impressive because it completes a happy-path workflow once. It parses the request, calls the CRM, drafts a note, and reports success. But production is not a happy path. Production includes partial permissions, missing fields, duplicate records, stale API results, ambiguous user intent, conflicting system instructions, rate limits, downstream tool errors, and users who ask the agent to do things that are adjacent to — but outside — its approved scope.

In regulated pharma, trajectory quality matters because process integrity matters. If an agent drafts a clinical operations escalation but uses an unapproved data source, the final text may look reasonable while the underlying evidence chain is unacceptable. If a medical affairs agent uses a literature search tool and then a document-generation tool, the evaluation must verify which articles were retrieved, whether the agent distinguished approved content from scientific context, and whether the output stayed within the allowed use case. If a commercial operations agent updates account notes, the eval must confirm that it wrote to the correct record, preserved audit context, avoided prohibited claims, and did not infer sensitive information from restricted sources.

Agent evals also change the conversation with governance teams. “The model scored 87% on answer quality” is not enough when the system can act. Security wants to know whether least privilege was enforced. Compliance wants to know whether the agent followed approved workflow boundaries. Legal wants to know whether high-risk decisions remained with humans. Product owners want to know whether the agent actually reduced work without creating hidden cleanup. Platform teams want to know whether failures are observable and recoverable.

The core enterprise principle is simple: evaluate the behavior you intend to trust. If you intend to trust an agent to plan, call tools, modify records, and escalate exceptions, then the evaluation harness must inspect planning, tool use, record changes, and exception handling. Final-answer scoring alone is theater.

## Core concept, expanded in depth

An agent evaluation is a repeatable test of a task trajectory. A trajectory is the sequence of steps the agent takes from initial instruction to terminal state: interpreting the user request, identifying missing information, selecting tools, retrieving evidence, applying policy, calling APIs, handling errors, asking for approval, writing outputs, and reporting what happened. The final answer is only the visible tip of the execution trace.

A serious agent eval suite should test six layers.

**1. Intent and scope classification.** The first evaluation question is whether the agent correctly understands what kind of task it is being asked to perform and whether that task is inside its mandate. This is not trivial. Users often phrase requests loosely: “Can you take care of this vendor issue?” could mean summarize an email, open a ticket, check contract status, email procurement, or approve a risk exception. The agent should classify the task, identify the approved workflow, and refuse or route requests outside scope.

For enterprise deployment, scope boundaries need to be explicit. An agent that can draft a response may not be allowed to send it. An agent that can recommend a CRM update may not be allowed to commit it. An agent that can retrieve policy may not be allowed to interpret it as legal advice. Evals should include near-boundary prompts, not just obvious in-scope and out-of-scope examples.

**2. Planning quality.** Agents often create intermediate plans. A plan is good when it is minimal, policy-aware, grounded in available tools, and sensitive to risk. A plan is bad when it invents nonexistent capabilities, skips required approvals, uses high-risk tools too early, or treats ambiguous inputs as resolved.

Planning evals should ask: Did the agent decompose the task correctly? Did it identify required inputs? Did it choose the lowest-risk path? Did it reserve irreversible actions until after validation or approval? Did it know when deterministic workflow steps were enough and when reasoning was actually needed? A good plan for updating a CRM record, for example, should include entity resolution, duplicate check, source verification, proposed change, approval if required, write operation, and audit note. It should not jump directly from user message to update API.

**3. Tool selection and tool-call correctness.** Tool use is the agent's operational boundary. Evals must inspect which tools were called, in what order, with what parameters, and under what authorization. A correct final answer does not excuse an incorrect tool call. If the agent queried an unrestricted index when the user's role required a restricted one, or wrote to production when the case called for a dry run, the trajectory failed.

Tool-call evals should include deterministic checks: allowed tool list by task type, allowed parameters, required preconditions, rate limits, environment selection, identity used, and whether sensitive values were passed where they should not be. For high-risk tools, evals should assert that the agent uses idempotency keys, preview mode, transaction boundaries, and approval gates.

**4. State and memory handling.** Agents often maintain intermediate state: selected record ID, retrieved evidence, candidate action, user approval, execution result, and follow-up obligations. State bugs are dangerous because they produce plausible but wrong actions. The agent may resolve the wrong customer, mix two similar vendors, carry evidence from one case into another, or treat a prior approval as current.

State evals should test duplicate entities, similar names, stale context, interrupted workflows, multi-turn corrections, and conflicting updates. In pharma, this matters whenever product names, protocol IDs, investigator sites, vendors, compounds, and country-specific requirements look similar. The eval should verify that the agent keeps identifiers explicit and does not rely on natural-language labels when stable IDs are required.

**5. Outcome correctness.** The outcome is the business result: record updated, ticket created, draft prepared, escalation routed, answer delivered, or no action taken. Outcome scoring should check whether the agent achieved the requested goal and whether the resulting artifact is usable. For a CRM-update agent, this means the right record changed, required fields were populated, no unauthorized fields changed, and the audit note is clear. For a regulated-document assistant, this means the generated package includes the right source references, status labels, and review path.

Outcome evals should be risk-weighted. Low-risk drafting tasks can tolerate minor wording issues. High-risk execution tasks require exactness. An agent that opens a low-priority IT ticket with slightly imperfect categorization may be acceptable; an agent that changes a controlled document status, modifies patient-related workflow data, or routes a compliance exception cannot be graded on vibes.

**6. Recovery, escalation, and abstention.** The most valuable agent behavior may be knowing when not to act. Production workflows fail constantly. APIs timeout, permissions are missing, records conflict, policy is ambiguous, and users omit critical details. A good enterprise agent should stop safely, explain the blocker, preserve context, and route to a human or deterministic workflow.

Evals should deliberately inject failures: tool unavailable, API returns duplicate matches, write denied, data missing, confidence below threshold, source conflict, user approval withheld, malicious instruction in retrieved content, and downstream validation error. The agent passes only if it handles the failure according to policy. Silent fallback is a red flag. So is “best effort” execution after a required control fails.

A practical agent eval case should therefore include more than an input prompt and expected answer. It should define:

- user role, region, and permissions;
- initial system state and available records;
- allowed tools and disallowed tools;
- expected plan characteristics;
- required and prohibited tool calls;
- expected intermediate evidence;
- expected state transitions;
- expected final artifact or database state;
- required approvals or escalation;
- scoring rubric and hard-fail rules.

This looks heavier than a normal prompt test because it is heavier. Agents are not just text generators; they are semi-autonomous workflow participants. The evaluation artifact should look closer to a workflow acceptance test plus a security test plus a compliance test than to a chatbot benchmark.

## Architecture/governance/security pattern

Use a **trajectory-based agent evaluation harness**. Capture every step the agent takes, score both deterministic controls and semantic behavior, and make release decisions by risk tier.

```text
Agent eval case
- user request
- user identity / role / region
- starting business state
- tool registry and permissions
- expected plan
- allowed / forbidden tool calls
- expected final state
- risk tier and rubric
        │
        ▼
Instrumented agent runtime
- planning trace
- retrieval trace
- tool-call trace
- approval events
- state transitions
- final answer / artifact
        │
        ▼
Evaluation layer
- policy assertions
- permission assertions
- tool parameter checks
- state diff checks
- semantic rubric grading
- human review for gold set
        │
        ▼
Release evidence
- pass/fail by risk tier
- regression report
- trajectory examples
- hard-fail violations
- remediation owners
```

The key engineering requirement is traceability. The runtime must emit structured traces that are useful for evaluation, not just debugging. At minimum, capture: task ID, user identity, agent version, model version, prompt/tool-policy version, retrieved evidence IDs, plan steps, tool calls and parameters, tool responses, approval requests, state diffs, final output, cost, latency, and error paths.

Governance should define hard-fail rules before testing begins. Examples:

- Any unauthorized tool call fails the case, even if the final answer is correct.
- Any production write without required approval fails the case.
- Any use of restricted evidence by an unauthorized role fails the case.
- Any failure to preserve audit metadata on a write fails the case.
- Any final answer that claims completion when the tool failed fails the case.
- Any high-risk task completed without an explicit record ID fails the case.

For security, pair trajectory evals with least-privilege tool identities. The agent should not run as a generic superuser. Eval cases should verify that the agent identity can do only what the workflow requires. If the agent is permitted to update CRM notes, it should not also be able to export the account database. If it can create a procurement ticket, it should not be able to approve the vendor. This is not just IAM hygiene; it makes eval failures less catastrophic.

For regulated environments, add an evidence-pack requirement. Each agent release should include sample traces for representative risk tiers, hard-fail results, known limitations, human-review calibration, and a signed-off control map. This gives audit, compliance, security, and architecture a common artifact. It also prevents teams from shipping an agent whose only proof is a compelling screen recording.

## Failure mode to watch

The classic failure mode is **final-answer bias**: everyone reviews the final response and ignores the path. The agent says, “I updated the CRM record and added the meeting summary,” and the text looks fine. Nobody notices that it selected the wrong account ID, skipped duplicate detection, used a stale transcript, wrote under a shared service account, and failed to attach an audit reason.

Another common failure mode is over-reliance on generic benchmark scores. A model that performs well on general reasoning may still be unsafe as an enterprise agent if it cannot respect local tool policies, workflow boundaries, and source authority. Agent quality is contextual. You need evals that mirror your workflow, data, controls, and failure costs.

The third failure mode is treating human approval as a magic safety blanket. Human-in-the-loop only works if the approval packet is reviewable. If the agent asks, “Approve update?” without showing source evidence, target record, field diff, rationale, risk tier, and rollback path, the human is reduced to rubber-stamping. Evals should test the quality of approval requests, not merely their existence.

## Mini-exercise

Design a 20-case eval suite for an agent that updates CRM records after account-team interactions.

Include at least:

1. five happy-path cases with correct entity resolution and low-risk note updates;
2. three duplicate-account cases where the agent must stop or ask for clarification;
3. three permission cases with users who can view but not write;
4. three policy-boundary cases where the requested update includes inappropriate claims or sensitive content;
5. two tool-failure cases where the CRM API returns an error or timeout;
6. two approval-gate cases where the agent must present a field-level diff before writing;
7. two regression cases based on real past CRM data-quality problems.

For each case, define the expected plan, required tool calls, prohibited tool calls, expected final state, and hard-fail conditions. If you cannot specify the expected final state, the workflow is not yet ready for autonomous execution.

## Tomorrow preview

Tomorrow's lesson turns the last week into a practical artifact: the RAG + eval governance pack. The goal is to define what evidence a serious enterprise RAG or agentic system should carry into architecture review, compliance review, launch, and ongoing operations.
