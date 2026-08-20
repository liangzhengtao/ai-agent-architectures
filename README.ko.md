[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# AI 에이전트 아키텍처

**AI 에이전트 아키텍처 가이드. 7가지 패턴 + 3개 사례 연구 및 프로덕션 코드 포함.**

---

## 이 저장소가 필요한 이유

AI 에이전트는 2025-2026년 가장 혁신적인 기술입니다. OpenAI, Anthropic, Google, Microsoft 등 주요 기술 기업 모두 에이전트 플랫폼을 구축하고 있습니다. 그러나 이러한 시스템의 아키텍처 패턴은 문서화가 부족하고 논문, 블로그 글, 비공개 구현에 분산되어 있습니다.

이 저장소는 모든 것을 하나의 참고 자료로 통합합니다: 주요 에이전트 패턴별 **아키텍처 다이어그램, 실행 가능한 Python 코드, 트레이드오프 분석, 실제 사례**.

---

## 목차

### 아키텍처 패턴

| # | 패턴 | 파일 | 한 줄 요약 |
|---|------|------|-----------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | 추론과 행동이 교차하는 반복 루프 |
| 2 | **도구 사용** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | 구조화된 함수 호출 및 도구 오케스트레이션 |
| 3 | **메모리 시스템** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | 단기, 장기, 에피소드 메모리 |
| 4 | **멀티 에이전트** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | 감독자, P2P, 토론, 군집 토폴로지 |
| 5 | **계획** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | 작업 분해 및 DAG 기반 실행 |
| 6 | **반성** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | 자기 비판 및 반복적 개선 |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | 검색 증강 생성 파이프라인 |

### 사례 연구

| # | 사례 연구 | 파일 | 배우는 내용 |
|---|----------|------|------------|
| 1 | **코딩 에이전트** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Cursor/Claude Code 아키텍처의 작동 원리 |
| 2 | **고객 지원** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | 도구 라우팅이 포함된 프로덕션 멀티턴 지원 |
| 3 | **연구 에이전트** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | 자동화된 문헌 리뷰 및 종합 |

---

## 빠른 시작

각 파일은 독립적이며 개별적으로 읽을 수 있습니다. 추천 읽기 순서입니다:

**초보자용:**

```
1. ReAct Pattern          — 모든 에이전트 아키텍처의 기초
2. Tool Use Pattern       — 에이전트가 세상과 상호작용하는 방법
3. RAG Pattern            — 가장 널리 배포된 패턴
4. Coding Agent Case Study — 모든 것이 어떻게 결합되는지 확인
```

**숙련된 실무자용:**

```
1. Multi-Agent Pattern    — 에이전트 설계의 최전선
2. Planning Pattern       — 복잡한 작업 분해
3. Reflection Pattern     — 자기 개선 루프
4. Memory Systems         — 상태 보유 에이전트
```

### 코드 실행

모든 코드 예제는 Python 3.10+ 기반이며 독립적으로 실행되도록 설계되었습니다:

```bash
# 개별 예제 실행
python architectures/react-pattern.py

# 또는 코드 블록을 Python REPL에 복사-붙여넣기
```

> **참고**: 코드는 시연을 위해 모의 LLM을 사용합니다. 프로덕션 사용 시 실제 API 호출(OpenAI, Anthropic 등)로 교체하세요.

---

## 아키텍처 개요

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

## 핵심 요약

1. **단일 패턴만으로는 충분하지 않습니다.** 프로덕션 에이전트는 여러 패턴을 조합합니다 — 핵심 루프에 ReAct, 지식에 RAG, 복잡한 작업에 Planning, 상태에 Memory.

2. **도구 사용은 보편적 인터페이스입니다.** 모든 패턴은 결국 세상과 상호작용하기 위해 도구를 사용합니다. 깔끔한 도구 인터페이스에 투자하세요.

3. **반성은 품질 승수입니다.** 자기 비판 루프는 지연 시간 대비 출력 품질을 획기적으로 향상시킵니다.

4. **멀티 에이전트는 최전선입니다.** 단일 에이전트 시스템이 한계에 도달하면, 멀티 에이전트 협업이 새로운 가능성을 열어줍니다.

---

## 참고 문헌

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

## 기여하기

기여를 환영합니다! 가이드라인은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

---

## 라이선스

이 프로젝트는 MIT 라이선스에 따라 사용이 허가됩니다 — 자세한 내용은 [LICENSE](LICENSE)를 참조하세요.

---

**[liangzhengtao](https://github.com/liangzhengtao)가 제작 | 유용하다면 ⭐ 스타를 눌러주세요!**
