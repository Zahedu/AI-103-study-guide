# Retrieval and indexing: quick reference

Use this guide to prepare content for search, select a query method, and check whether retrieval returns useful evidence.

## The content pipeline

| Concept | Meaning | Practical note |
| --- | --- | --- |
| **Source document** | The original PDF, web page, manual, or data record. | Extract usable text and retain source metadata such as title, page, or access scope. |
| **Chunk** | A smaller passage derived from a document. | Chunk long or multi-topic documents so search can return a focused passage; preserve enough context for the passage to make sense. |
| **Embedding** | A numeric vector representation of content. | An embedding model creates vectors for content and queries; use a compatible embedding model for both sides of vector retrieval. |
| **Index** | A structured store of searchable fields, vectors, and metadata. | Keep human-readable text retrievable for grounding, and retain identifiers that point back to the source. |

Typical flow: **source → extract and clean → chunk when useful → create embeddings if using vector search → index → retrieve relevant passages**.

## Search and ranking methods

| Method | What it does | Good fit |
| --- | --- | --- |
| **Keyword / full-text search** | Matches query words against analyzed text, commonly ranked with BM25. | Exact names, product codes, phrases, or terminology. |
| **Vector search** | Finds nearby vectors that represent semantically similar content. | Paraphrases, synonyms, or queries whose wording differs from the source. |
| **Hybrid search** | Runs keyword and vector searches together and combines their results. | General-purpose retrieval when exact terms and semantic similarity both matter. |
| **Semantic ranking** | Reranks an initial result set based on semantic relevance. | Improving the ordering of candidates already returned by keyword, vector, or hybrid search. |

In Azure AI Search, semantic ranking operates over an initial BM25- or RRF-ranked candidate set; it is not a standalone retrieval method and does not search the whole corpus for missed results. [Microsoft Learn: semantic ranking](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)

## Evaluate retrieval relevance

Create a set of realistic user queries and identify the passages that should answer each one. Run the same queries against candidate configurations, then inspect whether relevant passages appear and where they rank.

- **Precision@k:** Of the top *k* results, what fraction is relevant?
- **Recall@k:** Of the known relevant passages, what fraction appears in the top *k*?
- Prefer **recall** when missing relevant evidence could make an answer incomplete; prefer **precision** when irrelevant results would reduce trust or clutter the user experience.
- Use human-checked relevance judgments for representative queries; aggregate scores can hide failures on particular query types.

## Example

The source handbook has a passage titled “Bereavement Leave.” A user asks, “How much time can I take off when a parent dies?” Keyword search may match “leave,” vector search may match the related meaning, and hybrid search can use both signals. Semantic ranking can then move the best passage higher among the retrieved candidates.

## Microsoft Learn

- [Azure AI Search query types](https://learn.microsoft.com/en-us/azure/search/search-query-overview)
- [Chunk large documents for vector search](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)
- [Azure AI Search semantic ranking](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)
- [Azure AI Search relevance overview](https://learn.microsoft.com/en-us/azure/search/search-relevance-overview)
