# Reflection Pattern: Self-Critique & Iterative Refinement

> How agents evaluate and improve their own outputs through self-reflection loops.

## Overview

Reflection is the agent's ability to step back, evaluate its own work, identify weaknesses,
and iteratively improve. Unlike ReAct (which interleaves reasoning with external actions),
reflection focuses on **internal self-critique** — the agent becomes both the producer and
the reviewer of its own output.

This pattern is inspired by human metacognition: we write a draft, re-read it critically,
and revise. For LLMs, this dramatically improves output quality because the model's critique
abilities are often stronger than its generation abilities on the first try.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                   Reflection Architecture                        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Basic Reflection Loop                        │   │
│  │                                                          │   │
│  │  Task ──▶ Generate ──▶ Reflect ──▶ Refine ──▶ Output     │   │
│  │                    ▲                  │                   │   │
│  │                    └──────────────────┘                   │   │
│  │                    (iterate N times)                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Multi-Agent Reflection (Reflexion)           │   │
│  │                                                          │   │
│  │  ┌─────────┐     ┌──────────┐     ┌─────────────┐       │   │
│  │  │Generator│────▶│Evaluator │────▶│  Reflector   │       │   │
│  │  │  Agent  │     │  Agent   │     │   Agent      │       │   │
│  │  └─────────┘     └──────────┘     └──────┬──────┘       │   │
│  │       ▲                                   │              │   │
│  │       └───────────────────────────────────┘              │   │
│  │              (verbal feedback loop)                       │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           Constitutional AI Reflection                    │   │
│  │                                                          │   │
│  │  Generate ──▶ Critique (per principle) ──▶ Revise        │   │
│  │                                                  │       │   │
│  │  Principles:                                       │       │   │
│  │  1. Is it helpful?                                ▼       │   │
│  │  2. Is it harmless?         Final Output ◄────────┘       │   │
│  │  3. Is it honest?                                         │   │
│  │  4. Is it unbiased?                                       │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │          Quality Progression (typical)                    │   │
│  │                                                          │   │
│  │  Score                                                    │   │
│  │  10 │                                    ████████        │   │
│  │   8 │                        ████████    ████████        │   │
│  │   6 │            ████████    ████████    ████████        │   │
│  │   4 │████████    ████████    ████████    ████████        │   │
│  │     └────────────────────────────────────────────        │   │
│  │       draft    reflection1  reflection2  final           │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Reflection Variants

| Variant | Mechanism | Use Case | Quality Gain |
|---------|-----------|----------|-------------|
| **Basic** | Single LLM generates + critiques + refines | General text improvement | Moderate |
| **Reflexion** | Actor + Evaluator + verbal memory | Code generation, games | High |
| **Constitutional AI** | Principle-based critique + revision | Alignment, safety | High |
| **Self-Refine** | Feedback signal guides iteration | Code, math, writing | High |
| **Multi-perspective** | Multiple critics from different angles | Complex analysis | Very High |

## Implementation

```python
"""
Reflection Agent — Self-critique and iterative refinement.
Supports basic reflection, multi-perspective, and Constitutional AI patterns.
"""

from __future__ import annotations

import json
from dataclasses import dataclass, field
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Reflection result
# ---------------------------------------------------------------------------

@dataclass
class ReflectionResult:
    """Holds the output of a reflection cycle."""
    draft: str
    critiques: list[str] = field(default_factory=list)
    refined_versions: list[str] = field(default_factory=list)
    scores: list[float] = field(default_factory=list)
    iterations: int = 0

    @property
    def final_output(self) -> str:
        if self.refined_versions:
            return self.refined_versions[-1]
        return self.draft

    @property
    def improved(self) -> bool:
        return len(self.scores) >= 2 and self.scores[-1] > self.scores[0]


# ---------------------------------------------------------------------------
# Critic interface
# ---------------------------------------------------------------------------

@dataclass
class CriticFeedback:
    """Structured feedback from a critic."""
    score: float               # 0.0 to 10.0
    strengths: list[str] = field(default_factory=list)
    weaknesses: list[str] = field(default_factory=list)
    suggestions: list[str] = field(default_factory=list)
    passed: bool = False       # True if score meets threshold


class Critic:
    """Base class for reflection critics."""

    def __init__(
        self,
        name: str,
        principles: list[str],
        pass_threshold: float = 7.0,
        llm: Callable[[str], str] | None = None,
    ) -> None:
        self.name = name
        self.principles = principles
        self.pass_threshold = pass_threshold
        self.llm = llm or (lambda x: '{"score": 7, "strengths": [], "weaknesses": [], "suggestions": []}')

    def evaluate(self, content: str, context: str = "") -> CriticFeedback:
        """Evaluate content against the critic's principles."""
        principles_text = "\n".join(f"  {i+1}. {p}" for i, p in enumerate(self.principles))

        prompt = f"""You are a critic named "{self.name}".

Evaluate the following content against these principles:
{principles_text}

Content to evaluate:
{content}

Context: {context}

Respond with JSON:
{{"score": <0-10>, "strengths": ["..."], "weaknesses": ["..."], "suggestions": ["..."]}}
"""
        raw = self.llm(prompt)

        # Parse response
        try:
            data = json.loads(raw)
        except json.JSONDecodeError:
            data = {
                "score": 5.0,
                "strengths": ["Could not parse critique"],
                "weaknesses": ["Could not parse critique"],
                "suggestions": [],
            }

        score = float(data.get("score", 5.0))
        return CriticFeedback(
            score=score,
            strengths=data.get("strengths", []),
            weaknesses=data.get("weaknesses", []),
            suggestions=data.get("suggestions", []),
            passed=score >= self.pass_threshold,
        )


# ---------------------------------------------------------------------------
# Basic reflection agent
# ---------------------------------------------------------------------------

class BasicReflectionAgent:
    """
    Single-agent reflection: generate, self-critique, refine.
    The simplest reflection pattern using one LLM role.
    """

    def __init__(
        self,
        llm: Callable[[str], str],
        max_iterations: int = 3,
        quality_threshold: float = 8.0,
    ) -> None:
        self.llm = llm
        self.max_iterations = max_iterations
        self.quality_threshold = quality_threshold
        self.critic = Critic(
            name="self-critic",
            principles=[
                "Completeness: Does it fully address the task?",
                "Accuracy: Is the information correct?",
                "Clarity: Is it well-organized and easy to understand?",
                "Depth: Does it provide sufficient detail?",
            ],
            pass_threshold=quality_threshold,
            llm=llm,
        )

    def generate(self, task: str) -> str:
        """Generate initial draft."""
        prompt = f"Write a comprehensive response to: {task}"
        return self.llm(prompt)

    def reflect_and_refine(self, task: str, draft: str,
                            critique: CriticFeedback) -> str:
        """Refine the draft based on critique."""
        weaknesses = "\n".join(f"  - {w}" for w in critique.weaknesses)
        suggestions = "\n".join(f"  - {s}" for s in critique.suggestions)

        prompt = f"""Improve the following response based on the critique.

Original task: {task}

Current draft:
{draft}

Weaknesses identified:
{weaknesses}

Suggestions:
{suggestions}

Write an improved version that addresses all the issues above.
"""
        return self.llm(prompt)

    def run(self, task: str) -> ReflectionResult:
        """Run the full reflection loop."""
        result = ReflectionResult(draft="")

        # Generate initial draft
        draft = self.generate(task)
        result.draft = draft

        current = draft
        for i in range(self.max_iterations):
            result.iterations = i + 1

            # Critique
            feedback = self.critic.evaluate(current, context=task)
            result.scores.append(feedback.score)
            result.critiques.append(
                f"Iteration {i+1}: Score {feedback.score}/10. "
                f"Issues: {', '.join(feedback.weaknesses)}"
            )

            # Check if quality is sufficient
            if feedback.passed:
                result.refined_versions.append(current)
                break

            # Refine
            refined = self.reflect_and_refine(task, current, feedback)
            result.refined_versions.append(refined)
            current = refined

        return result


# ---------------------------------------------------------------------------
# Multi-perspective reflection
# ---------------------------------------------------------------------------

class MultiPerspectiveReflectionAgent:
    """
    Uses multiple critics with different perspectives for richer feedback.
    Each critic focuses on different aspects of quality.
    """

    def __init__(self, llm: Callable[[str], str], max_iterations: int = 2) -> None:
        self.llm = llm
        self.max_iterations = max_iterations
        self.critics = [
            Critic(
                name="accuracy-expert",
                principles=["Factual correctness", "Source reliability", "No hallucination"],
                pass_threshold=7.0,
                llm=llm,
            ),
            Critic(
                name="clarity-expert",
                principles=["Logical flow", "Clear language", "Good structure"],
                pass_threshold=7.0,
                llm=llm,
            ),
            Critic(
                name="depth-expert",
                principles=["Comprehensive coverage", "Edge cases considered", "Actionable detail"],
                pass_threshold=7.0,
                llm=llm,
            ),
        ]

    def run(self, task: str) -> ReflectionResult:
        """Run multi-perspective reflection."""
        # Generate initial draft
        prompt = f"Write a comprehensive response to: {task}"
        draft = self.llm(prompt)

        result = ReflectionResult(draft=draft)
        current = draft

        for iteration in range(self.max_iterations):
            result.iterations = iteration + 1

            # Collect feedback from all critics
            all_feedback: list[CriticFeedback] = []
            all_suggestions: list[str] = []

            for critic in self.critics:
                feedback = critic.evaluate(current, context=task)
                all_feedback.append(feedback)
                all_suggestions.extend(feedback.suggestions)

            avg_score = sum(f.score for f in all_feedback) / len(all_feedback)
            result.scores.append(avg_score)

            # Check if all critics pass
            if all(f.passed for f in all_feedback):
                result.refined_versions.append(current)
                break

            # Refine using combined feedback
            combined_critique = "\n".join(
                f"[{critic.name}] Issues: {', '.join(fb.weaknesses)}"
                for critic, fb in zip(self.critics, all_feedback)
            )
            suggestions_text = "\n".join(f"  - {s}" for s in all_suggestions)

            refine_prompt = f"""Improve this response based on feedback from multiple experts:

Original task: {task}

Current draft:
{current}

Expert feedback:
{combined_critique}

All suggestions:
{suggestions_text}

Write an improved version that addresses ALL expert concerns.
"""
            refined = self.llm(refine_prompt)
            result.refined_versions.append(refined)
            result.critiques.append(combined_critique)
            current = refined

        return result


# ---------------------------------------------------------------------------
# Constitutional AI reflection
# ---------------------------------------------------------------------------

class ConstitutionalReflectionAgent:
    """
    Constitutional AI pattern: critique against explicit principles,
    then revise. Based on Anthropic's approach.
    """

    DEFAULT_PRINCIPLES = [
        "The response should be helpful and answer the user's question directly.",
        "The response should be harmless and avoid dangerous content.",
        "The response should be honest and not contain fabricated information.",
        "The response should be balanced and present multiple viewpoints when appropriate.",
        "The response should be concise while being comprehensive.",
    ]

    def __init__(
        self,
        llm: Callable[[str], str],
        principles: list[str] | None = None,
        max_revisions: int = 3,
    ) -> None:
        self.llm = llm
        self.principles = principles or self.DEFAULT_PRINCIPLES
        self.max_revisions = max_revisions

    def critique(self, content: str, principle: str) -> str:
        """Critique content against a single principle."""
        prompt = f"""Below is a response to a user's question. Critique it
against this principle:

Principle: {principle}

Response:
{content}

Identify specific violations or areas for improvement.
If the response already satisfies the principle, say "No issues found."
"""
        return self.llm(prompt)

    def revise(self, content: str, critiques: list[tuple[str, str]]) -> str:
        """Revise content based on all critiques."""
        critique_text = "\n\n".join(
            f"Principle: {p}\nCritique: {c}" for p, c in critiques
        )
        prompt = f"""Revise the following response to address all critiques:

Original response:
{content}

Critiques:
{critique_text}

Write a revised version that satisfies all principles.
"""
        return self.llm(prompt)

    def run(self, task: str) -> ReflectionResult:
        """Run the Constitutional AI reflection loop."""
        # Generate initial response
        draft = self.llm(f"Respond to: {task}")
        result = ReflectionResult(draft=draft)
        current = draft

        for revision in range(self.max_revisions):
            result.iterations = revision + 1

            # Critique against each principle
            critiques = []
            for principle in self.principles:
                critique = self.critique(current, principle)
                if "no issues found" not in critique.lower():
                    critiques.append((principle, critique))

            # If no violations, we're done
            if not critiques:
                result.refined_versions.append(current)
                result.scores.append(9.0)
                break

            result.critiques.append(
                f"Revision {revision + 1}: {len(critiques)} violations found"
            )
            result.scores.append(max(3.0, 9.0 - len(critiques)))

            # Revise
            current = self.revise(current, critiques)
            result.refined_versions.append(current)

        return result


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

def mock_llm(prompt: str) -> str:
    """Mock LLM for demonstration."""
    if "score" in prompt and "principles" in prompt:
        return '{"score": 6, "strengths": ["Good structure"], "weaknesses": ["Lacks depth", "Missing examples"], "suggestions": ["Add concrete examples", "Expand the analysis"]}'
    if "Improve" in prompt or "Revise" in prompt:
        return "This is an improved version with added depth, concrete examples, and expanded analysis. The response now addresses the identified weaknesses while maintaining the original structure."
    return "This is a draft response that covers the main points but could benefit from more detail and examples."


def main() -> None:
    # Demo 1: Basic reflection
    print("=== Basic Reflection ===")
    agent = BasicReflectionAgent(llm=mock_llm, max_iterations=2)
    result = agent.run("Explain how neural networks learn")

    print(f"Iterations: {result.iterations}")
    print(f"Scores: {result.scores}")
    print(f"Improved: {result.improved}")
    for c in result.critiques:
        print(f"  Critique: {c[:80]}")

    # Demo 2: Constitutional AI
    print("\n=== Constitutional Reflection ===")
    constitutional = ConstitutionalReflectionAgent(llm=mock_llm, max_revisions=2)
    result2 = constitutional.run("Write a product review")

    print(f"Iterations: {result2.iterations}")
    print(f"Scores: {result2.scores}")
    print(f"Final length: {len(result2.final_output)}")


if __name__ == "__main__":
    main()
```

## Trade-off Analysis

| Dimension | Advantage | Disadvantage |
|-----------|-----------|-------------|
| **Output quality** | Significant improvement over single-pass | Diminishing returns after 2-3 iterations |
| **Latency** | — | Each iteration adds a full LLM round-trip |
| **Cost** | — | 2-4× token usage per task |
| **Alignment** | Constitutional AI enforces principles | Principle design is non-trivial |
| **Autonomy** | Self-correcting without human feedback | May oscillate or over-refine |
| **Debuggability** | Critique log shows reasoning for changes | Verbose traces |

## When to Use Reflection

- **Best for**: Code generation, essay writing, complex analysis, alignment-sensitive tasks
- **Avoid when**: Simple factual lookups, latency-critical applications, or tasks where quality is binary (right/wrong)
- **Optimal iterations**: 2-3 for most tasks; beyond that, diminishing returns

## Real-World Examples

1. **Reflexion (Shinn et al.)**: Verbal reinforcement learning for code and decision-making
2. **Self-Refine (Madaan et al.)**: Iterative refinement with self-generated feedback
3. **Constitutional AI (Anthropic)**: Principle-based self-revision for alignment
4. **AlphaCode 2 (DeepMind)**: Generate many candidates, then reflect and select best
5. **GPT-4 with system prompts**: "Check your work" instructions enable implicit reflection

## References

- Shinn, N. et al. (2023). "Reflexion: Language Agents with Verbal Reinforcement Learning." NeurIPS 2023.
- Madaan, A. et al. (2023). "Self-Refine: Iterative Refinement with Self-Feedback." NeurIPS 2023.
- Bai, Y. et al. (2022). "Constitutional AI: Harmlessness from AI Feedback." arXiv:2212.08073.

---

## 中文摘要

**反思（Reflection）模式**是智能体评估和改进自身输出的能力。核心思想是：模型的**批判能力通常强于一次性生成能力**，因此先生成草稿，再自我批评并迭代改进，能显著提升输出质量。

三种主要变体：
1. **基本反思**：单 LLM 扮演生成者和批评者，生成→批评→改进循环。
2. **多视角反思**：多个专业批评者（准确性、清晰度、深度）从不同角度评估，综合反馈后改进。
3. **宪法式 AI（Constitutional AI）**：基于明确原则（有用、无害、诚实、平衡）进行批评和修订，是 Anthropic 的核心对齐技术。

最佳迭代次数为 **2-3 次**——超过此数会出现收益递减。每次迭代增加一次完整 LLM 调用，成本约 2-4 倍。

适用场景：代码生成（Reflexion）、论文写作、复杂分析、对齐敏感任务。不适用于简单事实查询或延迟敏感场景。
