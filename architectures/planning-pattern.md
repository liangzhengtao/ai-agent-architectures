# Planning Pattern: Task Decomposition & Hierarchical Execution

> How agents break complex goals into actionable sub-tasks and execute them systematically.

## Overview

Planning is the ability to decompose a complex goal into a sequence of manageable sub-tasks,
determine dependencies between them, and execute them in the right order. Without planning,
agents are limited to reactive behavior — responding to each input without a global strategy.

Planning patterns draw from classical AI (STRIPS, HTN planning) but adapt them for the
stochastic, open-world nature of LLM agents.

## Architecture Diagram

```
┌───────────────────────────────────────────────────────────────┐
│                    Planning Architecture                        │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐   │
│  │                 Plan Generation (LLM)                   │   │
│  │                                                         │   │
│  │  Input: High-level goal                                 │   │
│  │  Output: Ordered list of sub-tasks with dependencies    │   │
│  │                                                         │   │
│  │  ┌───────────────────────────────────────────────┐     │   │
│  │  │  Goal: "Build a REST API for user management" │     │   │
│  │  │                                               │     │   │
│  │  │  Plan:                                        │     │   │
│  │  │  1. Design data models        [no deps]      │     │   │
│  │  │  2. Create database schema    [depends: 1]   │     │   │
│  │  │  3. Implement CRUD endpoints  [depends: 2]   │     │   │
│  │  │  4. Add authentication        [depends: 3]   │     │   │
│  │  │  5. Write tests               [depends: 3,4] │     │   │
│  │  │  6. Deploy to cloud           [depends: 5]   │     │   │
│  │  └───────────────────────────────────────────────┘     │   │
│  └────────────────────────────────────────────────────────┘   │
│                             │                                  │
│                             ▼                                  │
│  ┌────────────────────────────────────────────────────────┐   │
│  │                 Execution Engine                         │   │
│  │                                                         │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │  Dependency Graph (DAG)                           │  │   │
│  │  │                                                   │  │   │
│  │  │    1 ──▶ 2 ──▶ 3 ──▶ 4 ──┐                       │  │   │
│  │  │                   │       ▼                       │  │   │
│  │  │                   └──▶ 5 ──▶ 6                   │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  │                                                         │   │
│  │  Executor runs tasks respecting dependencies:          │   │
│  │  - Ready tasks (all deps met) run in parallel          │   │
│  │  - Failed tasks trigger re-planning                    │   │
│  │  - Completed results feed into dependent tasks         │   │
│  └────────────────────────────────────────────────────────┘   │
│                             │                                  │
│                             ▼                                  │
│  ┌────────────────────────────────────────────────────────┐   │
│  │              Re-planning Loop                            │   │
│  │                                                         │   │
│  │  Monitor ──▶ Detect deviation ──▶ Re-plan ──▶ Resume   │   │
│  │                                                         │   │
│  │  Triggers: task failure, new information, goal change   │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                │
│  ┌──────────────────────────────────────────────────────┐     │
│  │         Plan-and-Execute vs. ReWOO vs. LATS           │     │
│  │                                                       │     │
│  │  Plan-and-Execute:  Plan first, then execute each     │     │
│  │  ReWOO:            Plan all, execute all, then solve  │     │
│  │  LATS:             Tree search with backtracking      │     │
│  └──────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

## Planning Strategies

| Strategy | How It Works | Pros | Cons |
|----------|-------------|------|------|
| **Plan-and-Execute** | Generate full plan, execute step by step | Simple, predictable | No mid-execution adaptation |
| **ReWOO** | Plan all reasoning, execute all tools, then answer | Efficient (fewer LLM calls) | No error recovery mid-plan |
| **LATS** | Monte Carlo tree search over action space | Handles uncertainty well | Computationally expensive |
| **Dynamic Re-planning** | Re-plan after each step based on results | Adaptive | Higher latency and cost |
| **Hierarchical (HTN)** | Decompose into sub-tasks recursively | Handles complexity | Hard to set right granularity |

## Implementation

```python
"""
Planning Agent — Plan-and-Execute with dependency resolution and re-planning.
Uses a DAG-based task scheduler for parallel execution.
"""

from __future__ import annotations

import asyncio
import time
import uuid
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Task and plan data structures
# ---------------------------------------------------------------------------

class TaskStatus(Enum):
    PENDING = "pending"
    READY = "ready"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"


@dataclass
class Task:
    """A single task in the plan."""
    task_id: str = field(default_factory=lambda: uuid.uuid4().hex[:8])
    description: str = ""
    dependencies: list[str] = field(default_factory=list)  # task_ids
    status: TaskStatus = TaskStatus.PENDING
    result: str = ""
    error: str = ""
    attempts: int = 0
    max_retries: int = 2

    @property
    def is_ready(self) -> bool:
        return self.status == TaskStatus.PENDING and not self.dependencies


@dataclass
class Plan:
    """A complete execution plan with dependency graph."""
    goal: str = ""
    tasks: dict[str, Task] = field(default_factory=dict)
    created_at: float = field(default_factory=time.time)

    def add_task(self, description: str, dependencies: list[str] | None = None) -> Task:
        task = Task(description=description, dependencies=dependencies or [])
        self.tasks[task.task_id] = task
        return task

    def get_ready_tasks(self) -> list[Task]:
        """Get all tasks whose dependencies are met."""
        completed_ids = {
            tid for tid, t in self.tasks.items()
            if t.status in (TaskStatus.COMPLETED, TaskStatus.SKIPPED)
        }
        ready = []
        for task in self.tasks.values():
            if task.status == TaskStatus.PENDING:
                if all(dep in completed_ids for dep in task.dependencies):
                    task.status = TaskStatus.READY
                    ready.append(task)
        return ready

    def is_complete(self) -> bool:
        return all(
            t.status in (TaskStatus.COMPLETED, TaskStatus.FAILED, TaskStatus.SKIPPED)
            for t in self.tasks.values()
        )

    def summary(self) -> str:
        lines = [f"Plan for: {self.goal}", f"Tasks: {len(self.tasks)}", ""]
        for task in self.tasks.values():
            deps = f" (deps: {', '.join(task.dependencies)})" if task.dependencies else ""
            lines.append(f"  [{task.status.value:>9}] {task.description}{deps}")
        return "\n".join(lines)


# ---------------------------------------------------------------------------
# Plan generator (uses LLM to create plans)
# ---------------------------------------------------------------------------

class PlanGenerator:
    """
    Generates execution plans from high-level goals.
    In production, this calls an LLM with planning-specific prompts.
    """

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.llm = llm or self._default_llm

    def _default_llm(self, prompt: str) -> str:
        """Mock LLM for demonstration."""
        return ""

    def generate(self, goal: str) -> Plan:
        """Generate a plan for the given goal."""
        plan = Plan(goal=goal)

        # In production, the LLM generates the task list.
        # Here we demonstrate with a structured decomposition.
        planning_prompt = f"""You are a planning agent. Decompose the following goal
into an ordered list of sub-tasks with dependencies.

Goal: {goal}

Output a JSON array of tasks:
[{{"description": "...", "dependencies": ["task_index", ...]}}]

Rules:
- Each task should be concrete and actionable
- Dependencies reference other task indices (0-based)
- Order from independent tasks to dependent tasks
"""

        # Simulate LLM plan generation
        plan = self._simulate_plan(goal)
        return plan

    def _simulate_plan(self, goal: str) -> Plan:
        """Generate a sample plan for demonstration."""
        plan = Plan(goal=goal)

        t1 = plan.add_task("Research and gather requirements")
        t2 = plan.add_task("Design system architecture", dependencies=[t1.task_id])
        t3 = plan.add_task("Implement core components", dependencies=[t2.task_id])
        t4 = plan.add_task("Write tests", dependencies=[t3.task_id])
        t5 = plan.add_task("Write documentation", dependencies=[t2.task_id])
        t6 = plan.add_task("Integration testing", dependencies=[t3.task_id, t4.task_id])
        t7 = plan.add_task("Deploy and verify", dependencies=[t5.task_id, t6.task_id])

        return plan


# ---------------------------------------------------------------------------
# Task executor
# ---------------------------------------------------------------------------

class TaskExecutor:
    """Executes individual tasks using tools and LLM."""

    def __init__(
        self,
        llm: Callable[[str], str] | None = None,
        tools: dict[str, Callable[..., str]] | None = None,
    ) -> None:
        self.llm = llm or (lambda x: f"Executed: {x[:50]}...")
        self.tools = tools or {}

    async def execute(self, task: Task, context: dict[str, str]) -> str:
        """Execute a single task with context from completed dependencies."""
        task.status = TaskStatus.RUNNING
        task.attempts += 1

        try:
            # Build context from dependencies
            dep_results = "\n".join(
                f"- {ctx}" for ctx in context.values()
            )

            prompt = f"""Execute this task:
Task: {task.description}
Context from previous steps:
{dep_results}

Provide the result of this task."""

            result = self.llm(prompt)
            task.status = TaskStatus.COMPLETED
            task.result = result
            return result

        except Exception as exc:
            task.error = str(exc)
            if task.attempts < task.max_retries:
                task.status = TaskStatus.PENDING  # retry
                return ""
            task.status = TaskStatus.FAILED
            return ""


# ---------------------------------------------------------------------------
# Plan executor (DAG scheduler)
# ---------------------------------------------------------------------------

class PlanExecutor:
    """
    Executes a plan by respecting the dependency DAG.
    Runs independent tasks in parallel.
    """

    def __init__(self, task_executor: TaskExecutor) -> None:
        self.executor = task_executor

    async def execute_plan(self, plan: Plan) -> dict[str, str]:
        """Execute all tasks in the plan respecting dependencies."""
        results: dict[str, str] = {}
        max_iterations = len(plan.tasks) * 2  # safety limit
        iteration = 0

        while not plan.is_complete() and iteration < max_iterations:
            iteration += 1
            ready = plan.get_ready_tasks()

            if not ready:
                # Check if we're stuck
                pending = [t for t in plan.tasks.values() if t.status == TaskStatus.PENDING]
                if pending:
                    # Force-skip blocked tasks
                    for t in pending:
                        t.status = TaskStatus.SKIPPED
                        t.error = "Blocked by failed dependencies"
                break

            # Execute ready tasks in parallel
            tasks_with_context = []
            for task in ready:
                context = {
                    dep_id: plan.tasks[dep_id].result
                    for dep_id in task.dependencies
                    if dep_id in plan.tasks
                    and plan.tasks[dep_id].status == TaskStatus.COMPLETED
                }
                tasks_with_context.append((task, context))

            execution_tasks = [
                self.executor.execute(task, ctx)
                for task, ctx in tasks_with_context
            ]
            task_results = await asyncio.gather(*execution_tasks)

            for (task, _), result in zip(tasks_with_context, task_results):
                if result:
                    results[task.task_id] = result

        return results


# ---------------------------------------------------------------------------
# Re-planner
# ---------------------------------------------------------------------------

class RePlanner:
    """
    Monitors plan execution and re-plans when things go wrong.
    """

    def __init__(self, plan_generator: PlanGenerator) -> None:
        self.generator = plan_generator

    def should_replan(self, plan: Plan) -> bool:
        """Check if re-planning is needed."""
        failed = [t for t in plan.tasks.values() if t.status == TaskStatus.FAILED]
        return len(failed) > 0

    def replan(self, original_plan: Plan, completed_results: dict[str, str]) -> Plan:
        """
        Generate a new plan based on current progress.
        Only re-plans the remaining tasks, keeping completed ones.
        """
        failed_tasks = [
            t for t in original_plan.tasks.values()
            if t.status == TaskStatus.FAILED
        ]

        # Build a summary of what's been done and what failed
        completed_summary = "\n".join(
            f"- DONE: {original_plan.tasks[tid].description}"
            for tid in completed_results
            if tid in original_plan.tasks
        )
        failed_summary = "\n".join(
            f"- FAILED: {t.description} (error: {t.error})"
            for t in failed_tasks
        )

        replan_goal = f"""Continue working on: {original_plan.goal}

Completed so far:
{completed_summary}

Failed tasks:
{failed_summary}

Create a plan for the remaining work, potentially with alternative approaches for failed tasks."""

        # In production, this calls the LLM with the replan prompt
        # Here we create a simple recovery plan
        new_plan = Plan(goal=original_plan.goal)
        for task in original_plan.tasks.values():
            if task.status == TaskStatus.COMPLETED:
                new_plan.tasks[task.task_id] = task
            elif task.status == TaskStatus.FAILED:
                retry_task = new_plan.add_task(
                    f"[RETRY] {task.description}",
                    dependencies=task.dependencies,
                )
                retry_task.attempts = 0

        return new_plan


# ---------------------------------------------------------------------------
# Full planning agent
# ---------------------------------------------------------------------------

class PlanningAgent:
    """
    Complete planning agent that generates, executes, and re-plans.
    """

    def __init__(self) -> None:
        self.generator = PlanGenerator()
        self.executor = TaskExecutor()
        self.plan_executor = PlanExecutor(self.executor)
        self.replanner = RePlanner(self.generator)

    async def run(self, goal: str, max_replans: int = 2) -> str:
        """Execute a goal with automatic planning and re-planning."""
        # Step 1: Generate initial plan
        plan = self.generator.generate(goal)
        print("=== Initial Plan ===")
        print(plan.summary())
        print()

        # Step 2: Execute
        for replan_round in range(max_replans + 1):
            results = await self.plan_executor.execute_plan(plan)

            # Step 3: Check if re-planning needed
            if not self.replanner.should_replan(plan):
                break

            if replan_round < max_replans:
                print(f"\n=== Re-planning (round {replan_round + 1}) ===")
                plan = self.replanner.replan(plan, results)
                print(plan.summary())

        # Step 3: Summarize results
        summary = [f"Goal: {goal}", f"Status: {'Complete' if plan.is_complete() else 'Partial'}", ""]
        for task in plan.tasks.values():
            icon = "✓" if task.status == TaskStatus.COMPLETED else "✗"
            summary.append(f"  {icon} {task.description}: {task.result[:80]}")

        return "\n".join(summary)


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

async def main() -> None:
    agent = PlanningAgent()
    result = await agent.run("Build a rate limiter API middleware with Redis")
    print("\n=== Final Result ===")
    print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

## Trade-off Analysis

| Dimension | Advantage | Disadvantage |
|-----------|-----------|-------------|
| **Complexity handling** | Breaks hard problems into manageable pieces | Overhead of plan generation |
| **Parallelism** | DAG enables concurrent execution | Dependency tracking adds complexity |
| **Adaptability** | Re-planning handles failures | Each re-plan costs an LLM call |
| **Token efficiency** | ReWOO uses fewer LLM calls | Plan-and-Execute uses more |
| **Predictability** | Clear execution path | May over-plan simple tasks |
| **Debuggability** | Plan is inspectable before execution | Stale plans can mislead |

## Real-World Examples

1. **LangChain Plan-and-Execute**: Explicit planning chain with replanning support
2. **BabyAGI**: Task-driven autonomous agent with priority queue
3. **HuggingGPT (Jarvis)**: LLM as controller dispatching to specialist models
4. **Voyager (Minecraft)**: Automatic curriculum with skill library
5. **OS-Copilot**: Generalist agent for OS task automation

## References

- Wang, L. et al. (2023). "Plan-and-Solve Prompting." ACL 2024.
- Xu, B. et al. (2023). "ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models." arXiv:2305.18323.
- Zhou, A. et al. (2023). "Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models." ICML 2024.

---

## 中文摘要

**规划模式**是智能体将复杂目标分解为可执行子任务的能力。没有规划的智能体只能做被动响应，有了规划则能制定全局策略。

三种主要规划策略：
- **Plan-and-Execute**：先生成完整计划，再逐步执行。简单可预测，但缺乏执行中调整能力。
- **ReWOO**：一次性规划所有推理步骤和工具调用，然后批量执行。Token 效率高，但无法中途纠错。
- **LATS（语言智能体树搜索）**：蒙特卡洛树搜索，支持回溯。适应性强但计算开销大。

实现核心是一个 **DAG（有向无环图）任务调度器**：解析任务依赖关系，无依赖的任务并行执行，有依赖的任务等待前置完成。当任务失败时，**重规划器（RePlanner）**根据当前进度生成新的执行计划。

关键权衡：规划开销 vs. 执行质量。简单任务无需规划（过度规划反而浪费 token），复杂多步任务则必须规划以保证正确的执行顺序和依赖管理。
