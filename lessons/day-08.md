# Enterprise Agentic AI Implementation — Day 8: RAG Is a Governance Problem, Not Just a Search Problem

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Understand why RAG quality depends on content lifecycle, ownership, permissions, provenance, and retrieval design.
**Exercise:** Define governance for one internal knowledge domain.

## One-sentence takeaway

RAG succeeds in the enterprise only when retrieval is treated as governed knowledge infrastructure, not as a vector database bolted onto a chatbot.

## Why it matters in enterprise AI

Most enterprise AI teams first encounter retrieval-augmented generation as a technical pattern: embed documents, store vectors, retrieve top-k chunks, pass them to an LLM, and generate an answer with citations. That is the right mechanical shape, but it is the wrong mental model for production. In an enterprise, especially in a regulated pharma environment, the hard problem is not merely finding semantically similar text. The hard problem is ensuring the agent retrieves the right information, from allowed sources, at the right version, for the right user, under the right business rules, with enough evidence to support the answer.

This changes the center of gravity. RAG is not just search quality. It is knowledge governance expressed through an AI system. If the corpus is unmanaged, retrieval will amplify that unmanaged state. If permissions are inconsistent, retrieval will surface information users should not see. If content has no owner, the agent cannot know whether a document is authoritative or obsolete. If metadata is weak, the system cannot distinguish final SOPs from drafts, approved medical response letters from scientist working notes, or current commercial policy from archived guidance. If provenance is missing, citations become decoration rather than evidence.

For a regulated enterprise context, this matters because many high-value agentic use cases start with knowledge: policy Q&A, medical information drafting, clinical-trial intelligence, competitive landscape synthesis, regulatory submission support, pharmacovigilance triage, SOP navigation, field medical enablement, and business-development diligence. Each looks like “RAG” at the demo stage. In production, each is a different governance problem.

The uncomfortable truth is that a model can be strong and the system can still be wrong because the retrieval layer supplied the wrong evidence. A beautifully phrased answer based on stale policy is worse than a clumsy answer that admits uncertainty. A confident summary of a draft protocol, when the approved protocol lives elsewhere, is not an LLM hallucination in the narrow sense; it is a knowledge-control failure.

Enterprise RAG should therefore be designed backward from governed use. Ask: What knowledge domain is this agent allowed to use? Who owns that knowledge? Which documents are authoritative? Which versions are valid today? Who can access which content? What metadata determines eligibility? What questions must be refused or escalated? What evaluation proves that retrieval is reliable enough for the workflow? Until those questions are answered, the vector store is only an index of organizational entropy.

## Core concept, expanded in depth

A RAG system has three overlapping responsibilities: access, relevance, and authority.

**Access** asks whether a user or agent is allowed to retrieve a piece of content. This is not optional. Enterprise RAG must preserve document-level, section-level, and sometimes field-level authorization. A search result is a disclosure event. If the system retrieves confidential business-development notes into a general assistant, the damage has already happened even if the final answer omits the sensitive text. The model has seen it, the trace may contain it, and the user may infer it.

**Relevance** asks whether the retrieved content actually helps answer the question. This is the familiar search problem: chunking, embeddings, lexical search, reranking, query rewriting, filters, and result diversity. Relevance is necessary, but it is not sufficient. The most semantically similar passage may be a draft, an outdated document, a superseded SOP, a regional exception, or a document outside the user’s business context.

**Authority** asks whether the retrieved content is the correct source to rely on. This is where many enterprise RAG efforts fail. The system needs a hierarchy of sources. For policy questions, the approved policy should outrank a Slack explanation of the policy. For medical content, an approved response document should outrank a slide deck. For clinical operations, the current protocol and approved amendments should outrank site notes unless the question is specifically about site execution. For regulatory claims, approved labeling and controlled submission content must be separated from internal exploratory analysis.

A useful way to think about this is that every retrievable object needs a “passport.” The passport should include source system, owner, document type, status, version, effective date, expiration or review date, jurisdiction, audience, confidentiality classification, regulated status, approval state, permissions, and lineage. Without that passport, the retrieval system cannot enforce serious business logic. It can only guess.

Chunking is also a governance decision, not only an information-retrieval trick. If chunks are too small, the agent loses context and may answer from fragments. If chunks are too large, retrieval becomes noisy and permissions become harder to enforce. In regulated content, chunks should preserve meaningful boundaries: SOP section, policy clause, medical response section, protocol eligibility criteria, trial endpoint description, label indication, or governance control. The chunk should carry inherited metadata from the parent document and local metadata from its section.

Metadata must be designed before scale. Retrofitting metadata after 500,000 documents are embedded is painful. At minimum, enterprise RAG needs metadata for domain, document type, status, version, effective date, owner, permission group, geography, product, function, lifecycle state, and source URL or system ID. Pharma-specific corpora often need additional fields: product, indication, study ID, molecule, asset stage, region, promotional/non-promotional boundary, GxP relevance, AE/PV sensitivity, and medical/legal/regulatory approval state.

Retrieval should use both semantic and deterministic controls. Semantic search is good at finding conceptually related content, but governance often requires exact filters. If the user asks a medical-information question in the United States, the retriever should filter to U.S.-approved materials before semantic ranking, not retrieve globally and ask the model to sort it out. If the question concerns a current SOP, archived SOPs should be excluded unless the user explicitly asks for history. If the user is in commercial, access to certain clinical strategy documents may be denied regardless of relevance.

The generation layer must also be constrained by retrieved evidence. A production RAG agent should distinguish between “the sources say,” “the sources imply,” and “the sources do not contain enough evidence.” It should cite specific documents, not vague collections. It should expose uncertainty when retrieved evidence conflicts or is incomplete. In higher-risk workflows, the agent should provide an evidence table: source, version, date, owner, excerpt summary, and how it supports the answer.

Finally, RAG governance needs lifecycle operations. Documents change. Policies expire. labels update. SOPs are revised. Trial records mature. Permissions shift. Employees change roles. If embeddings are not refreshed, deleted, or invalidated when source content changes, the RAG system becomes a stale cache with a fluent interface. Production systems need ingestion monitoring, freshness SLAs, deletion propagation, version tracking, reindex queues, and retrieval regression tests after corpus updates.

## Architecture/governance/security pattern

Use a **governed RAG control plane** that sits between source systems and agent applications. The control plane should make content eligibility explicit before the model ever sees context.

```text
Governed RAG pattern

Source systems
  - SharePoint / Veeva / Confluence / Teams / file shares / databases
  - approved content repositories and regulated record systems

Ingestion layer
  - connector authentication
  - document normalization
  - text extraction and structure preservation
  - metadata mapping
  - classification and sensitivity tagging
  - owner and lifecycle assignment

Knowledge governance layer
  - source eligibility rules
  - permission synchronization
  - document status and version policy
  - retention/deletion propagation
  - approval-state validation
  - audit trail for indexing events

Index layer
  - vector index for semantic retrieval
  - keyword index for exact terms, IDs, product names
  - metadata index for filters
  - lineage store for document/chunk relationships

Retrieval service
  - user and agent identity check
  - policy-based prefilters
  - hybrid retrieval
  - reranking
  - source authority scoring
  - citation package assembly

Agent / answer layer
  - evidence-grounded generation
  - refusal and escalation rules
  - confidence and conflict handling
  - trace logging
  - feedback capture
```

The key design move is to separate retrieval from the individual chatbot. Do not let every team build its own private ingestion pipeline, permission model, and vector store. That creates duplicated risk and inconsistent answers. Instead, provide common governed knowledge services: approved connectors, metadata standards, source registries, permission sync, retrieval APIs, citation format, eval harnesses, and monitoring.

In a regulated environment, the retrieval service should enforce policy before ranking. A simplified policy might look like this:

```text
Retrieval eligibility policy

allow retrieval only if:
  user has source permission
  agent is approved for the knowledge domain
  document lifecycle_state in [approved, effective]
  document effective_date <= today
  document review_status != expired
  document geography matches user/task scope
  document type is permitted for intended use
  content classification is allowed for the agent tier

denied or escalated if:
  document is draft/unapproved for regulated answer
  document includes AE/PV-sensitive material outside workflow
  query asks for promotional claims not supported by approved content
  sources conflict across versions
  current approved source cannot be found
```

This pattern also supports reuse. The same governed RAG layer can serve a policy assistant, a medical-information drafting agent, and a clinical-operations copilot, but each application receives only the domains, document types, and permissions appropriate to its intended use.

## Failure mode to watch

The most common failure mode is **semantic relevance overriding institutional authority**.

A user asks, “What is our process for handling a quality deviation involving temperature excursion?” The retriever finds a highly relevant training deck, an old SOP, a team FAQ, and the current approved SOP. The model synthesizes across all four because they are semantically useful. The answer is coherent, but it blends superseded details with current procedure. Everyone calls it a hallucination. It is actually a retrieval-governance failure.

Watch for these signals:

- citations point to drafts, archives, or convenience documents instead of controlled sources;
- the agent cites multiple conflicting documents without identifying which is authoritative;
- users say “the answer is right most of the time” but cannot explain source selection;
- permission filters are applied after retrieval instead of before retrieval;
- metadata fields are sparse, inconsistent, or manually invented during ingestion;
- embeddings are refreshed on a schedule but not triggered by source-system change events;
- feedback reports answer quality but not retrieval quality.

The fix is not simply a better embedding model. Better embeddings may retrieve the wrong authoritative class more efficiently. The fix is to encode authority, lifecycle, and permission into the retrieval process.

## Mini-exercise

Choose one internal knowledge domain that would plausibly support an enterprise agent: SOPs, medical information content, clinical-trial operating documents, regulatory intelligence, commercial policy, procurement guidance, or HR policy.

For that domain, write a one-page governance profile:

1. **Domain and intended use:** What questions or workflow steps may the agent support?
2. **Authoritative sources:** Which repositories and document types are eligible?
3. **Excluded sources:** Which drafts, chats, slide decks, archives, or unofficial notes must be excluded?
4. **Owner:** Who owns source quality and lifecycle decisions?
5. **Metadata:** What fields are mandatory for retrieval filters and citations?
6. **Permissions:** Which roles can retrieve which content?
7. **Freshness:** How quickly must updates, expirations, and deletions propagate?
8. **Evaluation:** What ten questions prove retrieval is finding the correct evidence?
9. **Escalation:** When should the agent refuse, ask for clarification, or route to a human?
10. **Trace evidence:** What must be logged to defend the answer later?

If the domain cannot answer these ten questions, it is not ready for production RAG. It may still be ready for exploration, but exploration should be labeled as exploration.

## Tomorrow preview

Tomorrow we will turn this governance view into a concrete RAG reference architecture: ingestion, normalization, indexing, retrieval, reranking, generation, citation, feedback, and evaluation loops.
