[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# بنى وكلاء الذكاء الاصطناعي

**الدليل المرجعي لبنى وكلاء الذكاء الاصطناعي. 7 أنماط + 3 دراسات حالة مع أكواد جاهزة للإنتاج.**

---

## لماذا هذا المستودع؟

وكلاء الذكاء الاصطناعي هي التقنية الأكثر تحولاً في 2025-2026. كل شركة تقنية كبرى — OpenAI، Anthropic، Google، Microsoft — تبني منصات للوكلاء. لكن الأنماط المعمارية وراء هذه الأنظمة موثقة بشكل ضعيف ومتناثرة عبر الأبحاث والمقالات وعمليات التنفيذ مغلقة المصدر.

يجمع هذا المستودع كل شيء في مرجع واحد: **مخططات معمارية، أكواد Python قابلة للتشغيل، تحليل المزايا والعيوب، وأمثلة واقعية** لكل نمط وكلاء رئيسي.

---

## المحتوى

### الأنماط المعمارية

| # | النمط | الملف | ملخص بجملة واحدة |
|---|-------|-------|-------------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | حلقة متبادلة بين التفكير والتنفيذ |
| 2 | **استخدام الأدوات** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | استدعاء وظائف منظم وتنسيق الأدوات |
| 3 | **أنظمة الذاكرة** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | الذاكرة قصيرة وطويلة المدى والحدثية |
| 4 | **وكلاء متعددون** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | إشراف، نظير-إلى-نظير، مناظرة، وأسراب |
| 5 | **التخطيط** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | تفكيك المهام والتنفيذ القائم على DAG |
| 6 | **التأمل** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | النقد الذاتي والتحسين التكراري |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | خطوط توليد معززة بالاسترجاع |

### دراسات الحالة

| # | دراسة الحالة | الملف | ما ستتعلمه |
|---|-------------|-------|------------|
| 1 | **وكيل البرمجة** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | كيف تعمل بنى Cursor/Claude Code |
| 2 | **دعم العملاء** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | دعم متعدد الجولات في بيئة إنتاجية مع توجيه الأدوات |
| 3 | **وكيل البحث** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | مراجعة وتحييد الأدبيات تلقائياً |

---

## البدء السريع

كل ملف مستقل ويمكن قراءته بشكل منفصل. إليك ترتيب قراءة مقترح:

**للمبتدئين:**

```
1. ReAct Pattern          — أساس جميع بنى الوكلاء
2. Tool Use Pattern       — كيف يتفاعل الوكيل مع العالم
3. RAG Pattern            — النمط الأكثر انتشاراً
4. Coding Agent Case Study — شاهد كيف يتكامل كل شيء
```

**للممارسين ذوي الخبرة:**

```
1. Multi-Agent Pattern    — الحدود الأمامية لتصميم الوكلاء
2. Planning Pattern       — تفكيك المهام المعقدة
3. Reflection Pattern     — حلقات التحسين الذاتي
4. Memory Systems         — الوكلاء ذوو الحالة
```

### تشغيل الأمثلة

جميع الأمثلة البرمجية مكتوبة بـ Python 3.10+ ومصممة للتشغيل بشكل مستقل:

```bash
# تشغيل أي مثال بشكل منفصل
python architectures/react-pattern.py

# أو انسخ الكود وألصقه في جلسة Python REPL
```

> **ملاحظة**: يستخدم الكود نماذج LLM وهمية لأغراض العرض. استبدلها باستدعاءات API حقيقية (OpenAI، Anthropic، إلخ) للاستخدام في بيئة إنتاجية.

---

## نظرة عامة على البنية المعمارية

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

## الاستنتاجات الرئيسية

1. **لا يوجد نمط واحد يكفي.** تجمع الوكلاء في بيئة الإنتاج عدة أنماط — ReAct للحلقة الأساسية، RAG للمعرفة، التخطيط للمهام المعقدة، الذاكرة للحالة.

2. **استخدام الأدوات هو الواجهة الشاملة.** كل نمط يستخدم في النهاية أدوات للتفاعل مع العالم. استثمر في واجهات أدوات نظيفة.

3. **التأمل هو مضاعف الجودة.** حلقات النقد الذاتي تحسن جودة المخرجات بشكل كبير مقابل زيادة زمن الاستجابة.

4. **الوكلاء المتعددون ه� الحدود الأمامية.** عندما تصل أنظمة الوكيل الواحد إلى حدودها، يفتح التعاون بين الوكلاء المتعددين إمكانيات جديدة.

---

## المراجع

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

## المساهمة

نرحب بالمساهمات! انظر [CONTRIBUTING.md](CONTRIBUTING.md) للإرشادات.

---

## الترخيص

هذا المشروع مرخص بموجب ترخيص MIT — انظر [LICENSE](LICENSE) للتفاصيل.

---

**أنشأه [liangzhengtao](https://github.com/liangzhengtao) | قم بتقييم هذا المستودع بنجمة إذا وجدته مفيداً!**
