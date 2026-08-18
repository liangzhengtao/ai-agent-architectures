# Case Study: AI Research Agent

> How automated research agents discover, read, synthesize, and report on scientific literature.

## Overview

AI research agents automate the traditionally manual process of literature review: searching
for relevant papers, reading abstracts and full texts, extracting key findings, identifying
trends, and synthesizing a coherent report. This is one of the most intellectually demanding
agent tasks because it requires multi-hop reasoning, domain expertise, critical evaluation,
and long-form generation.

Systems like Elicit, Consensus, Semantic Scholar's TLDR, and SciSpace have pioneered this
space, while general-purpose agents (ChatGPT with browsing, Perplexity) increasingly handle
research queries.

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                    AI Research Agent Architecture                     │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Input & Scoping                              │  │
│  │                                                               │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │  │
│  │  │ Research     │  │ Scope        │  │ Methodology          │ │  │
│  │  │ Question     │  │ Definition   │  │ Constraints          │ │  │
│  │  │              │  │              │  │                      │ │  │
│  │  │ "What are the│  │ Time: 2022-  │  │ Peer-reviewed only   │ │  │
│  │  │  trends in   │  │   2026       │  │ English + Chinese    │ │  │
│  │  │  AI agents?" │  │ Field: CS/ML │  │ Min citations: 5     │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘ │  │
│  └──────────────────────────┬─────────────────────────────────────┘  │
│                             │                                        │
│                             ▼                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Multi-Source Search                          │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │Semantic  │  │ arXiv    │  │ Google   │  │ PubMed /     │  │  │
│  │  │Scholar   │  │ API      │  │ Scholar  │  │ IEEE / ACM   │  │  │
│  │  │API       │  │          │  │          │  │              │  │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │  │
│  │       └──────────────┼──────────────┘               │          │  │
│  │                      ▼                              │          │  │
│  │              ┌──────────────┐                        │          │  │
│  │              │  Result      │◄───────────────────────┘          │  │
│  │              │  Dedup &     │                                   │  │
│  │              │  Merge       │                                   │  │
│  │              └──────┬───────┘                                   │  │
│  └─────────────────────┼───────────────────────────────────────────┘  │
│                        │                                              │
│                        ▼                                              │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Paper Evaluation Pipeline                    │  │
│  │                                                               │  │
│  │  ┌─────────────────┐  ┌──────────────┐  ┌─────────────────┐  │  │
│  │  │ Relevance       │  │ Quality      │  │ Novelty         │  │  │
│  │  │ Scoring         │  │ Assessment   │  │ Detection       │  │  │
│  │  │                 │  │              │  │                 │  │  │
│  │  │ Semantic sim    │  │ Citation cnt │  │ Is this a new   │  │  │
│  │  │ to research Q   │  │ Venue tier   │  │ contribution or │  │  │
│  │  │                 │  │ Recency      │  │ incremental?    │  │  │
│  │  │ Filter: score   │  │              │  │                 │  │  │
│  │  │ > threshold     │  │ Rank papers  │  │ Flag key ideas  │  │  │
│  │  └────────┬────────┘  └──────┬───────┘  └────────┬────────┘  │  │
│  │           └──────────────────┼───────────────────┘            │  │
│  │                              ▼                                │  │
│  │                    ┌──────────────┐                            │  │
│  │                    │  Ranked      │                            │  │
│  │                    │  Paper List  │                            │  │
│  │                    │  (Top-N)     │                            │  │
│  │                    └──────┬───────┘                            │  │
│  └───────────────────────────┼────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Deep Reading & Extraction                    │  │
│  │                                                               │  │
│  │  For each paper:                                              │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │ 1. Read abstract + conclusion                            │ │  │
│  │  │ 2. Extract: title, authors, year, venue, key findings    │ │  │
│  │  │ 3. Identify methodology, datasets, metrics               │ │  │
│  │  │ 4. Note limitations and future work                      │ │  │
│  │  │ 5. Map relationships to other papers in the set          │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                                                               │  │
│  │  Output: Structured paper cards with extracted metadata       │  │
│  └──────────────────────────┬─────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Synthesis & Report Generation                │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ Theme    │  │ Trend    │  │ Gap      │  │ Report       │  │  │
│  │  │ Cluster  │  │ Analysis │  │ Analysis │  │ Writer       │  │  │
│  │  │          │  │          │  │          │  │              │  │  │
│  │  │ Group by │  │ How has  │  │ What's   │  │ Generate     │  │  │
│  │  │ subtopic │  │ the field│  │ missing? │  │ structured   │  │  │
│  │  │          │  │ evolved? │  │          │  │ report       │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  Output: Literature review with citations, themes, and insights      │
└──────────────────────────────────────────────────────────────────────┘
```

## Research Pipeline Stages

| Stage | Purpose | Key Challenge |
|-------|---------|--------------|
| **Scoping** | Define research question and boundaries | Vague queries yield noisy results |
| **Search** | Multi-source paper discovery | Different APIs, different schemas |
| **Filter** | Relevance and quality scoring | Balancing precision vs. recall |
| **Read** | Deep extraction from selected papers | PDF parsing, table extraction |
| **Synthesize** | Cross-paper theme and trend analysis | Maintaining coherent narrative |
| **Report** | Structured output with citations | Accurate citation attribution |

## Implementation

```python
"""
Research Agent — Automated literature review and synthesis.
Demonstrates multi-source search, paper evaluation, and report generation.
"""

from __future__ import annotations

import json
import time
from dataclasses import dataclass, field
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Paper model
# ---------------------------------------------------------------------------

@dataclass
class Paper:
    """Represents a research paper with extracted metadata."""
    paper_id: str
    title: str
    authors: list[str] = field(default_factory=list)
    year: int = 0
    venue: str = ""
    abstract: str = ""
    url: str = ""
    citation_count: int = 0
    key_findings: list[str] = field(default_factory=list)
    methodology: str = ""
    limitations: list[str] = field(default_factory=list)
    themes: list[str] = field(default_factory=list)
    relevance_score: float = 0.0
    quality_score: float = 0.0

    def to_citation(self) -> str:
        authors_str = ", ".join(self.authors[:3])
        if len(self.authors) > 3:
            authors_str += " et al."
        return f"{authors_str} ({self.year}). \"{self.title}.\" {self.venue}."


@dataclass
class ResearchReport:
    """Final research report with structured sections."""
    question: str = ""
    abstract: str = ""
    introduction: str = ""
    methodology_note: str = ""
    themes: list[dict[str, Any]] = field(default_factory=list)
    trends: list[str] = field(default_factory=list)
    gaps: list[str] = field(default_factory=list)
    conclusion: str = ""
    papers: list[Paper] = field(default_factory=list)
    bibliography: list[str] = field(default_factory=list)


# ---------------------------------------------------------------------------
# Search tools (mock implementations)
# ---------------------------------------------------------------------------

class SemanticScholarAPI:
    """Mock Semantic Scholar API."""

    MOCK_DATA = [
        Paper(
            paper_id="s2-001",
            title="ReAct: Synergizing Reasoning and Acting in Language Models",
            authors=["Shunyu Yao", "Jeffrey Zhao", "Nan Du", "Izhak Shafran"],
            year=2023,
            venue="ICLR 2023",
            abstract="We introduce ReAct, a novel prompt-based paradigm for combining reasoning and acting.",
            citation_count=850,
        ),
        Paper(
            paper_id="s2-002",
            title="AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation",
            authors=["Qingyun Wu", "Gagan Bansal", "Jieyu Zhang"],
            year=2023,
            venue="arXiv 2023",
            abstract="AutoGen is a framework for building multi-agent systems with LLMs.",
            citation_count=620,
        ),
        Paper(
            paper_id="s2-003",
            title="Reflexion: Language Agents with Verbal Reinforcement Learning",
            authors=["Noah Shinn", "Federico Cassano", "Ashwin Gopinath"],
            year=2023,
            venue="NeurIPS 2023",
            abstract="Reflexion equips agents with dynamic memory and self-reflection.",
            citation_count=410,
        ),
    ]

    def search(self, query: str, limit: int = 10,
               year_range: tuple[int, int] | None = None) -> list[Paper]:
        results = self.MOCK_DATA.copy()
        if year_range:
            results = [p for p in results if year_range[0] <= p.year <= year_range[1]]
        return results[:limit]


class ArxivAPI:
    """Mock arXiv API."""

    MOCK_DATA = [
        Paper(
            paper_id="arxiv-001",
            title="Language Agent Tree Search Unifies Reasoning, Acting, and Planning",
            authors=["Andy Zhou", "Kai Yan", "Michal Shlapentokh-Rothman"],
            year=2023,
            venue="ICML 2024",
            abstract="LATS integrates Monte Carlo tree search with language agents.",
            citation_count=280,
        ),
        Paper(
            paper_id="arxiv-002",
            title="Retrieval-Augmented Generation for Large Language Models: A Survey",
            authors=["Yunfan Gao", "Yun Xiong", "Xinyu Gao"],
            year=2023,
            venue="arXiv 2023",
            abstract="Comprehensive survey of RAG approaches for LLMs.",
            citation_count=950,
        ),
    ]

    def search(self, query: str, limit: int = 10) -> list[Paper]:
        return self.MOCK_DATA[:limit]


# ---------------------------------------------------------------------------
# Paper evaluator
# ---------------------------------------------------------------------------

class PaperEvaluator:
    """Evaluates papers for relevance, quality, and novelty."""

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: "")

    def score_relevance(self, paper: Paper, research_question: str) -> float:
        """Score how relevant a paper is to the research question (0-1)."""
        question_words = set(research_question.lower().split())
        title_words = set(paper.title.lower().split())
        abstract_words = set(paper.abstract.lower().split())

        title_overlap = len(question_words & title_words) / (len(question_words) + 1)
        abstract_overlap = len(question_words & abstract_words) / (len(question_words) + 1)

        score = 0.6 * min(title_overlap * 3, 1.0) + 0.4 * min(abstract_overlap * 2, 1.0)
        return round(min(score, 1.0), 3)

    def score_quality(self, paper: Paper) -> float:
        """Score paper quality based on available metadata (0-1)."""
        score = 0.0

        # Citation score (log scale)
        if paper.citation_count > 500:
            score += 0.4
        elif paper.citation_count > 100:
            score += 0.3
        elif paper.citation_count > 20:
            score += 0.2
        else:
            score += 0.1

        # Venue score
        top_venues = {"NeurIPS", "ICML", "ICLR", "ACL", "AAAI", "CVPR", "ICCV"}
        if any(v in paper.venue for v in top_venues):
            score += 0.3
        elif "arXiv" in paper.venue:
            score += 0.15
        else:
            score += 0.2

        # Recency bonus
        if paper.year >= 2025:
            score += 0.3
        elif paper.year >= 2023:
            score += 0.2
        else:
            score += 0.1

        return round(min(score, 1.0), 3)

    def evaluate_batch(self, papers: list[Paper],
                       research_question: str) -> list[Paper]:
        """Score and rank a batch of papers."""
        for paper in papers:
            paper.relevance_score = self.score_relevance(paper, research_question)
            paper.quality_score = self.score_quality(paper)

        # Combined score
        papers.sort(
            key=lambda p: 0.6 * p.relevance_score + 0.4 * p.quality_score,
            reverse=True,
        )
        return papers


# ---------------------------------------------------------------------------
# Paper reader (information extraction)
# ---------------------------------------------------------------------------

class PaperReader:
    """Extracts structured information from papers."""

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: "")

    def extract_findings(self, paper: Paper) -> list[str]:
        """Extract key findings from paper abstract."""
        # In production, this reads the full PDF
        # Here we simulate with abstract analysis
        if paper.abstract:
            return [
                f"Main contribution: {paper.abstract[:100]}",
                f"Published in {paper.venue} ({paper.year})",
                f"Cited {paper.citation_count} times",
            ]
        return ["No abstract available"]

    def extract_methodology(self, paper: Paper) -> str:
        """Identify the methodology used."""
        abstract_lower = paper.abstract.lower()
        methods = []
        if "prompt" in abstract_lower:
            methods.append("prompt engineering")
        if "fine-tun" in abstract_lower:
            methods.append("fine-tuning")
        if "reinforcement" in abstract_lower:
            methods.append("RL/reinforcement learning")
        if "search" in abstract_lower or "tree" in abstract_lower:
            methods.append("search/planning")
        if "agent" in abstract_lower:
            methods.append("agentic")
        if "survey" in abstract_lower:
            methods.append("survey/review")
        return ", ".join(methods) if methods else "not specified"

    def read_paper(self, paper: Paper) -> Paper:
        """Perform deep reading and extraction on a paper."""
        paper.key_findings = self.extract_findings(paper)
        paper.methodology = self.extract_methodology(paper)
        return paper


# ---------------------------------------------------------------------------
# Theme clusterer
# ---------------------------------------------------------------------------

class ThemeClusterer:
    """Groups papers into thematic clusters."""

    THEME_KEYWORDS = {
        "reasoning": ["reasoning", "chain-of-thought", "thinking", "planning"],
        "tool_use": ["tool", "function calling", "API", "action"],
        "memory": ["memory", "context", "retrieval", "RAG", "long-term"],
        "multi_agent": ["multi-agent", "collaboration", "team", "swarm"],
        "reflection": ["reflection", "self-critique", "refinement", "revision"],
        "evaluation": ["benchmark", "evaluation", "metric", "comparison"],
    }

    def cluster(self, papers: list[Paper]) -> dict[str, list[Paper]]:
        """Cluster papers by theme."""
        clusters: dict[str, list[Paper]] = {t: [] for t in self.THEME_KEYWORDS}

        for paper in papers:
            text = f"{paper.title} {paper.abstract}".lower()
            for theme, keywords in self.THEME_KEYWORDS.items():
                if any(kw in text for kw in keywords):
                    clusters[theme].append(paper)
                    paper.themes.append(theme)

        # Remove empty clusters
        return {k: v for k, v in clusters.items() if v}


# ---------------------------------------------------------------------------
# Report generator
# ---------------------------------------------------------------------------

class ReportGenerator:
    """Generates the final research report."""

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: "")

    def generate(self, research_question: str, papers: list[Paper],
                 themes: dict[str, list[Paper]]) -> ResearchReport:
        """Generate a structured research report."""
        report = ResearchReport(question=research_question)
        report.papers = papers

        # Bibliography
        report.bibliography = [p.to_citation() for p in papers]

        # Abstract
        report.abstract = (
            f"This literature review examines {len(papers)} papers related to "
            f"'{research_question}'. Key themes include: "
            + ", ".join(themes.keys()) + "."
        )

        # Introduction
        report.introduction = (
            f"The field of AI agents has seen rapid advancement in recent years. "
            f"This review synthesizes findings from {len(papers)} papers published "
            f"between {min(p.year for p in papers)} and {max(p.year for p in papers)}."
        )

        # Themes
        for theme_name, theme_papers in themes.items():
            report.themes.append({
                "name": theme_name.replace("_", " ").title(),
                "paper_count": len(theme_papers),
                "papers": [p.paper_id for p in theme_papers],
                "summary": f"Theme '{theme_name}' is covered by {len(theme_papers)} papers.",
            })

        # Trends
        year_dist = {}
        for p in papers:
            year_dist[p.year] = year_dist.get(p.year, 0) + 1
        report.trends = [
            f"Publication activity: {year_dist}",
            "Increasing focus on multi-agent systems and tool use",
            "Reflection and self-correction emerging as key patterns",
        ]

        # Gaps
        report.gaps = [
            "Limited work on long-term agent memory systems",
            "Few standardized benchmarks for agent evaluation",
            "Safety and alignment of autonomous agents underexplored",
        ]

        # Conclusion
        report.conclusion = (
            f"AI agent architectures are rapidly evolving from simple prompt-based systems "
            f"to sophisticated multi-pattern architectures. The most promising directions "
            f"include agentic RAG, multi-agent collaboration, and reflection-based self-improvement."
        )

        return report


# ---------------------------------------------------------------------------
# Main research agent
# ---------------------------------------------------------------------------

class ResearchAgent:
    """
    Automated research agent that performs end-to-end literature review.
    """

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or (lambda x: "")
        self.searchers = {
            "semantic_scholar": SemanticScholarAPI(),
            "arxiv": ArxivAPI(),
        }
        self.evaluator = PaperEvaluator(llm)
        self.reader = PaperReader(llm)
        self.clusterer = ThemeClusterer()
        self.reporter = ReportGenerator(llm)

    def research(self, question: str, year_range: tuple[int, int] = (2022, 2026),
                 max_papers: int = 20) -> ResearchReport:
        """Run the full research pipeline."""

        # Stage 1: Multi-source search
        print(f"[1/5] Searching for: '{question}'")
        all_papers: dict[str, Paper] = {}
        for name, searcher in self.searchers.items():
            if hasattr(searcher, 'search'):
                kwargs = {"query": question, "limit": 10}
                if hasattr(searcher, 'year_range'):
                    kwargs["year_range"] = year_range
                results = searcher.search(**kwargs)
                for p in results:
                    if p.paper_id not in all_papers:
                        all_papers[p.paper_id] = p
                print(f"  {name}: found {len(results)} papers")

        papers = list(all_papers.values())
        print(f"  Total unique papers: {len(papers)}")

        # Stage 2: Evaluate and rank
        print("[2/5] Evaluating relevance and quality...")
        papers = self.evaluator.evaluate_batch(papers, question)
        papers = papers[:max_papers]
        print(f"  Top {len(papers)} papers selected")

        # Stage 3: Deep reading
        print("[3/5] Deep reading and extracting...")
        for paper in papers:
            self.reader.read_paper(paper)
        print(f"  Extracted findings from {len(papers)} papers")

        # Stage 4: Theme clustering
        print("[4/5] Clustering themes...")
        themes = self.clusterer.cluster(papers)
        print(f"  Found {len(themes)} themes: {', '.join(themes.keys())}")

        # Stage 5: Generate report
        print("[5/5] Generating report...")
        report = self.reporter.generate(question, papers, themes)
        print("  Done!")

        return report


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

def main() -> None:
    agent = ResearchAgent()
    report = agent.research("What are the key architecture patterns for AI agents?")

    print("\n" + "=" * 70)
    print("RESEARCH REPORT")
    print("=" * 70)
    print(f"\nQuestion: {report.question}")
    print(f"\nAbstract: {report.abstract}")
    print(f"\nIntroduction: {report.introduction}")

    print(f"\nThemes ({len(report.themes)}):")
    for theme in report.themes:
        print(f"  - {theme['name']}: {theme['paper_count']} papers")

    print(f"\nTrends:")
    for trend in report.trends:
        print(f"  - {trend}")

    print(f"\nResearch Gaps:")
    for gap in report.gaps:
        print(f"  - {gap}")

    print(f"\nConclusion: {report.conclusion}")

    print(f"\nBibliography ({len(report.bibliography)}):")
    for i, cite in enumerate(report.bibliography, 1):
        print(f"  [{i}] {cite}")

    print(f"\nPapers scored:")
    for p in report.papers:
        print(f"  {p.title[:50]:50s} | Rel:{p.relevance_score:.2f} "
              f"Qual:{p.quality_score:.2f} | {p.methodology}")


if __name__ == "__main__":
    main()
```

## Key Insights

### What Makes Research Agents Hard

1. **PDF parsing is brutal**: Academic papers have complex layouts (two-column, figures, tables, equations)
2. **Citation accuracy is critical**: A single wrong citation undermines the entire report
3. **Evaluating quality requires domain expertise**: A paper's venue, citation count, and methodology all matter
4. **Synthesis is the hardest part**: Simply summarizing N papers is not a literature review — you need to identify patterns, contradictions, and gaps
5. **Keeping up with the pace**: In ML/AI, 100+ new papers appear daily on arXiv alone

### Agent Architecture Lessons

| Pattern | How It's Used in Research Agents |
|---------|--------------------------------|
| **RAG** | Semantic search over paper corpus |
| **Planning** | Multi-stage pipeline with clear phases |
| **Tool Use** | Multiple search APIs, PDF parsers, databases |
| **Reflection** | Quality scoring, relevance filtering |
| **Memory** | Track which papers have been read, cross-reference |
| **Multi-Agent** | Separate agents for search, read, synthesize |

## Real-World Products

1. **Elicit**: AI research assistant with structured literature review
2. **Consensus**: Evidence-based answers from scientific literature
3. **Semantic Scholar + TLDR**: AI-powered paper summaries
4. **SciSpace (Typeset)**: AI research paper reader and explainer
5. **Perplexity AI**: Research-mode with academic source focus
6. **Google Scholar + NotebookLM**: AI-powered research synthesis

---

## 中文摘要

**AI 研究智能体**自动化文献综述的全流程：搜索→筛选→阅读→提取→聚类→综合报告。这是最具智力挑战的智能体任务之一。

五阶段流水线：
1. **多源搜索**：Semantic Scholar、arXiv、Google Scholar、PubMed 等 API 并行检索，结果去重合并
2. **评估排序**：相关性评分（语义相似度）+ 质量评分（引用数、期刊级别、时效性）的加权排序
3. **深度阅读**：提取关键发现、方法论、数据集、指标、局限性等结构化信息
4. **主题聚类**：自动将论文按子主题分组（推理、工具使用、记忆、多智能体、反思等）
5. **报告生成**：含摘要、引言、主题分析、趋势、研究空白和结论的结构化综述

最大的技术难点：PDF 解析（双栏、图表、公式）、引用准确性（一个错误引用毁掉整篇综述）、质量评估需要领域专业知识、综合（不是简单总结 N 篇论文，而是发现模式、矛盾和空白）。
