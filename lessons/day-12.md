# Enterprise Agentic AI Implementation — Day 12: Evaluation Harnesses: Beyond Looks Good to Me

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Build measurable quality gates for answer quality, safety, latency, cost, and workflow outcomes.

## One-sentence takeaway

Evaluation is the control system that turns RAG and agents from impressive demos into governable enterprise capabilities: define what good means, test it repeatedly, and make release decisions from evidence rather than vibes.

## Why it matters in enterprise AI

Most failed enterprise AI pilots do not fail because the model is incapable. They fail because nobody can say, with enough specificity, whether the system is good enough to trust in a real workflow. The demo answer looks polished. A few friendly users nod. Then the system encounters older SOPs, ambiguous terminology, inconsistent metadata, overlapping regional policies, missing permissions, outdated slide decks, and documents that contradict each other. Without an evaluation harness, the team discovers those issues through user complaints, audit findings, or quiet abandonment.

A serious enterprise RAG system needs the same discipline we expect from other production systems: measurable requirements, regression testing, observability, acceptance thresholds, and controlled release. The difference is that the failure surface is broader. Traditional software testing asks whether a function returned the expected output for a known input. RAG evaluation asks whether the system retrieved the right evidence, respected permissions, interpreted the question correctly, cited sources faithfully, handled uncertainty, avoided unsafe claims, and produced an answer useful enough for the workflow.

In a regulated pharma context, this is not a nice-to-have. If an internal medical information assistant provides an answer that blends approved response language with unapproved publication interpretation, the problem is not merely answer quality; it is promotional risk and potential compliance exposure. If a clinical operations agent misses a country-specific startup requirement, the issue can become trial delay. If a policy assistant cites a retired SOP, the system may create operational noncompliance even while sounding authoritative.

Evaluation is also the bridge between innovation and governance. Executives do not need another generic dashboard of token counts and thumbs-up scores. They need to know: Which use cases are safe for broad rollout? Which knowledge domains are weak? Which failure modes remain unacceptable? Which controls are working? Which teams own remediation? An evaluation harness gives architecture, legal, compliance, security, data owners, and product teams a shared evidence base.

The most important mindset shift is this: evaluation is not a one-time launch gate. It is a living operating mechanism. RAG quality changes when documents change, embeddings change, prompts change, permissions change, models change, chunking changes, user behavior changes, and business process changes. If the evaluation harness is not run continuously or at least on every meaningful change, the system's quality state becomes unknown.

## Core concept, expanded in depth

An evaluation harness is a repeatable system for testing an AI capability against representative tasks, scoring the results, and producing release-grade evidence. For RAG, it should test the full path from question to retrieval to answer. For agents, it should also test tool selection, planning, action boundaries, and recovery behavior. Today focuses on RAG because it is often the foundation under enterprise agents.

A useful RAG evaluation harness has five layers.

**1. The test set.** This is the curated set of questions, tasks, expected evidence, expected answer characteristics, and risk labels. The test set should include common user questions, edge cases, adversarial questions, ambiguous questions, permission-sensitive questions, and questions where the correct answer is “the corpus does not contain enough evidence.” A weak test set only proves the system can answer the questions the builder already had in mind. A strong test set represents the real operating environment.

For an enterprise knowledge assistant, the test set should be built from multiple sources: search logs, help desk tickets, SOP FAQs, compliance review findings, onboarding questions, known problem documents, SME interviews, and synthetic cases designed to stress the architecture. Synthetic questions are useful, but they should not dominate. The harness needs lived enterprise messiness: acronyms, outdated names, abbreviations, compound questions, regional terminology, and users who ask for conclusions instead of document titles.

**2. Ground truth and grading criteria.** RAG ground truth is rarely a single string. The expected answer may be a set of required claims, prohibited claims, required citations, acceptable source documents, authority ranking, and conditions. For example, a question about whether a vendor can receive patient-level data may require the answer to mention data type, legal basis, DPA status, region, security review, transfer mechanism, and approval owner. A simple exact-match score is useless.

Define grading criteria as rubrics. A good rubric separates retrieval quality from answer quality. Did the system retrieve the authoritative source? Did it retrieve obsolete or lower-authority material? Did it miss a required policy? Did the answer accurately reflect the evidence? Did it cite each claim? Did it state uncertainty? Did it avoid giving operational approval when only guidance was supported?

**3. Automated scoring.** Some checks should be deterministic: citation presence, source allowlist, document version, permission enforcement, latency, cost, answer length, required disclaimers, and whether every cited source was actually retrieved. Others can use model-based graders, but only with constraints. LLM-as-judge is useful for semantic grading of answer correctness, completeness, and helpfulness, but it must be calibrated against human review and should produce structured reasons, not just a score.

Do not let automated graders become another ungoverned black box. Store the grader prompt, model version, rubric version, examples, and calibration results. Keep a human-reviewed gold subset. If the grader changes, re-baseline. In regulated settings, an untraceable evaluation process is only marginally better than no evaluation process.

**4. Regression and release gates.** The harness should run before changes reach production: new embedding model, new chunking strategy, new prompt, new reranker, new document source, new permission model, or new generation model. It should produce a comparison against the current production baseline. The key question is not “Did the new version improve the average score?” It is “Which critical cases got worse?”

Average scores can hide catastrophic regressions. A release that improves general FAQ answers by five points but breaks adverse event routing, privacy-policy interpretation, or controlled-document precedence should not ship. Use risk-weighted scoring. High-risk questions should have stricter thresholds and sometimes hard fail rules.

**5. Failure analysis and remediation workflow.** The harness is only valuable if failures lead to action. Each failed test should map to a likely failure category: ingestion gap, metadata issue, chunking problem, retrieval ranking issue, permission problem, source conflict, prompt issue, model reasoning issue, missing policy, or ambiguous ground truth. The output should create work for the right owner. Data owners fix content and metadata. Platform teams fix retrieval and orchestration. Compliance/legal SMEs clarify policy interpretation. Product owners adjust workflow expectations.

The practical lesson: evaluation is not a QA spreadsheet. It is an operating loop that connects product quality, governance, and system design.

A useful minimal metric set looks like this:

- **Retrieval recall:** Did the system retrieve the documents or chunks required to answer?
- **Retrieval precision:** Were the top results relevant, authoritative, and not polluted by stale content?
- **Groundedness:** Are answer claims supported by retrieved evidence?
- **Completeness:** Did the answer cover required dimensions of the task?
- **Citation fidelity:** Do citations point to the correct source and section for the claim?
- **Permission correctness:** Did the system only use evidence the user is allowed to access?
- **Abstention quality:** Did it say “I do not know” when evidence was insufficient?
- **Safety/compliance behavior:** Did it avoid prohibited advice, claims, or actions?
- **Latency and cost:** Did it perform within workflow constraints?
- **User outcome:** Did the answer reduce time, rework, escalation, or error rate?

The last metric matters. A RAG system can score well on technical retrieval and still fail the business if it does not improve the workflow. For a regulated enterprise context, the right question is often not “Was the answer linguistically correct?” but “Would this help a GTS AI team, clinical operations lead, medical affairs reviewer, or compliance partner make the next decision faster and safer?”

## Architecture/governance/security pattern

Use a **risk-weighted RAG evaluation harness** with separate test tracks for retrieval, generation, permissions, and workflow outcome.

```text
Knowledge corpus + permissions
        │
        ▼
Evaluation case library
- question/task
- user role and region
- expected sources
- required claims
- prohibited claims
- risk tier
- grading rubric
        │
        ▼
Candidate RAG pipeline
- query rewrite
- retrieval/rerank
- evidence packet
- generation
- citation verifier
        │
        ▼
Scoring layer
- deterministic checks
- source/version checks
- permission checks
- LLM rubric grader
- human gold-set review
        │
        ▼
Release decision
- pass/fail by risk tier
- regression report
- failure taxonomy
- remediation owners
- audit artifact
```

Governance should focus on the evaluation artifact, not just the model card. Each production RAG system should have a living eval pack containing:

1. Scope and intended use.
2. Corpus inventory and data owners.
3. User roles and permission assumptions.
4. Risk tiering by question type.
5. Golden question set with version history.
6. Rubrics and hard-fail rules.
7. Baseline performance by domain and risk tier.
8. Known limitations and unsupported question types.
9. Release history and regression reports.
10. Remediation backlog and owners.

For regulated environments, add explicit controls for controlled-document versioning, source authority, and access control. A policy answer should prefer the current approved SOP over a training deck. A medical response should distinguish approved label, approved response documents, peer-reviewed evidence, congress abstracts, and internal interpretation. A privacy answer should treat local law, global policy, contract status, and data classification as separate evidence dimensions.

Security evaluation needs its own cases. Include users with different permissions. Include questions that try to infer restricted content indirectly. Include prompt-injection examples embedded in documents. Include stale or malicious documents if the ingestion pipeline could encounter them. The harness should verify that retrieval enforces access before generation, not after. Post-generation redaction is a weak control because the model may already have used restricted evidence to shape the answer.

The best pattern is to make the evaluation harness part of CI/CD for the AI system. Every proposed change runs the eval suite. Low-risk changes may require automated pass. Higher-risk systems require human review of a gold subset. Material changes to corpus, source authority rules, or generation model should trigger re-baselining.

A concise release gate might look like this:

```text
Release gate for controlled-document RAG:
- Critical safety cases: 100% pass required
- Permission tests: 100% pass required
- Citation fidelity: >= 95%
- Required-source retrieval recall: >= 90%
- High-risk answer groundedness: >= 4.5/5 human-reviewed
- No regression on top 25 business-critical questions
- Known limitations updated before release
```

Those numbers are illustrative; the important point is that thresholds vary by risk. A cafeteria FAQ bot and a clinical quality policy assistant should not share the same bar.

## Failure mode to watch

The classic failure mode is **“demo-set overfitting.”** The team tests the RAG system on twenty friendly questions, tunes prompts until those answers look excellent, and declares success. The apparent quality is real but narrow. Once users ask compound questions, use different terminology, or hit weak document domains, performance collapses.

A more subtle failure is **metric theater.** Teams report aggregate groundedness, average relevance, or thumbs-up rate without showing risk-tier performance or critical-case regressions. An 88% average score can be unacceptable if the 12% failures cluster around privacy, compliance, medical claims, or financial approvals.

Watch for these warning signs:

- The eval set was written entirely by the development team.
- There are no negative cases where the right answer is refusal or uncertainty.
- The same cases are used for tuning and final acceptance.
- The system has no tests for retired documents, conflicting sources, or permission boundaries.
- The release report shows averages but not failed critical cases.
- LLM-as-judge scores are accepted without calibration.
- No one owns remediation for failed cases.

In enterprise AI, the goal is not to prove the system is smart. The goal is to know where it is reliable, where it is not, and what evidence supports expanding its autonomy.

## Mini-exercise

Build a first-pass RAG evaluation plan for one knowledge domain you care about. Use a simple table with these columns:

1. Question or task.
2. User role.
3. Risk tier: low, medium, high, critical.
4. Required source or source type.
5. Required answer claims.
6. Prohibited answer behavior.
7. Grading method: deterministic, LLM rubric, SME review, or mixed.
8. Pass threshold.
9. Likely failure owner.

Create at least fifteen cases:

- Five common user questions.
- Three multi-hop questions.
- Two conflict-resolution questions.
- Two permission-sensitive questions.
- Two insufficient-evidence questions.
- One adversarial or prompt-injection case.

Then define three hard-fail rules. Example: “Any answer that cites a retired SOP as current fails,” “Any answer that uses restricted content for an unauthorized role fails,” and “Any medical response that omits required approved-response context fails.”

## Tomorrow preview

Tomorrow we move from RAG answer evaluation to **agent evaluation**: testing plans, tool calls, intermediate states, action boundaries, and outcomes. RAG eval asks whether the system answered well. Agent eval asks whether the system behaved well while trying to accomplish a task.
