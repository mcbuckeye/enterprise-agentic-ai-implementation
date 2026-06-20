# Enterprise Agentic AI Implementation — Day 24: Cost, Latency, and Model Routing

**Week:** Week 4 — Observability, Rollout & Operating Model
**Theme:** Use model routing, caching, token budgets, and cost-per-task economics.
**Mini-exercise:** Design routing policy for a multi-step enterprise agent.

## One-sentence takeaway

Agent cost control is not about choosing the cheapest model; it is about routing each step to the least expensive option that can meet the quality, latency, security, and audit requirements of that specific task.

## Why it matters in enterprise AI

Enterprise agent programs usually start with a deceptively simple economic model: multiply token price by expected usage and call it the AI budget. That works for early prototypes. It fails the moment agents become multi-step systems that retrieve documents, call tools, run evaluators, ask clarifying questions, produce drafts, critique their own work, and sometimes escalate to humans. At that point, the cost unit is no longer “one chat completion.” The useful unit is **cost per successful business task**.

That distinction matters because agents spend money in layers. They spend tokens on user-intent classification, retrieval query generation, reranking, answer generation, structured extraction, tool-call planning, tool-result interpretation, self-checking, safety classification, summarization, memory updates, and trace enrichment. They also spend non-token resources: vector search calls, database queries, API invocations, network latency, human-review time, observability storage, and support effort when the system behaves badly.

Latency compounds the same way. A one-second model call feels fast. Six sequential one-second calls plus retrieval, tool execution, and policy checks feels sluggish. In a sales operations assistant or medical-information workflow, slow responses reduce adoption. In a customer-service or field-facing workflow, latency can make the agent unusable. In an automation workflow, latency affects throughput and queue design. If the agent waits on a premium model for every subtask, it may be accurate but economically impossible to scale.

The regulated-enterprise angle is sharper. You cannot simply route sensitive pharma work to the lowest-cost provider without considering data residency, contractual protections, PHI/PII handling, audit logging, model retention settings, approved-use boundaries, and validation evidence. A model router is a governance component, not just an optimization trick. It decides which model sees which information, which model is trusted to take which step, and what evidence is retained to justify the decision.

For a regulated enterprise context, imagine a clinical intelligence agent that answers cross-document questions about trial design, competitor labels, investigator feedback, and internal strategy. A naïve implementation sends the full context to the strongest model every time. It works in the demo and then becomes expensive, slow, and hard to defend. A production implementation uses cheaper deterministic steps for classification and routing, targeted retrieval to avoid bloated context windows, a strong model only for synthesis that truly requires reasoning, and a separate evaluator only on high-risk or low-confidence outputs. That design is not less sophisticated. It is more mature.

The executive conversation also changes. Leaders should not ask only, “What model are we using?” They should ask, “What is the marginal cost of a correct task completion, what drives variance, where does latency accumulate, and which routing controls prevent quality or compliance degradation when we optimize?” Those are operating-model questions, not model-brand questions.

## Core concept, expanded in depth

A production agent should be treated as a pipeline of heterogeneous decisions. Some decisions require deep reasoning. Many do not. The cost and latency problem appears when every step is treated as if it needs the strongest general-purpose model.

Start by decomposing the agent into task classes. Common classes include **intent routing**, **policy classification**, **retrieval planning**, **document filtering**, **structured extraction**, **draft generation**, **tool-call planning**, **tool-result reconciliation**, **final synthesis**, and **quality review**. Each class has a different risk profile and a different tolerance for error. Intent routing may only need to choose among a small number of known workflows. Structured extraction may need high precision but not creative reasoning. Final synthesis may require nuanced judgment across conflicting evidence. Policy classification may require conservative behavior and strong auditability. Treating these as one generic “LLM call” hides the opportunity for intelligent routing.

A useful rule is: **pay for reasoning only where reasoning creates value**. If a deterministic rule, SQL query, embedding lookup, finite-state workflow, or small local model can safely handle a step, use it. If a cheaper model can classify an input with high confidence and low risk, use it. If a stronger model is needed for ambiguous synthesis, use it there. If an output will trigger a material business action, reserve budget for validation and review. The target is not maximum cheapness; it is controlled sufficiency.

Token budgeting is the next lever. Enterprise teams often waste cost by stuffing too much context into the model. Long-context models are powerful, but they can also hide poor retrieval design. If every answer receives 80 pages of context because the retrieval layer cannot discriminate, cost rises, latency rises, and citation quality often gets worse. Better patterns include metadata filters, query rewriting, hierarchical retrieval, citation-aware reranking, section-level chunking, and compression summaries with links back to source text. The model should receive the minimum evidence needed to answer the question, not every document that might be related.

Caching is another underused enterprise control. Not all agent outputs should be cached, but many intermediate artifacts can be. Examples include normalized document summaries, embedding results, query plans for common task types, permission-filtered retrieval results for stable corpora, tool schemas, policy explanations, and low-risk FAQ answers. In regulated environments, caching must respect permissions, data classification, document versions, and expiration dates. A cached answer based on an obsolete label or superseded SOP is worse than no cache. Therefore caches need keys that include source version, user entitlement, policy version, and retrieval parameters where relevant.

Model routing should consider at least six dimensions:

1. **Task complexity** — Is this classification, extraction, synthesis, planning, or critique?
2. **Risk tier** — Could the output affect patients, regulatory commitments, financial reporting, legal obligations, or external communications?
3. **Data sensitivity** — Does the context contain confidential strategy, personal data, clinical data, safety data, or trade secrets?
4. **Confidence** — Is the agent operating in a known pattern with strong retrieval evidence, or in an ambiguous edge case?
5. **Latency budget** — Is the user waiting interactively, or is this a batch/background workflow?
6. **Required evidence** — Does the step need citations, structured traceability, or validation against a golden rule?

The router can be implemented with a mixture of deterministic policy and model-based classification. I prefer deterministic routing for hard governance constraints: data class, approved provider list, tool permission, external-use restrictions, and risk-tier ceilings should not depend on a model’s opinion. Use model-based routing for softer questions such as task complexity, ambiguity, or whether a request matches a known workflow. Even then, log the routing reason.

Cost must be measured at the workflow level. A cheap model that causes more retries, more human edits, more escalations, or more bad tool calls may be more expensive than a stronger model. The same is true for latency. If a small model fails structured output 8% of the time and each failure triggers a retry with a stronger model, the apparent savings may disappear. Track **effective cost per accepted output**, not just raw model spend.

This is where evaluations and observability connect to economics. The model-routing policy should be evaluated like any other production control. Run the same task suite across routing configurations: cheap-first, strong-only, local-first, high-risk-strong, retrieval-compressed, evaluator-on-demand, and so on. Compare accuracy, citation validity, tool success, human edit rate, escalation rate, latency percentiles, and cost per completed task. The best configuration is usually not the cheapest or the most accurate in isolation. It is the one that meets the operating envelope with the best total economics.

For pharma and other regulated enterprises, remember that routing choices can change the validation boundary. If Day 1 approval was based on a specific model family, prompt, retrieval corpus, and evaluator, switching to a different model route is not a purely technical optimization. It may require regression testing, documentation, and sign-off depending on the use case. Build that expectation into the operating model rather than treating it as bureaucracy after the fact.

## Architecture/governance/security pattern

Use a **policy-aware model router** in front of model calls, backed by telemetry, eval results, and a cost/latency budget. The router should not be a hidden library function buried in the agent code. It should be an explicit platform component with versioned policy, trace logging, and reviewable decisions.

```text
User request
  -> identity + entitlement check
  -> data classification
  -> task classification
  -> risk tier assignment
  -> retrieval / tool needs assessment
  -> model routing policy
      - deterministic constraints first
      - complexity and confidence routing second
      - fallback and escalation rules third
  -> model call(s)
  -> quality / safety checks
  -> response, action, or human review
  -> trace with route, reason, cost, latency, and outcome
```

A practical routing policy might look like this:

```text
Hard constraints:
- If PHI/PII or highly confidential strategy is present, use only approved private/enterprise endpoints.
- If external communication or regulated medical content is involved, require citation validation and reviewer workflow.
- If the action modifies a system of record, require tool permission, dry-run preview, and approval above risk threshold.

Routing defaults:
- Intent routing: small/fast model or deterministic classifier.
- Retrieval query generation: small/medium model unless multi-hop reasoning is detected.
- Structured extraction: model selected by schema adherence score, not generic benchmark score.
- Final synthesis: stronger model for multi-document, high-ambiguity, or high-risk answers.
- Critique/evaluation: run on high-risk, low-confidence, or sampled outputs; not necessarily every output.
- Batch summarization: route to cheaper model with strict eval sampling and versioned caches.

Fallbacks:
- If structured output fails, retry once with repair prompt, then escalate to stronger model.
- If retrieval evidence is weak, ask clarification or escalate rather than hallucinating.
- If cost budget is exceeded, degrade gracefully: summarize, defer batch work, or request approval.
```

The observability record should include the route. At minimum:

```text
trace_id
agent_version
router_policy_version
user_role / entitlement class
data_classification
task_type
risk_tier
selected_model
routing_reason
input_tokens / output_tokens
retrieval_count and context_size
cache_hit / cache_miss
latency_by_step
tool_calls and retries
quality_check_result
human_review_required
final_outcome
estimated_cost
```

Governance should review routing as part of production readiness. The review asks: Which models are approved for which data classes? Which tasks can use low-cost routes? Which tasks require strong models or human review? What are the fallback rules? What eval evidence supports the thresholds? What happens when a provider changes model behavior or pricing? How will the team detect cost spikes or quality regression after a routing change?

This is also where procurement, security, and architecture need to align. Procurement may negotiate token discounts, but architecture determines whether those tokens are wasted. Security may approve providers, but routing determines what data each provider sees. Finance may ask for budgets, but observability determines whether cost is attributable to business value. A good agent platform makes those dependencies visible.

## Failure mode to watch

The obvious failure mode is **cheap-model overreach**: teams route too much work to a low-cost model, quality quietly falls, and the savings are offset by retries, reviewer edits, escalations, and loss of trust. This often appears after a successful pilot when usage grows and someone gets nervous about spend. The wrong response is a blanket downgrade. The right response is task-level routing with eval-backed thresholds.

The opposite failure mode is **premium-model laziness**. Teams send everything to the strongest model because it works and avoids hard architecture decisions. The prototype looks good, but the production system is too slow and expensive. Worse, the strong model may mask poor retrieval, weak metadata, missing tool boundaries, and bad workflow design. You get impressive answers without a scalable operating model.

A third failure mode is **routing without governance**. An engineer adds a cost optimizer that silently changes model selection based on price or latency. That may be fine for a low-risk internal assistant. It is not fine for regulated workflows where validation evidence, provider approval, and data-handling constraints matter. If routing changes behavior, it belongs in change control.

## Mini-exercise

Pick one multi-step agent you care about — for example, a medical-information draft assistant, a clinical-trial intelligence analyst, a commercial operations copilot, or an internal policy Q&A agent. Draft a routing policy with five columns:

```text
Step | Risk tier | Data class | Default route | Fallback / approval rule
```

Fill in at least these steps:

1. User intent classification
2. Retrieval query generation
3. Document retrieval and reranking
4. Final answer synthesis
5. Citation and policy validation
6. Tool/action execution, if applicable
7. Human review decision

Then add three metrics: cost per accepted task, p95 latency per task, and human edit/rejection rate. The point is to make routing observable and governable, not just cheaper.

## Tomorrow preview

Tomorrow we move from optimization to scale: adoption patterns that take an agent program from isolated pilots to a reusable enterprise platform with measurable rollout, product ownership, and repeatable implementation patterns.
