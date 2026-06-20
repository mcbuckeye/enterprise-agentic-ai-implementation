# Enterprise Agentic AI Implementation — Day 11: Multi-Hop and Cross-Document RAG

**Week:** Week 2 — RAG Governance, Knowledge Systems & Evaluation
**Theme:** Answer enterprise questions that require synthesis across multiple documents and conflicting evidence.
**Exercise:** Write five multi-hop eval questions for a document corpus.

## One-sentence takeaway

Enterprise RAG becomes useful when it can assemble a chain of evidence across documents, not merely retrieve the one chunk that sounds most similar to the question.

## Why it matters in enterprise AI

Most executive and operational questions are not single-document lookup questions. They require connecting facts across policies, SOPs, labels, protocols, contracts, tickets, emails, scientific publications, financial systems, and historical decisions. A simple RAG system can answer, “What does this SOP say about vendor qualification?” A more valuable system can answer, “For a proposed oncology data vendor supporting an EU clinical study, what approvals, privacy constraints, security reviews, and data-transfer controls apply before launch?” That second question is multi-hop by nature.

The gap matters because enterprise users rarely describe their information need in the same shape as the corpus. They ask business questions. The corpus stores fragments of institutional reality. A good RAG system must map from the business question to the right sequence of retrieval steps, then reconcile the evidence into an answer with citations and uncertainty.

In pharma, this is not academic. A clinical operations agent might need to combine a protocol, country startup requirements, site communication templates, monitoring plans, and data-privacy guidance. A medical affairs assistant might need to compare an approved response letter, local label, global scientific platform, publication, and adverse-event reporting policy. A business development diligence agent might need to connect asset mechanism, trial readouts, competitive landscape, regulatory status, patent life, and internal strategic priorities. If the system retrieves only the “closest” document, it will produce confident but incomplete analysis.

Multi-hop RAG is also a governance problem. The system must show which evidence came from which source, what authority each source has, and where the evidence conflicts. In regulated environments, synthesis without provenance is dangerous. The answer should not just be plausible; it should be reconstructable.

## Core concept, expanded in depth

Multi-hop RAG is retrieval that intentionally decomposes a question into sub-questions, gathers evidence from multiple places, and reasons over the relationships among those evidence items. Cross-document RAG is the specific case where the answer depends on more than one document or source system. Together, they shift RAG from “find relevant text” to “build an evidence graph for the task.”

A single-hop query has one dominant retrieval target. Example: “What is the retention period in SOP-123?” The answer is probably in one section of one SOP. A multi-hop query has dependencies. Example: “Can this vendor process patient-level trial data for an EU study before the DPA is executed?” That question requires knowing the study geography, the data type, the vendor role, the privacy rule, the contract status, and the approval workflow. No one chunk contains the full answer.

There are several common multi-hop patterns:

1. **Entity-linking hops.** Start with one entity and retrieve documents about related entities. Example: asset → indication → trial → protocol amendment → country requirement.
2. **Policy-application hops.** Retrieve the relevant rule, then retrieve facts needed to apply the rule. Example: data classification policy → dataset metadata → vendor contract → security review status.
3. **Comparison hops.** Retrieve evidence from multiple sources and compare them. Example: US label vs EU SmPC vs approved response letter.
4. **Temporal hops.** Retrieve current and historical documents to determine what changed and when. Example: SOP version 4 vs version 5; protocol amendment 2 vs amendment 3.
5. **Exception hops.** Retrieve the general rule, then search for exceptions, local addenda, or override decisions.
6. **Conflict-resolution hops.** Retrieve conflicting sources and rank them by authority, date, region, and intended use.

The architecture must support this explicitly. If the retrieval layer only accepts one query string and returns top-k chunks, the model will be forced to improvise a reasoning process inside the prompt. That may work in demos, but it is brittle in production. A better design gives the agent a retrieval plan.

A retrieval plan usually has four stages.

First, **question decomposition**. The system rewrites the user question into sub-questions and identifies required entities, filters, and source types. For a question about whether a clinical study team can send a dataset to an external analytics vendor, the decomposition might identify: study ID, geography, data classification, vendor name, contract status, DPA status, security review status, SOPs governing transfer, and approval authority.

Second, **targeted retrieval**. Each sub-question retrieves from the right source. Policies may come from a controlled document system. Vendor status may come from procurement or GRC. Study metadata may come from CTMS. Security approval may come from a ticketing system. Publications may come from curated scientific repositories. Do not pretend that one vector index is the enterprise knowledge layer. Vector search is one retrieval primitive; it is not the architecture.

Third, **evidence assembly**. Retrieved items are normalized into an evidence packet: claim, source, locator, authority, date, region, confidence, and access context. The evidence packet should be structured enough that a downstream generator, critic, or auditor can inspect it. This is where citation discipline starts. If the system cannot explain which evidence supported which claim, it cannot be trusted for regulated work.

Fourth, **synthesis with conflict handling**. The model generates an answer using the assembled evidence, but it must also identify gaps and conflicts. If the global SOP says one thing and a local country addendum says another, the answer should not average them. It should state the conflict, apply authority rules, and recommend escalation if policy precedence is unclear.

The key design move is to separate retrieval reasoning from answer prose. The retrieval phase should produce a traceable evidence graph before the final response is written.

## Architecture, governance, and security pattern

Use an evidence-orchestrated RAG pattern:

```text
User question
  -> intent classifier
  -> question decomposer
  -> source router
  -> targeted retrievers
       - vector retrieval for semantic evidence
       - keyword/BM25 for exact IDs and terms
       - structured queries for systems of record
       - graph/entity lookup for relationships
       - policy registry lookup for authoritative rules
  -> evidence normalizer
  -> authority/conflict resolver
  -> synthesis model
  -> citation/grounding verifier
  -> response + trace + feedback event
```

The important part is not the tool list; it is the contract between stages. The decomposer should emit a plan that can be inspected. The source router should restrict retrieval to approved repositories based on user role, purpose, and data sensitivity. The evidence normalizer should attach source metadata. The conflict resolver should apply deterministic precedence rules where possible. The generator should be forbidden from inventing unsupported bridges between evidence items.

A practical evidence packet might look like this:

```json
{
  "claim": "EU patient-level data transfer to Vendor X requires executed DPA before production transfer.",
  "source": "Global Data Privacy SOP",
  "source_type": "controlled_policy",
  "authority_tier": "global_sop",
  "locator": "Section 6.2, Data Processor Requirements",
  "effective_date": "2026-02-01",
  "region": "EU",
  "confidence": "high",
  "retrieved_for": "policy_application_hop",
  "access_checked": true
}
```

For regulated environments, add governance controls around the retrieval plan itself:

- **Repository allowlists by use case.** A medical response assistant should retrieve approved medical information and source references, not random slide decks.
- **Purpose-bound retrieval.** The same user may have access to a document but not for every use. Promotional, medical, regulatory, and clinical operations contexts need separation.
- **Authority tiering.** Labels, SOPs, approved response documents, and signed contracts outrank draft notes, meeting minutes, and training slides.
- **Version and date filters.** Current effective documents should be preferred unless the user explicitly asks historical questions.
- **Conflict policy.** Define what happens when sources disagree: cite both, apply precedence, route to owner, or refuse to conclude.
- **Trace retention.** Store the retrieval plan, evidence packet, model answer, citations, and user feedback for audit and quality improvement.

Security is sharper in multi-hop systems because each hop can expand access. A decomposer might infer that it should search HR, legal, finance, or clinical repositories. That does not mean it should be allowed to. Tool and repository access must be constrained before retrieval, not cleaned up afterward. If an agent retrieves unauthorized context and then “does not show it,” the data exposure already happened.

## Failure mode to watch

The common failure mode is **semantic stitching**: the system retrieves several individually relevant snippets and then writes a smooth narrative that connects them in a way the evidence does not actually support.

This is especially dangerous because the answer looks better than a bad single-hop answer. It has citations. It mentions the right systems. It uses enterprise vocabulary. But the logical bridge is invented. For example, it may cite a data-transfer SOP, a vendor security approval, and a study startup checklist, then conclude that transfer is approved even though the DPA status was never retrieved. Each citation is real; the conclusion is not.

Watch for these symptoms:

- citations support nearby facts but not the actual recommendation;
- the answer collapses “not found” into “not required”;
- the system treats draft, expired, or regional documents as equivalent to current global policy;
- comparison answers ignore audience or jurisdiction;
- multi-step answers do not expose intermediate assumptions;
- retrieval expands into repositories that were not approved for the use case.

The antidote is evidence-linked claims. Every material conclusion should map to one or more evidence items, and every required sub-question should be marked answered, unanswered, or conflicting. In high-risk workflows, the system should return “insufficient evidence” rather than synthesizing past a missing hop.

## Mini-exercise

Write five multi-hop evaluation questions for one enterprise corpus you care about. Use questions that cannot be answered from one chunk.

For each question, define:

1. the required source systems or document classes;
2. the intermediate hops;
3. the expected evidence items;
4. the authority rule if sources conflict;
5. what the system should say if one required hop is missing.

Example set for a pharma knowledge corpus:

- “For Study ABC in Germany, what approvals are required before sharing patient-level data with Vendor X?”
- “Does the current EU label support the same safety statement used in the latest medical response letter?”
- “What changed between protocol amendment 2 and amendment 3 that affects site training?”
- “Can this field team use a published subgroup result in external discussion, given the approved claims library and audience?”
- “Which active CLL assets have both Phase 3 evidence and unresolved regulatory commitments relevant to launch planning?”

Do not make these easy. If the evaluation suite only tests single-hop lookup, the RAG system will look healthier than it is.

## Tomorrow preview

Tomorrow we move from retrieval behavior to measurement: how to build evaluation harnesses that test answer quality, safety, latency, cost, and workflow outcomes instead of relying on “looks good to me.”
