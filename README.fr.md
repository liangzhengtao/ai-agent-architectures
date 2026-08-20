[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Architectures d'agents IA

**Le guide complet des architectures d'agents IA. 7 modèles + 3 études de cas avec du code de production.**

---

## Pourquoi ce projet ?

Les agents IA sont la technologie la plus transformatrice de 2025-2026. Chaque grande entreprise technologique — OpenAI, Anthropic, Google, Microsoft — construit des plateformes d'agents. Cependant, les modèles architecturaux qui sous-tendent ces systèmes sont mal documentés et dispersés entre articles scientifiques, billets de blog et implémentations propriétaires.

Ce projet consolide tout en une seule référence : **diagrammes d'architecture, code Python fonctionnel, analyse des compromis et exemples concrets** pour chaque modèle d'agent majeur.

---

## Sommaire

### Modèles d'architecture

| # | Modèle | Fichier | Résumé en une phrase |
|---|--------|---------|---------------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Boucle de raisonnement et d'action entrelacés |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Appels de fonctions structurés et orchestration d'outils |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Mémoire à court terme, long terme et épisodique |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Topologies superviseur, pair-à-pair, débat et essaim |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Décomposition de tâches et exécution par DAG |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Auto-critique et raffinement itératif |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Pipelines de génération augmentée par la récupération |

### Études de cas

| # | Étude de cas | Fichier | Ce que vous apprendrez |
|---|-------------|---------|----------------------|
| 1 | **Agent de codage** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Le fonctionnement des architectures Cursor / Claude Code |
| 2 | **Support client** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Support multi-tours de production avec routage d'outils |
| 3 | **Agent de recherche** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Revue de littérature automatisée et synthèse |

---

## Démarrage rapide

Chaque fichier est autonome et peut être lu indépendamment. Voici l'ordre de lecture suggéré :

**Pour les débutants :**

```
1. Modèle ReAct          — La base de toutes les architectures d'agents
2. Modèle Tool Use       — Comment les agents interagissent avec le monde
3. Modèle RAG            — Le modèle le plus largement déployé
4. Étude de cas Agent de codage — Voyez comment tout s'assemble
```

**Pour les praticiens expérimentés :**

```
1. Modèle Multi-Agent    — L'avant-garde de la conception d'agents
2. Modèle Planning       — Décomposition de tâches complexes
3. Modèle Reflection     — Boucles d'amélioration continue
4. Systèmes de mémoire   — Agents avec état
```

### Exécuter le code

Tous les exemples de code sont en Python 3.10+ et conçus pour fonctionner de manière autonome :

```bash
# Exécuter un exemple individuel
python architectures/react-pattern.py

# Ou copier-coller les blocs de code dans votre REPL Python
```

> **Note** : Le code utilise des LLM simulés pour la démonstration. Remplacez par de vrais appels API (OpenAI, Anthropic, etc.) pour une utilisation en production.

---

## Vue d'ensemble de l'architecture

```
┌─────────────────────────────────────────────────────────┐
│              AI Agent Architecture Stack                  │
│                                                          │
│  Layer 4: Application                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Coding   │ │ Customer │ │ Research │  ← Études de cas│
│  │ Agent    │ │ Support  │ │ Agent    │                 │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
│       └─────────────┼───────────┘                        │
│                     ▼                                    │
│  Layer 3: Orchestration                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │Planning  │ │Multi-Agnt│ │Reflection│  ← Modèles     │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 2: Core Patterns                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │  ReAct   │ │Tool Use  │ │  Memory  │  ← Fondation   │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 1: Knowledge                                      │
│  ┌──────────────────────────────┐                       │
│  │    RAG (Retrieval Augmented  │  ← Ancrage            │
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

## Enseignements clés

1. **Aucun modèle unique n'est suffisant.** Les agents de production combinent plusieurs modèles — ReAct pour la boucle principale, RAG pour les connaissances, Planning pour les tâches complexes, Memory pour l'état.

2. **L'utilisation d'outils est l'interface universelle.** Chaque modèle finit par utiliser des outils pour interagir avec le monde. Investissez dans des interfaces d'outils propres.

3. **La réflexion est le multiplicateur de qualité.** Les boucles d'auto-critique améliorent considérablement la qualité de la sortie au prix de la latence.

4. **Le multi-agent est la frontière.** Lorsque les systèmes mono-agent atteignent leurs limites, la collaboration multi-agent débloque de nouvelles capacités.

---

## Références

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

## Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](CONTRIBUTING.md) pour les directives.

---

## Licence

Ce projet est sous licence MIT — voir [LICENSE](LICENSE) pour les détails.

---

**Créé par [liangzhengtao](https://github.com/liangzhengtao) | Donnez une étoile si vous trouvez ce projet utile !**
