[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Arquitecturas de Agentes de IA

**La guía definitiva de arquitecturas de agentes de IA. 7 patrones + 3 estudios de caso con código de producción.**

---

## ¿Por qué este proyecto?

Los agentes de IA son la tecnología más transformadora de 2025-2026. Cada gran empresa tecnológica — OpenAI, Anthropic, Google, Microsoft — está construyendo plataformas de agentes. Sin embargo, los patrones arquitectónicos detrás de estos sistemas están mal documentados y dispersos entre papers, blogs e implementaciones propietarias.

Este proyecto consolida todo en una única referencia: **diagramas de arquitectura, código Python funcional, análisis de trade-offs y ejemplos del mundo real** para cada patrón de agente importante.

---

## Contenido

### Patrones de arquitectura

| # | Patrón | Archivo | Resumen |
|---|--------|---------|---------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | Bucle intercalado de razonamiento y acción |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | Llamadas a funciones estructuradas y orquestación de herramientas |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | Memoria a corto plazo, largo plazo y episódica |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | Topologías de supervisor, par a par, debate y enjambre |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | Descomposición de tareas y ejecución basada en DAG |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | Autocrítica y refinamiento iterativo |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | Pipelines de generación aumentada por recuperación |

### Estudios de caso

| # | Estudio de caso | Archivo | Lo que aprenderás |
|---|----------------|---------|-------------------|
| 1 | **Agente de codificación** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Cómo funcionan las arquitecturas de Cursor / Claude Code |
| 2 | **Soporte al cliente** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | Soporte multiturno de producción con enrutamiento de herramientas |
| 3 | **Agente de investigación** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | Revisión automatizada de literatura y síntesis |

---

## Inicio rápido

Cada archivo es autónomo y puede leerse de forma independiente. Este es el orden de lectura sugerido:

**Para principiantes:**

```
1. Patrón ReAct          — La base de todas las arquitecturas de agentes
2. Patrón Tool Use       — Cómo los agentes interactúan con el mundo
3. Patrón RAG            — El patrón más ampliamente desplegado
4. Estudio de caso de Agente de codificación — Ve cómo todo se integra
```

**Para profesionales experimentados:**

```
1. Patrón Multi-Agent    — La vanguardia del diseño de agentes
2. Patrón Planning       — Descomposición de tareas complejas
3. Patrón Reflection     — Bucles de auto-mejora
4. Sistemas de memoria   — Agentes con estado
```

### Ejecutar el código

Todos los ejemplos de código están escritos en Python 3.10+ y están diseñados para ejecutarse de forma independiente:

```bash
# Ejecutar un ejemplo individual
python architectures/react-pattern.py

# O copiar y pegar los bloques de código en tu REPL de Python
```

> **Nota**: El código utiliza LLMs simulados para la demostración. Reemplázalos con llamadas API reales (OpenAI, Anthropic, etc.) para uso en producción.

---

## Resumen de la arquitectura

```
┌─────────────────────────────────────────────────────────┐
│              AI Agent Architecture Stack                  │
│                                                          │
│  Layer 4: Application                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Coding   │ │ Customer │ │ Research │  ← Estudios caso│
│  │ Agent    │ │ Support  │ │ Agent    │                 │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
│       └─────────────┼───────────┘                        │
│                     ▼                                    │
│  Layer 3: Orchestration                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │Planning  │ │Multi-Agnt│ │Reflection│  ← Patrones    │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 2: Core Patterns                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │  ReAct   │ │Tool Use  │ │  Memory  │  ← Fundación   │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 1: Knowledge                                      │
│  ┌──────────────────────────────┐                       │
│  │    RAG (Retrieval Augmented  │  ← Base de conocimiento│
│  │    Generation)               │                       │
│  └──────────────────────────────┘                       │
│                     ▲                                    │
│                     │                                    │
│  Layer 0: Foundation Model                               │
│  ┌──────────────────────────────┐                       │
│  │  LLM (GPT-4, Claude, Gemini) │  ← Inteligencia      │
│  └──────────────────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

---

## Conclusiones clave

1. **Ningún patrón por sí solo es suficiente.** Los agentes de producción combinan múltiples patrones — ReAct para el bucle principal, RAG para conocimiento, Planning para tareas complejas, Memory para estado.

2. **El uso de herramientas es la interfaz universal.** Todos los patrones finalmente utilizan herramientas para interactuar con el mundo. Invierte en interfaces de herramientas limpias.

3. **La reflexión es el multiplicador de calidad.** Los bucles de autocrítica mejoran drásticamente la calidad de la salida a costa de la latencia.

4. **El multi-agente es la frontera.** Cuando los sistemas de agente único alcanzan sus límites, la colaboración multi-agente desbloquea nuevas capacidades.

---

## Referencias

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

## Contribuir

¡Las contribuciones son bienvenidas! Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para las directrices.

---

## Licencia

Este proyecto está licenciado bajo la licencia MIT — ver [LICENSE](LICENSE) para más detalles.

---

**Creado por [liangzhengtao](https://github.com/liangzhengtao) | ¡Dale una estrella si te resulta útil!**
