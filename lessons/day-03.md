# Day 3 — Agent Patterns: Router, Planner, Worker, Critic, Supervisor

**One-sentence takeaway:** Enterprise agents become safer and more useful when you decompose them into predictable roles — router, planner, bounded workers, critic, and supervisor — instead of asking one general-purpose agent to interpret, plan, act, validate, and govern itself.

## Why it matters in enterprise AI

The first two lessons framed the shift from LLM applications to agents and then put the model inside a production reference architecture. Today is about composition. Once an agent can use tools, retrieve context, make intermediate decisions, and update workflow state, the question is no longer “Which model should we call?” The question is “Which parts of this workflow require judgment, which parts require deterministic control, and which agent role should own each decision?”

A single broad assistant feels attractive because it is easy to demo. Give it a powerful model, a large system prompt, a vector store, and a few tools. Let it figure things out. For a pilot, that can look impressive. For an enterprise program, it becomes hard to test, hard to secure, hard to explain, and hard to scale. The same model instance is classifying intent, deciding risk, selecting tools, interpreting evidence, making business judgments, checking its own work, and sometimes executing actions. That is too much responsibility in one opaque loop.

In regulated environments, this is not merely an engineering cleanliness issue. It affects validation, auditability, segregation of duties, access control, and incident response. If an agent produces a bad answer or takes the wrong action, you need to know whether the failure was routing, planning, retrieval, tool selection, policy enforcement, execution, or review. Monolithic agents blur those boundaries. Composed agents make them inspectable.

The practical enterprise pattern is to split agency into roles. A router decides what kind of request this is and where it belongs. A planner decomposes an approved request into steps. Workers execute bounded subtasks with narrow tool access. A critic evaluates outputs against evidence, policy, and acceptance criteria. A supervisor manages state, approvals, escalation, retry behavior, and completion. These are not necessarily separate models. They are separable responsibilities. Sometimes they are separate prompts. Sometimes they are deterministic services. Sometimes they are separate agents with independent permissions.

The point is control. Predictable composition lets you build systems where autonomy is local and bounded rather than global and vague.

## Core concept, expanded in depth

The core concept is role decomposition. Instead of building one universal agent, design an agentic workflow as a set of cooperating components, each with a clear contract, limited authority, and measurable outputs.

A useful mental model is an enterprise operating team. You would not ask one person to intake every request, decide whether it is legal, retrieve all evidence, make every system change, review their own work, approve high-risk actions, and declare the process complete. You would separate responsibilities. Software agents deserve the same discipline.

### Router

The router is the front door. It classifies intent, identifies the business domain, determines whether the request is in scope, estimates risk, and sends the work to the correct path. Routing can be model-assisted, deterministic, or hybrid.

For example, an enterprise AI portal might receive these requests:

- “Summarize the latest CLL competitor updates for tomorrow’s leadership meeting.”
- “Draft a response to this medical information question.”
- “Update the CRM record for this account.”
- “Compare two SOPs and identify conflicts.”
- “Create a slide deck from these notes.”

These should not all go to the same agent with the same tools. The competitive intelligence request may need scientific and commercial sources but no write access. The medical information request may require strict approved-response workflows and human review. The CRM update requires identity checks, transaction logging, and approval depending on the field. The SOP comparison requires document version control and citation fidelity. The slide request may be low regulatory risk but still needs data-loss prevention around confidential content.

A router makes the first governance decision: what kind of work is this, and what control envelope applies?

A strong router produces structured output, not prose. For example:

```text
intent: medical_information_draft
business_domain: medical_affairs
risk_tier: high
allowed_workflow: medinfo_response_drafting
requires_human_review: true
allowed_tools: [approved_content_search, case_context_reader]
denied_tools: [external_web, crm_write, email_send]
reason: user asks for response to external medical question
```

That output becomes machine-readable policy input for downstream components. The router should also abstain when the request is ambiguous or out of scope. A good router protects the rest of the system from receiving work it should never handle.

### Planner

The planner converts a scoped request into a sequence of steps. The planner should not have unlimited freedom. In enterprise systems, the best planner is often constrained by workflow templates, allowed transitions, and known tool contracts.

For a cross-document RAG task, the planner might decide:

1. Identify required document types.
2. Retrieve current approved SOPs and related guidance.
3. Extract relevant sections.
4. Compare obligations and detect conflicts.
5. Draft answer with citations.
6. Send to critic for evidence and policy review.

For an agent that prepares a vendor risk packet, the planner might:

1. Confirm vendor identity.
2. Retrieve contract, DPA, security questionnaire, and prior assessments.
3. Identify missing artifacts.
4. Draft follow-up request.
5. Create review task for procurement or security.

The planner’s output should be explicit enough to test. You should be able to ask: did it choose a valid workflow? Did it include required evidence-gathering steps? Did it avoid prohibited actions? Did it route high-risk actions for approval?

A planning failure is different from a generation failure. If the final answer is weak because the plan skipped retrieval of controlled documents, tuning the final prompt will not fix the architecture. You need a planning eval.

### Worker

Workers perform bounded tasks. A worker should have a narrow mission, a narrow context window, and narrow tool permissions. This is where most enterprise agent architectures should become boring on purpose.

Examples:

- A retrieval worker searches approved documents and returns cited passages.
- A data extraction worker converts an email or PDF into a structured schema.
- A comparison worker identifies differences between two policy versions.
- A CRM worker prepares a proposed update but cannot commit it.
- A drafting worker writes a response using only approved evidence.
- A ticket worker creates a draft ticket in a queue but cannot assign regulated decisions.

The worker pattern reduces blast radius. If the retrieval worker is compromised by prompt injection inside a document, it should not have access to email-sending or record-writing tools. If the drafting worker hallucinates, the critic should catch unsupported claims before anything leaves the system. If the CRM worker produces malformed fields, the action gateway should reject the schema before execution.

Workers also make evaluation cleaner. You can test extraction accuracy, retrieval recall, citation faithfulness, tool argument correctness, and drafting quality independently. This is essential when scaling from a handful of demos to a portfolio of enterprise agents.

### Critic

The critic is the evaluation role inside the workflow. It checks whether the output satisfies the task, follows policy, uses valid evidence, avoids unsupported claims, and meets acceptance criteria. The critic is not magic, and it should not be treated as a guaranteed truth machine. But it is valuable when paired with explicit rubrics, source access, and deterministic checks.

A critic for a regulated content workflow might check:

- Are all factual claims supported by cited approved sources?
- Are the cited sources current and within allowed document classes?
- Does the answer avoid medical, legal, or promotional claims outside scope?
- Did the agent disclose uncertainty where evidence is incomplete?
- Are patient-level or confidential details handled according to policy?
- Does the output require human approval before use?

A critic for a tool-using workflow might check:

- Did the worker call allowed tools only?
- Were arguments well-formed and within policy?
- Was a write action proposed instead of executed when approval was required?
- Are rollback or compensation steps available?
- Did retries stay within rate limits?

The critic should produce structured findings: pass, fail, needs human review, missing evidence, unsupported claim, policy violation, or retry with constraints. That structure allows the supervisor to decide what happens next.

One caution: do not use the same prompt, same context, and same assumptions for both worker and critic and then assume independence. A critic is stronger when it has a different rubric, different context framing, and access to source material or deterministic validators.

### Supervisor

The supervisor is the workflow manager. It maintains state, enforces transitions, tracks approvals, manages retries, invokes critics, escalates failures, and decides when the task is complete. In many enterprise implementations, the supervisor should be mostly deterministic orchestration code rather than a free-form agent.

The supervisor answers operational questions:

- Has the router assigned this to an approved workflow?
- Which step is active?
- Which worker is allowed to run now?
- Has the critic approved the result?
- Does this step need human review?
- Has an approval expired?
- Did a tool fail in a retryable way?
- Should the workflow stop, retry, escalate, or continue?
- What final artifact and audit trail should be stored?

This is where agent architecture intersects with platforms like n8n, Temporal, LangGraph-style state machines, or custom FastAPI orchestration. The supervisor should make agent behavior operationally legible. It should be possible to inspect a run and see the state transitions, not just a transcript of model thoughts.

## Architecture/governance/security pattern

A clean enterprise pattern looks like this:

```text
User / Event
   |
   v
Router
   - classify intent
   - assign domain and risk tier
   - select approved workflow
   - deny or escalate out-of-scope requests
   |
   v
Supervisor / State Machine
   - enforce workflow transitions
   - maintain audit state
   - call allowed roles only
   |
   +--> Planner
   |      - produce bounded step plan
   |      - use approved workflow template
   |
   +--> Worker A: Retrieval
   |      - read-only approved sources
   |      - return citations and metadata
   |
   +--> Worker B: Extraction or Analysis
   |      - transform evidence into structured output
   |
   +--> Worker C: Drafting or Proposed Action
   |      - draft answer or proposed system change
   |      - no direct high-risk execution
   |
   +--> Critic
   |      - check evidence, policy, schema, and acceptance criteria
   |
   +--> Human Review / Action Gateway
          - approve, reject, execute, rollback, or escalate
```

The security principle is least privilege by role. The router does not need write tools. The planner does not need raw access to every document. The retrieval worker does not need messaging tools. The drafting worker does not need CRM write access. The critic may need read access to evidence and policy but should not execute business actions. The supervisor may coordinate execution but should route writes through an action gateway with policy checks.

In a pharma context, this matters because the same broad user request can touch different regulatory regimes. “Help me respond to this customer question” could be a benign internal drafting task, a medical information response, a pharmacovigilance signal, or a promotional-review issue depending on content. A router and supervisor can force the workflow to branch correctly. A monolithic assistant might simply answer.

Governance should also be encoded in artifacts:

- Role definitions and allowed tools.
- Input and output schemas for each role.
- Risk tier mapping by workflow.
- Required approvals by action type.
- Evals per role and per full trajectory.
- Trace schema connecting router decisions, planner steps, worker outputs, critic findings, approvals, and final outcome.
- Exception handling and incident review paths.

That artifact set is what lets architecture review boards and compliance teams reason about agent behavior without reading thousands of prompt transcripts.

## Failure mode to watch

The big failure mode is the “manager agent with god tools.” This is the pattern where a single agent receives broad instructions, full context, many tools, and permission to decide when to act. It is tempting because it reduces upfront design. It is dangerous because every control becomes prompt-dependent.

Symptoms include:

- The agent has both read and write access across unrelated systems.
- Tool permissions are assigned by convenience rather than task need.
- The agent decides for itself whether human approval is required.
- The same model plans, executes, and validates its own work.
- Logs show final outputs but not role-specific decisions.
- Failures are diagnosed by changing the system prompt rather than isolating the failed component.
- The organization cannot explain why one request was answered, another was escalated, and another caused a tool call.

The regulated-environment implication is severe: you cannot validate what you cannot decompose. If the agent is a black box with a bag of tools, every new tool and every new document source changes the risk profile of the whole system. That makes production review slow, brittle, and adversarial.

A better posture is boring modularity. Give each role a job. Give each job a contract. Give each contract evals. Give each tool a policy gate. Then let autonomy operate inside those boundaries.

## Mini-exercise

Take a broad assistant use case you are considering — for example, “an internal AI assistant that helps commercial, medical, and operations teams answer questions and complete tasks.” Redesign it as a composed agent system.

Write down:

1. **Router:** What intents must it distinguish? Which requests are out of scope? Which ones require regulated workflows?
2. **Planner:** Which workflows need explicit step plans? Which should follow fixed templates?
3. **Workers:** What are the bounded workers? Retrieval, extraction, comparison, drafting, ticket creation, data update, monitoring?
4. **Critic:** What must be checked before output or action? Evidence support, citation quality, policy compliance, schema validity, data classification, approval requirement?
5. **Supervisor:** What state transitions, retries, approvals, and escalations are required?
6. **Permissions:** Which tools does each role actually need? Which tools should it explicitly not have?

The useful output is not a beautiful diagram. It is a responsibility map. If two roles can do the same high-risk thing, tighten the design. If no role owns a required control, add it. If the system depends on one giant prompt to behave, decompose further.

## Tomorrow preview

Tomorrow we will choose the right architecture by use case: when a simple RAG assistant is enough, when a deterministic workflow with model steps is better, when a true agent is justified, and how to map architecture to risk, latency, data sensitivity, and action criticality.
