[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# AIエージェントアーキテクチャ

**AIエージェントアーキテクチャの決定版ガイド。7つのパターンと3つのケーススタディ、本番環境対応のコード付き。**

---

## このプロジェクトについて

AIエージェントは2025〜2026年で最も変革的なテクノロジーです。OpenAI、Anthropic、Google、Microsoftをはじめ、主要テック企業がエージェントプラットフォームを構築しています。しかし、これらのシステムの背後にあるアーキテクチャパターンは散在しており、文書化も不十分です。

本プロジェクトはすべてを一箇所にまとめています：**アーキテクチャ図、動作するPythonコード、トレードオフ分析、実世界の例題**を、主要なエージェントパターンごとに提供します。

---

## 目次

### アーキテクチャパターン

| # | パターン | ファイル | 一言で表すと |
|---|---------|---------|-------------|
| 1 | **ReAct** | [`architectures/react-pattern.md`](architectures/react-pattern.md) | 推論と行動の交互ループ |
| 2 | **Tool Use** | [`architectures/tool-use-pattern.md`](architectures/tool-use-pattern.md) | 構造化された関数呼び出しとツールオーケストレーション |
| 3 | **Memory Systems** | [`architectures/memory-systems.md`](architectures/memory-systems.md) | 短期・長期・エピソード記憶 |
| 4 | **Multi-Agent** | [`architectures/multi-agent.md`](architectures/multi-agent.md) | スーパーバイザー、ピアツーピア、ディベート、群衆トポロジー |
| 5 | **Planning** | [`architectures/planning-pattern.md`](architectures/planning-pattern.md) | タスク分解とDAGベースの実行 |
| 6 | **Reflection** | [`architectures/reflection-pattern.md`](architectures/reflection-pattern.md) | 自己批判と反復的改善 |
| 7 | **RAG** | [`architectures/rag-pattern.md`](architectures/rag-pattern.md) | 検索拡張生成パイプライン |

### ケーススタディ

| # | ケーススタディ | ファイル | 学べること |
|---|--------------|---------|-----------|
| 1 | **コーディングエージェント** | [`case-studies/coding-agent.md`](case-studies/coding-agent.md) | Cursor / Claude Code のアーキテクチャの仕組み |
| 2 | **カスタマーサポート** | [`case-studies/customer-support.md`](case-studies/customer-support.md) | 本番環境向けのマルチターンサポートとツールルーティング |
| 3 | **リサーチエージェント** | [`case-studies/research-agent.md`](case-studies/research-agent.md) | 自動文献レビューと合成 |

---

## クイックスタート

各ファイルは独立して完結しており、単独で読むことができます。推奨する読み順は以下の通りです：

**初心者向け：**

```
1. ReAct パターン          — すべてのエージェントアーキテクチャの基礎
2. Tool Use パターン       — エージェントが世界とどうやりとりするか
3. RAG パターン            — 最も広く使われているパターン
4. コーディングエージェントのケーススタディ — すべてがどう組み合わさるか
```

**経験豊富な実践者向け：**

```
1. Multi-Agent パターン    — エージェント設計の最前線
2. Planning パターン       — 複雑なタスク分解
3. Reflection パターン     — 自己改善ループ
4. Memory システム         — ステートフルエージェント
```

### コードを実行する

すべてのコード例はPython 3.10+で、単体で実行できるように設計されています：

```bash
# 個別の例を実行
python architectures/react-pattern.py

# またはコードブロックをPython REPLに貼り付け
```

> **注意**: コードではデモ用のモックLLMを使用しています。本番環境では実際のAPI呼び出し（OpenAI、Anthropicなど）に置き換えてください。

---

## アーキテクチャ概要

```
┌─────────────────────────────────────────────────────────┐
│              AI Agent Architecture Stack                  │
│                                                          │
│  Layer 4: Application                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Coding   │ │ Customer │ │ Research │  ← ケーススタディ│
│  │ Agent    │ │ Support  │ │ Agent    │                 │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
│       └─────────────┼───────────┘                        │
│                     ▼                                    │
│  Layer 3: Orchestration                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │Planning  │ │Multi-Agnt│ │Reflection│  ← パターン    │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 2: Core Patterns                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │  ReAct   │ │Tool Use  │ │  Memory  │  ← 基盤        │
│  └──────────┘ └──────────┘ └──────────┘                │
│                     ▲                                    │
│                     │                                    │
│  Layer 1: Knowledge                                      │
│  ┌──────────────────────────────┐                       │
│  │    RAG (Retrieval Augmented  │  ← 知識の基盤         │
│  │    Generation)               │                       │
│  └──────────────────────────────┘                       │
│                     ▲                                    │
│                     │                                    │
│  Layer 0: Foundation Model                               │
│  ┌──────────────────────────────┐                       │
│  │  LLM (GPT-4, Claude, Gemini) │  ← 知能             │
│  └──────────────────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

---

## 重要なポイント

1. **単一のパターンでは不十分。** 本番環境のエージェントは複数のパターンを組み合わせます——ReActがコアループ、RAGが知識補強、Planningが複雑なタスク分解、Memoryが状態管理を担います。

2. **ツール使用はユニバーサルインターフェース。** すべてのパターンは最終的にツールを通じて世界とやりとりします。クリーンなツールインターフェースへの投資が重要です。

3. **リフレクションは品質の倍増器。** 自己批判ループはレイテンシと引き換えに、出力品質を劇的に向上させます。

4. **マルチエージェントはフロンティア。** 単一エージェントシステムが限界に達したとき、マルチエージェントの協調が新たな能力を切り開きます。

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

## コントリビューション

コントリビューションを歓迎します！ガイドラインは [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。

---

## ライセンス

本プロジェクトはMITライセンスで提供されています。詳細は [LICENSE](LICENSE) をご覧ください。

---

**[liangzhengtao](https://github.com/liangzhengtao) が構築 | 役に立ったら Star をお願いします！**
