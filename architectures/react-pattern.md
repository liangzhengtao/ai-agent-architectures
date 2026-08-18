# ReAct Pattern: Reasoning + Acting

> The foundational agent architecture that interweaves reasoning traces with action execution.

## Overview

ReAct (Yao et al., 2023) is the seminal pattern that combines chain-of-thought reasoning with
tool use in an interleaved loop. Instead of reasoning first then acting (or acting without
reasoning), ReAct agents alternate between **Thought**, **Action**, and **Observation** steps,
making the reasoning process transparent and debuggable.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│                    User Query                        │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   LLM Backbone  │
              │  (GPT-4, etc.)  │
              └────────┬────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
  ┌───────────┐  ┌───────────┐  ┌───────────┐
  │  Thought   │  │  Action   │  │Observation │
  │ (Reasoning)│──▶│(Tool Call)│──▶│ (Result)   │
  └───────────┘  └─────┬─────┘  └─────┬──────┘
        ▲              │              │
        │              ▼              │
        │        ┌───────────┐       │
        │        │   Tools    │       │
        │        │ ┌───────┐ │       │
        │        │ │Search │ │       │
        │        │ │Calc   │ │       │
        │        │ │Code   │ │       │
        │        │ │API    │ │       │
        │        │ └───────┘ │       │
        │        └───────────┘       │
        │                            │
        └────────────────────────────┘
              (Loop until answer)

  ┌──────────────────────────────────────┐
  │         Trace Example                 │
  │                                      │
  │  Thought: I need to find the GDP of  │
  │    France in 2025.                   │
  │  Action: search("France GDP 2025")   │
  │  Observation: $3.13 trillion         │
  │  Thought: Now I need to compare it.  │
  │  Action: search("Germany GDP 2025")  │
  │  Observation: $4.59 trillion         │
  │  Thought: I have both numbers.       │
  │  Answer: Germany's GDP exceeds       │
  │    France's by $1.46 trillion.       │
  └──────────────────────────────────────┘
```

## Core Mechanism

The ReAct loop follows a strict alternation:

1. **Thought**: The LLM produces a reasoning step explaining what to do next
2. **Action**: Based on the thought, the agent selects and calls a tool
3. **Observation**: The tool result is fed back into the context
4. Repeat until the agent produces a final **Answer**

The key insight is that interleaving reasoning with actions lets the agent
recover from errors — if an observation is unexpected, the next thought can
adjust the strategy.

## Implementation

```python
"""
ReAct Agent — A minimal but complete implementation.
Demonstrates the Thought → Action → Observation loop.
"""

from __future__ import annotations

import json
import re
from dataclasses import dataclass, field
from typing import Any, Callable

# ---------------------------------------------------------------------------
# Tool infrastructure
# ---------------------------------------------------------------------------

@dataclass
class Tool:
    """A callable tool available to the agent."""
    name: str
    description: str
    func: Callable[..., str]

    def execute(self, **kwargs: Any) -> str:
        return self.func(**kwargs)


@dataclass
class ToolRegistry:
    """Registry of available tools."""
    tools: dict[str, Tool] = field(default_factory=dict)

    def register(self, tool: Tool) -> None:
        self.tools[tool.name] = tool

    def call(self, name: str, args: dict[str, Any]) -> str:
        if name not in self.tools:
            return f"Error: unknown tool '{name}'"
        return self.tools[name].execute(**args)

    def format_descriptions(self) -> str:
        lines = []
        for t in self.tools.values():
            lines.append(f"- {t.name}: {t.description}")
        return "\n".join(lines)


# ---------------------------------------------------------------------------
# ReAct Agent
# ---------------------------------------------------------------------------

@dataclass
class ReActStep:
    """One step in the ReAct trace."""
    step_type: str        # "thought", "action", "observation", "answer"
    content: str
    tool_name: str | None = None
    tool_args: dict[str, Any] | None = None


class ReActAgent:
    """
    ReAct agent that interleaves reasoning and tool use.

    The agent produces a sequence of (Thought, Action, Observation) tuples
    until it has enough information to produce a final Answer.
    """

    def __init__(
        self,
        llm: Callable[[str], str],
        tools: ToolRegistry,
        max_steps: int = 10,
    ) -> None:
        self.llm = llm
        self.tools = tools
        self.max_steps = max_steps
        self.trace: list[ReActStep] = []

    def _build_prompt(self, query: str) -> str:
        """Construct the ReAct prompt with tool descriptions and trace."""
        tool_desc = self.tools.format_descriptions()
        trace_text = ""
        for step in self.trace:
            if step.step_type == "thought":
                trace_text += f"Thought: {step.content}\n"
            elif step.step_type == "action":
                args_str = json.dumps(step.tool_args or {})
                trace_text += f"Action: {step.tool_name}({args_str})\n"
            elif step.step_type == "observation":
                trace_text += f"Observation: {step.content}\n"
            elif step.step_type == "answer":
                trace_text += f"Answer: {step.content}\n"

        return f"""You are a ReAct agent. Solve the task step by step.

Available tools:
{tool_desc}

Respond with EXACTLY ONE of:
  Thought: <your reasoning>
  Action: <tool_name>(<json_args>)
  Answer: <final answer>

{trace_text}Question: {query}
"""

    def _parse_response(self, text: str) -> ReActStep:
        """Parse the LLM output into a structured step."""
        text = text.strip()

        # Check for final answer
        answer_match = re.match(r"Answer:\s*(.*)", text, re.DOTALL)
        if answer_match:
            return ReActStep(step_type="answer", content=answer_match.group(1).strip())

        # Check for thought
        thought_match = re.match(r"Thought:\s*(.*)", text, re.DOTALL)
        if thought_match:
            return ReActStep(step_type="thought", content=thought_match.group(1).strip())

        # Check for action
        action_match = re.match(
            r"Action:\s*(\w+)\s*\((.*)\)", text, re.DOTALL
        )
        if action_match:
            tool_name = action_match.group(1)
            try:
                tool_args = json.loads(action_match.group(2))
            except json.JSONDecodeError:
                tool_args = {"query": action_match.group(2).strip().strip('"')}
            return ReActStep(
                step_type="action",
                content=text,
                tool_name=tool_name,
                tool_args=tool_args,
            )

        # Fallback: treat as thought
        return ReActStep(step_type="thought", content=text)

    def run(self, query: str) -> str:
        """Execute the ReAct loop and return the final answer."""
        self.trace.clear()

        for _ in range(self.max_steps):
            # 1. Generate next step from LLM
            prompt = self._build_prompt(query)
            raw = self.llm(prompt)
            step = self._parse_response(raw)
            self.trace.append(step)

            # 2. If answer, return it
            if step.step_type == "answer":
                return step.content

            # 3. If action, execute tool and record observation
            if step.step_type == "action" and step.tool_name:
                result = self.tools.call(step.tool_name, step.tool_args or {})
                obs = ReActStep(step_type="observation", content=result)
                self.trace.append(obs)

        return "Agent reached max steps without finding an answer."


# ---------------------------------------------------------------------------
# Example usage with mock LLM
# ---------------------------------------------------------------------------

def mock_llm(prompt: str) -> str:
    """Mock LLM that follows the ReAct pattern for demonstration."""
    if "France GDP" not in prompt and "Question" in prompt:
        return 'Thought: I need to find the GDP of France in 2025.'
    if "Observation:" not in prompt or prompt.count("Observation:") < 2:
        return 'Action: search({"query": "France GDP 2025"})'
    return 'Answer: The GDP of France in 2025 is approximately $3.13 trillion.'


def search_tool(query: str) -> str:
    """Mock search tool."""
    if "France GDP" in query:
        return "France GDP in 2025: $3.13 trillion (nominal)"
    return f"No results for: {query}"


def main() -> None:
    registry = ToolRegistry()
    registry.register(Tool(
        name="search",
        description="Search for factual information",
        func=search_tool,
    ))

    agent = ReActAgent(llm=mock_llm, tools=registry)
    answer = agent.run("What is the GDP of France in 2025?")

    print("=== ReAct Trace ===")
    for step in agent.trace:
        print(f"  [{step.step_type.upper()}] {step.content[:80]}")
    print(f"\nFinal Answer: {answer}")


if __name__ == "__main__":
    main()
```

## Trade-off Analysis

| Dimension | ReAct Advantage | ReAct Limitation |
|-----------|----------------|------------------|
| **Transparency** | Full reasoning trace visible | Trace can be verbose and costly |
| **Error Recovery** | Can adjust mid-execution | May enter reasoning loops |
| **Latency** | — | Multiple LLM calls per query |
| **Cost** | — | Token usage scales with steps |
| **Accuracy** | Outperforms chain-of-thought on knowledge tasks | Depends heavily on tool quality |
| **Simplicity** | Easy to implement and debug | Prompt engineering is still needed |
| **Composability** | Tools are pluggable | No built-in planning horizon |

## When to Use ReAct

- **Best for**: Tasks requiring factual lookups, multi-hop reasoning, or iterative exploration
- **Avoid when**: Simple single-step tasks (overhead not justified), or latency-sensitive applications
- **Scale consideration**: Works well for 2-8 step tasks; beyond that, consider Planning patterns

## Real-World Examples

1. **LangChain ReAct Agent**: The default agent type in LangChain implements this pattern with `create_react_agent()`
2. **OpenAI Assistants API**: The tool-calling loop follows the same Thought-Action-Observation structure
3. **Perplexity AI**: Search-augmented generation uses a ReAct-like loop for query decomposition
4. **Claude with tool use**: Anthropic's Claude implements a variant where reasoning is interleaved with tool calls

## References

- Yao, S. et al. (2023). "ReAct: Synergizing Reasoning and Acting in Language Models." ICLR 2023.
- Shinn, N. et al. (2023). "Reflexion: Language Agents with Verbal Reinforcement Learning." NeurIPS 2023.

---

## 中文摘要

**ReAct（推理+行动）模式**是最基础也最重要的智能体架构。它的核心思想是让大语言模型在推理和行动之间交替进行：先用 Thought 步骤进行思考，再用 Action 步骤调用工具，然后将工具返回的 Observation 结果反馈给模型继续推理。

这种模式的优势在于**可解释性强**——每一步推理过程都清晰可见，便于调试和审计。同时，它具备**错误恢复能力**：如果工具返回了意外结果，模型可以在下一个 Thought 中调整策略。

局限性主要在于**延迟和成本**：每个查询可能需要多次 LLM 调用，token 消耗较大。对于简单的单步任务，这种开销并不划算。

典型应用场景包括：多跳事实查询（需要多次搜索并综合信息）、需要实时数据的任务、以及任何需要工具交互的场景。LangChain 的 ReAct Agent、OpenAI 的 Assistants API、以及 Perplexity 的搜索增强生成都是这一模式的实际实现。
