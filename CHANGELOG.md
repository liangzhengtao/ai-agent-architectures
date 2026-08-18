# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-08-18

### Added

#### Architecture Patterns (7)
- **ReAct Pattern** — Reasoning + Acting interleaved loop with chain-of-thought trace
- **Tool Use Pattern** — Function calling, tool routing, and structured output parsing
- **Memory Systems** — Short-term (context window), long-term (vector store), episodic, semantic
- **Multi-Agent Collaboration** — Supervisor, peer-to-peer, debate, and swarm topologies
- **Planning Pattern** — Hierarchical task decomposition, ReWOO, and plan-and-execute
- **Reflection Pattern** — Self-critique, iterative refinement, and Constitutional AI alignment
- **RAG Pattern** — Naive RAG, advanced RAG, and modular RAG pipelines

#### Case Studies (3)
- **Coding Agent** — Deep dive into Cursor / Claude Code style architectures
- **Customer Support Agent** — Production multi-turn support agent with tool routing
- **Research Agent** — Automated literature review and synthesis agent

#### Project Infrastructure
- Bilingual README (English + 中文)
- MIT License
- CI pipeline with markdown lint and link checking
- Issue templates (bug report, feature request, new pattern proposal)
- Pull request template
- Contributing guide, Security policy, Code of Conduct

### Notes
- All code examples target Python 3.10+
- Every architecture file includes ASCII diagrams, implementation code, trade-off analysis, and 中文摘要
