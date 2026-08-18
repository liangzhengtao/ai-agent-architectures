# Multi-Agent Collaboration Patterns

> How multiple AI agents coordinate, communicate, and divide work.

## Overview

Single-agent architectures hit limits when tasks require diverse expertise, parallel execution,
or adversarial validation. Multi-agent systems distribute work across specialized agents that
communicate through structured protocols. This pattern draws from distributed systems theory
and organizational design.

The key insight: a team of focused agents often outperforms a single generalist agent, because
each agent can be optimized for its specific role with tailored prompts, tools, and constraints.

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                   Multi-Agent Topologies                          │
│                                                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐ │
│  │   Supervisor     │  │   Peer-to-Peer  │  │   Hierarchical   │ │
│  │                  │  │                  │  │                   │ │
│  │    ┌──────┐     │  │  A ── B ── C    │  │      Leader       │ │
│  │    │Supv. │     │  │  │ ╲  │ ╱  │    │  │     ╱  │  ╲      │ │
│  │    └──┬───┘     │  │  D ── E ── F    │  │   A     B     C   │ │
│  │    ╱  │  ╲      │  │                  │  │  ╱│╲   ╱│╲   ╱│╲  │ │
│  │   A   B   C     │  │  (mesh / gossip) │  │ D E F G H I J K L│ │
│  │                  │  │                  │  │                   │ │
│  │  (centralized)   │  │                  │  │  (tree structure) │ │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘ │
│                                                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐ │
│  │   Debate / Vote  │  │   Pipeline      │  │   Swarm          │ │
│  │                  │  │                  │  │                   │ │
│  │   A ── B         │  │  A → B → C → D  │  │  ·  ·  ·  ·  ·  │ │
│  │   │ ╲  │         │  │  (sequential)   │  │ ·  ·  ·  ·  ·  ·│ │
│  │   C   D          │  │                  │  │  ·  ·  ·  ·  ·  │ │
│  │   (adversarial)  │  │                  │  │ (stigmergic)     │ │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘ │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Communication Protocol                        │   │
│  │                                                           │   │
│  │  Message = {                                              │   │
│  │    "from": "agent_a",                                     │   │
│  │    "to": "agent_b",                                       │   │
│  │    "type": "task" | "result" | "question" | "feedback",   │   │
│  │    "content": "...",                                      │   │
│  │    "context": { ... }                                     │   │
│  │  }                                                        │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

## Topology Comparison

| Topology | Coordination | Fault Tolerance | Scalability | Best For |
|----------|-------------|----------------|-------------|----------|
| Supervisor | Centralized | Low (single point) | Medium | Task routing, orchestration |
| Peer-to-Peer | Distributed | High | High | Collaborative problem solving |
| Hierarchical | Tree-based | Medium | High | Large-scale decomposition |
| Debate | Adversarial | Medium | Low | Truth-seeking, fact-checking |
| Pipeline | Sequential | Low | Low | Linear workflows |
| Swarm | Emergent | Very High | Very High | Exploration, optimization |

## Implementation

```python
"""
Multi-Agent Framework — Supervisor topology with message passing.
Supports agent specialization, delegation, and result aggregation.
"""

from __future__ import annotations

import asyncio
import time
import uuid
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Message protocol
# ---------------------------------------------------------------------------

class MessageType(Enum):
    TASK = "task"
    RESULT = "result"
    QUESTION = "question"
    FEEDBACK = "feedback"
    DELEGATE = "delegate"
    COMPLETE = "complete"


@dataclass
class AgentMessage:
    """Structured message between agents."""
    msg_id: str = field(default_factory=lambda: uuid.uuid4().hex[:8])
    from_agent: str = ""
    to_agent: str = ""
    msg_type: MessageType = MessageType.TASK
    content: str = ""
    metadata: dict[str, Any] = field(default_factory=dict)
    timestamp: float = field(default_factory=time.time)

    def reply(self, from_agent: str, content: str,
              msg_type: MessageType = MessageType.RESULT) -> AgentMessage:
        return AgentMessage(
            from_agent=from_agent,
            to_agent=self.from_agent,
            msg_type=msg_type,
            content=content,
            metadata={"in_reply_to": self.msg_id},
        )


# ---------------------------------------------------------------------------
# Base agent
# ---------------------------------------------------------------------------

class Agent:
    """Base class for all agents in the multi-agent system."""

    def __init__(
        self,
        name: str,
        role: str,
        system_prompt: str,
        llm: Callable[[str], str] | None = None,
        tools: list[Any] | None = None,
    ) -> None:
        self.name = name
        self.role = role
        self.system_prompt = system_prompt
        self.llm = llm or self._default_llm
        self.tools = tools or []
        self.inbox: asyncio.Queue[AgentMessage] = asyncio.Queue()
        self.history: list[AgentMessage] = []
        self._running = False

    def _default_llm(self, prompt: str) -> str:
        return f"[{self.name}] I would process: {prompt[:50]}..."

    async def send(self, message: AgentMessage) -> None:
        """Send a message to another agent."""
        self.history.append(message)

    async def receive(self, message: AgentMessage) -> None:
        """Receive a message from another agent."""
        await self.inbox.put(message)
        self.history.append(message)

    async def process(self, message: AgentMessage) -> AgentMessage:
        """Process an incoming message and produce a response.
        Override in subclasses for specialized behavior."""
        prompt = f"""{self.system_prompt}

You are the "{self.name}" agent with role: {self.role}.

Received message from {message.from_agent}:
Type: {message.msg_type.value}
Content: {message.content}

Respond with your analysis or action result."""

        response = self.llm(prompt)
        return message.reply(
            from_agent=self.name,
            content=response,
            msg_type=MessageType.RESULT,
        )


# ---------------------------------------------------------------------------
# Specialized agent types
# ---------------------------------------------------------------------------

class ResearcherAgent(Agent):
    """Agent specialized in research and information gathering."""

    def __init__(self, name: str = "researcher") -> None:
        super().__init__(
            name=name,
            role="Researcher",
            system_prompt=(
                "You are a research specialist. Gather information, "
                "find relevant sources, and provide comprehensive analysis."
            ),
        )

    async def process(self, message: AgentMessage) -> AgentMessage:
        query = message.content
        # In production: call search APIs, read documents, etc.
        findings = f"Research findings for: {query}\n"
        findings += "1. Found 3 relevant papers\n"
        findings += "2. Key trend: increasing adoption of multi-agent systems\n"
        findings += "3. Market size estimated at $15B by 2027"

        return message.reply(
            from_agent=self.name,
            content=findings,
            msg_type=MessageType.RESULT,
        )


class CoderAgent(Agent):
    """Agent specialized in writing and reviewing code."""

    def __init__(self, name: str = "coder") -> None:
        super().__init__(
            name=name,
            role="Software Engineer",
            system_prompt=(
                "You are an expert software engineer. Write clean, "
                "well-tested code following best practices."
            ),
        )

    async def process(self, message: AgentMessage) -> AgentMessage:
        task = message.content
        code = f"Implementation for: {task}\n"
        code += "```python\ndef solve():\n    # Implementation here\n    pass\n```"

        return message.reply(
            from_agent=self.name,
            content=code,
            msg_type=MessageType.RESULT,
        )


class ReviewerAgent(Agent):
    """Agent specialized in review and quality assurance."""

    def __init__(self, name: str = "reviewer") -> None:
        super().__init__(
            name=name,
            role="Code Reviewer / QA",
            system_prompt=(
                "You are a meticulous reviewer. Check for correctness, "
                "edge cases, security issues, and style problems."
            ),
        )

    async def process(self, message: AgentMessage) -> AgentMessage:
        content = message.content
        review = f"Review of: {content[:50]}...\n"
        review += "Score: 8/10\n"
        review += "Issues:\n"
        review += "  - Missing error handling for edge case X\n"
        review += "  - Consider adding type hints\n"
        review += "Approved with minor changes."

        return message.reply(
            from_agent=self.name,
            content=review,
            msg_type=MessageType.FEEDBACK,
        )


# ---------------------------------------------------------------------------
# Supervisor (orchestrator)
# ---------------------------------------------------------------------------

class SupervisorAgent(Agent):
    """
    Supervisor that orchestrates a team of agents.
    Routes tasks, aggregates results, and manages workflow.
    """

    def __init__(
        self,
        name: str = "supervisor",
        agents: list[Agent] | None = None,
    ) -> None:
        super().__init__(
            name=name,
            role="Supervisor / Orchestrator",
            system_prompt=(
                "You are the supervisor. Analyze incoming tasks, "
                "delegate to appropriate specialists, and synthesize results."
            ),
        )
        self.team: dict[str, Agent] = {}
        if agents:
            for agent in agents:
                self.add_agent(agent)

    def add_agent(self, agent: Agent) -> None:
        self.team[agent.name] = agent

    def _select_agent(self, task: str) -> Agent | None:
        """Select the best agent for a task based on keywords."""
        task_lower = task.lower()
        if any(w in task_lower for w in ["code", "implement", "write", "function"]):
            return self.team.get("coder")
        if any(w in task_lower for w in ["review", "check", "test", "audit"]):
            return self.team.get("reviewer")
        if any(w in task_lower for w in ["research", "find", "search", "analyze"]):
            return self.team.get("researcher")
        # Default to first available agent
        return next(iter(self.team.values()), None)

    async def delegate(self, task: str) -> dict[str, str]:
        """
        Delegate a task to the appropriate agent(s) and collect results.
        Returns a dict mapping agent names to their results.
        """
        results: dict[str, str] = {}

        # Step 1: Route to primary agent
        primary = self._select_agent(task)
        if not primary:
            return {"error": "No suitable agent found"}

        task_msg = AgentMessage(
            from_agent=self.name,
            to_agent=primary.name,
            msg_type=MessageType.TASK,
            content=task,
        )

        response = await primary.process(task_msg)
        results[primary.name] = response.content

        # Step 2: Send to reviewer if content looks substantial
        reviewer = self.team.get("reviewer")
        if reviewer and primary.name != "reviewer":
            review_msg = AgentMessage(
                from_agent=self.name,
                to_agent=reviewer.name,
                msg_type=MessageType.TASK,
                content=f"Review this work:\n{response.content}",
            )
            review_response = await reviewer.process(review_msg)
            results[reviewer.name] = review_response.content

        return results

    async def run_team_task(self, task: str) -> str:
        """
        Run a complete team task: delegate, review, and synthesize.
        """
        # Phase 1: Research
        researcher = self.team.get("researcher")
        research_result = ""
        if researcher:
            msg = AgentMessage(
                from_agent=self.name,
                to_agent=researcher.name,
                msg_type=MessageType.TASK,
                content=task,
            )
            resp = await researcher.process(msg)
            research_result = resp.content

        # Phase 2: Implementation (with research context)
        coder = self.team.get("coder")
        impl_result = ""
        if coder:
            msg = AgentMessage(
                from_agent=self.name,
                to_agent=coder.name,
                msg_type=MessageType.TASK,
                content=f"Based on this research:\n{research_result}\n\nTask: {task}",
            )
            resp = await coder.process(msg)
            impl_result = resp.content

        # Phase 3: Review
        reviewer = self.team.get("reviewer")
        review_result = ""
        if reviewer:
            msg = AgentMessage(
                from_agent=self.name,
                to_agent=reviewer.name,
                msg_type=MessageType.TASK,
                content=f"Review this implementation:\n{impl_result}",
            )
            resp = await reviewer.process(msg)
            review_result = resp.content

        # Synthesize
        synthesis = f"""## Team Task Result

### Task
{task}

### Research
{research_result}

### Implementation
{impl_result}

### Review
{review_result}
"""
        return synthesis


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

async def main() -> None:
    # Build the team
    supervisor = SupervisorAgent(agents=[
        ResearcherAgent(),
        CoderAgent(),
        ReviewerAgent(),
    ])

    # Run a team task
    result = await supervisor.run_team_task(
        "Design a rate limiter middleware for a FastAPI application"
    )
    print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

## Trade-off Analysis

| Dimension | Multi-Agent Advantage | Multi-Agent Challenge |
|-----------|---------------------|----------------------|
| **Quality** | Multiple perspectives reduce errors | Coordination overhead can slow convergence |
| **Parallelism** | Independent tasks run concurrently | Dependencies create bottlenecks |
| **Specialization** | Each agent optimized for its role | Prompt engineering per agent is expensive |
| **Debuggability** | Clear message logs per agent | Harder to trace cross-agent issues |
| **Cost** | — | N agents = ~N× token cost |
| **Reliability** | Redundancy through multiple agents | Agent communication can fail |
| **Flexibility** | Easy to add/remove agents | Interface contracts between agents needed |

## When to Use Multi-Agent

- **Use when**: Task requires diverse expertise, parallel sub-tasks, or adversarial validation
- **Avoid when**: Task is simple enough for a single agent, or latency budget is very tight
- **Rule of thumb**: If your single-agent prompt is getting longer than 3 pages, consider splitting

## Real-World Examples

1. **AutoGen (Microsoft)**: Multi-agent conversation framework with group chat
2. **CrewAI**: Role-based multi-agent orchestration with task delegation
3. **ChatDev**: Virtual software company with CEO, CTO, programmer, and tester agents
4. **MetaGPT**: Multi-agent system that simulates a software company's SDLC
5. **LangGraph**: Graph-based multi-agent workflows with state management
6. **Devin (Cognition)**: AI software engineer using multi-agent architecture internally

## References

- Wu, Q. et al. (2023). "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation." arXiv:2308.08155.
- Hong, S. et al. (2023). "MetaGPT: Meta Programming for Multi-Agent Collaborative Framework." ICLR 2024.

---

## 中文摘要

**多智能体协作模式**将复杂任务分配给多个专业化智能体协同完成。核心思想是：一组专注的智能体通常优于一个全能智能体。

六种主要拓扑结构：
- **Supervisor（监督者）**：中央调度，适合任务路由
- **Peer-to-Peer（对等网络）**：去中心化协作，高容错
- **Hierarchical（层级制）**：树状结构，适合大规模分解
- **Debate（辩论）**：对抗式验证，适合事实核查
- **Pipeline（流水线）**：顺序执行，适合线性工作流
- **Swarm（群体智能）**：涌现行为，高可扩展性

实现要点：结构化的**消息协议**（支持 task/result/question/feedback 四种类型）、基于角色的**专业化 Agent**（研究员、编码者、审核者等）、以及 Supervisor 的**任务路由**逻辑。

权衡：多视角提升质量但增加成本（N 个 Agent ≈ N 倍 token 消耗），并行执行提升速度但协调增加复杂度。当单 Agent 提示词超过 3 页时，应考虑拆分为多智能体系统。
