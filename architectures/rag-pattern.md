# RAG Pattern: Retrieval Augmented Generation

> How agents ground their responses in external knowledge through retrieval.

## Overview

RAG (Retrieval Augmented Generation) is the pattern of augmenting an LLM's generated output
with relevant information retrieved from external sources. Instead of relying solely on the
model's parametric memory (which can hallucinate or be outdated), RAG fetches actual documents,
passes them as context, and instructs the model to ground its answer in the retrieved evidence.

First proposed by Lewis et al. (2020), RAG has evolved from simple "retrieve-then-generate"
into sophisticated multi-stage pipelines with query transformation, re-ranking, and
adaptive retrieval.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    RAG Architecture Spectrum                         │
│                                                                      │
│  Naive RAG          Advanced RAG           Modular RAG               │
│  ┌──────┐           ┌──────────────┐       ┌───────────────────┐    │
│  │Query │           │Query Transform│       │  Router           │    │
│  └──┬───┘           │  - HyDE       │       │  - Route by query │    │
│     │               │  - Multi-Query│       │  - Select module  │    │
│     ▼               │  - Step-Back  │       └────────┬──────────┘    │
│ ┌────────┐          └──────┬───────┘                │               │
│ │Retrieve│                 ▼                         ▼               │
│ └──┬─────┘          ┌──────────────┐       ┌───────────────────┐    │
│    │                │  Retrieve     │       │  ┌─────────────┐  │    │
│    ▼                │  + Re-Rank    │       │  │ Naive RAG   │  │    │
│ ┌────────┐          └──────┬───────┘       │  ├─────────────┤  │    │
│ │Generate│                 ▼                │  │ Graph RAG   │  │    │
│ └──┬─────┘          ┌──────────────┐       │  ├─────────────┤  │    │
│    │                │  Generate     │       │  │ Self-RAG    │  │    │
│    ▼                │  + Citations  │       │  ├─────────────┤  │    │
│  Answer             └──────┬───────┘       │  │ Corrective  │  │    │
│                            ▼               │  └─────────────┘  │    │
│                          Answer            └────────┬──────────┘    │
│                                                     ▼               │
│                                                  Answer             │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   Detailed RAG Pipeline                           │
│                                                                  │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌────────────┐ │
│  │  User    │───▶│  Query   │───▶│ Retriever│───▶│  Re-Ranker │ │
│  │  Query   │    │ Transform│    │ (Vector  │    │ (Cross-Enc)│ │
│  └─────────┘    │          │    │  Search) │    │            │ │
│                  │ HyDE     │    │          │    │ Top-K      │ │
│                  │ Multi-Q  │    │ Top-N    │    │ Selection  │ │
│                  └──────────┘    └──────────┘    └─────┬──────┘ │
│                                                       │         │
│                  ┌─────────────────────────────────────┘         │
│                  ▼                                                │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────────┐ │
│  │  Source   │    │ Context  │    │  Prompt  │    │   LLM      │ │
│  │ Documents│───▶│ Assembly │───▶│ Template │───▶│ Generator   │ │
│  │          │    │ + Cite   │    │          │    │            │ │
│  │ [Chunks] │    │          │    │ "Based on│    │ Grounded   │ │
│  │          │    │ Dedup &  │    │ context, │    │ Answer +   │ │
│  │          │    │ Truncate │    │ answer.."│    │ Citations  │ │
│  └──────────┘    └──────────┘    └──────────┘    └────────────┘ │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Ingestion Pipeline (offline)                  │   │
│  │                                                          │   │
│  │  Documents ──▶ Chunk ──▶ Embed ──▶ Index ──▶ Vector DB   │   │
│  │                                                          │   │
│  │  Chunking: Fixed-size | Semantic | Recursive | Parent    │   │
│  │  Embedding: text-embedding-3-large, BGE, E5, etc.       │   │
│  │  Vector DB: FAISS, Pinecone, Weaviate, Milvus, Chroma   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## RAG Evolution

| Generation | Name | Key Innovation | Limitation |
|-----------|------|---------------|------------|
| **Gen 1** | Naive RAG | Simple retrieve + generate | No query optimization |
| **Gen 2** | Advanced RAG | Query rewriting, re-ranking, citations | Pipeline complexity |
| **Gen 3** | Modular RAG | Swappable modules, routing, self-reflection | Engineering overhead |
| **Gen 4** | Agentic RAG | Agent decides when/how to retrieve | Still emerging |

## Implementation

```python
"""
RAG Pipeline — Complete retrieval-augmented generation with advanced features.
Supports document ingestion, query transformation, retrieval, re-ranking, and generation.
"""

from __future__ import annotations

import hashlib
import json
import re
import time
from dataclasses import dataclass, field
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Document and chunk models
# ---------------------------------------------------------------------------

@dataclass
class Document:
    """A source document."""
    doc_id: str
    content: str
    metadata: dict[str, Any] = field(default_factory=dict)
    source: str = ""


@dataclass
class Chunk:
    """A chunk of a document with embedding."""
    chunk_id: str
    doc_id: str
    content: str
    embedding: list[float] = field(default_factory=list)
    metadata: dict[str, Any] = field(default_factory=dict)
    start_char: int = 0
    end_char: int = 0


@dataclass
class RetrievedChunk:
    """A chunk with its retrieval score."""
    chunk: Chunk
    score: float
    retrieval_method: str = "vector"


# ---------------------------------------------------------------------------
# Text chunking strategies
# ---------------------------------------------------------------------------

class TextChunker:
    """Splits documents into chunks for indexing."""

    def __init__(self, chunk_size: int = 512, overlap: int = 64) -> None:
        self.chunk_size = chunk_size
        self.overlap = overlap

    def chunk_document(self, doc: Document) -> list[Chunk]:
        """Split a document into overlapping chunks."""
        text = doc.content
        chunks = []

        # Try paragraph-aware chunking first
        paragraphs = text.split("\n\n")
        current_chunk = ""
        current_start = 0

        for para in paragraphs:
            if len(current_chunk) + len(para) > self.chunk_size and current_chunk:
                chunk_id = hashlib.md5(
                    f"{doc.doc_id}:{current_start}".encode()
                ).hexdigest()[:12]
                chunks.append(Chunk(
                    chunk_id=chunk_id,
                    doc_id=doc.doc_id,
                    content=current_chunk.strip(),
                    metadata=doc.metadata.copy(),
                    start_char=current_start,
                    end_char=current_start + len(current_chunk),
                ))
                # Overlap: keep last portion
                overlap_text = current_chunk[-self.overlap:] if self.overlap else ""
                current_start += len(current_chunk) - len(overlap_text)
                current_chunk = overlap_text + "\n\n" + para
            else:
                current_chunk += ("\n\n" if current_chunk else "") + para

        # Final chunk
        if current_chunk.strip():
            chunk_id = hashlib.md5(
                f"{doc.doc_id}:{current_start}".encode()
            ).hexdigest()[:12]
            chunks.append(Chunk(
                chunk_id=chunk_id,
                doc_id=doc.doc_id,
                content=current_chunk.strip(),
                metadata=doc.metadata.copy(),
                start_char=current_start,
                end_char=current_start + len(current_chunk),
            ))

        return chunks


# ---------------------------------------------------------------------------
# Embedding service (mock)
# ---------------------------------------------------------------------------

class EmbeddingService:
    """Embedding service — replace with real model in production."""

    def __init__(self, dimension: int = 384) -> None:
        self.dimension = dimension

    def embed(self, text: str) -> list[float]:
        """Generate a deterministic mock embedding."""
        import random
        random.seed(hash(text) % (2**31))
        vec = [random.gauss(0, 1) for _ in range(self.dimension)]
        norm = sum(x * x for x in vec) ** 0.5
        return [x / norm for x in vec]

    def embed_batch(self, texts: list[str]) -> list[list[float]]:
        return [self.embed(t) for t in texts]


# ---------------------------------------------------------------------------
# Vector store
# ---------------------------------------------------------------------------

class VectorStore:
    """In-memory vector store with cosine similarity search."""

    def __init__(self) -> None:
        self.chunks: dict[str, tuple[Chunk, list[float]]] = {}

    def add(self, chunk: Chunk) -> None:
        self.chunks[chunk.chunk_id] = (chunk, chunk.embedding)

    def search(self, query_embedding: list[float], top_k: int = 10) -> list[RetrievedChunk]:
        """Search for similar chunks."""
        results = []
        for chunk, emb in self.chunks.values():
            score = self._cosine_similarity(query_embedding, emb)
            results.append(RetrievedChunk(chunk=chunk, score=score))

        results.sort(key=lambda x: x.score, reverse=True)
        return results[:top_k]

    def _cosine_similarity(self, a: list[float], b: list[float]) -> float:
        dot = sum(x * y for x, y in zip(a, b))
        norm_a = sum(x * x for x in a) ** 0.5
        norm_b = sum(x * x for x in b) ** 0.5
        return dot / (norm_a * norm_b + 1e-10)

    def __len__(self) -> int:
        return len(self.chunks)


# ---------------------------------------------------------------------------
# Query transformation
# ---------------------------------------------------------------------------

class QueryTransformer:
    """Transforms queries to improve retrieval quality."""

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: x)

    def hypothetical_document_embedding(self, query: str) -> str:
        """
        HyDE: Generate a hypothetical answer, then use its embedding for retrieval.
        The hypothetical answer is closer to actual documents than the raw query.
        """
        prompt = f"""Write a short, factual paragraph that would answer this question.
Write it as if it were an excerpt from a reference document.

Question: {query}"""
        return self.llm(prompt)

    def multi_query(self, query: str, n: int = 3) -> list[str]:
        """
        Generate multiple reformulations of the query for broader retrieval.
        """
        prompt = f"""Generate {n} different versions of this search query.
Each should capture a different aspect or phrasing.

Original: {query}

Output as a JSON array of strings."""

        response = self.llm(prompt)
        try:
            queries = json.loads(response)
            return [query] + queries[:n]
        except (json.JSONDecodeError, TypeError):
            return [query]

    def step_back(self, query: str) -> str:
        """
        Generate a higher-level / more abstract version of the query.
        Useful for retrieving background context.
        """
        prompt = f"""Generate a broader, more general version of this question
that would help provide background context.

Original: {query}

Step-back question:"""
        return self.llm(prompt)


# ---------------------------------------------------------------------------
# Re-ranker
# ---------------------------------------------------------------------------

class ReRanker:
    """Re-ranks retrieved chunks for relevance."""

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: x)

    def rerank(self, query: str, chunks: list[RetrievedChunk],
               top_k: int = 5) -> list[RetrievedChunk]:
        """Re-rank chunks by relevance to query."""

        # In production, use a cross-encoder model
        # Here we simulate with a simple keyword overlap heuristic
        query_words = set(query.lower().split())

        for rc in chunks:
            chunk_words = set(rc.chunk.content.lower().split())
            overlap = len(query_words & chunk_words) / (len(query_words) + 1)
            # Combine original vector score with keyword overlap
            rc.score = 0.6 * rc.score + 0.4 * overlap

        chunks.sort(key=lambda x: x.score, reverse=True)
        return chunks[:top_k]


# ---------------------------------------------------------------------------
# RAG pipeline
# ---------------------------------------------------------------------------

@dataclass
class RAGResponse:
    """Response from the RAG pipeline."""
    answer: str
    sources: list[dict[str, Any]]
    query_transforms: list[str]
    retrieval_count: int
    latency_ms: float


class RAGPipeline:
    """
    Complete RAG pipeline with query transformation, retrieval,
    re-ranking, and grounded generation.
    """

    def __init__(
        self,
        llm: Callable[[str], str],
        embedding_service: EmbeddingService | None = None,
        vector_store: VectorStore | None = None,
        chunk_size: int = 512,
        retrieve_top_k: int = 20,
        rerank_top_k: int = 5,
    ) -> None:
        self.llm = llm
        self.embedder = embedding_service or EmbeddingService()
        self.store = vector_store or VectorStore()
        self.chunker = TextChunker(chunk_size=chunk_size)
        self.query_transformer = QueryTransformer(llm=llm)
        self.reranker = ReRanker(llm=llm)
        self.retrieve_top_k = retrieve_top_k
        self.rerank_top_k = rerank_top_k

    # -- Ingestion --

    def ingest(self, documents: list[Document]) -> int:
        """Ingest documents into the vector store."""
        total_chunks = 0
        for doc in documents:
            chunks = self.chunker.chunk_document(doc)
            embeddings = self.embedder.embed_batch(
                [c.content for c in chunks]
            )
            for chunk, emb in zip(chunks, embeddings):
                chunk.embedding = emb
                self.store.add(chunk)
            total_chunks += len(chunks)
        return total_chunks

    # -- Retrieval --

    def retrieve(self, query: str, use_hyde: bool = False,
                 use_multi_query: bool = False) -> list[RetrievedChunk]:
        """Retrieve relevant chunks with optional query transformation."""
        queries = [query]

        if use_hyde:
            hypothetical = self.query_transformer.hypothetical_document_embedding(query)
            queries = [hypothetical]

        if use_multi_query:
            queries = self.query_transformer.multi_query(query)

        # Retrieve for each query variant
        all_chunks: dict[str, RetrievedChunk] = {}
        for q in queries:
            q_emb = self.embedder.embed(q)
            results = self.store.search(q_emb, top_k=self.retrieve_top_k)
            for rc in results:
                if rc.chunk.chunk_id in all_chunks:
                    # Keep higher score
                    if rc.score > all_chunks[rc.chunk.chunk_id].score:
                        all_chunks[rc.chunk.chunk_id] = rc
                else:
                    all_chunks[rc.chunk.chunk_id] = rc

        return sorted(all_chunks.values(), key=lambda x: x.score, reverse=True)

    # -- Generation --

    def generate(self, query: str, chunks: list[RetrievedChunk]) -> str:
        """Generate a grounded answer from retrieved context."""
        # Assemble context
        context_parts = []
        for i, rc in enumerate(chunks[: self.rerank_top_k]):
            source = rc.chunk.metadata.get("source", "unknown")
            context_parts.append(
                f"[{i+1}] (Source: {source}, Score: {rc.score:.3f})\n{rc.chunk.content}"
            )
        context = "\n\n".join(context_parts)

        prompt = f"""Answer the question based ONLY on the provided context.
If the context doesn't contain enough information, say so.
Cite your sources using [number] notation.

Context:
{context}

Question: {query}

Answer:"""
        return self.llm(prompt)

    # -- Full pipeline --

    def query(
        self,
        question: str,
        use_hyde: bool = False,
        use_multi_query: bool = False,
    ) -> RAGResponse:
        """Run the complete RAG pipeline."""
        start = time.monotonic()

        # Retrieve
        chunks = self.retrieve(question, use_hyde=use_hyde,
                                use_multi_query=use_multi_query)

        # Re-rank
        chunks = self.reranker.rerank(question, chunks, top_k=self.rerank_top_k)

        # Generate
        answer = self.generate(question, chunks)

        latency = (time.monotonic() - start) * 1000

        sources = [
            {
                "content": rc.chunk.content[:200],
                "source": rc.chunk.metadata.get("source", "unknown"),
                "score": rc.score,
            }
            for rc in chunks
        ]

        return RAGResponse(
            answer=answer,
            sources=sources,
            query_transforms=[question],
            retrieval_count=len(chunks),
            latency_ms=latency,
        )


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

def mock_llm(prompt: str) -> str:
    if "hypothetical" in prompt.lower() or "factual paragraph" in prompt.lower():
        return "Python is a high-level programming language known for its readability and versatility."
    if "Answer the question" in prompt:
        return "Based on the provided context, Python is widely used for web development, data science, and AI/ML. [1][2]"
    return prompt


def main() -> None:
    # Create sample documents
    docs = [
        Document(
            doc_id="doc1",
            content="Python is a high-level, general-purpose programming language. "
                    "Its design philosophy emphasizes code readability with the use "
                    "of significant indentation. Python is dynamically typed and "
                    "garbage-collected.",
            source="wikipedia",
            metadata={"source": "Wikipedia - Python", "year": 2025},
        ),
        Document(
            doc_id="doc2",
            content="Python is widely used in machine learning, data science, "
                    "web development, and scientific computing. Major frameworks "
                    "include Django, FastAPI, PyTorch, and scikit-learn.",
            source="survey",
            metadata={"source": "Stack Overflow Survey 2025"},
        ),
    ]

    # Build RAG pipeline
    rag = RAGPipeline(llm=mock_llm, chunk_size=200, rerank_top_k=3)

    # Ingest
    n_chunks = rag.ingest(docs)
    print(f"Ingested {n_chunks} chunks from {len(docs)} documents")

    # Query
    response = rag.query("What is Python used for?")
    print(f"\nAnswer: {response.answer}")
    print(f"Sources: {len(response.sources)}")
    for src in response.sources:
        print(f"  [{src['score']:.3f}] {src['source']}: {src['content'][:60]}...")
    print(f"Latency: {response.latency_ms:.1f}ms")


if __name__ == "__main__":
    main()
```

## Trade-off Analysis

| Dimension | RAG Advantage | RAG Challenge |
|-----------|--------------|---------------|
| **Accuracy** | Grounded in real documents | Retrieval quality limits answer quality |
| **Freshness** | Easy to update knowledge base | Requires re-indexing pipeline |
| **Cost** | — | Embedding + vector search + generation |
| **Latency** | — | Retrieval adds 50-200ms per query |
| **Hallucination** | Significantly reduced | Not eliminated (model may still hallucinate) |
| **Transparency** | Citations enable verification | Chunk-level citations can be imprecise |
| **Scalability** | Vector DB scales to billions | Quality degrades with very large corpora |

## Chunking Strategy Comparison

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| **Fixed-size** | Split every N tokens with overlap | Uniform text, simple setup |
| **Semantic** | Split at semantic boundaries | Articles with clear topics |
| **Recursive** | Split by paragraphs, then sentences, then chars | Mixed-format documents |
| **Parent-child** | Small chunks for retrieval, return parent for context | High precision + full context |

## Real-World Examples

1. **Perplexity AI**: Search + RAG with inline citations
2. **Microsoft Copilot**: RAG over enterprise documents (GraphRAG)
3. **Google Vertex AI Search**: Managed RAG for enterprise
4. **LlamaIndex**: RAG framework with advanced query engines
5. **LangChain RAG**: Modular RAG with retriever/generator chains

## References

- Lewis, P. et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020.
- Gao, Y. et al. (2023). "Retrieval-Augmented Generation for Large Language Models: A Survey." arXiv:2312.10997.
- Edge, D. et al. (2024). "From Local to Global: A Graph RAG Approach to Query-Focused Summarization." arXiv:2404.16130.

---

## 中文摘要

**RAG（检索增强生成）模式**通过从外部知识库检索相关文档来增强 LLM 的生成质量，是解决幻觉和知识过时问题的核心方案。

三代演进：
1. **朴素 RAG（Naive RAG）**：查询→检索→生成，简单但缺乏查询优化。
2. **高级 RAG（Advanced RAG）**：加入查询转换（HyDE、多查询、Step-Back）、重排序（Re-Ranking）、引用标注。
3. **模块化 RAG（Modular RAG）**：可插拔模块组合，路由器按查询类型选择不同检索策略。

关键组件：
- **分块策略**：固定大小、语义分块、递归分块、父子分块（小块检索+大块返回上下文）
- **查询转换**：HyDE（生成假设文档再嵌入）、多查询（多种表述扩大召回）
- **重排序**：交叉编码器精排，向量检索粗排+重排序精排
- **向量数据库**：FAISS、Pinecone、Milvus、Chroma 等

权衡：RAG 显著减少幻觉且易于更新知识，但检索质量直接限制回答质量，增加 50-200ms 延迟。Perplexity AI、Microsoft Copilot、Google Vertex AI Search 都是 RAG 的代表性产品。
