[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)
n<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# AI Agent Architectures

**The guide to AI agent architectures. 7 patterns + 3 case studies with production code.**

---

## Why This Repo?

AI agents are the most transformative technology of 2025-2026. Every major tech company — OpenAI, Anthropic, Google, Microsoft — is building agent platforms. But the architectural patterns behind these systems are poorly documented and scattered across papers, blog posts, and closed-source implementations.

This repo consolidates everything into one reference: **architecture diagrams, working Python code, trade-off analysis, and real-world examples** for every major agent pattern.

---

## Contents

### Architecture Patterns

| # | Pattern | File | One-line Summary |
|---|---------|------|-----------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Interleaved reasoning and acting loop |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Structured function calling and tool orchestration |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Short-term, long-term, and episodic memory |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Supervisor, peer-to-peer, debate, and swarm topologies |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Task decomposition and DAG-based execution |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Self-critique and iterative refinement |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Retrieval augmented generation pipelines |

### Case Studies

| # | Case Study | File | What You'll Learn |
|---|-----------|------|------------------|
| 1 | **Coding Agent** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | How Cursor/Claude Code architectures work |
| 2 | **Customer Support** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Production multi-turn support with tool routing |
| 3 | **Research Agent** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Automated literature review and synthesis |

---

## Quick Start

Each file is self-contained and can be read independently. Here's a suggested reading order:

**For beginners:**

```
1. ReAct Pattern          — The foundation of all agent architectures
2. Tool Use Pattern       — How agents interact with the world
3. RAG Pattern            — The most widely deployed pattern
4. Coding Agent Case Study — See how it all comes together
```

**For experienced practitioners:**

```
1. Multi-Agent Pattern    — The frontier of agent design
2. Planning Pattern       — Complex task decomposition
3. Reflection Pattern     — Self-improvement loops
4. Memory Systems         — Stateful agents
```

### Running the Code

All code examples are Python 3.10+ and designed to run standalone:

```bash
# Run any individual example
python architectures/react-pattern.py

# Or copy-paste code blocks into your Python REPL
```

> **Note**: Code uses mock LLMs for demonstration. Replace with real API calls (OpenAI, Anthropic, etc.) for production use.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│              AI Agent Architecture Stack                  │
│                                                          │
│  Layer 4: Application                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Coding   │ │ Customer │ │ Research │  ← Case Studies │
│  │ Agent    │ │ Support  │ │ Agent    │                 │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
│       └─────────────┼───────────┘                        │
│                     ▼                                    │
│  Layer 3: Orchestration                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │Planning  │ │Multi-Agnt│ │Reflection│  ← Patterns    │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 2: Core Patterns                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │  ReAct   │ │Tool Use  │ │  Memory  │  ← Foundation  │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 1: Knowledge                                      │
│  ┌──────────────────────────────┐                       │
│  │    RAG (Retrieval Augmented  │  ← Grounding         │
│  │    Generation)               │                       │
│  └──────────────────────────────┘                       │
│                     ▲                                    │
│                     │                                    │
│  Layer 0: Foundation Model                               │
│  ┌──────────────────────────────┐                       │
│  │  LLM (GPT-4, Claude, Gemini) │  ← Intelligence      │
│  └──────────────────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

---

## Key Takeaways

1. **No single pattern is sufficient.** Production agents combine multiple patterns — ReAct for the core loop, RAG for knowledge, Planning for complex tasks, Memory for state.

2. **Tool use is the universal interface.** Every pattern finally uses tools to interact with the world. Invest in clean tool interfaces.

3. **Reflection is the quality multiplier.** Self-critique loops dramatically improve output quality at the cost of latency.

4. **Multi-agent is the frontier.** When single-agent systems hit limits, multi-agent collaboration unlocks new capabilities.

---

## References

- Yao, S. et al. (2023). "ReAct: Synergizing Reasoning and Acting in Language Models." ICLR 2023.
- Lewis, P. et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020.
- Shinn, N. et al. (2023). "Reflexion: Language Agents with Verbal Reinforcement Learning." NeurIPS 2023.
- Wu, Q. et al. (2023). "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation."
- Schick, T. et al. (2023). "Toolformer: Language Models Can Teach Themselves to Use Tools." NeurIPS 2023.
- Packer, C. et al. (2023). "MemGPT: Towards LLMs as Operating Systems."
- Wang, L. et al. (2023). "Plan-and-Solve Prompting." ACL 2024.
- Madaan, A. et al. (2023). "Self-Refine: Iterative Refinement with Self-Feedback." NeurIPS 2023.
- Hong, S. et al. (2023). "MetaGPT: Meta Programming for Multi-Agent Collaborative Framework." ICLR 2024.
- Gao, Y. et al. (2023). "Retrieval-Augmented Generation for Large Language Models: A Survey."

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

**Built by [liangzhengtao](https://github.com/liangzhengtao) | Star this repo if you find it useful!**
