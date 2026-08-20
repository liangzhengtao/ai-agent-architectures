[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# KI-Agent-Architekturen

**Der Leitfaden zu KI-Agent-Architekturen. 7 Muster + 3 Fallstudien mit produktionsreifem Code.**

---

## Warum dieses Repository?

KI-Agenten sind die transformativste Technologie der Jahre 2025-2026. Jedes große Technologieunternehmen — OpenAI, Anthropic, Google, Microsoft — baut Agent-Plattformen. Doch die architektonischen Muster hinter diesen Systemen sind schlecht dokumentiert und über wissenschaftliche Artikel, Blogbeiträge und Closed-Source-Implementierungen verstreut.

Dieses Repository bündelt alles in einer einzigen Referenz: **Architekturdiagramme, funktionsfähigen Python-Code, Trade-off-Analyse und reale Beispiele** für jedes wichtige Agent-Muster.

---

## Inhalt

### Architekturmuster

| # | Muster | Datei | Kurzbeschreibung |
|---|--------|-------|------------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Abwechselnder Reasoning- und Acting-Zyklus |
| 2 | **Tool-Nutzung** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Strukturierte Funktionsaufrufe und Tool-Orchestrierung |
| 3 | **Speichersysteme** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Kurzzeit-, Langzeit- und episodisches Gedächtnis |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Supervisor-, Peer-to-Peer-, Debatten- und Schwarm-Topologien |
| 5 | **Planung** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Aufgabenzerlegung und DAG-basierte Ausführung |
| 6 | **Reflexion** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Selbstkritik und iterative Verfeinerung |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Retrieval-Augmented-Generation-Pipelines |

### Fallstudien

| # | Fallstudie | Datei | Was Sie lernen |
|---|-----------|-------|----------------|
| 1 | **Coding-Agent** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Wie Cursor/Claude-Code-Architekturen funktionieren |
| 2 | **Kundensupport** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Produktionsreifer Multi-Turn-Support mit Tool-Routing |
| 3 | **Recherche-Agent** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Automatisierte Literaturrecherche und -synthese |

---

## Schnellstart

Jede Datei ist eigenständig und kann unabhängig gelesen werden. Empfohlene Lesereihenfolge:

**Für Einsteiger:**

```
1. ReAct Pattern          — Die Grundlage aller Agent-Architekturen
2. Tool Use Pattern       — Wie Agenten mit der Welt interagieren
3. RAG Pattern            — Das am weitesten verbreitete Muster
4. Coding Agent Case Study — Sehen Sie, wie alles zusammenkommt
```

**Für erfahrene Praktiker:**

```
1. Multi-Agent Pattern    — Die Grenze des Agent-Designs
2. Planning Pattern       — Komplexe Aufgabenzerlegung
3. Reflection Pattern     — Selbstverbesserungs-Zyklen
4. Memory Systems         — Zustandsbehaftete Agenten
```

### Code ausführen

Alle Codebeispiele verwenden Python 3.10+ und sind für den eigenständigen Betrieb konzipiert:

```bash
# Einzelnes Beispiel ausführen
python architectures/react-pattern.py

# Oder Code-Blöcke in die Python-REPL kopieren
```

> **Hinweis**: Der Code verwendet simulierte LLMs zu Demonstrationszwecken. Ersetzen Sie diese durch echte API-Aufrufe (OpenAI, Anthropic etc.) für den Produktiveinsatz.

---

## Architekturübersicht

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

## Kernaussagen

1. **Kein einzelnes Muster reicht aus.** Produktionsagenten kombinieren mehrere Muster — ReAct für die Kernschleife, RAG für Wissen, Planung für komplexe Aufgaben, Speicher für Zustand.

2. **Tool-Nutzung ist die universelle Schnittstelle.** Jedes Muster nutzt letztlich Tools, um mit der Welt zu interagieren. Investieren Sie in saubere Tool-Schnittstellen.

3. **Reflexion ist der Qualitätsmultiplikator.** Selbstkritik-Schleifen verbessern die Ausgabequalität drastisch, auf Kosten der Latenz.

4. **Multi-Agent ist die Grenze.** Wenn Einzelagent-Systeme an ihre Grenzen stoßen, erschließt Multi-Agent-Zusammenarbeit neue Fähigkeiten.

---

## Referenzen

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

## Mitwirken

Wir freuen uns über Beiträge! Siehe [CONTRIBUTING.md](CONTRIBUTING.md) für Richtlinien.

---

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz — siehe [LICENSE](LICENSE) für Details.

---

**Erstellt von [liangzhengtao](https://github.com/liangzhengtao) | Stern vergeben, wenn nützlich!**
