[English](#english) | [中文](#中文)

# AI Agent Architectures

**The definitive guide to AI agent architectures. 7 patterns + 3 case studies with production code.**

**最权威的 AI 智能体架构指南。7 种设计模式 + 3 个实战案例，附生产级代码。**

---

## Why This Repo? / 为什么需要这个项目？

AI agents are the most transformative technology of 2025-2026. Every major tech company — OpenAI, Anthropic, Google, Microsoft — is building agent platforms. But the architectural patterns behind these systems are poorly documented and scattered across papers, blog posts, and closed-source implementations.

This repo consolidates everything into one reference: **architecture diagrams, working Python code, trade-off analysis, and real-world examples** for every major agent pattern.

AI 智能体是 2025-2026 年最具变革性的技术。但其背后的架构模式文档分散在论文、博客和闭源实现中。本项目将所有内容整合为一个参考：每种模式都包含**架构图、可运行的 Python 代码、权衡分析和实际案例**。

---

## Contents / 目录

### Architecture Patterns / 架构模式

| # | Pattern | File | One-line Summary |
|---|---------|------|-----------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Interleaved reasoning and acting loop |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Structured function calling and tool orchestration |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Short-term, long-term, and episodic memory |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Supervisor, peer-to-peer, debate, and swarm topologies |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Task decomposition and DAG-based execution |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Self-critique and iterative refinement |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Retrieval augmented generation pipelines |

### Case Studies / 实战案例

| # | Case Study | File | What You'll Learn |
|---|-----------|------|------------------|
| 1 | **Coding Agent** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | How Cursor/Claude Code architectures work |
| 2 | **Customer Support** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Production multi-turn support with tool routing |
| 3 | **Research Agent** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Automated literature review and synthesis |

---

## Quick Start / 快速开始

Each file is self-contained and can be read independently. Here's a suggested reading order:

每个文件独立成篇，可单独阅读。建议阅读顺序：

**For beginners / 初学者:**

```
1. ReAct Pattern          — The foundation of all agent architectures
2. Tool Use Pattern       — How agents interact with the world
3. RAG Pattern            — The most widely deployed pattern
4. Coding Agent Case Study — See how it all comes together
```

**For experienced practitioners / 有经验的从业者:**

```
1. Multi-Agent Pattern    — The frontier of agent design
2. Planning Pattern       — Complex task decomposition
3. Reflection Pattern     — Self-improvement loops
4. Memory Systems         — Stateful agents
```

### Running the Code / 运行代码

All code examples are Python 3.10+ and designed to run standalone:

所有代码示例基于 Python 3.10+，可独立运行：

```bash
# Run any individual example
python architectures/react-pattern.py

# Or copy-paste code blocks into your Python REPL
```

> **Note**: Code uses mock LLMs for demonstration. Replace with real API calls (OpenAI, Anthropic, etc.) for production use.
>
> **注意**：示例代码使用模拟 LLM。生产环境请替换为真实 API 调用。

---

## Architecture Overview / 架构总览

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

## Key Takeaways / 核心要点

1. **No single pattern is sufficient.** Production agents combine multiple patterns — ReAct for the core loop, RAG for knowledge, Planning for complex tasks, Memory for state.

2. **没有一种模式是充分的。** 生产级智能体组合多种模式——ReAct 核心循环、RAG 知识增强、Planning 复杂任务分解、Memory 状态管理。

3. **Tool use is the universal interface.** Every pattern ultimately uses tools to interact with the world. Invest in clean tool interfaces.

4. **工具使用是通用接口。** 每种模式最终都通过工具与世界交互。投资于干净的工具接口设计。

5. **Reflection is the quality multiplier.** Self-critique loops dramatically improve output quality at the cost of latency.

6. **反思是质量倍增器。** 自我批评循环以延迟为代价显著提升输出质量。

7. **Multi-agent is the frontier.** When single-agent systems hit limits, multi-agent collaboration unlocks new capabilities.

8. **多智能体是前沿方向。** 当单智能体系统遇到瓶颈时，多智能体协作解锁新能力。

---

## References / 参考文献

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

## Contributing / 贡献

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

欢迎贡献！请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

---

## License / 许可证

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

本项目采用 MIT 许可证——详见 [LICENSE](LICENSE)。

---

**Built by [liangzhengtao](https://github.com/liangzhengtao) | Star this repo if you find it useful!**
