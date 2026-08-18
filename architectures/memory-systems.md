# Memory Systems: Short-term, Long-term, and Episodic Memory

> How agents retain, retrieve, and leverage information across interactions.

## Overview

Memory is what transforms a stateless LLM into a stateful agent. Without memory, every
conversation starts from scratch. Memory systems enable agents to learn from past interactions,
maintain context across sessions, build user profiles, and accumulate domain knowledge.

Memory in AI agents draws inspiration from cognitive science — humans have working memory
(limited, fast), long-term memory (vast, slower to access), episodic memory (specific events),
and semantic memory (general knowledge).

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Agent Memory System                       │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Working Memory (Context Window)         │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐   │   │
│  │  │ System   │  │ Recent   │  │ Retrieved Context     │   │   │
│  │  │ Prompt   │  │ Messages │  │ (from long-term mem)  │   │   │
│  │  │ (static) │  │ (sliding │  │                       │   │   │
│  │  │          │  │  window) │  │                       │   │   │
│  │  └──────────┘  └──────────┘  └──────────────────────┘   │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                             │                                    │
│              ┌──────────────┼──────────────┐                    │
│              ▼              ▼              ▼                    │
│  ┌──────────────────┐ ┌──────────────┐ ┌──────────────────┐   │
│  │  Semantic Memory  │ │  Episodic    │ │  Procedural      │   │
│  │  (Knowledge Base) │ │  Memory      │ │  Memory          │   │
│  │                   │ │              │ │                   │   │
│  │  ┌─────────────┐  │ │  ┌─────────┐ │ │  ┌─────────────┐ │   │
│  │  │ Vector DB   │  │ │  │Timeline │ │ │  │ Tool Use    │ │   │
│  │  │ (embeddings)│  │ │  │ Store   │ │ │  │ Patterns    │ │   │
│  │  └─────────────┘  │ │  └─────────┘ │ │  └─────────────┘ │   │
│  │                   │ │              │ │                   │   │
│  │  ┌─────────────┐  │ │  ┌─────────┐ │ │  ┌─────────────┐ │   │
│  │  │ Knowledge   │  │ │  │Summary  │ │ │  │ Learned     │ │   │
│  │  │ Graph       │  │ │  │ Index   │ │ │  │ Workflows   │ │   │
│  │  └─────────────┘  │ │  └─────────┘ │ │  └─────────────┘ │   │
│  └──────────────────┘ └──────────────┘ └──────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Memory Lifecycle Manager                      │   │
│  │                                                           │   │
│  │  Write ──▶ Encode ──▶ Store ──▶ Index ──▶ Retrieve ──▶   │   │
│  │                                      ◄── Decay/Evict ◄── │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘

  ┌───────────────────────────────────────────────┐
  │          Memory Access Patterns                 │
  │                                                │
  │  Recency  ████████░░  (recent items weighted)  │
  │  Relevance █████████░  (semantic similarity)   │
  │  Frequency ██████░░░░  (common items cached)   │
  │  Importance █████████░  (explicit importance)   │
  │                                                │
  │  Score = α·recency + β·relevance + γ·frequency │
  └───────────────────────────────────────────────┘
```

## Memory Types

### 1. Working Memory (Context Window)
The current conversation context. Limited by the model's context window (8K-200K tokens).
Managed via sliding window, summarization, or smart pruning.

### 2. Semantic Memory (Facts & Knowledge)
General knowledge stored as embeddings in a vector database. Retrieved via similarity search.
Includes user preferences, domain facts, and documentation.

### 3. Episodic Memory (Experiences)
Specific past interactions stored as episodes. Includes the full context, actions taken,
outcomes, and lessons learned. Useful for few-shot learning from past successes.

### 4. Procedural Memory (How-to)
Learned patterns and workflows. Can be extracted from successful interaction sequences
and reused as templates for similar future tasks.

## Implementation

```python
"""
Agent Memory System — Multi-layer memory with consolidation.
Supports short-term, semantic, and episodic memory.
"""

from __future__ import annotations

import hashlib
import json
import time
from collections import deque
from dataclasses import dataclass, field
from typing import Any


# ---------------------------------------------------------------------------
# Memory entry types
# ---------------------------------------------------------------------------

@dataclass
class MemoryEntry:
    """A single memory entry with metadata for retrieval."""
    content: str
    memory_type: str          # "semantic", "episodic", "procedural"
    timestamp: float
    importance: float = 0.5   # 0.0 (trivial) to 1.0 (critical)
    access_count: int = 0
    embedding: list[float] | None = None
    metadata: dict[str, Any] = field(default_factory=dict)

    @property
    def id(self) -> str:
        return hashlib.md5(
            f"{self.content}:{self.timestamp}".encode()
        ).hexdigest()[:12]

    def decay_score(self, current_time: float, half_life: float = 3600.0) -> float:
        """Compute decayed importance score."""
        import math
        age = current_time - self.timestamp
        recency = math.exp(-age / half_life)
        frequency = min(self.access_count / 10.0, 1.0)
        return 0.4 * self.importance + 0.3 * recency + 0.3 * frequency


# ---------------------------------------------------------------------------
# Vector store (simple in-memory implementation)
# ---------------------------------------------------------------------------

class SimpleVectorStore:
    """
    Minimal vector store using cosine similarity.
    Replace with FAISS, Chroma, Pinecone, etc. in production.
    """

    def __init__(self) -> None:
        self.entries: dict[str, tuple[MemoryEntry, list[float]]] = {}

    def _cosine_similarity(self, a: list[float], b: list[float]) -> float:
        """Compute cosine similarity between two vectors."""
        dot = sum(x * y for x, y in zip(a, b))
        norm_a = sum(x * x for x in a) ** 0.5
        norm_b = sum(x * x for x in b) ** 0.5
        if norm_a == 0 or norm_b == 0:
            return 0.0
        return dot / (norm_a * norm_b)

    def add(self, entry: MemoryEntry, embedding: list[float]) -> None:
        self.entries[entry.id] = (entry, embedding)

    def search(
        self, query_embedding: list[float], top_k: int = 5
    ) -> list[tuple[MemoryEntry, float]]:
        """Find most similar entries."""
        results = []
        for entry, emb in self.entries.values():
            score = self._cosine_similarity(query_embedding, emb)
            results.append((entry, score))
        results.sort(key=lambda x: x[1], reverse=True)
        return results[:top_k]

    def remove(self, entry_id: str) -> None:
        self.entries.pop(entry_id, None)

    def __len__(self) -> int:
        return len(self.entries)


# ---------------------------------------------------------------------------
# Embedding service (mock for demonstration)
# ---------------------------------------------------------------------------

class EmbeddingService:
    """Embedding service — replace with real model in production."""

    def __init__(self, dimension: int = 128) -> None:
        self.dimension = dimension

    def embed(self, text: str) -> list[float]:
        """Generate a deterministic mock embedding from text."""
        import random
        random.seed(hash(text) % (2**31))
        vec = [random.gauss(0, 1) for _ in range(self.dimension)]
        norm = sum(x * x for x in vec) ** 0.5
        return [x / norm for x in vec]


# ---------------------------------------------------------------------------
# Working memory (context window manager)
# ---------------------------------------------------------------------------

class WorkingMemory:
    """
    Manages the context window — the agent's active working memory.
    Uses a sliding window with optional summarization.
    """

    def __init__(self, max_tokens: int = 8000, summary_threshold: int = 6000) -> None:
        self.messages: deque[dict[str, str]] = deque()
        self.max_tokens = max_tokens
        self.summary_threshold = summary_threshold
        self.summary: str = ""

    def add(self, role: str, content: str) -> None:
        self.messages.append({"role": role, "content": content})
        self._maybe_compact()

    def get_context(self) -> list[dict[str, str]]:
        """Get current context for the LLM."""
        context = []
        if self.summary:
            context.append({
                "role": "system",
                "content": f"Previous conversation summary: {self.summary}",
            })
        context.extend(self.messages)
        return context

    def _estimate_tokens(self, text: str) -> int:
        return len(text) // 4  # rough approximation

    def _maybe_compact(self) -> None:
        """Compact old messages when approaching the token limit."""
        total = sum(self._estimate_tokens(m["content"]) for m in self.messages)
        if total > self.summary_threshold:
            # Summarize oldest half of messages
            half = len(self.messages) // 2
            old_messages = [self.messages.popleft() for _ in range(half)]
            old_text = " ".join(m["content"] for m in old_messages)
            self.summary = f"[Summarized {half} messages] {old_text[:500]}..."


# ---------------------------------------------------------------------------
# Long-term memory (semantic + episodic)
# ---------------------------------------------------------------------------

class LongTermMemory:
    """
    Long-term memory with semantic and episodic stores.
    Supports write, search, consolidation, and eviction.
    """

    def __init__(
        self,
        embedding_service: EmbeddingService | None = None,
        max_entries: int = 10000,
    ) -> None:
        self.embedder = embedding_service or EmbeddingService()
        self.semantic_store = SimpleVectorStore()
        self.episodic_store = SimpleVectorStore()
        self.max_entries = max_entries

    def store_semantic(self, content: str, importance: float = 0.5,
                       metadata: dict[str, Any] | None = None) -> str:
        """Store a fact or piece of knowledge."""
        entry = MemoryEntry(
            content=content,
            memory_type="semantic",
            timestamp=time.time(),
            importance=importance,
            metadata=metadata or {},
        )
        embedding = self.embedder.embed(content)
        entry.embedding = embedding
        self.semantic_store.add(entry, embedding)
        return entry.id

    def store_episodic(self, content: str, importance: float = 0.7,
                       metadata: dict[str, Any] | None = None) -> str:
        """Store an interaction episode."""
        entry = MemoryEntry(
            content=content,
            memory_type="episodic",
            timestamp=time.time(),
            importance=importance,
            metadata=metadata or {},
        )
        embedding = self.embedder.embed(content)
        entry.embedding = embedding
        self.episodic_store.add(entry, embedding)
        return entry.id

    def search(self, query: str, memory_type: str = "all",
               top_k: int = 5) -> list[tuple[MemoryEntry, float]]:
        """Search across memory stores."""
        query_emb = self.embedder.embed(query)
        results = []

        if memory_type in ("all", "semantic"):
            results.extend(self.semantic_store.search(query_emb, top_k))
        if memory_type in ("all", "episodic"):
            results.extend(self.episodic_store.search(query_emb, top_k))

        results.sort(key=lambda x: x[1], reverse=True)

        # Update access counts
        for entry, _ in results:
            entry.access_count += 1

        return results[:top_k]

    def consolidate(self) -> int:
        """
        Consolidate memories: evict low-score entries when over capacity.
        Returns number of entries removed.
        """
        total = len(self.semantic_store) + len(self.episodic_store)
        if total <= self.max_entries:
            return 0

        now = time.time()
        all_entries = []
        for entry, _ in self.semantic_store.entries.values():
            all_entries.append(("semantic", entry.id, entry.decay_score(now)))
        for entry, _ in self.episodic_store.entries.values():
            all_entries.append(("episodic", entry.id, entry.decay_score(now)))

        # Sort by score ascending (remove lowest scores first)
        all_entries.sort(key=lambda x: x[2])
        to_remove = total - self.max_entries

        for store_type, entry_id, _ in all_entries[:to_remove]:
            if store_type == "semantic":
                self.semantic_store.remove(entry_id)
            else:
                self.episodic_store.remove(entry_id)

        return to_remove

    def stats(self) -> dict[str, int]:
        return {
            "semantic_count": len(self.semantic_store),
            "episodic_count": len(self.episodic_store),
            "total": len(self.semantic_store) + len(self.episodic_store),
        }


# ---------------------------------------------------------------------------
# Full memory system
# ---------------------------------------------------------------------------

class AgentMemorySystem:
    """
    Unified memory system combining working memory and long-term memory.
    """

    def __init__(self) -> None:
        self.working = WorkingMemory(max_tokens=8000)
        self.long_term = LongTermMemory()
        self._interaction_count = 0

    def on_user_message(self, content: str) -> None:
        """Record a user message."""
        self.working.add("user", content)
        self._interaction_count += 1

    def on_agent_response(self, content: str) -> None:
        """Record an agent response."""
        self.working.add("assistant", content)

    def on_important_event(self, content: str, importance: float = 0.8) -> str:
        """Store an important event in long-term memory."""
        return self.long_term.store_episodic(content, importance=importance)

    def recall(self, query: str, top_k: int = 3) -> list[str]:
        """Recall relevant memories for a query."""
        results = self.long_term.search(query, top_k=top_k)
        return [entry.content for entry, score in results if score > 0.3]

    def get_context(self) -> list[dict[str, str]]:
        """Get the full context for LLM, enriched with recalled memories."""
        context = self.working.get_context()

        # Inject recalled memories if available
        if self.working.messages:
            last_msg = self.working.messages[-1]["content"]
            memories = self.recall(last_msg, top_k=3)
            if memories:
                memory_block = "\n".join(f"- {m}" for m in memories)
                context.insert(1, {
                    "role": "system",
                    "content": f"Relevant memories:\n{memory_block}",
                })

        return context

    def periodic_maintenance(self) -> dict[str, Any]:
        """Run periodic maintenance tasks."""
        evicted = self.long_term.consolidate()
        return {
            "evicted_count": evicted,
            "memory_stats": self.long_term.stats(),
            "working_memory_size": len(self.working.messages),
        }


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

def main() -> None:
    memory = AgentMemorySystem()

    # Simulate interactions
    memory.on_user_message("I prefer Python over JavaScript for backend work.")
    memory.on_important_event(
        "User prefers Python for backend development.",
        importance=0.9,
    )

    memory.on_user_message("What's the best framework for REST APIs in Python?")
    memory.on_agent_response("FastAPI is the most popular choice in 2026.")

    memory.on_important_event(
        "Discussed FastAPI as recommended Python REST framework.",
        importance=0.7,
    )

    # Recall relevant memories
    results = memory.recall("What language does the user prefer?")
    print("=== Recalled Memories ===")
    for r in results:
        print(f"  - {r}")

    # Check memory stats
    stats = memory.periodic_maintenance()
    print(f"\n=== Memory Stats ===")
    print(f"  Semantic entries: {stats['memory_stats']['semantic_count']}")
    print(f"  Episodic entries: {stats['memory_stats']['episodic_count']}")
    print(f"  Working memory: {stats['working_memory_size']} messages")

    # Show enriched context
    context = memory.get_context()
    print(f"\n=== Context ({len(context)} messages) ===")
    for msg in context:
        preview = msg["content"][:60].replace("\n", " ")
        print(f"  [{msg['role']}] {preview}...")


if __name__ == "__main__":
    main()
```

## Trade-off Analysis

| Dimension | Advantage | Challenge |
|-----------|-----------|-----------|
| **Context Quality** | Richer context improves responses | Too much retrieved context adds noise |
| **Latency** | — | Vector search adds 10-100ms per query |
| **Storage** | Enables multi-session learning | Unbounded growth requires eviction |
| **Privacy** | — | Memory may retain sensitive information |
| **Consistency** | — | Conflicting memories can confuse the agent |
| **Cost** | — | Embedding generation and storage costs |
| **Freshness** | — | Stale memories may be outdated or wrong |

## Retrieval Strategies

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| **Recency** | Weight recent items higher | Conversational agents |
| **Relevance** | Semantic similarity search | Knowledge-heavy tasks |
| **Frequency** | Cache commonly accessed items | High-traffic systems |
| **Hybrid** | Weighted combination of all | Production systems |

## Real-World Examples

1. **MemGPT (now Letta)**: Virtual context management inspired by OS memory hierarchy
2. **ChatGPT Memory**: OpenAI's persistent memory across conversations
3. **Zep**: Open-source long-term memory layer for AI agents
4. **Mem0**: Memory-as-a-service platform for personalized AI
5. **LangChain Memory**: Multiple memory types (buffer, summary, entity, vector)

## References

- Packer, C. et al. (2023). "MemGPT: Towards LLMs as Operating Systems." arXiv:2310.08560.
- Zhong, W. et al. (2024). "MemoryBank: Enhancing Large Language Models with Long-Term Memory." AAAI 2024.

---

## 中文摘要

**记忆系统**是将无状态的 LLM 转变为有状态智能体的关键。类比人类认知，智能体记忆分为四层：

1. **工作记忆（Working Memory）**：即上下文窗口，容量有限（8K-200K tokens），通过滑动窗口和摘要压缩管理。
2. **语义记忆（Semantic Memory）**：存储事实和知识，以向量嵌入形式存入向量数据库，通过相似度搜索检索。
3. **情景记忆（Episodic Memory）**：记录具体交互事件，包含完整上下文和结果，支持从过去经验中学习。
4. **程序记忆（Procedural Memory）**：存储学到的工作流模式，可作为未来类似任务的模板。

关键设计决策包括：**检索策略**（最近性、相关性、频率的加权混合）、**记忆生命周期管理**（写入→编码→存储→索引→检索→衰减/淘汰）、以及**隐私保护**（记忆可能保留敏感信息需要清理机制）。

生产系统推荐使用 MemGPT/Letta 的分层管理思想，或 Zep、Mem0 等专门的记忆服务。
