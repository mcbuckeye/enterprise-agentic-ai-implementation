# Enterprise Agentic AI Implementation — Day 10: Chunking, Metadata, and Retrieval Strategy

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Improve retrieval by designing the corpus before the query arrives.
**Exercise:** Design metadata for policy, SOP, and scientific-document retrieval.

## One-sentence takeaway

Great RAG retrieval is designed before indexing: chunk boundaries, metadata, and retrieval policy determine whether the model receives useful evidence or semantically related noise.

## Why it matters in enterprise AI

Most teams discover retrieval quality problems too late. They build a corpus, run embeddings, wire up a chat UI, and only then notice that the system retrieves the wrong paragraph, misses exact identifiers, confuses regions, cites outdated documents, or pulls background material when the user needed approved guidance. The instinct is to swap embedding models, increase top-k, or add a stronger LLM. Sometimes that helps. Usually it only hides the real problem: the corpus was not designed for retrieval.

In enterprise AI, retrieval is not just a relevance problem. It is a governance problem, a security problem, a workflow problem, and an information-architecture problem. The question is not, “Which chunks are closest to this query in vector space?” The real question is, “Which pieces of authorized, current, business-relevant evidence should this user and this agent be allowed to use for this task?”

That distinction matters in regulated pharma because many documents discuss the same molecule, indication, endpoint, or adverse event. The right evidence depends on status, region, audience, use case, approval state, effective date, and authority level. A sales-facing copilot, medical affairs assistant, clinical operations agent, and business-development diligence tool should not retrieve the same evidence just because the terms overlap.

Retrieval strategy is an architecture decision, not an implementation detail. It determines how documents are split, what metadata is required, which indexes are built, how filters are applied, how results are reranked, and how citations are produced. If those decisions are implicit, the system will behave inconsistently. If they are explicit, retrieval becomes governable and testable.

The practical goal: make the right evidence easy to retrieve and the wrong evidence hard to misuse.

## Core concept, expanded in depth

A production retrieval strategy has three tightly connected parts: chunking, metadata, and retrieval orchestration. Chunking defines the unit of evidence. Metadata defines the business meaning and control attributes around that evidence. Retrieval orchestration decides how candidate evidence is found, filtered, ranked, and assembled into a context pack.

### 1. Chunking: define the unit of evidence

A chunk is not merely a token window. It is the smallest evidence unit the system can retrieve, cite, evaluate, and govern. Bad chunking creates two opposite failure modes. If chunks are too large, retrieval returns broad sections that contain the answer somewhere inside a long passage; the model must hunt through irrelevant text and may cite a section without grounding the exact claim. If chunks are too small, retrieval loses surrounding context; the model sees a fragment without definitions, caveats, applicability, or exceptions.

The right chunking strategy depends on the document type. Enterprise documents usually have natural semantic boundaries:

- **Policies and SOPs:** sections, procedures, responsibilities, exceptions, definitions, effective-date blocks.
- **Clinical protocols:** eligibility criteria, objectives, endpoints, visit schedules, amendment history, safety monitoring, statistical analysis sections.
- **Medical-information content:** question modules, approved response blocks, product/indication sections, references, regional variants.
- **Regulatory documents:** module sections, commitments, response-to-question items, country-specific appendices.
- **Scientific publications:** abstract, methods, results, tables, figures, limitations, discussion, cited claims.
- **Commercial or training content:** approved claims, audience restrictions, slide notes, promotional/non-promotional classification.

For each class, chunk around business meaning. A protocol inclusion criterion should usually be retrievable as a criterion plus its heading path and study context. A policy exception should include the exception and the policy section it modifies. A table row may need to be chunked with its column headers; otherwise the row values are meaningless. A figure caption may need nearby explanatory text. Chunking should preserve enough local context that the evidence remains interpretable outside the full document.

A useful pattern is **hierarchical chunking**. Store multiple granularities: document summary, section summary, and atomic evidence chunk. The section-level object helps retrieval find the right neighborhood; the atomic chunk supports precise citation. For example, a query about dose modifications in a protocol may first match a “Dose Modification and Safety Management” section summary, then retrieve the specific subsection or table rows needed for the answer. This avoids forcing one chunk size to serve every task.

Another important pattern is **parent-child retrieval**. Search over compact child chunks, but pass the parent context into generation. The child chunk gives high recall and precision; the parent section supplies definitions and caveats. This is often better than stuffing an entire document into context or relying on isolated snippets.

Chunking must also be version-aware. If a policy has versions 4.0 and 5.0, chunks from both may have similar text. Without version metadata and supersession rules, retrieval may mix them. The same applies to protocol amendments, label updates, approved response expirations, and replaced training materials. A chunk should know which document version it came from, whether that version is current, and what superseded it.

### 2. Metadata: make enterprise meaning machine-actionable

Metadata is the difference between generic search and governed retrieval. It is how the platform knows that two semantically similar chunks have different authority, audience, geography, lifecycle status, confidentiality, and applicability.

At minimum, every chunk should inherit a document passport:

- source system and source object ID;
- document title and canonical URL;
- document type;
- owner or accountable function;
- authority tier;
- lifecycle status, such as draft, approved, effective, archived, superseded;
- version or revision;
- effective date, expiration date, and last-indexed timestamp;
- confidentiality classification;
- access-control groups or entitlements;
- product, indication, region, country, study, molecule, or business domain where applicable;
- citation locator, such as page, section, paragraph, slide, table, or controlled-content ID.

Then add chunk-level metadata:

- heading path;
- section type;
- semantic role, such as definition, requirement, exception, rationale, evidence, procedure, claim, warning, limitation;
- entities extracted from the chunk;
- numeric measures or identifiers;
- related chunks or parent section;
- citation span;
- quality flags, such as OCR confidence, table-extraction confidence, or human-curated status.

This overhead enables precision. If a user asks, “What is the current policy for external data sharing in the EU?” semantic search alone may retrieve old policies, US policies, draft guidance, and training slides. Metadata allows deterministic filters: current only, policy/SOP document types, EU or global applicability, approved status, effective date valid today, user authorized. The LLM should not sort that out after the fact.

Metadata also supports retrieval intent. A query may need different evidence based on task type:

- **Answer a factual question:** retrieve authoritative current sources.
- **Draft a document:** retrieve templates, prior examples, and controlled content, with clear separation between reusable language and background context.
- **Compare versions:** retrieve current and prior versions intentionally.
- **Investigate an issue:** retrieve broader sources, including tickets and historical notes, but label them lower authority.
- **Prepare a regulated communication:** retrieve only approved content and required references.

The same corpus can support all of these only if metadata makes the differences explicit.

### 3. Retrieval orchestration: combine filters, search, reranking, and context assembly

Enterprise retrieval should usually be hybrid and staged. A practical sequence looks like this:

1. Identify the user, agent, application, business domain, and task intent.
2. Apply mandatory security and eligibility filters before search.
3. Rewrite or enrich the query with domain synonyms, acronyms, product names, study IDs, and controlled vocabulary.
4. Run hybrid retrieval across lexical, vector, and metadata indexes.
5. Retrieve at multiple granularities where useful: section summaries plus atomic chunks.
6. Rerank candidates using relevance, authority, freshness, permission, and document status.
7. Diversify evidence to avoid five near-duplicate chunks from one document unless the task requires it.
8. Detect conflicts, gaps, stale evidence, and unsupported claims.
9. Assemble a structured evidence pack for generation, including citations and metadata.

Vector search is powerful for conceptual similarity, but it should rarely operate alone. Lexical search is better for exact terms: study IDs, policy numbers, product names, gene symbols, molecule names, adverse event terms, regulatory phrases, and proper nouns. Metadata filters are better for region, status, date, owner, document type, and audience. Reranking is better for final ordering once candidates have been found.

A strong retrieval service treats the LLM as one component, not the policy engine. If a document is unauthorized, superseded, draft-only, or regionally inapplicable, it should be excluded or explicitly labeled before the context reaches generation. “Tell the model to ignore it” is not an access-control strategy.

The output of retrieval should be a context pack, not a blob of text. A context pack might include each evidence item with title, document ID, version, section, authority tier, status, effective date, region, snippet, and relevance rationale. This structure makes grounded generation easier and makes observability far more useful. When an answer fails, you can inspect whether the retriever found bad evidence, the reranker selected poorly, or the generator misused good evidence.

## Architecture/governance/security pattern

Use a **retrieval contract** for each knowledge domain. The contract defines how documents are chunked, which metadata is mandatory, which filters apply, which retrieval methods are used, and how evidence may be used by different agent tasks.

```text
Retrieval contract: controlled SOP and policy corpus

Document types:
  SOP | policy | work instruction | template | FAQ | training guide

Chunking rules:
  - Split by heading path and numbered requirement.
  - Keep definitions with term and scope.
  - Keep exceptions with parent requirement.
  - Attach tables with column headers and section context.
  - Store section summaries and atomic requirement chunks.

Mandatory metadata:
  source_system, object_id, title, owner_function, document_type,
  authority_tier, lifecycle_status, version, effective_date,
  expiration_or_review_date, region, audience, confidentiality,
  entitlement_groups, heading_path, citation_locator, last_indexed_at

Pre-retrieval filters:
  - User entitlement includes document entitlement group.
  - lifecycle_status in {approved, effective} for answer mode.
  - effective_date <= today.
  - region in {requested_region, global}.
  - document_type allowed for task intent.

Retrieval strategy:
  - Hybrid search: BM25/keyword + vector + metadata filters.
  - Query expansion from controlled vocabulary.
  - Parent-child retrieval for long sections.
  - Rerank by relevance, authority, freshness, and exact identifier match.

Context pack:
  evidence_id, snippet, parent_section_summary, title, version,
  status, effective_date, section, page_or_clause, source_url,
  relevance_reason, usage_restrictions

Generation rules:
  - Answer only from eligible evidence.
  - Cite section or clause.
  - Disclose if evidence conflicts or is insufficient.
  - Escalate when no current approved evidence is found.
```

This pattern does two useful things. First, it makes retrieval reviewable by compliance, security, data owners, and business stakeholders. They do not need to understand embedding internals to review whether only approved SOPs are eligible for answer mode. Second, it gives engineering a testable contract. If the contract says archived documents must be excluded, the eval suite can include archived-document traps. If EU answers must prefer EU-specific policy over global fallback, the tests can assert that behavior.

For regulated environments, add a **retrieval decision log**. For each answer, store the query, normalized intent, applied filters, candidate counts, selected evidence, rejected high-scoring evidence, reranker scores, generation model, final citations, and no-answer/escalation decisions. This is invaluable for debugging and for audit conversations. It also helps separate model behavior from retrieval behavior. Many “LLM hallucinations” are actually retrieval defects.

A practical security baseline is: enforce access control before retrieval; never rely on prompt instructions to hide unauthorized evidence; treat source documents as untrusted input; propagate deletions and permission changes; tie citations to immutable source versions; monitor stale-source usage; and require stricter filters for agents that can take action. Once retrieved evidence can update CRM, initiate a workflow, modify a controlled record, draft external communication, or trigger a decision, the retrieval layer is part of the security boundary.

## Failure mode to watch

The failure mode is **semantic soup**: the corpus is chopped into arbitrary token windows, embedded, and searched with top-k similarity, while critical business distinctions are left for the model to infer.

Semantic soup looks impressive in demos because the system retrieves something related. It fails in production because “related” is not the same as “authorized, current, applicable, and sufficient.” Users ask about a current policy and receive a good-sounding answer based on a superseded training deck. A clinical operations user asks about a protocol procedure and receives text from a previous amendment. A medical user asks for approved language and receives a scientific-background paragraph that was never approved for that purpose. A global policy answer quietly ignores a country-specific exception. A confidential diligence document appears in a general business-development assistant because the vector index had no effective entitlement filter.

The warning signs are easy to spot:

- Chunking rules are “500 tokens with 100 overlap” for every document type.
- Metadata is limited to filename and URL.
- There is no lifecycle status or version field in the index.
- Top-k is increased whenever answers are bad.
- The team cannot explain why a specific chunk was retrieved.
- Citations point to documents but not sections, pages, clauses, or versions.
- Retrieval evals only measure whether the final answer “looks right.”
- Permission filtering happens after retrieval or inside the prompt.
- Product, country, study, or function filters are optional user instructions rather than system-enforced controls.

The fix is to treat retrieval as engineered infrastructure: define document-specific chunking rules, require metadata, build hybrid retrieval, evaluate retrieval separately from generation, and log retrieval decisions. If quality is poor, inspect corpus eligibility, parsing, chunks, metadata, filters, search recall, reranking, context assembly, then generation. Do not start by swapping models.

## Mini-exercise

Design metadata for three knowledge domains: policy, SOP, and scientific-document retrieval. Keep it practical. For each domain, define the fields you would require before allowing the content into a production RAG system.

1. **Policy corpus**
   - What fields establish authority, currentness, geography, owner, audience, and access?
   - Which document states are allowed for answer mode?
   - How should global policy and country-specific exceptions be ranked?

2. **SOP corpus**
   - What fields identify procedure version, effective date, role applicability, system or process area, and supersession?
   - How would you chunk procedures, responsibilities, definitions, exceptions, and tables?
   - What should happen when no current effective SOP is found?

3. **Scientific-document corpus**
   - What fields distinguish publication, abstract, poster, internal summary, medical response, and approved content?
   - How should product, molecule, indication, study, endpoint, population, and evidence level be represented?
   - Which uses require approved content only, and which can use broader scientific evidence with caveats?

Then create a small retrieval contract for one domain. Include mandatory metadata, pre-retrieval filters, retrieval strategy, reranking criteria, citation expectations, and escalation rules. Finally, write five retrieval eval questions that would fail if metadata were missing. Example: “For an EU user, answer using only current effective external-data-sharing policy and cite the applicable clause.”

## Tomorrow preview

Tomorrow we move from single-document retrieval to multi-hop and cross-document RAG: how to answer enterprise questions that require synthesis across multiple sources, conflicting evidence, and explicit reasoning over provenance.
