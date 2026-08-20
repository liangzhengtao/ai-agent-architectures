[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Архитектуры ИИ-агентов

**Руководство по архитектурам ИИ-агентов. 7 паттернов + 3 примера из практики с кодом для продакшена.**

---

## Зачем нужен этот репозиторий?

ИИ-агенты — самая трансформационная технология 2025-2026 годов. Все крупные технологические компании — OpenAI, Anthropic, Google, Microsoft — строят платформы для агентов. Однако архитектурные паттерны этих систем плохо документированы и разбросаны по статьям, блогам и закрытым реализациям.

Этот репозиторий объединяет всё в единый справочник: **архитектурные схемы, рабочий код на Python, анализ компромиссов и реальные примеры** для каждого основного паттерна агентов.

---

## Содержание

### Архитектурные паттерны

| # | Паттерн | Файл | Краткое описание |
|---|---------|------|-----------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Чередующийся цикл рассуждения и действия |
| 2 | **Использование инструментов** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Структурированные вызовы функций и оркестрация инструментов |
| 3 | **Системы памяти** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Кратковременная, долговременная и эпизодическая память |
| 4 | **Мультиагентные системы** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Топологии: супервизор, одноранговая, дебаты, рой |
| 5 | **Планирование** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Декомпозиция задач и выполнение на основе DAG |
| 6 | **Рефлексия** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Самокритика и итеративное улучшение |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Конвейеры генерации с дополнением из поиска |

### Примеры из практики

| # | Пример | Файл | Что вы узнаете |
|---|--------|------|----------------|
| 1 | **Кодинг-агент** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Как работают архитектуры Cursor/Claude Code |
| 2 | **Поддержка клиентов** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Продакшен-поддержка с несколькими раундами и маршрутизацией инструментов |
| 3 | **Исследовательский агент** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Автоматизированный обзор и синтез литературы |

---

## Быстрый старт

Каждый файл является самостоятельным и может быть прочитан независимо. Рекомендуемый порядок чтения:

**Для начинающих:**

```
1. ReAct Pattern          — Основа всех архитектур агентов
2. Tool Use Pattern       — Как агенты взаимодействуют с миром
3. RAG Pattern            — Самый широко применяемый паттерн
4. Coding Agent Case Study — Как всё работает вместе
```

**Для опытных специалистов:**

```
1. Multi-Agent Pattern    — Передний край дизайна агентов
2. Planning Pattern       — Декомпозиция сложных задач
3. Reflection Pattern     — Циклы самоулучшения
4. Memory Systems         — Агенты с состоянием
```

### Запуск кода

Все примеры кода написаны на Python 3.10+ и предназначены для автономного запуска:

```bash
# Запустить любой пример
python architectures/react-pattern.py

# Или скопируйте блоки кода в Python REPL
```

> **Примечание**: Код использует имитационные LLM для демонстрации. Замените реальными вызовами API (OpenAI, Anthropic и др.) для продакшена.

---

## Обзор архитектуры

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

## Ключевые выводы

1. **Ни один паттерн не является достаточным сам по себе.** Продакшен-агенты комбинируют несколько паттернов — ReAct для основного цикла, RAG для знаний, Planning для сложных задач, Memory для состояния.

2. **Использование инструментов — универсальный интерфейс.** Каждый паттерн в конечном итоге использует инструменты для взаимодействия с миром. Инвестируйте в чистые интерфейсы инструментов.

3. **Рефлексия — множитель качества.** Циклы самокритики радикально повышают качество вывода ценой увеличения задержки.

4. **Мультиагентные системы — это будущее.** Когда одноагентные системы достигают предела, мультиагентное сотрудничество открывает новые возможности.

---

## Литература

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

## Участие в проекте

Мы приветствуем вклад! См. [CONTRIBUTING.md](CONTRIBUTING.md) для руководящих принципов.

---

## Лицензия

Проект распространяется под лицензией MIT — подробности в [LICENSE](LICENSE).

---

**Создано [liangzhengtao](https://github.com/liangzhengtao) | Поставьте звезду, если полезно!**
