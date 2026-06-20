# Day 29 — Capstone Part 1: Design an Enterprise Agent Blueprint

**Week:** Capstone

## One-sentence takeaway

A serious enterprise agent blueprint is not a prompt, demo, or architecture diagram; it is a decision package that connects a measurable business outcome to workflow scope, autonomy level, data controls, tool permissions, evals, observability, ownership, and rollout.

## Why it matters in enterprise AI

Most agent failures in the enterprise do not happen because the model cannot reason. They happen because the team never made the system boundaries explicit. A prototype gets framed as an assistant, then gradually receives tools, then starts touching real business records, then someone asks whether it is compliant, supportable, observable, and owned. By then the architecture has already hardened around convenience rather than control.

The blueprint is the antidote. It is the artifact you create before production work begins, and it should be clear enough that product, architecture, security, compliance, data owners, and operations can all challenge it. It forces a basic question: "What exact decision or action are we delegating, under what conditions, using what evidence, with what rollback path?"

In a regulated pharma environment, this matters because agentic systems often sit near sensitive workflows: clinical operations, medical information, regulatory intelligence, safety intake, quality systems, commercial review, field medical knowledge, supply planning, vendor oversight, and portfolio decision support. Even when the agent is not itself making a regulated decision, it may retrieve controlled content, summarize scientific evidence, route requests, update systems of record, or influence human decisions. That is enough to require traceability, access control, validation, and lifecycle ownership.

The point is not to make every agent heavyweight. The point is to stop treating every agent the same. A read-only policy explainer for internal IT does not need the same control set as an agent that drafts a response to a healthcare professional or updates a clinical trial management system. The blueprint lets you right-size the system.

## Core Concept, Expanded In Depth

The enterprise agent blueprint should answer ten questions in a form that is specific, reviewable, and testable.

### 1. What outcome is the agent accountable for?

Start with the business outcome, not the technology. "Use agents for clinical operations" is not an outcome. "Reduce manual site-feasibility packet preparation time from four hours to forty-five minutes while preserving source citations and approval workflow" is much better. The outcome should specify the workflow, target user, baseline, expected improvement, and quality constraint.

For a regulated enterprise context, good candidate outcomes might look like:

- Medical information: reduce time to prepare evidence-backed draft responses while maintaining citation completeness and required review.
- Clinical operations: identify site activation blockers earlier by synthesizing CTMS records, emails, SOPs, and study plans.
- Regulatory intelligence: monitor label changes, competitor approvals, guideline updates, and internal implication summaries.
- Digital workplace: resolve employee IT or policy questions with permission-aware retrieval and ticket creation only when needed.
- Business development: screen external assets against target product profile, mechanism, trial status, safety signals, and strategic fit.

Each of these can be agentic, but each has a different action risk profile.

### 2. What workflow steps are in scope?

Draw the workflow as it exists today. Then mark which steps the agent will observe, assist, draft, recommend, execute, monitor, or self-correct. This prevents the common failure where the agent is asked to "help with the workflow" and quietly accumulates responsibility for everything.

A useful mapping looks like this:

```text
Step 1: Intake request             Agent observes and classifies
Step 2: Retrieve evidence          Agent executes under user permissions
Step 3: Draft summary              Agent drafts with citations
Step 4: Check policy constraints   Agent runs deterministic checks
Step 5: Submit for review          Agent prepares package, human submits
Step 6: Record decision            Agent writes only after approval
Step 7: Monitor follow-up          Agent monitors and alerts
```

This makes autonomy visible. It also separates model judgment from deterministic workflow rules. In regulated environments, many "agent" controls should be boring software controls: state machines, policy engines, approval queues, schemas, and audit logs.

### 3. What autonomy tier is allowed?

Use a small set of autonomy tiers and assign one per workflow step, not one for the whole agent.

Tier 0: answer only. The agent explains or summarizes but does not prepare a business artifact.

Tier 1: draft. The agent drafts a document, message, plan, or analysis for human editing.

Tier 2: recommend. The agent proposes a next best action, classification, route, or decision.

Tier 3: execute with approval. The agent can prepare tool calls or record changes, but a human approves before commit.

Tier 4: autonomous within scope. The agent acts without per-action approval inside narrow, reversible, monitored limits.

Tier 5: autonomous high-control. The agent performs material actions with strong preconditions, formal validation, circuit breakers, and periodic governance review.

For the capstone blueprint, most first production agents should live in Tiers 1 to 3. Tier 4 is reasonable for low-risk operational tasks with strong rollback. Tier 5 should be rare and earned with evidence.

### 4. What data does the agent need, and who owns it?

Data design is usually the hidden determinant of agent quality. The blueprint should list every source, data class, owner, freshness requirement, permission model, and retention rule. Do not write "SharePoint" or "Veeva" as a source and move on. Specify the collection, document types, authority, and lifecycle.

Example:

```text
Source: Global Medical Affairs response library
Owner: Medical Information
Data class: approved medical/scientific content; may contain controlled language
Freshness: daily sync; retired content excluded from default retrieval
Permissions: user must have region and role access
Provenance: document ID, version, approval date, expiry date
Use constraint: cited draft only; no autonomous external send
```

This level of specificity pays off later in retrieval quality, access control, auditability, and change management.

### 5. What tools can the agent use?

Tool use is the security boundary. The blueprint should include a tool registry with read/write classification, allowed operations, authentication mode, rate limits, approval requirements, and rollback options. Tools should not be described at the product level; they should be described as capabilities.

"Salesforce access" is too broad. "Read account plan, read interaction history, create draft call note, update call note after approval" is reviewable.

For each tool, answer:

- What operation is allowed?
- Is it read, draft, write, delete, send, approve, or escalate?
- Which identity is used: user delegated, agent service account, or workflow service?
- What authorization check happens before the call?
- What is logged before and after the call?
- Can the operation be reversed?
- What is the per-user and per-agent rate limit?

Agents should receive narrow tools, not general tools. If the agent needs to update a record status, give it `submit_status_change_proposal()` rather than a raw database client.

### 6. What evidence does the agent need to show?

Enterprise users do not need a theatrical chain of thought. They need usable evidence: sources, versions, retrieval rationale, tool inputs, tool outputs, policy checks, confidence indicators, and explicit uncertainties. The blueprint should define the evidence contract shown to users and stored for audit.

In pharma workflows, citations should include document title, version, approval status, date, and section where possible. If evidence is conflicting, the agent should surface the conflict instead of smoothing it away. If the retrieved content is expired, region-inappropriate, or outside the user's access, it should be excluded or flagged according to policy.

### 7. What evals prove the agent is ready?

The blueprint should define pre-launch evals before implementation begins. Otherwise teams end up testing whatever the agent happens to do instead of what the workflow requires.

Use at least five eval classes:

- Golden workflow cases: representative success paths with expected outputs.
- Edge cases: incomplete intake, ambiguous terminology, stale documents, missing permissions.
- Adversarial cases: prompt injection, malicious document content, requests to bypass approval.
- Tool trajectory tests: correct sequence of retrieval, validation, draft, approval, write.
- Human review tests: whether reviewers can understand, approve, reject, and correct efficiently.

For a regulated environment, evals should be versioned. You need to know which prompt, model, retrieval index, tool version, and policy rules passed which test set.

### 8. What observability is required?

If you cannot reconstruct what happened, the agent is not production-ready. The blueprint should define the minimum trace schema. At a minimum, log user, agent version, request type, data sources queried, retrieved document IDs, tool calls, policy decisions, approvals, final output, latency, cost, and error state.

Do not log sensitive content blindly. Observability needs its own data classification and retention design. In some workflows, traces may contain PHI, confidential BD material, employee data, or commercially sensitive strategy. That means encryption, access control, retention limits, and redaction rules are part of the observability plan, not an afterthought.

### 9. Who owns the agent after launch?

An enterprise agent has at least five owners:

- Product owner: business outcome and prioritization.
- Data owner: source quality, permissions, and freshness.
- Tool owner: API contracts, limits, and operational dependencies.
- Technical owner: architecture, reliability, deployment, and incident response.
- Governance owner: risk tier, evidence pack, review cadence, and exceptions.

If the blueprint cannot name these people or roles, the agent is not ready for production.

### 10. How does rollout happen?

Rollout should move from shadow mode to limited pilot to controlled production. In shadow mode, the agent runs beside the existing workflow and compares its outputs to human outcomes. In pilot, a small user group uses the agent with tight monitoring and clear support. In controlled production, the agent expands by user cohort, geography, data domain, or autonomy level.

The blueprint should specify success metrics for each stage and stop criteria. Stop criteria matter. If citation completeness drops below threshold, tool errors spike, human reviewers reject too many outputs, or users start using the agent outside scope, the system should pause or roll back.

## Architecture/Governance/Security Pattern

For Day 29, use the "blueprint-to-control-plane" pattern. The blueprint is not a document that disappears after approval. It should compile into configuration used by the platform.

```text
Agent Blueprint
  -> Risk tier and autonomy map
  -> Data source registry
  -> Tool permission manifest
  -> Policy checks
  -> Eval suite
  -> Trace schema
  -> Rollout plan
  -> Ownership model

Agent Platform Control Plane
  -> Enforces identity and access
  -> Issues scoped tool credentials
  -> Routes approval requests
  -> Runs eval gates before deployment
  -> Captures traces and metrics
  -> Produces governance reports
```

The practical implementation is a repository or registry entry per agent. A production-ready entry might contain:

```text
/agent-blueprint.yaml
/architecture.md
/threat-model.md
/evals/golden-cases.jsonl
/evals/adversarial-cases.jsonl
/tools/permissions.yaml
/retrieval/data-sources.yaml
/observability/trace-schema.json
/runbooks/rollback.md
/runbooks/support.md
/rollout/phase-plan.md
```

Here is a compact blueprint schema:

```yaml
agent:
  name: regulatory-intelligence-monitor
  owner: regulatory-strategy
  outcome: "Detect relevant external regulatory changes and draft impact summaries."
  autonomy:
    monitor_sources: tier_4
    draft_summary: tier_1
    recommend_owner: tier_2
    publish_summary: tier_3
data:
  sources:
    - name: health-authority-updates
      owner: regulatory-intelligence
      class: public_external
      freshness: hourly
    - name: internal-product-map
      owner: portfolio-strategy
      class: confidential
      freshness: daily
tools:
  allowed:
    - search_public_sources
    - retrieve_internal_product_map
    - create_draft_impact_summary
    - submit_for_regulatory_review
controls:
  external_send: prohibited
  approval_required_for: [publish_summary, update_tracker]
  prompt_injection_tests: required
  trace_retention_days: 365
evals:
  golden_cases: 50
  adversarial_cases: 25
  minimum_citation_precision: 0.9
  reviewer_acceptance_target: 0.8
rollout:
  phase_1: shadow_mode_2_weeks
  phase_2: pilot_10_users
  phase_3: regional_expansion
```

This pattern has a useful governance property: reviewers approve explicit configuration, not vibes. Engineering can automate checks against that configuration. Security can diff permission changes. Compliance can inspect evidence. Product can track whether the agent is delivering the intended outcome.

## Failure Mode To Watch

The big failure mode is blueprint theater: a polished document that describes a plausible system but does not constrain the actual implementation.

You can spot blueprint theater by looking for vague nouns: "integrates with enterprise data," "uses approved content," "supports review," "logs activity," "uses human oversight," or "follows security best practices." Those phrases are not wrong, but they are not controls. Replace them with named systems, named data classes, named tool operations, named approval rules, named eval thresholds, and named owners.

Another warning sign is a single autonomy level for the whole agent. Real workflows are mixed. The same agent may autonomously monitor public sources, draft a summary for human review, recommend a routing decision, and require explicit approval before updating a tracker. If you collapse that into "human in the loop," you lose the detail that matters.

The most dangerous version appears when a team pilots with Tier 1 behavior but builds infrastructure capable of Tier 4 behavior. The demo drafts; the tool credentials can write. The UI says review is required; the backend does not enforce it. The agent policy says citations are mandatory; the deployment pipeline does not fail when citation evals regress. This is how a controlled assistant becomes an uncontrolled action system.

Your blueprint should be executable enough that this cannot happen quietly.

## Mini-exercise

Pick one enterprise agent candidate and write a one-page blueprint. Use this structure:

1. Outcome: the business result, baseline, target improvement, and quality constraint.
2. Workflow: five to eight steps, with the agent role for each step.
3. Autonomy map: tier per workflow step.
4. Data: sources, owners, classifications, freshness, permissions, provenance.
5. Tools: allowed operations, identity model, approval rules, rollback path.
6. Evidence contract: what the user sees and what the audit trail stores.
7. Evals: golden cases, edge cases, adversarial cases, tool trajectory tests, acceptance thresholds.
8. Controls: security, privacy, compliance, retention, circuit breakers.
9. Observability: trace fields, dashboards, alerts, review cadence.
10. Rollout: shadow mode, pilot, expansion, stop criteria, named owners.

Use a real candidate if possible. A strong pharma example would be "regulatory intelligence monitor for competitor label and guideline changes" or "medical information draft response assistant." Avoid choosing the easiest chatbot. The capstone is more useful if the workflow has enough data, tool, and governance complexity to expose the architecture.

## Tomorrow Preview

Tomorrow is the final day: Capstone Part 2. We will turn the blueprint into an executive readout and 30/60/90-day implementation roadmap: decisions needed, value case, risk posture, controls, operating model, metrics, and the first platform moves required to scale beyond one agent.
