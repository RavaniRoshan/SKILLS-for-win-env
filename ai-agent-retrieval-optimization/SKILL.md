---
name: ai-agent-retrieval-optimization
description: Optimize knowledge retrieval for RAG and context selection.
---

# AI Agent Retrieval Optimization

## Purpose
Improve the relevance, latency, and coverage of knowledge retrieval in RAG pipelines to ensure agents receive the most useful context for each query.

## When to Use
- Agent responses lack factual grounding or cite incorrect sources
- Retrieval latency is too high for user-facing applications
- Retrieved chunks are consistently irrelevant to the query
- Agent ignores or misuses provided context documents
- Need to tune chunk size, overlap, or embedding model for a domain
- Building or migrating a new retrieval pipeline

## When Not to Use
- No external knowledge is needed (agent operates on parametric knowledge only)
- The knowledge base is tiny (< 10 documents) and direct prompting suffices
- The bottleneck is model capability, not retrieval quality
- The system is already performing at ceiling on relevance metrics

## Inputs
- Corpus of documents with metadata and source provenance
- Sample queries representative of real user traffic
- Current retrieval pipeline configuration (chunk size, overlap, embedding model, top-k)
- Retrieval latency SLAs and throughput requirements
- Relevance judgments or user feedback on past retrievals

## Outputs
- Optimal chunk size, overlap, and chunking strategy for the corpus
- Recommended embedding model and reranking strategy
- Metadata filtering rules and hybrid search weights
- Evaluation results comparing before/after on relevance and latency
- Monitoring dashboard specification for retrieval quality

## Rules
- Never use test queries that overlap with training data of the embedding model
- Always measure both precision@k and recall@k simultaneously
- Chunk boundaries must respect semantic units (paragraphs, sections, not arbitrary token counts)
- Reranking must never increase latency beyond the agreed SLA
- Keep at least one A/B test running in production before full rollout

## Failure Modes
- Over-chunking: tiny chunks lose surrounding context and semantic coherence
- Overlap blindness: excessive overlap inflates retrieval metrics without real improvement
- Query-to-chunk vocabulary gap: embedding fails when query and document use different terms
- Metadata neglect: ignoring document metadata leads to irrelevant retrievals from wrong sections

## Checklist
1. Analyze corpus structure and identify natural semantic boundaries
2. Establish baseline relevance and latency metrics with current configuration
3. Test at least 3 chunk sizes and 2 overlap values on held-out queries
4. Evaluate embedding model candidates on domain-specific queries
5. Implement and benchmark at least one reranking stage
6. Tune top-k and similarity thresholds on validation queries
7. Set up continuous monitoring for retrieval relevance drift
8. Document the final configuration with rationale for each parameter
