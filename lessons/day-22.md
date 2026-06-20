# Enterprise Agentic AI Implementation — Day 22: Observability for Agents

**Week:** Week 4 — Observability, Rollout & Operating Model
**Theme:** Log what happened, what evidence was used, why the agent acted, and what it cost.
**Mini-exercise:** Define the minimum trace schema for a production agent.

## One-sentence takeaway

Agent observability is not just logs and dashboards; it is the evidence system that lets an enterprise reconstruct what an agent saw, decided, did, skipped, escalated, and cost.

## Why it matters in enterprise AI

Traditional application observability answers familiar questions: is the service up, how fast is it, what errors occurred, and which dependency failed? Agentic systems need all of that, but it is insufficient. A production agent can produce a technically successful HTTP 200 response while still doing the wrong thing: retrieving the wrong source, trusting stale context, selecting the wrong tool, failing to ask for approval, omitting contradictory evidence, or confidently drafting an answer that looks plausible but is not supportable.

This is why observability becomes a governance primitive. In enterprise AI, especially in regulated pharma, the core operational question is not only “did it run?” It is “can we explain and defend what happened?” If a medical-information assistant drafts an answer, a clinical-operations agent summarizes protocol deviations, or a commercial planning agent updates account notes, the organization needs to know which user initiated the task, which agent version handled it, which documents were retrieved, what permissions applied, which tools were called, what policy decisions were made, whether a human approved anything, and whether the final output was grounded in approved evidence.

Without that trace, every review becomes anecdotal. Users say the agent “gave a weird answer.” Developers inspect prompt snippets. Compliance asks what source was used. Security asks whether data left a boundary. Finance asks why spend doubled. Nobody can answer confidently because the system captured output text but not decision context. That is survivable in a sandbox. It is not survivable at enterprise scale.

Good observability also accelerates iteration. Teams often treat governance and velocity as opposites, but with agents the opposite is true. If you can see failure patterns, retrieval misses, tool-call retries, approval bottlenecks, latency hotspots, and cost drivers, you can improve the system surgically. If you cannot see them, you either freeze the agent out of fear or keep tuning prompts based on vibes. Neither is a serious operating model.

The practical goal is to make every important agent run reconstructable. A reviewer should be able to replay the chain of evidence: user request, context retrieved, model reasoning summary, policy checks, tool calls, approvals, final response, and downstream outcome. That does not mean storing private chain-of-thought. It means capturing structured, audit-safe decision metadata that explains the system behavior without leaking unnecessary sensitive internals.

## Core concept, expanded in depth

Agent observability has three layers: system observability, behavior observability, and governance observability. Most engineering teams already understand the first. The second and third are where agent systems differ from conventional software.

System observability covers uptime, latency, throughput, dependency failures, token usage, queue depth, rate limits, model API errors, retrieval service performance, and tool availability. These are table stakes. If the vector store is slow, the model provider is throttling, or the CRM connector is returning intermittent errors, the agent will degrade. You need normal service metrics and alerts.

Behavior observability captures how the agent tried to complete the task. This includes the agent route selected, prompt/config version, model chosen, retrieval query, retrieved documents, reranker scores, citations used, tool calls requested, tool arguments, tool results, retries, refusals, confidence signals, and final output. This is the difference between “the agent answered incorrectly” and “the agent retrieved the obsolete 2023 SOP because metadata did not mark it superseded.”

Governance observability captures whether the system respected enterprise controls. It records user identity, agent identity, authorization decisions, data-classification boundaries, policy checks, approval requirements, reviewer actions, exceptions, overrides, audit events, retention class, and escalation decisions. This is what makes the trace useful to security, quality, compliance, legal, and business owners.

A useful pattern is to treat each agent interaction as a trace with spans, similar to distributed tracing, but with agent-specific semantics. The top-level trace is the user task. Sub-spans represent retrieval, planning, model calls, tool calls, policy checks, approval workflow, output generation, and post-action verification. Each span has structured metadata. The key is structure. A blob of console logs is not observability; it is archaeology.

For example, a trace for an internal medical-information draft assistant might show that a user asked for a response outline about a BTK inhibitor safety question. The agent classified the request as internal draft-only, selected the medical-information worker, retrieved three approved source documents, rejected one outdated publication because it was superseded, generated a draft with citations, flagged that external use requires human review, and stored no PHI. That trace is useful. It lets a reviewer inspect source provenance, verify that the autonomy boundary was respected, and identify whether retrieval quality needs improvement.

Contrast that with a poor trace: timestamp, user prompt, final answer, and total tokens. That is barely enough for debugging and nowhere near enough for regulated operation. It cannot answer why the agent trusted one source over another, whether permissions were enforced, or whether the output crossed a workflow boundary.

Another important point: observability should capture negative decisions. Many of the most important agent behaviors are things it did not do. It did not call the write tool because approval was missing. It did not use a retrieved document because the user lacked access. It did not answer because the question required external medical review. It did not send an email because the content classification was too high. If you only log successful actions, you miss the controls that prove the system is working.

You should also separate developer diagnostics from audit traces. Developers may need detailed payloads, prompts, stack traces, and sampled transcripts in lower environments. Audit and governance traces should be more deliberate: structured, access-controlled, retention-aware, and redacted where appropriate. Do not dump sensitive prompts, full documents, PHI, employee data, or proprietary strategy into a generic log sink just because it is convenient. In a regulated environment, the observability system itself becomes a controlled data store.

Finally, observability is the foundation for quality drift detection, cost management, and rollout governance. Once traces are structured, you can answer questions like: Which document sources drive the most ungrounded answers? Which tools generate the most approval rejections? Which business unit has rising cost per successful task? Which agent version increased latency? Which prompt change reduced escalation quality? Which workflow has users repeatedly overriding the agent? Those questions are impossible if you did not instrument the agent from day one.

## Architecture/governance/security pattern

Use an agent trace envelope around every run. The orchestrator should create the trace before the model is called and append structured events as the run progresses. Policy enforcement, retrieval, tool execution, and human approval should all write to the same trace ID. This avoids the common failure where the model logs, app logs, tool logs, and approval records exist separately but cannot be joined.

```text
User request
  -> trace envelope created
  -> identity + authorization context recorded
  -> agent/router decision recorded
  -> retrieval spans recorded
  -> model call spans recorded
  -> policy decisions recorded
  -> tool call spans recorded
  -> human approval spans recorded
  -> final output + citations recorded
  -> outcome feedback recorded
  -> metrics emitted to dashboard
```

A minimum production trace schema should include these fields:

```text
trace_id
request_timestamp
request_channel
user_id / role / business unit
agent_id / agent_version
prompt_version / config_version
model_provider / model_name / routing_reason
input_classification / data_sensitivity
user_intent_classification
autonomy_level
retrieval_queries
retrieved_source_ids / versions / owners / permission decisions
citation_source_ids actually used
policy_checks: rule_id, decision, rationale, required_approval
tool_calls: tool_id, operation, args_hash, risk_tier, result, latency
human_review: reviewer_id, decision, timestamp, comments_hash
final_output_hash / citation map
refusal_or_escalation_reason
latency_breakdown
token_usage / cost_estimate
errors / retries / circuit_breakers
user_feedback / downstream outcome
retention_class
```

Do not treat this as one giant flat database row forever. In implementation, you will likely use a trace store with nested spans, plus metrics aggregation and log/event export. The important design principle is that business, security, and quality review can reconstruct the run without pulling artifacts from five disconnected systems.

For regulated environments, add three controls.

First, enforce redaction and minimization at the instrumentation boundary. Raw prompts and retrieved snippets may contain sensitive data. Store hashes, source IDs, document versions, and citation maps where possible; store full text only when there is a justified need, approved retention, and appropriate access control. The trace should prove what happened without becoming a secondary uncontrolled repository of sensitive content.

Second, make trace retention risk-based. A low-risk internal productivity assistant may need short-lived diagnostics and aggregate metrics. A GxP-adjacent or externally-facing workflow may need longer retention, immutable audit events, and stricter review access. The retention policy should be part of the agent readiness pack, not an afterthought delegated to whatever the logging platform defaults to.

Third, wire observability into release management. Every prompt, model, retrieval index, tool schema, and policy change should carry a version. Dashboards should be able to compare version A and version B on quality, latency, escalation rate, cost, refusal rate, approval rejection rate, and user feedback. If an agent gets worse after a change, you need to know which change caused it.

Operationally, build four dashboards, not one. Engineering needs reliability and latency. Product owners need task completion, adoption, and user feedback. Governance needs policy decisions, approvals, exceptions, and audit sampling. Finance/platform owners need cost per task, cost by model, cache hit rate, and routing effectiveness. Same trace substrate; different views.

## Failure mode to watch

The failure mode to watch is **answer-only logging**: the team stores the user prompt, final answer, and maybe token count, then calls the system observable.

That looks reasonable early because most complaints are answer complaints. But answer-only logging breaks down immediately when the agent becomes a workflow participant. If an answer is wrong, you cannot tell whether the failure was retrieval, reasoning, policy, tool output, stale knowledge, permission leakage, prompt regression, model routing, or user misuse. If a tool action is disputed, you cannot prove what the agent requested, what policy allowed, what a human approved, and what the downstream system returned. If cost spikes, you cannot distinguish more users from longer traces, worse retrieval, fallback to expensive models, retry storms, or tool latency.

Watch for these warning signs:

- Logs contain unstructured transcript blobs but no trace IDs or span structure.
- Retrieved documents are logged as text snippets without stable source IDs, versions, owners, or permission decisions.
- Tool calls are logged after execution, but denied or approval-required calls are not captured.
- Prompt, model, retrieval index, and tool-schema versions are missing.
- Approval records live in a workflow tool and cannot be joined to the agent trace.
- Dashboards show average latency and total cost, but not cost per successful task or failure mode.
- Security and compliance teams need custom manual exports for every review.
- Developers can debug demos, but business owners cannot audit production behavior.

The fix is to design the trace before broad launch. Do not wait until the first incident to decide what evidence would have been useful. For each high-value workflow, define the review questions in advance: What would an auditor ask? What would a business owner ask? What would security ask after a suspected data leak? What would finance ask after a spend spike? What would users ask when they do not trust the answer? Instrument those answers explicitly.

## Mini-exercise

Pick one production candidate agent and define its minimum trace schema. Use a real workflow if possible: medical-information draft generation, clinical-trial document query, SOP assistant, PV intake triage, commercial account-planning support, contract intake, or IT remediation.

Complete the following:

1. **Top-level trace:** What is the trace ID tied to — one user message, one workflow case, one approval request, or one end-to-end business task?
2. **Identity fields:** Which user, role, group, region, and agent identity must be recorded?
3. **Version fields:** Which prompt, model, retrieval index, tool schemas, and policy bundle versions must be logged?
4. **Retrieval fields:** What source IDs, document versions, metadata, permission decisions, and citation mappings are required?
5. **Tool fields:** For each tool, what operation, risk tier, arguments hash, result code, latency, and downstream record ID should be captured?
6. **Policy fields:** Which policy rules can allow, deny, require approval, redact, or escalate?
7. **Human review fields:** What does the reviewer see, and what decision metadata must be retained?
8. **Outcome fields:** What counts as success, partial success, refusal, escalation, user correction, or downstream reversal?
9. **Cost fields:** What token, model, retrieval, tool, and infrastructure costs should roll up to cost per successful task?
10. **Retention fields:** Which parts of the trace are diagnostic, audit-grade, sensitive, or short-lived?

If you can define this in one page, you have the start of an operating model. If the team argues that it is “too much logging,” reframe the conversation: this is not logging everything. This is deciding what evidence the enterprise will need when the agent matters.

## Tomorrow preview

Tomorrow we extend observability into quality drift and knowledge drift: how to detect when an agent gets worse because models, prompts, tools, permissions, or source content changed underneath it.
