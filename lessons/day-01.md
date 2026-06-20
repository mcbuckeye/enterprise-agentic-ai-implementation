# Day 1 — From LLMs to Agents: What Actually Changes?

**Week:** Week 1: Agentic AI foundations and reference architectures

**Today’s takeaway:** an agent is not “a chatbot with tools.” It is a system that can observe state, decide what to do next, take bounded actions, inspect results, and continue toward a goal. That shift from *answer generation* to *action selection* is why enterprise agentic AI needs architecture, governance, security, evals, and observability from day one.

## Why this matters

The first 30-day LLM track built the conceptual foundation: tokens, embeddings, transformers, context windows, fine-tuning, RAG, evaluation, and the operating mechanics of modern models. This second track starts where the first one ends: using LLMs as components inside enterprise systems that actually do work.

The crucial mental jump is this: once a model can call tools, retrieve private documents, send messages, update records, trigger workflows, or make recommendations that humans operationalize, you are no longer managing a text generator. You are managing a semi-autonomous software system with probabilistic reasoning in the middle.

  **The enterprise implication:** model quality is only one control. You also need boundaries around data access, tool permissions, human approval, audit trails, rollback, and production monitoring.

## The autonomy ladder

Most enterprise conversations about “agents” get muddled because people use the same word for very different levels of autonomy. A practical way to clarify the discussion is to place systems on an autonomy ladder.

| Level | Pattern                  | Example                                                               | Main risk                                              |
| ----- | ------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------ |
| 1     | Answer                   | Respond to a policy question with citations                           | Wrong or unsupported answer                            |
| 2     | Draft                    | Draft a response, summary, SOP, or analysis                           | Plausible but inaccurate content                       |
| 3     | Recommend                | Recommend next best action, escalation, or prioritization             | Bad decision support                                   |
| 4     | Execute with approval    | Prepare updates, route tickets, generate records pending human review | Approval fatigue or missed bad action                  |
| 5     | Execute autonomously     | Perform low-risk, reversible actions within policy                    | Bad action at scale                                    |
| 6     | Monitor and self-correct | Detect drift/failure, retry, escalate, or remediate                   | Runaway loops, hidden failures, unclear accountability |

Regulated enterprises should not avoid the upper rungs forever, but they should earn their way there. Start with bounded tasks, explicit approval points, measurable evals, and clear rollback. Then expand autonomy only where the system has demonstrated reliability and the business process can tolerate the residual risk.

## What changes when an LLM becomes an agent?

### 1. The unit of design changes from prompt to workflow

A chatbot prompt can be judged mostly by the answer it produces. An agent workflow must be judged by the entire trajectory: what it read, what it ignored, what plan it formed, which tools it called, whether those tool calls were authorized, how it handled errors, and whether the final outcome matched the business objective.

```text
Traditional LLM app:
User question → Prompt → Model → Answer

Agentic system:
Goal + context → Plan → Retrieve evidence → Choose tool → Act → Observe result → Revise → Escalate or complete
```

### 2. The failure modes become operational

A bad answer is a quality problem. A bad tool call can be an operational incident. If an agent sends the wrong external message, updates the wrong record, leaks sensitive context, or loops through thousands of API calls, the failure is no longer confined to the chat window.

### 3. Identity and authorization become first-class

When a human asks a model a question, the access question is usually “what can the user see?” When an agent acts, the access question becomes more complex: what can the user authorize, what can the agent do on the user’s behalf, what can the app do independently, and which actions require additional approval?

### 4. Evaluation must test behavior, not vibes

For a plain answer system, you can test factuality, citation accuracy, and helpfulness. For agents, you also need to test task completion, tool-call correctness, safe refusal, recovery from failed tools, escalation thresholds, latency, cost, and business-process outcomes.

## A useful working definition

**Enterprise agent:** a governed software system that uses one or more AI models to interpret goals, reason over context, choose among permitted actions, interact with tools or knowledge sources, and produce auditable outcomes inside defined policy boundaries.

This definition intentionally includes governance and boundaries. In an enterprise, especially a regulated one, an “agent” without policy, identity, logging, and evaluation is not a production architecture. It is a demo.

## The simplest reference model

We will build this out in detail tomorrow, but the minimum mental model looks like this:

```text
User / Event
   ↓
Agent Orchestrator
   ↓
Policy + Identity Checks
   ↓
Context Assembly: retrieval, memory, system state
   ↓
Model Reasoning / Planning
   ↓
Tool Selection and Authorization
   ↓
Action / Observation Loop
   ↓
Human Review or Completion
   ↓
Trace, Eval, Feedback, Monitoring
```

The model is only one part of the loop. The surrounding system determines whether the agent is safe, measurable, and maintainable.

## Enterprise examples

### Internal knowledge assistant

At the low-autonomy end, a RAG assistant answers employee questions from governed documents. It retrieves source material, cites evidence, and abstains when confidence is low. The main risks are stale content, bad retrieval, permission leakage, and unsupported synthesis.

### Medical/legal/regulatory intake router

A mid-autonomy agent classifies requests, extracts missing facts, routes to the right queue, drafts a response, and flags required review. It may not make the final regulated decision, but it can compress cycle time by cleaning up intake and prioritization.

### Workflow execution agent

A higher-autonomy agent updates systems, triggers tasks, sends notifications, or remediates issues. This is where tool governance becomes central: which fields can it update, under what conditions, with which approvals, and how can changes be rolled back?

## The anti-pattern: one heroic agent

The tempting but usually wrong architecture is a single general-purpose enterprise agent connected to every system with broad permissions. It looks impressive in a demo because it can do many things. It is brittle in production because the planning space is too wide, the permissions are too broad, the eval surface is too large, and ownership is unclear.

  **Better pattern:** small, bounded agents with explicit job descriptions, scoped tools, narrow eval suites, and clear owners. Compose them through deterministic workflows where possible.

## Mini-exercise

**Classify five potential enterprise use cases by autonomy level.**

- Pick five real workflows: one knowledge Q&A, one drafting task, one decision-support task, one system-update task, and one monitoring/remediation task.

- Place each on the autonomy ladder: answer, draft, recommend, execute with approval, execute autonomously, monitor/self-correct.

- For each one, identify the first control you would require before pilot: citation, human review, permission scoping, eval harness, audit log, or rollback.

## Key questions to keep asking

- What is the agent allowed to decide?

- What is the agent allowed to do?

- What must a human approve?

- What evidence does the agent need?

- What happens if the tool call fails?

- How do we know the agent is getting better or worse?

- Who owns the workflow after launch?

  **Tomorrow:** The Enterprise Agent Reference Architecture — the production components that need to surround the model.
