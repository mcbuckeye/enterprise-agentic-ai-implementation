# Enterprise Agentic AI Implementation — Day 9: RAG Reference Architecture

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Design ingestion, normalization, indexing, retrieval, reranking, generation, citation, feedback, and eval loops.
**Exercise:** Draw a RAG pipeline with governance checkpoints.

## One-sentence takeaway

A production RAG system is not a vector database plus a prompt; it is a governed knowledge pipeline with controls at ingestion, retrieval, generation, feedback, and evaluation.

## Why it matters in enterprise AI

Most RAG demos collapse the architecture into three boxes: documents, vector store, LLM. That is fine for a proof of concept, but it hides the parts that determine whether the system can survive contact with enterprise reality. In a regulated company, the difference between a prototype and a deployable RAG capability is not primarily the embedding model. It is whether the system can answer with current, authorized, attributable evidence while leaving behind enough traceability for security, compliance, quality, and business owners to trust it.

The enterprise RAG architecture has to support several simultaneous promises. It must retrieve relevant content. It must respect identity and permissions. It must know which sources are authoritative. It must preserve provenance from final answer back to source system and document version. It must detect stale or conflicting evidence. It must let teams evaluate quality before release and monitor drift after release. It must expose when the answer is unsupported rather than improvising.

For a pharma enterprise, this matters because the same pattern gets reused across very different risk domains. A policy assistant, a medical-information drafting tool, a clinical-trial intelligence agent, a regulatory-submission summarizer, and a business-development diligence copilot all look superficially like RAG. But the controls differ. Medical content may require approved-response boundaries. Regulatory use cases require versioned evidence and auditability. Clinical operations may require study, country, protocol amendment, and site-specific metadata. Commercial users may need carefully separated promotional and non-promotional content. Business-development use cases may involve highly confidential material with narrow need-to-know access.

If the architecture is only a retrieval hack embedded inside one application, every team rebuilds the same fragile pieces: connectors, chunking, security filters, citations, evals, feedback, logging, and reindexing. That creates inconsistency and risk. A platform approach treats RAG as reusable enterprise infrastructure: source ingestion, knowledge governance, retrieval services, answer generation, evaluation, and observability become shared capabilities with clear interfaces.

The goal is not to over-engineer every use case. The goal is to put the right controls in the right layer so that low-risk assistants can move quickly and high-risk workflows can inherit stronger governance without being reinvented from scratch.

## Core concept, expanded in depth

A robust RAG reference architecture has eight layers: source systems, ingestion, normalization, indexing, retrieval, reranking, generation, and feedback/evaluation. The key design move is to make each layer explicit, observable, and governable.

**1. Source systems.** Enterprise knowledge lives in many places: SharePoint, Veeva, Confluence, Teams, file shares, data warehouses, document-management systems, ticketing tools, CRM, regulatory repositories, clinical-trial systems, and controlled quality systems. The architecture should not pretend all sources are equal. Each source has a different authority level, permission model, update pattern, document structure, and compliance implication.

Start by classifying sources into tiers. Tier 1 sources are authoritative systems of record: approved SOP repositories, controlled medical content, regulatory document systems, validated data sources, official policies, approved labels, and final trial documents. Tier 2 sources are managed working knowledge: team wikis, internal playbooks, approved slide repositories, curated FAQs. Tier 3 sources are informal or volatile: chat exports, email threads, notes, drafts, and ad hoc documents. A RAG system can use all three, but it should not treat them the same. Retrieval should prefer higher-authority sources, and generation should disclose when an answer depends on lower-authority evidence.

**2. Ingestion.** Ingestion is where documents enter the AI-readable knowledge layer. This includes connector authentication, source crawling, incremental sync, file extraction, document parsing, text extraction, table extraction, image/OCR handling, and source metadata capture. It also includes deletion detection. If a source document is removed, archived, or permission-restricted, the derived chunks and embeddings must be removed or made inaccessible.

In regulated environments, ingestion must be auditable. You need to know when content was indexed, by what connector version, from which source URL or object ID, with which permissions, and under which document status. If a user challenges an answer, the system must trace the answer back to the exact indexed version, not just a filename that may have changed.

**3. Normalization and enrichment.** Raw extracted text is rarely enough. Normalization turns heterogeneous content into a consistent internal representation. It preserves structure: titles, headings, sections, tables, footnotes, page numbers, document identifiers, owners, effective dates, approval state, country, product, indication, lifecycle state, and confidentiality classification.

This layer is where metadata becomes operational. A protocol document should not just be text. It should carry study ID, amendment number, country applicability, phase, indication, document status, and effective date. A policy should carry owner, effective date, expiration or review date, region, audience, and supersession relationship. A medical-response document should carry product, indication, region, approved use, MLR status, and expiration date. These fields later become retrieval filters and governance controls.

**4. Chunking and indexing.** Chunking should preserve meaning, not merely count tokens. The best chunk boundary is often a business boundary: an SOP section, a protocol inclusion criterion, a label subsection, a table row group, a policy clause, or a medical-response module. Each chunk should inherit document metadata and add local metadata such as heading path, section type, page, and semantic role.

Indexing should usually be hybrid. A vector index supports semantic similarity. A lexical index supports exact terms, acronyms, product names, study IDs, policy numbers, and regulatory phrases. A metadata index supports deterministic filtering. A lineage store maps chunks back to documents, versions, source systems, and permissions. For enterprise RAG, all four matter. Vector-only retrieval is too weak for governed work because exact identifiers and business filters matter as much as semantic resemblance.

**5. Retrieval.** Retrieval is not just top-k similarity. It is a policy-mediated search process. The retriever should first establish user identity, agent identity, business context, tenant or function, and requested task. Then it should apply source eligibility and permission filters before candidate passages reach the model. This is critical: access control should happen before generation, not after.

A typical retrieval sequence looks like this: interpret the query, detect domain and intent, apply mandatory filters, expand acronyms or synonyms, search hybrid indexes, retrieve candidate chunks, diversify results, and pass them to a reranker. For regulated use cases, mandatory filters may include approved status, effective date, region, product, function, and user permission group. The model should not be asked to ignore unauthorized or irrelevant context; the architecture should prevent that context from appearing.

**6. Reranking and evidence selection.** Reranking is the bridge between broad search and final answer. It scores candidates for answer usefulness, not just similarity. A good reranker considers query relevance, source authority, freshness, completeness, document status, and diversity of evidence. It can also penalize stale drafts, low-authority sources, superseded documents, and chunks that match words but not intent.

Evidence selection should produce a compact context pack with explicit provenance. Instead of dumping ten chunks into a prompt, the system should assemble structured evidence: source title, document ID, version, date, owner, authority tier, chunk text, section heading, and relevance rationale. This makes answer generation easier to constrain and makes traces easier to audit.

**7. Generation and citation.** The generation layer converts evidence into a response. Its job is not to be creative; its job is to answer within the boundaries of retrieved evidence. The prompt should require grounded claims, citations, uncertainty disclosure, and refusal when evidence is insufficient. For higher-risk workflows, the response should include an evidence table and note conflicts or gaps.

Citations need to be real. A citation should resolve to a specific document and, where possible, a section, page, paragraph, or controlled-content identifier. “According to the policy library” is not a citation. It is decorative provenance. The user, reviewer, or auditor must be able to follow the answer back to the source.

**8. Feedback, evaluation, and monitoring.** RAG quality decays unless it is measured. Feedback captures user corrections, thumbs up/down, missing-source reports, citation complaints, and escalation outcomes. Evaluation turns those signals into test cases. Monitoring tracks retrieval hit rate, no-answer rate, citation coverage, source freshness, latency, cost, permission denials, answer quality, and domain-specific defects.

The highest-leverage practice is to build an evaluation harness from day one. Maintain golden questions for each knowledge domain. Include single-document questions, multi-document synthesis, current-versus-archived cases, permission boundary tests, no-answer cases, conflicting-evidence cases, and adversarial prompt-injection cases. Every significant change to ingestion, chunking, embedding, retrieval, prompt, or model should run through regression tests.

## Architecture/governance/security pattern

Use a **RAG control plane** that separates knowledge infrastructure from individual applications. Applications call a retrieval-and-answer service; they do not each invent their own indexing pipeline.

```text
Enterprise RAG reference architecture

[Source systems]
  SharePoint | Veeva | Confluence | file shares | databases | clinical/regulatory systems
        |
        v
[Connector + ingestion layer]
  auth, crawl, delta sync, deletion sync, extraction, OCR/table parsing, audit events
        |
        v
[Normalization + metadata enrichment]
  structure preservation, document passports, authority tier, lifecycle status, permissions
        |
        v
[Knowledge governance layer]
  source eligibility, approval-state rules, version policy, retention, owner workflow
        |
        v
[Index layer]
  vector index + keyword index + metadata index + lineage/provenance store
        |
        v
[Retrieval service]
  identity check, policy filters, hybrid search, query rewriting, candidate retrieval
        |
        v
[Reranker + evidence pack builder]
  authority, freshness, relevance, diversity, conflict detection, citation-ready context
        |
        v
[Generation service]
  grounded answer, citations, uncertainty, refusal/escalation, format controls
        |
        v
[Feedback + eval + observability]
  user feedback, golden tests, traces, quality metrics, drift monitoring, cost/latency
```

The security pattern is simple: **filter before retrieval, constrain before generation, audit after response.**

Pre-retrieval controls decide which sources and chunks are eligible for a user, agent, task, and domain. This prevents the model from seeing content it should not see. Generation controls require the answer to stay within evidence and cite sources. Post-response controls log the trace, capture feedback, and route high-risk outputs to review.

A useful governance object is the **knowledge domain contract**. Each domain onboarded to the RAG platform should define:

- source systems and authority ranking;
- content owners and review cadence;
- metadata requirements;
- permission model;
- approved lifecycle states;
- freshness SLA;
- indexing and deletion behavior;
- citation expectations;
- no-answer and escalation rules;
- evaluation set and acceptance thresholds;
- monitoring dashboard owner.

This contract prevents the RAG platform from becoming a generic dumping ground. It also gives business, IT, security, legal, compliance, and data owners a common artifact to review.

For example, a medical-information RAG domain might allow only approved response documents and current labels for final answers, while permitting internal scientific literature summaries only for background synthesis to trained medical users. A clinical-trial operations domain might require country, site, protocol version, and amendment filters. A business-development diligence domain might enforce deal-team membership and watermark every trace as confidential.

## Failure mode to watch

The most common failure mode is **architecture by demo artifact**: the team ships the prototype’s vector store as if it were production infrastructure.

It starts innocently. A team loads a few PDFs, gets impressive answers, adds a chat interface, and declares success. Then more documents are added without ownership. Drafts and final versions mix. Metadata is inconsistent. Permissions are approximated. Retrieval returns plausible but stale evidence. Citations point to documents but not versions. No one knows when the index last synced. Feedback is captured but not converted into regression tests. The model is blamed for hallucinating when the deeper issue is that the architecture never controlled the knowledge layer.

In pharma, this can show up as answers based on superseded SOPs, non-current labels, regional guidance applied globally, draft medical content treated as approved content, or clinical strategy notes exposed outside their intended audience. Even if no patient or regulatory harm occurs, trust collapses. Once users believe the system might cite the wrong source, adoption drops sharply.

Watch for these warning signs:

- The team cannot list exactly which sources are indexed.
- There is no document owner or authority tier in metadata.
- Archived, draft, and final documents are searchable together.
- Access control is implemented only in the UI, not retrieval.
- Citations link to filenames rather than immutable versions or source IDs.
- Reindexing is manual or undocumented.
- There is no golden-question eval set.
- User feedback does not become test cases.
- Quality review focuses only on final answer wording, not retrieved evidence.

The corrective action is to pause feature expansion and harden the pipeline. Add source inventory, metadata contracts, lifecycle sync, permission enforcement, retrieval traces, and evaluation gates. The lesson is not “avoid RAG.” The lesson is “do not let a demo pipeline quietly become a production knowledge system.”

## Mini-exercise

Draw a RAG pipeline for one enterprise knowledge domain, preferably one with real compliance implications. Good candidates: SOP Q&A, medical-information response support, clinical-trial intelligence, regulatory document search, or internal AI policy guidance.

For each layer, write one governance checkpoint:

1. **Source systems:** Which repositories are allowed, and which are explicitly excluded?
2. **Ingestion:** How do you detect updates, deletions, status changes, and permission changes?
3. **Normalization:** What metadata is mandatory before a document can be indexed?
4. **Chunking/indexing:** What business boundary should chunks preserve?
5. **Retrieval:** Which filters must apply before semantic search results reach the model?
6. **Reranking:** How should authority, freshness, and relevance be balanced?
7. **Generation:** What must the answer cite, refuse, or escalate?
8. **Feedback/evaluation:** What ten questions would reveal whether the system is safe enough to pilot?

Then add one red-team case: a question that should not be answered even if semantically relevant content exists. Examples: a user asking outside their permission scope, a request for promotional use of non-promotional content, or a question requiring a current approved source when only archived material is available.

## Tomorrow preview

Tomorrow we’ll go deeper on **chunking, metadata, and retrieval strategy**: how to design the corpus before the query arrives, and why retrieval quality is mostly determined upstream of the LLM.
