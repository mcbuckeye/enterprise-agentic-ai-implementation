# Day 30 — Capstone Part 2: Executive Readout and Implementation Roadmap

**Week:** Capstone

## One-sentence takeaway

An executive readout for enterprise agentic AI should convert the technical blueprint into a decision-ready operating plan: value, scope, risk, controls, investment, metrics, and a credible 30/60/90-day path to production.

## Why it matters in enterprise AI

Agent programs fail in the last mile when the team can explain the prototype but cannot explain the decision. Executives rarely need another demo of a model drafting text or calling tools. They need to know which business outcome is being pursued, what level of autonomy is being authorized, which risks are being accepted or mitigated, what evidence says the system is ready, and who will own it after launch.

That distinction matters even more in a regulated pharma environment. A leadership team may be willing to invest aggressively in agentic AI, but only if the program does not create uncontrolled scientific, compliance, privacy, quality, or operational risk. The readout has to speak both languages: the business language of cycle time, capacity, decision quality, and platform reuse; and the governance language of access, validation, auditability, human review, and lifecycle management.

The final capstone artifact is not a slide deck full of AI enthusiasm. It is an implementation contract. It should make it easy for a senior leader to say one of three things: approve the next phase, reject the use case because the value or controls are insufficient, or ask for specific missing evidence. Ambiguity is the enemy. If the readout ends with everyone saying "interesting" but no one knowing what decision was made, it failed.

For an enterprise AI leader, the goal is to build a repeatable pattern. The first agent roadmap should not be a one-off hero project that requires unusual attention from the best engineers, compliance partners, and data owners. It should prove the operating model: how ideas enter the pipeline, how risk is tiered, how reusable platform capabilities are applied, how evals gate launch, how support works, and how the program learns.

## Core Concept, Expanded In Depth

The executive readout should be short enough to land in one meeting, but complete enough to survive scrutiny afterward. Think of it as seven linked decisions.

### 1. What decision do you need from leadership?

Start with the ask. Do not make executives infer it from the roadmap. A strong readout opens with a concrete decision:

- Approve a 90-day controlled production pilot for a specific agent.
- Fund the platform capabilities required by three near-term agents.
- Authorize access to named data sources under defined controls.
- Approve a risk-tiering and human-review policy for a class of agents.
- Select between workflow automation, copilot, or agent architecture for a candidate use case.

The ask should include scope, time horizon, resources, and boundaries. "Approve agentic AI for medical affairs" is too broad. "Approve a 60-user pilot of a medical information draft-response agent for internal use only, with cited outputs, no external send capability, and mandatory reviewer approval" is decision-ready.

### 2. What business outcome is worth the risk and investment?

The readout should tie the agent to a measurable enterprise outcome. Executives will tolerate complexity if the problem is real and the path to value is credible. Use baseline metrics wherever possible:

- Current cycle time: how long the workflow takes today.
- Current volume: how many requests, cases, reviews, or decisions occur per month.
- Current pain: rework, backlog, inconsistent quality, delayed response, duplicated research, or staff capacity constraint.
- Expected improvement: time saved, better triage, faster evidence synthesis, reduced manual transfer, improved audit readiness.
- Quality guardrail: what must not degrade.

In pharma, the quality guardrail is often more important than the productivity claim. A regulatory intelligence monitor might reduce scanning effort, but leadership needs assurance that it will not miss material changes, overstate implications, or route confidential analysis to the wrong audience. A clinical operations agent might accelerate issue detection, but it cannot invent status, pressure teams into wrong actions, or bypass study governance.

Frame value as a balanced equation:

```text
Value = workflow impact x adoption likelihood x reuse potential
        minus residual risk x operating burden x integration complexity
```

That formula keeps the conversation grounded. A flashy agent with weak adoption and high residual risk is a poor first production candidate. A less glamorous agent that removes repeated manual synthesis, fits existing controls, and reuses platform components may be the better bet.

### 3. What exactly will the agent do, and what will it not do?

Executives need a plain-language autonomy map. Avoid describing the system as "an AI agent that supports the workflow." That hides the control decisions. Instead, break the workflow into steps and assign an autonomy tier to each.

Example for a business development screening agent:

```text
Monitor external sources for new assets:          autonomous within approved source list
Extract company, asset, indication, phase:        automated with confidence threshold
Compare against strategic filters:                automated rules + model-assisted synthesis
Draft opportunity memo:                           agent drafts with citations
Recommend follow-up priority:                     agent recommends, human decides
Contact external party:                           out of scope
Update pipeline system of record:                 approval required before write
```

The "not do" column is essential. It builds trust because it shows that the team understands the boundary. For regulated workflows, boundaries might include no external communication, no medical advice, no autonomous approval, no safety case closure, no changes to validated quality records without approved workflow, and no retrieval from unapproved content sources.

### 4. What architecture and control pattern makes it safe enough?

The readout should explain the architecture in executive terms without burying the audience in framework details. The most useful pattern is a controlled agent behind an enterprise control plane:

```text
User request
  -> identity and entitlement check
  -> workflow router
  -> retrieval from governed sources
  -> policy and risk checks
  -> bounded tool calls
  -> draft/recommend/execute path
  -> human approval where required
  -> audit trace and monitoring
```

The point is that the model is not the control system. Identity, permissions, data governance, tool scopes, deterministic policy checks, approval queues, eval gates, and observability are the control system. The model contributes language understanding, synthesis, planning, and flexible handling of ambiguity inside that system.

For leadership, call out the controls that directly reduce risk:

- Permission-aware retrieval using the user's entitlements or a scoped agent identity.
- Approved content sources with version, owner, expiry, and provenance metadata.
- Narrow tools that expose business operations, not raw database or application access.
- Human approval for material writes, sends, submissions, or status changes.
- Evals that test normal, edge, and adversarial cases before deployment.
- Runtime monitoring for quality, tool errors, latency, cost, and policy violations.
- Rollback and kill-switch paths when behavior drifts or controls fail.

This turns the conversation from "Can we trust AI?" into "Have we implemented the controls required for this risk tier?"

### 5. What evidence says the system is ready?

Do not ask leadership to approve based on confidence. Ask them to approve based on evidence. The readout should include a compact evidence pack:

- Evals: pass rates across golden cases, edge cases, adversarial prompts, tool trajectories, and reviewer acceptance tests.
- Retrieval quality: citation accuracy, source freshness, permission correctness, and handling of conflicting evidence.
- Security review: threat model, tool permission review, prompt-injection tests, data retention review, and identity model.
- Compliance review: workflow-specific controls, recordkeeping implications, human-review points, and audit trace sufficiency.
- Pilot feedback: user acceptance, reviewer burden, error patterns, and training needs.
- Operational readiness: support owner, incident process, monitoring dashboard, and release/change process.

In a regulated environment, make the versioning explicit. The evidence should identify the model, prompts, retrieval index, data sources, tool versions, policy rules, and eval set used. If any of those change materially, the team should know what must be retested.

A clean executive message sounds like this: "We are not claiming the agent is generally safe. We are showing that this version of this agent, operating within this scope, against these sources and tools, passed these launch gates."

### 6. What are the residual risks and how will they be managed?

Every serious agent has residual risk. Naming it improves credibility. Hiding it creates governance theater.

For a pharma enterprise, common residual risks include:

- The agent retrieves correct but region-inappropriate or expired content.
- The agent summarizes scientific evidence accurately but with misleading emphasis.
- Users over-trust draft outputs and reduce review quality.
- Tool calls update records with technically valid but business-wrong values.
- Prompt injection in documents, emails, or web pages attempts to override policy.
- Observability captures sensitive content and creates a new data-governance surface.
- A model, prompt, index, or API change causes quality drift after launch.

Each risk should have an owner and control. For example, over-trust can be managed through reviewer training, UI design that shows evidence and uncertainty, sampling audits, and rejection analytics. Prompt injection can be managed through untrusted-context labeling, instruction hierarchy, content sanitization, tool-call policy checks, and adversarial evals. Knowledge drift can be managed through source freshness monitoring, index-change tests, monthly quality reviews, and retirement workflows for expired content.

Leadership does not need every implementation detail, but they do need confidence that risk is being converted into a managed operating process.

### 7. What is the 30/60/90-day roadmap?

The roadmap should show a path from decision to evidence to controlled value. Avoid generic phases like "design, build, deploy." Use decision gates.

**Days 0-30: Decision and design hardening**

Confirm the use case, outcome metrics, workflow scope, autonomy tiers, data sources, tool permissions, and risk tier. Produce the agent blueprint, threat model, eval plan, trace schema, rollout plan, and ownership model. Build a thin prototype only to validate feasibility, not to create pressure for premature launch.

Outputs:

- Approved agent blueprint.
- Named product, data, security, compliance, and technical owners.
- Data-source inventory and access model.
- Tool registry with allowed operations.
- Eval suite draft with golden and adversarial cases.
- Pilot cohort and success metrics.

Decision gate: leadership confirms the use case is worth building and the control plan is proportionate.

**Days 31-60: Build, integrate, and test**

Implement the production-shaped agent using governed retrieval, scoped tools, approval workflow, and observability from the start. Run evals continuously. Include representative users and reviewers early enough to catch workflow mismatch. Keep the agent in shadow or restricted mode until launch gates are met.

Outputs:

- Working agent in non-production or restricted production environment.
- Governed retrieval pipeline and citation contract.
- Tool integrations with scoped permissions and audit logging.
- Human-review UI or workflow.
- Eval results and defect remediation log.
- Monitoring dashboard and support runbook.

Decision gate: launch only if quality, security, compliance, and operational readiness thresholds are met.

**Days 61-90: Controlled pilot and scale decision**

Run a bounded pilot with clear eligibility, training, support, and monitoring. Measure workflow impact, reviewer burden, adoption, error rates, and residual-risk signals. Use the pilot to decide whether to scale, hold, redesign, or retire.

Outputs:

- Pilot performance report.
- User and reviewer feedback.
- Quality and safety trend analysis.
- Updated control plan based on real usage.
- Scale recommendation and investment request.
- Reusable platform capabilities identified for the next agents.

Decision gate: approve scale, extend pilot with specific fixes, or stop.

## Architecture/Governance/Security Pattern

Use the "executive readout as governance artifact" pattern. The readout is not separate from delivery; it becomes the top-level index to the agent's production evidence.

```text
Executive Readout
  -> Business case
  -> Autonomy and scope map
  -> Architecture/control pattern
  -> Evidence pack
  -> Risk register
  -> 30/60/90 roadmap
  -> Decisions requested

Production Evidence Repository
  -> agent-blueprint.yaml
  -> threat-model.md
  -> eval-results/
  -> data-source-inventory.yaml
  -> tool-permissions.yaml
  -> trace-schema.json
  -> pilot-report.md
  -> support-runbook.md
  -> change-log.md
```

The practical governance move is to make the readout link to living artifacts. When the agent changes, the evidence changes. When a control exception is approved, it appears in the record. When a model or retrieval index is updated, the eval results and change log show what was retested.

For a portfolio of enterprise agents, this pattern scales into an agent inventory. Each agent has a risk tier, owner, lifecycle state, data domains, tool permissions, eval status, production date, incident history, and next review date. That inventory is what prevents agent sprawl.

## Failure mode to watch

The most common failure is the "demo-to-roadmap gap." A team shows an impressive prototype, leadership gets excited, and the next step becomes "scale it" before the production questions are answered. The result is a system with vague ownership, weak evals, unclear data boundaries, and controls added late under pressure.

Watch for these symptoms:

- The roadmap starts with engineering tasks but no leadership decision.
- The value case uses anecdotes instead of baseline and target metrics.
- The autonomy level is described globally instead of step-by-step.
- Tool access is broad because the team wants flexibility.
- Human review is mentioned but not designed as a workflow.
- Evals are postponed until after "MVP."
- No one can say who owns quality after launch.
- The pilot has no stop criteria.

The fix is to slow down the decision long enough to make it precise. That does not mean bureaucracy. It means building a short, reusable readout format that forces the minimum viable governance conversation before money, access, and executive attention are committed.

## Mini-exercise

Produce a one-page executive readout for one agent candidate. Use this structure:

1. Decision requested: What exactly should leadership approve?
2. Use case and outcome: What workflow changes, and what metric improves?
3. Scope and autonomy: What will the agent do, and what is explicitly out of scope?
4. Architecture and controls: What pattern makes it safe enough for this risk tier?
5. Evidence required: What evals, reviews, and pilot data must exist before launch?
6. Residual risks: What could still go wrong, who owns it, and how is it monitored?
7. 30/60/90 roadmap: What happens in each phase, and what are the decision gates?

Keep it brutally concrete. If a line could apply to any agent, rewrite it until it applies only to this workflow.

## Tomorrow preview

This is Day 30, so there is no tomorrow lesson in the course. The next practical step is to pick one real enterprise workflow and turn the capstone blueprint plus executive readout into a working governance pack: blueprint, eval suite, tool manifest, trace schema, pilot plan, and leadership decision memo.

The durable lesson from the full 30 days is simple: enterprise agentic AI is not won by giving models more freedom. It is won by creating systems where autonomy is explicit, tools are bounded, evidence is visible, controls are testable, and ownership survives the demo.
