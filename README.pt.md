[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Arquiteturas de Agentes de IA

**O guia completo de arquiteturas de agentes de IA. 7 padrões + 3 estudos de caso com código de produção.**

---

## Por que este repositório?

Agentes de IA são a tecnologia mais transformadora de 2025-2026. Todas as grandes empresas de tecnologia — OpenAI, Anthropic, Google, Microsoft — estão construindo plataformas de agentes. Porém, os padrões arquitetônicos por trás desses sistemas são mal documentados e dispersos em artigos, posts de blog e implementações fechadas.

Este repositório consolida tudo em uma única referência: **diagramas de arquitetura, código Python funcional, análise de trade-offs e exemplos reais** para cada padrão de agente importante.

---

## Conteúdo

### Padrões Arquitetônicos

| # | Padrão | Arquivo | Resumo |
|---|--------|---------|--------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Loop intercalado de raciocínio e ação |
| 2 | **Uso de Ferramentas** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Chamadas de função estruturadas e orquestração de ferramentas |
| 3 | **Sistemas de Memória** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Memória de curto prazo, longo prazo e episódica |
| 4 | **Multi-Agente** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Topologias de supervisão, par-a-par, debate e enxame |
| 5 | **Planejamento** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Decomposição de tarefas e execução baseada em DAG |
| 6 | **Reflexão** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Auto-crítica e refinamento iterativo |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Pipelines de geração aumentada por recuperação |

### Estudos de Caso

| # | Estudo de Caso | Arquivo | O que você aprenderá |
|---|---------------|---------|---------------------|
| 1 | **Agente de Código** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Como funcionam as arquiteturas do Cursor/Claude Code |
| 2 | **Suporte ao Cliente** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Suporte multi-turno em produção com roteamento de ferramentas |
| 3 | **Agente de Pesquisa** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Revisão e síntese automatizada de literatura |

---

## Início Rápido

Cada arquivo é independente e pode ser lido separadamente. Aqui está uma ordem de leitura sugerida:

**Para iniciantes:**

```
1. ReAct Pattern          — A base de todas as arquiteturas de agentes
2. Tool Use Pattern       — Como agentes interagem com o mundo
3. RAG Pattern            — O padrão mais amplamente implantado
4. Coding Agent Case Study — Veja como tudo se encaixa
```

**Para profissionais experientes:**

```
1. Multi-Agent Pattern    — A fronteira do design de agentes
2. Planning Pattern       — Decomposição de tarefas complexas
3. Reflection Pattern     — Loops de auto-aprimoramento
4. Memory Systems         — Agentes com estado
```

### Executando o Código

Todos os exemplos de código são Python 3.10+ e projetados para rodar de forma independente:

```bash
# Executar qualquer exemplo individual
python architectures/react-pattern.py

# Ou copie e cole os blocos de código no seu REPL Python
```

> **Nota**: O código usa LLMs simulados para demonstração. Substitua por chamadas de API reais (OpenAI, Anthropic, etc.) para uso em produção.

---

## Visão Geral da Arquitetura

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

## Conclusões Principais

1. **Nenhum padrão isolado é suficiente.** Agentes em produção combinam múltiplos padrões — ReAct para o loop central, RAG para conhecimento, Planejamento para tarefas complexas, Memória para estado.

2. **O uso de ferramentas é a interface universal.** Todo padrão eventualmente usa ferramentas para interagir com o mundo. Invista em interfaces de ferramentas limpas.

3. **A reflexão é o multiplicador de qualidade.** Loops de auto-crítica melhoram drasticamente a qualidade da saída, ao custo de latência.

4. **Multi-agente é a fronteira.** Quando sistemas de agente único atingem seus limites, a colaboração multi-agente desbloqueia novas capacidades.

---

## Referências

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

## Contribuição

Aceitamos contribuições! Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para as diretrizes.

---

## Licença

Este projeto está licenciado sob a licença MIT — veja [LICENSE](LICENSE) para detalhes.

---

**Criado por [liangzhengtao](https://github.com/liangzhengtao) | Dê uma estrela se achou útil!**
