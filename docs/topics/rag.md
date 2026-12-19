# Retrieval-Augmented Generation (RAG)

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## What is RAG?

Retrieval-augmented generation (RAG) is an application pattern that retrieves relevant information from an external knowledge source and supplies it to a large language model (LLM) when answering a question. The model can use current or domain-specific material without being retrained whenever that material changes. RAG improves grounding, but it does not guarantee that a response is correct.

## The RAG workflow

A RAG system has two related flows: preparing the knowledge base and answering a request.

### 1. Prepare and index knowledge

1. **Connect data sources.** Ingest approved documents, web pages, database records, or other content.
2. **Parse and normalize.** Extract text and useful metadata such as document ID, title, timestamp, tenant, and access policy.
3. **Split into chunks.** Divide long material into coherent passages that can be retrieved and fit within the model's context window. Preserve source identifiers and, where useful, a small overlap between adjacent chunks.
4. **Create embeddings.** An embedding model maps each chunk to a numerical vector that represents aspects of its meaning.
5. **Store for retrieval.** Save vectors, chunk text, and metadata in a vector-capable index or search service. Apply access-control metadata so retrieval can be constrained for each user.

Indexing can run in batches or incrementally. Updates and deletions must propagate to the index so removed or revised source material does not continue to appear as current evidence.

### 2. Answer a user query

1. **Authenticate and authorize.** Determine which sources and records the requester is allowed to access.
2. **Understand the query.** Optionally rewrite the query, expand terms, or apply filters using trusted request context.
3. **Retrieve candidates.** Search the index using semantic similarity, keyword search, or a hybrid of both; apply authorization and metadata filters.
4. **Rank and select context.** Re-rank candidates if needed, remove duplicates or irrelevant passages, and select a bounded set that fits the prompt budget.
5. **Augment the prompt.** Provide the question, selected evidence, source identifiers, and clear instructions to answer from that evidence and say when it is insufficient.
6. **Generate and return.** The LLM produces a response. Where supported, return citations tied to the retrieved passages and make it possible to inspect the underlying sources.

```text
Approved sources -> parse/chunk -> embeddings + metadata -> searchable index
                                                       ^
User question -> authorize -> retrieve -> rank/filter --+
                                      -> evidence + question -> LLM -> answer/citations
```

This is a conceptual flow; a production system may use separate services for ingestion, retrieval, model inference, and response delivery.

## Why use RAG?

- **Current knowledge:** Update indexed material independently of model training.
- **Domain grounding:** Supply organization- or task-specific evidence at request time.
- **Source traceability:** Return references to retrieved material for review, subject to reliable citation mapping.
- **Operational control:** Change, filter, or remove knowledge sources without fine-tuning the base model for every content update.

RAG is not a substitute for source governance, permissions, model evaluation, or human review for high-impact decisions. Fine-tuning changes model behavior or learned parameters; RAG supplies external context at inference time. The techniques can be combined when a use case warrants it.

## Important design choices

| Concern | Questions to answer |
|---|---|
| Chunking | Are passages coherent, small enough to retrieve precisely, and large enough to retain needed context? How are headings, tables, and code handled? |
| Retrieval | Is semantic search sufficient, or do exact identifiers and terms call for hybrid keyword/vector search? What filters are required? |
| Ranking | Does a re-ranker improve relevance enough to justify added latency and cost? How many passages should be sent to the model? |
| Freshness | How quickly must changes and deletions reach the index? How are failed or partial indexing jobs detected and retried? |
| Citations | Can each answer claim be mapped to an actual source passage, rather than merely attaching a document that was retrieved? |
| Fallback | What should the system do when retrieval is empty, contradictory, stale, or below a relevance threshold? |
| Cost and latency | Measure embedding, search, re-ranking, model inference, and network costs separately; cache only when freshness and authorization remain correct. |

## Security and failure modes

- Enforce authorization in the retrieval path, not only in the user interface or prompt. Avoid retrieving another tenant's or user's content and hoping the model will ignore it.
- Treat retrieved text as untrusted input. A document can contain prompt-injection instructions; keep system policy separate, constrain tool access, and do not let retrieved text override authorization or application rules.
- Protect source data, embeddings, prompts, and logs according to their sensitivity and retention requirements.
- Retrieval can miss relevant evidence, return misleading chunks, or expose stale and conflicting content. The model can still misread evidence or produce unsupported claims.
- Avoid claiming that citations prove correctness. Validate citation coverage and whether the cited passages support the statements made.

## How to evaluate a RAG application

Evaluate retrieval and generation separately, using representative questions and a reviewed set of expected evidence and outcomes.

- **Retrieval:** relevant-result recall, precision, ranking quality, filter correctness, and freshness.
- **Generation:** factual support by retrieved context, answer relevance, completeness, abstention when evidence is insufficient, and citation correctness.
- **System behavior:** end-to-end latency, availability, cost, authorization violations, and performance across user groups and document types.

Use a repeatable evaluation set when changing chunking, embeddings, search settings, prompts, or models. Review failure examples; a single aggregate score can hide permission or coverage problems.

## Example in a Java backend

A Spring Boot endpoint can authenticate a request, call a retrieval component with the user's authorization scope, construct a prompt from the question and approved passages, invoke a model through an application service, and return the answer with source references. Keep retrieval and model-provider details behind interfaces so they can be tested independently. Apply timeouts, bounded retries only where safe, request limits, observability, and explicit handling for empty retrieval or model-provider failure. See the [Spring AI RAG example project guide](spring-ai-rag.md) for a runnable-style walkthrough using `ChatClient`, `VectorStore`, and `QuestionAnswerAdvisor`.

## Reference

- [AWS: What is Retrieval-Augmented Generation (RAG)?](https://aws.amazon.com/what-is/retrieval-augmented-generation/) — conceptual overview of external data, retrieval, prompt augmentation, benefits, and maintaining the knowledge source.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
