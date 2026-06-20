# Enterprise Agentic AI Implementation — Day 6: The Agent Build-or-Buy Decision

**Week:** Week 1 — Agentic AI Foundations & Reference Architectures
**Theme:** Decide when to use enterprise platforms, vendor agents, open-source frameworks, or custom builds.
**Exercise:** Create a build/buy rubric for three enterprise agent opportunities.

## One-sentence takeaway

The right build-or-buy decision for enterprise agents is not “vendor versus custom”; it is deciding which layers of the agent stack must be owned, which can be rented, and where regulated-enterprise risk makes delegation unacceptable.

## Why it matters in enterprise AI

Agentic AI creates a more complicated sourcing decision than conventional software. With a normal SaaS tool, the question is often whether the vendor already solves the workflow well enough. With an agent, the question expands: who controls the reasoning path, the data boundary, the tool permissions, the evidence policy, the evaluation harness, the audit trail, and the lifecycle changes after launch?

That distinction matters because agents sit closer to judgment and action than traditional applications. A document management system stores records. A workflow system routes tasks. An analytics tool summarizes metrics. An agent may interpret documents, decide which tasks matter, call systems of record, propose actions, generate regulated text, and learn from human feedback loops. The system may be packaged as a vendor “copilot,” but operationally it may become a decision-support layer across knowledge, process, and transaction boundaries.

In a regulated pharma context, the buy decision carries extra weight. If a vendor agent drafts medical-information content, summarizes safety cases, triages quality deviations, prepares clinical-trial feasibility analysis, or assists field medical teams, the enterprise cannot simply point at the vendor and say “the model did it.” The company still owns intended use, validation, record integrity, privacy, access control, promotional boundaries, medical/legal/regulatory review, and auditability.

At the same time, building everything from scratch is usually wasteful. Foundation models are improving quickly. Enterprise AI platforms are adding identity, retrieval, orchestration, guardrails, evals, and observability. Domain vendors may already have connectors, curated content, workflow knowledge, and regulatory certifications. Internal teams should not spend eighteen months rebuilding generic chat, vector search, admin consoles, or OAuth plumbing unless those layers create durable advantage or control risk that cannot be outsourced.

The practical answer is a layered sourcing model. Build the parts that encode your differentiated process, governed data semantics, risk controls, eval standards, and integration boundaries. Buy or reuse the commodity parts where a platform is good enough, secure enough, observable enough, and contractually controllable. Treat vendor agents as components in your architecture, not as magic black boxes.

## Core concept, expanded in depth

A useful build-or-buy decision starts by decomposing the agent into layers. The mistake is evaluating an agent as a single object: “Should we build a clinical operations agent?” That question is too broad. The better question is: which layers must we own for this use case, and which layers can safely come from a platform or vendor?

Think of an enterprise agent stack as eight separable layers.

1. **User experience and workflow surface** — chat, embedded UI, task queue, review screen, mobile interface, Teams/Slack integration, or system-of-record plugin.
2. **Orchestration logic** — routing, planning, state management, tool sequencing, retries, escalation, and transaction boundaries.
3. **Model layer** — foundation model, smaller specialist model, model routing policy, prompting, structured outputs, and fallback behavior.
4. **Knowledge layer** — ingestion, normalization, retrieval, metadata, provenance, permission filters, versioning, and content lifecycle.
5. **Tool layer** — connectors to enterprise systems, tool schemas, permissions, action policies, dry-run modes, approvals, and rollback.
6. **Governance and policy layer** — intended use, risk tier, access rules, source eligibility, human review, safety policies, retention, and exception handling.
7. **Evaluation layer** — golden tasks, retrieval evals, trajectory evals, red-team tests, regression tests, business outcome metrics, and launch gates.
8. **Observability and operations layer** — traces, costs, latency, tool calls, user edits, policy denials, incidents, drift monitoring, and support runbooks.

You rarely need to build all eight. You also rarely want to buy all eight blindly.

A vendor may own the user experience and model layer. An internal platform may own identity, retrieval governance, evals, and observability. A business product team may own workflow design and approval rules. Security may own tool permission boundaries. Compliance may own intended-use documentation and evidence retention. The architecture should make those ownership seams explicit.

### The four sourcing options

Most enterprise agent opportunities fall into four practical categories.

**1. Buy a vendor agent.** This is appropriate when the workflow is non-differentiated, the vendor has strong domain coverage, the action surface is narrow, and the data/control requirements are acceptable. Examples might include IT service desk triage, contract metadata extraction, meeting summarization, or narrow CRM assistant functions — assuming the vendor meets security, privacy, and audit requirements.

The advantage is speed. The risk is opacity. Vendor agents can hide reasoning paths, prompt changes, retrieval behavior, model routing, and failure modes. If the use case is low-risk and the vendor provides adequate logging, admin controls, data isolation, and contractual commitments, buying is rational. If the agent influences regulated decisions or modifies high-value records, opacity becomes expensive.

**2. Use an enterprise AI platform and configure the agent.** This is the middle path: use Microsoft, Google, AWS, ServiceNow, Salesforce, Databricks, OpenAI Enterprise, Anthropic, or another platform for model access, orchestration primitives, connectors, identity, and monitoring, while owning the workflow, data policy, prompts, evals, and governance. This is often the best default for large enterprises because it avoids rebuilding commodity infrastructure while preserving control over business logic.

The limitation is platform gravity. Platforms make some patterns easy and others awkward. They may encourage generic copilots, shallow tool use, or prompt-centric controls. The enterprise needs architecture discipline to prevent platform convenience from defining the control model.

**3. Build with open-source frameworks and internal components.** Frameworks like LangGraph-style state machines, LlamaIndex-style retrieval tooling, semantic-kernel patterns, workflow engines, eval frameworks, and custom FastAPI services can be effective when the enterprise needs precise orchestration, strict transaction control, deep integration, or specialized evaluation. This option is attractive for internal agent platforms, regulated workflow agents, or differentiated capabilities tied to proprietary data and process.

The risk is maintenance burden. Internal teams inherit framework churn, security patching, model-provider changes, connector upkeep, prompt regression, eval maintenance, and production support. Open source reduces license cost, not ownership cost.

**4. Fully custom build.** This is reserved for use cases where the agent is strategically differentiating, deeply embedded in proprietary workflows, or carries risk that demands bespoke controls. Examples might include a drug-development decision-support agent that synthesizes internal and external evidence, a regulatory submission intelligence platform, or a business-development agent that links competitive intelligence, scientific rationale, deal criteria, and executive workflow.

The advantage is maximum control. The risk is overengineering. A full custom build should be justified by durable strategic value, not developer preference.

### The decision axis that matters: control versus speed

Build-or-buy is often framed as cost versus speed. That is incomplete. For agents, the primary axis is **control versus speed under risk**.

Control means the enterprise can answer these questions:

- What exactly is the agent allowed to do?
- Which data sources can it use, and why are they eligible?
- Which systems can it touch, under whose identity, with what permissions?
- What happens when the model is uncertain, wrong, or manipulated?
- How are outputs reviewed, edited, rejected, and recorded?
- Can we reproduce or explain the decision path after the fact?
- Can we regression-test the workflow when the model, prompt, documents, or tools change?
- Can we disable, roll back, or constrain behavior during an incident?

If the answer is “the vendor handles that, but we cannot inspect it,” the agent may still be acceptable for low-risk work. It is not acceptable for high-risk enterprise action.

Speed matters too. A safe pilot that teaches the organization is better than a theoretical architecture that never ships. The art is choosing the lightest sourcing model that still satisfies the risk envelope.

## Architecture/governance/security pattern

Use a **layered ownership matrix** for every agent proposal. The matrix forces the team to specify which party owns each layer, what evidence proves readiness, and which risks remain.

```text
Agent build/buy ownership matrix

Layer                         Own / Buy / Shared     Required evidence
----------------------------  -------------------    -----------------------------
UX + workflow surface          Buy or shared          Role-based UX, review states
Orchestration/state            Own for high risk      State diagram, retry rules
Model access/routing           Buy/platform           Model policy, fallback tests
Knowledge/retrieval            Usually own/shared     Metadata, permissions, evals
Tool connectors/actions        Own policy boundary    Tool registry, least privilege
Governance/policy              Own                    Intended use, risk tier
Evaluation                     Own                    Golden set, red-team suite
Observability/operations       Own/shared             Trace schema, incident runbook
```

The pattern I’d recommend as the enterprise default is: **buy model capacity and platform primitives; own governance, evals, tool policy, and regulated workflow semantics.**

That means the enterprise platform can provide authentication, model APIs, vector stores, logging infrastructure, and common connectors. But internal product and governance teams define intended use, content eligibility, approval thresholds, tool permissions, test suites, and production readiness criteria.

For regulated workflows, put a policy gateway between the agent and any consequential tool. The agent can propose actions in structured form. The gateway validates identity, permission, action type, data classification, approval requirement, rate limit, and rollback availability before anything executes.

```text
User request
  -> Agent router
  -> Retrieval with permission + source eligibility filters
  -> Planner / worker agent
  -> Structured proposed action
  -> Policy gateway
       - intended-use check
       - user/agent identity check
       - data classification check
       - tool permission check
       - approval rule check
       - audit log write
  -> Human review if needed
  -> Tool execution / record update
  -> Trace + outcome monitoring
```

This pattern lets you buy useful capabilities without outsourcing accountability. It also gives procurement and architecture teams a concrete way to evaluate vendors. The question is no longer “Does the demo look good?” It becomes “Can this component operate inside our control plane?”

Vendor due diligence should include specific agent questions:

- Can we restrict retrieval to approved repositories and metadata filters?
- Can we bring our own evaluation sets and run regression tests before model or prompt changes?
- Are prompts, model versions, tool calls, and retrieved sources logged at the level we need?
- Can tool actions require our approval workflow instead of the vendor’s generic one?
- Can the agent run under scoped service identities with least privilege?
- Can we export traces for audit, monitoring, and incident investigation?
- What data is retained, used for training, or processed by subcontractors?
- How are model upgrades announced, tested, delayed, or pinned?
- Can we disable specific tools, data domains, or actions during an incident?
- Does the contract support regulated-record, privacy, security, and retention requirements?

If a vendor cannot answer those questions, that does not automatically disqualify them. It does define where they can be used. Low-risk productivity use cases may tolerate weaker controls. Regulated or action-taking workflows should not.

## Failure mode to watch

The most common failure mode is **buying a black-box copilot and accidentally turning it into infrastructure**.

This happens gradually. A team adopts a vendor assistant for convenience. Users like it. The assistant gets access to more documents. Then it gets connectors. Then it starts drafting workflow outputs. Then people copy its recommendations into systems of record. Then another team asks for automation. Six months later, the company has an agent influencing regulated work, but no declared intended use, no eval harness, no source eligibility model, no trace schema, no owner for prompt changes, and no reliable way to explain why a recommendation was made.

The system did not fail because someone made one reckless decision. It failed because small convenience decisions accumulated into a control-plane problem.

Watch for these symptoms:

- Vendor demos become production pilots without architecture review.
- “Read-only” agents influence decisions that are manually entered elsewhere.
- Teams rely on vendor-provided accuracy claims instead of internal evals.
- Tool permissions are granted at user-level breadth instead of task-level need.
- Prompt changes are treated as content updates, not software changes.
- Procurement approves AI tools without asking about traces, model upgrades, retrieval controls, or data retention.
- Business owners cannot explain what would trigger human review.
- Nobody knows whether the agent is a product, platform component, automation, or regulated system.

The correction is not to block vendors. The correction is to require every vendor or platform agent to fit into the enterprise agent control model. If it cannot, constrain it to low-risk use or isolate it until controls exist.

## Mini-exercise

Pick three candidate agent opportunities in your environment. For each, complete a simple build/buy rubric.

Use this scoring model from 1 to 5, where 5 means “strong reason to own/build internally.”

```text
Use case: _______________________________

Strategic differentiation:      1 2 3 4 5
Regulated decision impact:      1 2 3 4 5
Action/tool risk:               1 2 3 4 5
Data sensitivity:               1 2 3 4 5
Need for custom workflow logic: 1 2 3 4 5
Need for audit-grade traces:    1 2 3 4 5
Vendor market maturity:         5 4 3 2 1   (reverse: mature vendor lowers build need)
Internal capability available:  1 2 3 4 5

Total build-control pressure: ______ / 40
```

Then classify the sourcing path:

- **8–15:** buy vendor tool, with standard security review.
- **16–24:** use enterprise platform; configure workflow and controls internally.
- **25–32:** build core orchestration, governance, evals, and tool policy internally; use platform/model components where possible.
- **33–40:** custom strategic build or tightly controlled internal platform product.

Try it on three examples:

1. An internal policy Q&A assistant for HR or IT.
2. A medical-information draft assistant using approved content.
3. A business-development opportunity agent that synthesizes scientific, commercial, and deal data.

The likely answer should differ across the three. If your rubric gives the same sourcing answer for all of them, the rubric is probably too generic.

## Tomorrow preview

Tomorrow we move from individual agent architecture to the review mechanism around it: **The Agent Architecture Review Board** — how to evaluate agent proposals before they drift from experiment to production.
