[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

# AI 智能体架构指南

**最权威的 AI 智能体架构指南。7 种设计模式 + 3 个实战案例，附生产级代码。**

---

## 为什么需要这个项目？

AI 智能体是 2025-2026 年最具变革性的技术。但其背后的架构模式文档分散在论文、博客和闭源实现中。本项目将所有内容整合为一个参考：每种模式都包含**架构图、可运行的 Python 代码、权衡分析和实际案例**。

---

## 目录

### 架构模式

| # | 模式 | 文件 | 一句话总结 |
|---|------|------|-----------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | 交错推理与行动循环 |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | 结构化函数调用与工具编排 |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | 短期、长期和情景记忆 |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | 监督者、点对点、辩论和群体拓扑 |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | 任务分解与 DAG 执行 |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | 自我批评与迭代优化 |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | 检索增强生成管线 |

### 实战案例

| # | 案例 | 文件 | 你将学到 |
|---|------|------|---------|
| 1 | **编码智能体** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Cursor/Claude Code 架构原理 |
| 2 | **客户支持** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | 生产级多轮支持与工具路由 |
| 3 | **研究智能体** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | 自动化文献综述与综合 |

---

## 快速开始

每个文件独立成篇，可单独阅读。建议阅读顺序：

**初学者：**

```
1. ReAct 模式          — 所有智能体架构的基础
2. Tool Use 模式       — 智能体如何与世界交互
3. RAG 模式            — 最广泛部署的模式
4. 编码智能体案例       — 看看所有模式如何整合
```

**有经验的从业者：**

```
1. Multi-Agent 模式    — 智能体设计的前沿
2. Planning 模式       — 复杂任务分解
3. Reflection 模式     — 自我改进循环
4. Memory 系统         — 有状态的智能体
```

### 运行代码

所有代码示例基于 Python 3.10+，可独立运行：

```bash
# 运行单个示例
python architectures/react-pattern.py

# 或者复制粘贴代码块到 Python REPL
```

> **注意**：示例代码使用模拟 LLM。生产环境请替换为真实 API 调用（OpenAI、Anthropic 等）。

---

## 架构总览

```
┌─────────────────────────────────────────────────────────┐
│              AI 智能体架构栈                               │
│                                                          │
│  第四层：应用层                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ 编码智能体│ │ 客户支持  │ │ 研究智能体│  ← 实战案例     │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
│       └─────────────┼───────────┘                        │
│                     ▼                                    │
│  第三层：编排层                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Planning │ │Multi-Agnt│ │Reflection│  ← 设计模式     │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  第二层：核心模式                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │  ReAct   │ │Tool Use  │ │  Memory  │  ← 基础        │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  第一层：知识层                                            │
│  ┌──────────────────────────────┐                       │
│  │    RAG（检索增强生成）         │  ← 知识接地          │
│  └──────────────────────────────┘                       │
│                     ▲                                    │
│                     │                                    │
│  第零层：基础模型                                          │
│  ┌──────────────────────────────┐                       │
│  │  LLM (GPT-4, Claude, Gemini) │  ← 智能              │
│  └──────────────────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

---

## 核心要点

1. **没有一种模式是充分的。** 生产级智能体组合多种模式——ReAct 核心循环、RAG 知识增强、Planning 复杂任务分解、Memory 状态管理。

2. **工具使用是通用接口。** 每种模式最终都通过工具与世界交互。投资于干净的工具接口设计。

3. **反思是质量倍增器。** 自我批评循环以延迟为代价显著提升输出质量。

4. **多智能体是前沿方向。** 当单智能体系统遇到瓶颈时，多智能体协作解锁新能力。

---

## 参考文献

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

## 贡献

欢迎贡献！请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

---

## 许可证

本项目采用 MIT 许可证——详见 [LICENSE](LICENSE)。

---

**由 [liangzhengtao](https://github.com/liangzhengtao) 构建 | 如果觉得有用，请给个 Star！**
