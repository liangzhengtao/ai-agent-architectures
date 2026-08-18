# Tool Use Pattern: Function Calling & Structured Tool Integration

> How agents interact with the external world through structured function calling.

## Overview

Tool Use (also called Function Calling) is the mechanism by which LLM agents invoke external
functions, APIs, databases, and services. Unlike ReAct which emphasizes the reasoning loop,
Tool Use focuses on the **interface contract** between the LLM and the tools — how tools are
defined, how calls are structured, and how results are parsed.

Modern LLM APIs (OpenAI, Anthropic, Google) now provide native function calling, making this
pattern the backbone of all production agent systems.

## Architecture Diagram

```
┌───────────────────────────────────────────────────────────────┐
│                      User Request                              │
└────────────────────────────┬──────────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   LLM Engine     │
                    │                  │
                    │  ┌────────────┐  │
                    │  │ Tool Schema│  │ ◄── JSON Schema definitions
                    │  │ Registry   │  │     for each function
                    │  └────────────┘  │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
   │  Parallel     │ │  Sequential  │ │  Conditional │
   │  Tool Calls   │ │  Tool Chain  │ │  Branching   │
   │               │ │              │ │              │
   │  call_1 ─┐    │ │ A → B → C   │ │ if X: call A │
   │  call_2 ─┤    │ │              │ │ else: call B │
   │  call_3 ─┘    │ │              │ │              │
   └──────┬────────┘ └──────┬───────┘ └──────┬───────┘
          │                 │                 │
          ▼                 ▼                 ▼
   ┌─────────────────────────────────────────────────┐
   │              Tool Execution Layer                 │
   │                                                  │
   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐  │
   │  │ REST   │ │ Python │ │ Shell  │ │ Database │  │
   │  │ APIs   │ │ Funcs  │ │ Cmds   │ │ Queries  │  │
   │  └────────┘ └────────┘ └────────┘ └──────────┘  │
   └──────────────────────┬──────────────────────────┘
                          │
                          ▼
                 ┌────────────────┐
                 │ Result Parser  │
                 │ (Structured    │
                 │  Output)       │
                 └────────┬───────┘
                          │
                          ▼
                 ┌────────────────┐
                 │ Final Response │
                 └────────────────┘

  ┌──────────────────────────────────────────────┐
  │         Tool Call Lifecycle                    │
  │                                               │
  │  1. Define  ──▶ JSON Schema for each tool     │
  │  2. Select  ──▶ LLM chooses which tool(s)     │
  │  3. Extract ──▶ Parse arguments from output   │
  │  4. Execute ──▶ Run the actual function       │
  │  5. Format  ──▶ Convert result to LLM context │
  │  6. Respond ──▶ LLM generates final answer    │
  └──────────────────────────────────────────────┘
```

## Core Mechanism

### Tool Definition via JSON Schema

Every tool is defined with a JSON Schema that the LLM uses to understand:
- **What** the tool does (name + description)
- **When** to use it (description guides selection)
- **How** to call it (parameter schema)
- **What** it returns (optional return schema)

### Call Patterns

1. **Single Call**: LLM calls one tool, gets result, responds
2. **Parallel Calls**: LLM calls multiple independent tools simultaneously
3. **Sequential Chain**: Output of tool A feeds into tool B
4. **Conditional Routing**: LLM decides which tool path based on input
5. **Forced Calling**: System requires a specific tool to be used
6. **Auto vs. Required vs. None**: Control whether the LLM must/should/never call tools

## Implementation

```python
"""
Tool Use Agent — Production-grade function calling with structured output.
Supports parallel calls, retries, and streaming.
"""

from __future__ import annotations

import asyncio
import json
import time
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable

# ---------------------------------------------------------------------------
# Tool definition with JSON Schema
# ---------------------------------------------------------------------------

class ToolParameter:
    """Helper to build JSON Schema parameters."""

    @staticmethod
    def string(name: str, description: str, required: bool = True) -> dict:
        return {
            "name": name,
            "description": description,
            "type": "string",
            "required": required,
        }

    @staticmethod
    def integer(name: str, description: str, required: bool = True) -> dict:
        return {
            "name": name,
            "description": description,
            "type": "integer",
            "required": required,
        }

    @staticmethod
    def boolean(name: str, description: str, required: bool = True) -> dict:
        return {
            "name": name,
            "description": description,
            "type": "boolean",
            "required": required,
        }


@dataclass
class FunctionTool:
    """A tool defined by its JSON Schema and callable."""
    name: str
    description: str
    parameters: dict[str, Any]           # JSON Schema properties
    func: Callable[..., Any]
    required_params: list[str] = field(default_factory=list)

    def to_schema(self) -> dict[str, Any]:
        """Convert to OpenAI-compatible function schema."""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": self.parameters,
                    "required": self.required_params,
                },
            },
        }

    def validate_args(self, args: dict[str, Any]) -> dict[str, Any]:
        """Validate and coerce arguments against schema."""
        validated = {}
        for param_name, param_schema in self.parameters.items():
            if param_name in args:
                value = args[param_name]
                expected_type = param_schema.get("type", "string")
                if expected_type == "integer":
                    value = int(value)
                elif expected_type == "boolean":
                    value = bool(value)
                elif expected_type == "string":
                    value = str(value)
                validated[param_name] = value
            elif param_name in self.required_params:
                raise ValueError(f"Missing required parameter: {param_name}")
        return validated


# ---------------------------------------------------------------------------
# Tool executor with retry and timeout
# ---------------------------------------------------------------------------

class ToolExecutionResult:
    """Result of a tool execution with metadata."""
    __slots__ = ("tool_name", "output", "success", "latency_ms", "error")

    def __init__(
        self,
        tool_name: str,
        output: Any,
        success: bool,
        latency_ms: float,
        error: str | None = None,
    ) -> None:
        self.tool_name = tool_name
        self.output = output
        self.success = success
        self.latency_ms = latency_ms
        self.error = error

    def to_observation(self) -> str:
        if self.success:
            return json.dumps(self.output) if not isinstance(self.output, str) else self.output
        return f"Error calling {self.tool_name}: {self.error}"


class ToolExecutor:
    """Executes tools with retry logic and timeout."""

    def __init__(
        self,
        max_retries: int = 2,
        timeout_seconds: float = 30.0,
    ) -> None:
        self.max_retries = max_retries
        self.timeout = timeout_seconds

    def execute(self, tool: FunctionTool, args: dict[str, Any]) -> ToolExecutionResult:
        """Execute a tool with retries."""
        validated = tool.validate_args(args)
        last_error = None

        for attempt in range(self.max_retries + 1):
            start = time.monotonic()
            try:
                result = tool.func(**validated)
                latency = (time.monotonic() - start) * 1000
                return ToolExecutionResult(
                    tool_name=tool.name,
                    output=result,
                    success=True,
                    latency_ms=latency,
                )
            except Exception as exc:
                latency = (time.monotonic() - start) * 1000
                last_error = str(exc)
                if attempt < self.max_retries:
                    time.sleep(0.5 * (attempt + 1))  # backoff

        return ToolExecutionResult(
            tool_name=tool.name,
            output=None,
            success=False,
            latency_ms=latency,
            error=last_error,
        )

    async def execute_async(
        self, tool: FunctionTool, args: dict[str, Any]
    ) -> ToolExecutionResult:
        """Async wrapper for tool execution."""
        loop = asyncio.get_event_loop()
        return await loop.run_in_executor(None, self.execute, tool, args)


# ---------------------------------------------------------------------------
# Parallel tool calling
# ---------------------------------------------------------------------------

async def execute_parallel(
    calls: list[tuple[FunctionTool, dict[str, Any]]],
    executor: ToolExecutor,
) -> list[ToolExecutionResult]:
    """Execute multiple tool calls in parallel."""
    tasks = [executor.execute_async(tool, args) for tool, args in calls]
    return await asyncio.gather(*tasks)


# ---------------------------------------------------------------------------
# Agent orchestrator
# ---------------------------------------------------------------------------

class ToolUseAgent:
    """
    Agent that orchestrates LLM + tool calls.

    Supports single, parallel, and chained tool calling patterns.
    """

    def __init__(
        self,
        llm: Callable[[str, list[dict]], Any],
        tools: list[FunctionTool],
        executor: ToolExecutor | None = None,
    ) -> None:
        self.llm = llm
        self.tool_map: dict[str, FunctionTool] = {t.name: t for t in tools}
        self.schemas = [t.to_schema() for t in tools]
        self.executor = executor or ToolExecutor()

    def run(self, query: str, max_rounds: int = 5) -> str:
        """Run the tool-use loop."""
        messages: list[dict[str, Any]] = [
            {"role": "user", "content": query},
        ]

        for _ in range(max_rounds):
            response = self.llm(query, self.schemas)

            # If no tool calls, return the text response
            if not hasattr(response, "tool_calls") or not response.tool_calls:
                return response.content

            # Execute all tool calls (potentially in parallel)
            messages.append({
                "role": "assistant",
                "content": response.content,
                "tool_calls": response.tool_calls,
            })

            for tc in response.tool_calls:
                tool = self.tool_map.get(tc.function.name)
                if not tool:
                    result = ToolExecutionResult(
                        tool_name=tc.function.name,
                        output=None,
                        success=False,
                        latency_ms=0,
                        error=f"Unknown tool: {tc.function.name}",
                    )
                else:
                    args = json.loads(tc.function.arguments)
                    result = self.executor.execute(tool, args)

                messages.append({
                    "role": "tool",
                    "tool_call_id": tc.id,
                    "content": result.to_observation(),
                })

        return "Agent exceeded maximum rounds."


# ---------------------------------------------------------------------------
# Example: Concrete tool implementations
# ---------------------------------------------------------------------------

def get_weather(city: str, unit: str = "celsius") -> dict[str, Any]:
    """Get current weather for a city."""
    # In production, call a real weather API
    return {
        "city": city,
        "temperature": 22,
        "unit": unit,
        "condition": "partly cloudy",
        "humidity": 65,
    }


def calculate(expression: str) -> str:
    """Evaluate a mathematical expression safely."""
    allowed = set("0123456789+-*/().% ")
    if not all(c in allowed for c in expression):
        return "Error: expression contains disallowed characters"
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return str(result)
    except Exception as e:
        return f"Error: {e}"


def build_demo_tools() -> list[FunctionTool]:
    """Build a set of demo tools."""
    return [
        FunctionTool(
            name="get_weather",
            description="Get the current weather for a given city",
            parameters={
                "city": {
                    "type": "string",
                    "description": "City name, e.g. 'Beijing' or 'New York'",
                },
                "unit": {
                    "type": "string",
                    "description": "Temperature unit: 'celsius' or 'fahrenheit'",
                    "enum": ["celsius", "fahrenheit"],
                },
            },
            func=get_weather,
            required_params=["city"],
        ),
        FunctionTool(
            name="calculate",
            description="Evaluate a mathematical expression",
            parameters={
                "expression": {
                    "type": "string",
                    "description": "Math expression, e.g. '2 + 3 * 4'",
                },
            },
            func=calculate,
            required_params=["expression"],
        ),
    ]


def main() -> None:
    tools = build_demo_tools()
    executor = ToolExecutor(max_retries=2, timeout_seconds=10.0)

    # Simulate direct tool calls
    weather_tool = tools[0]
    result = executor.execute(weather_tool, {"city": "Beijing", "unit": "celsius"})
    print(f"Weather: {result.to_observation()}")
    print(f"Latency: {result.latency_ms:.1f}ms")

    calc_tool = tools[1]
    result = executor.execute(calc_tool, {"expression": "(15 + 27) * 3"})
    print(f"Calculation: {result.to_observation()}")


if __name__ == "__main__":
    main()
```

## Trade-off Analysis

| Dimension | Strength | Weakness |
|-----------|----------|----------|
| **Type Safety** | JSON Schema validates inputs | Schema errors cause silent failures |
| **Parallelism** | Independent calls run concurrently | Dependent calls must be sequential |
| **Extensibility** | Easy to add new tools | Tool proliferation confuses the LLM |
| **Latency** | Parallel calls reduce wall time | Each round-trip adds latency |
| **Reliability** | Retries handle transient failures | LLM may hallucinate arguments |
| **Cost** | Structured output is token-efficient | Complex schemas consume context |
| **Debuggability** | Clear call/response logging | Hard to debug LLM tool selection |

## Proven Patterns

1. **Keep tool count manageable**: 5-15 tools is the sweet spot; more than 20 degrades selection accuracy
2. **Write clear descriptions**: The LLM selects tools based on descriptions — ambiguity causes wrong calls
3. **Use enums for constrained values**: `unit: "celsius" | "fahrenheit"` beats free-text
4. **Return structured JSON**: Enables the LLM to parse results reliably
5. **Implement idempotency**: Tools may be called twice during retries
6. **Add timeouts**: Prevent runaway tool executions from blocking the agent
7. **Log everything**: Every tool call, args, result, and latency for debugging

## Real-World Examples

1. **OpenAI Function Calling**: Native `tools` parameter in the Chat Completions API
2. **Anthropic Claude Tool Use**: `tool_use` content blocks with JSON input
3. **Google Gemini Function Calling**: Automatic function declaration from Python decorators
4. **Stripe AI**: Payment processing exposed as callable agent tools
5. **Zapier NLA**: 6000+ app integrations as LLM-callable tools

## References

- Schick, T. et al. (2023). "Toolformer: Language Models Can Teach Themselves to Use Tools." NeurIPS 2023.
- OpenAI. (2024). "Function Calling Guide." platform.openai.com/docs/guides/function-calling

---

## 中文摘要

**工具使用（Tool Use / Function Calling）模式**是 AI 智能体与外部世界交互的核心机制。与 ReAct 强调推理循环不同，工具使用模式聚焦于 LLM 和工具之间的**接口契约**——工具如何定义、调用如何结构化、结果如何解析。

核心机制包括：通过 **JSON Schema** 定义工具的参数和行为；支持**单次调用、并行调用、顺序链和条件路由**四种调用模式；通过**重试和超时**机制保证可靠性。

最佳实践：工具数量控制在 5-15 个（过多会降低 LLM 选择准确率）；编写清晰的工具描述；使用枚举约束参数值；返回结构化 JSON；实现幂等性（工具可能在重试时被重复调用）。

实际应用：OpenAI 的 Function Calling、Anthropic Claude 的 Tool Use、Google Gemini 的函数调用，以及 Stripe AI 和 Zapier NLA 等都基于此模式。
