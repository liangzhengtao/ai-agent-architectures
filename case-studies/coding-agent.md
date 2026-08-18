# Case Study: AI Coding Agent (Cursor / Claude Code Architecture)

> Deep dive into how modern AI coding agents work — from codebase indexing to multi-file editing.

## Overview

AI coding agents like Cursor, Claude Code, GitHub Copilot Workspace, and Windsurf represent
the most complex real-world deployment of agent architectures. They combine nearly every
pattern covered in this report: RAG for codebase understanding, ReAct for tool use loops,
planning for multi-file edits, reflection for self-correction, and memory for session context.

This case study dissects the architecture that powers these tools.

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                    AI Coding Agent Architecture                       │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    User Interface Layer                         │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ Chat     │  │ Inline   │  │Terminal  │  │ Diff Review  │  │  │
│  │  │ Panel    │  │ Edit     │  │ Commands │  │ & Accept     │  │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │  │
│  └───────┼──────────────┼──────────────┼───────────────┼──────────┘  │
│          └──────────────┼──────────────┘               │             │
│                         ▼                              │             │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Agent Orchestration Layer                    │  │
│  │                                                               │  │
│  │  ┌────────────────┐  ┌──────────────────┐  ┌───────────────┐  │  │
│  │  │ Intent Router  │  │ Context Manager   │  │ Safety Guard  │  │  │
│  │  │                │  │                   │  │               │  │  │
│  │  │ "Edit code"    │  │ File tree context │  │ No secrets    │  │  │
│  │  │ "Explain"      │  │ Active file ctx   │  │ No rm -rf     │  │  │
│  │  │ "Debug"        │  │ Recent changes    │  │ No destructive│  │  │
│  │  │ "Refactor"     │  │ Conversation hist │  │ ops           │  │  │
│  │  └───────┬────────┘  └──────────────────┘  └───────────────┘  │  │
│  │          │                                                     │  │
│  │          ▼                                                     │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │              Agent Loop (ReAct Pattern)                   │  │  │
│  │  │                                                          │  │  │
│  │  │  Think ──▶ Select Tool ──▶ Execute ──▶ Observe ──▶ Loop │  │  │
│  │  │                                                          │  │  │
│  │  │  Tools:                                                  │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────────────┐  │  │  │
│  │  │  │Read    │ │Edit    │ │Glob    │ │Terminal          │  │  │  │
│  │  │  │File    │ │File    │ │Search  │ │Execute           │  │  │  │
│  │  │  └────────┘ └────────┘ └────────┘ └──────────────────┘  │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────────────┐  │  │  │
│  │  │  │Grep    │ │LSP     │ │Git     │ │Browser           │  │  │  │
│  │  │  │Search  │ │Query   │ │Ops     │ │Search            │  │  │  │
│  │  │  └────────┘ └────────┘ └────────┘ └──────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                         │                                             │
│                         ▼                                             │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Code Intelligence Layer                      │  │
│  │                                                               │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │  │
│  │  │ Codebase     │  │ AST / LSP    │  │ Dependency           │ │  │
│  │  │ Index (RAG)  │  │ Analysis     │  │ Graph                │ │  │
│  │  │              │  │              │  │                      │ │  │
│  │  │ Embeddings   │  │ Symbols      │  │ Import chains        │ │  │
│  │  │ of all files │  │ References   │  │ Module deps          │ │  │
│  │  │              │  │ Definitions  │  │ Type relationships   │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘ │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Model Layer                                  │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ Fast     │  │ Powerful │  │ Inline   │  │ Embedding    │  │  │
│  │  │ Model    │  │ Model    │  │ Complete │  │ Model        │  │  │
│  │  │ (400ms)  │  │ (2-5s)   │  │ (200ms)  │  │ (50ms/chunk) │  │  │
│  │  │          │  │          │  │          │  │              │  │  │
│  │  │ Tab comp │  │ Chat/Agnt│  │ Fill-mid │  │ Code search  │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

## Key Design Decisions

### 1. Dual-Model Architecture
- **Fast model** (300-500ms): Handles autocomplete, inline suggestions, and simple queries
- **Powerful model** (2-5s): Handles complex reasoning, multi-file edits, and agentic tasks
- The system routes to the appropriate model based on task complexity

### 2. Context Window Management
The biggest challenge is fitting the right context into the LLM's window:
- **System prompt** (~2K tokens): Role, capabilities, safety rules
- **File tree** (~1-2K tokens): Project structure overview
- **Active file** (~2-5K tokens): Currently open file content
- **Relevant files** (~5-20K tokens): Retrieved via RAG from codebase index
- **Conversation history** (~2-10K tokens): Recent messages
- **Tool results** (~1-5K tokens): Output from recent tool calls

### 3. Edit Operations
Rather than generating entire files, coding agents use surgical edits:
- **Search-and-replace**: Find exact old text, replace with new text
- **Diff-based**: Generate unified diffs that can be applied selectively
- **AST-aware**: Understand code structure for precise modifications

## Implementation

```python
"""
AI Coding Agent — Simplified but realistic architecture.
Demonstrates the key patterns used by Cursor, Claude Code, etc.
"""

from __future__ import annotations

import json
import os
import re
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any, Callable


# ---------------------------------------------------------------------------
# File system tools
# ---------------------------------------------------------------------------

@dataclass
class FileToolResult:
    """Result from a file system tool."""
    success: bool
    content: str
    metadata: dict[str, Any] = field(default_factory=dict)


class FileReadTool:
    """Read file contents with line numbers."""

    def execute(self, path: str, line_range: str | None = None) -> FileToolResult:
        try:
            file_path = Path(path)
            if not file_path.exists():
                return FileToolResult(False, f"File not found: {path}")
            if not file_path.is_file():
                return FileToolResult(False, f"Not a file: {path}")

            content = file_path.read_text(encoding="utf-8")
            lines = content.splitlines(keepends=True)

            if line_range:
                parts = line_range.split("-")
                start = max(0, int(parts[0]) - 1)
                end = int(parts[1]) if len(parts) > 1 else start + 50
                lines = lines[start:end]

            numbered = [f"{i+1:4d} | {line}" for i, line in enumerate(lines)]
            return FileToolResult(
                True,
                "".join(numbered),
                metadata={"lines": len(lines), "path": str(file_path)},
            )
        except Exception as e:
            return FileToolResult(False, f"Error reading {path}: {e}")


class FileEditTool:
    """Edit files using search-and-replace (the core coding agent primitive)."""

    def execute(self, path: str, old_text: str, new_text: str) -> FileToolResult:
        try:
            file_path = Path(path)
            if not file_path.exists():
                return FileToolResult(False, f"File not found: {path}")

            content = file_path.read_text(encoding="utf-8")

            count = content.count(old_text)
            if count == 0:
                return FileToolResult(False, "old_text not found in file")
            if count > 1:
                return FileToolResult(
                    False,
                    f"old_text found {count} times — must be unique",
                )

            new_content = content.replace(old_text, new_text, 1)
            file_path.write_text(new_content, encoding="utf-8")

            return FileToolResult(
                True,
                f"Successfully replaced text in {path}",
                metadata={"path": str(file_path), "diff_lines": abs(len(new_text) - len(old_text))},
            )
        except Exception as e:
            return FileToolResult(False, f"Error editing {path}: {e}")


class GlobTool:
    """Find files matching a pattern."""

    def execute(self, pattern: str, path: str = ".") -> FileToolResult:
        try:
            root = Path(path)
            matches = list(root.glob(pattern))
            matches = [m for m in matches if m.is_file()][:50]  # cap results
            result_lines = [str(m.relative_to(root)) for m in matches]
            return FileToolResult(
                True,
                "\n".join(result_lines),
                metadata={"count": len(matches)},
            )
        except Exception as e:
            return FileToolResult(False, f"Glob error: {e}")


class GrepTool:
    """Search file contents using regex."""

    def execute(self, pattern: str, path: str = ".",
                file_type: str | None = None) -> FileToolResult:
        try:
            root = Path(path)
            results = []
            for file_path in root.rglob("*"):
                if not file_path.is_file():
                    continue
                if file_type and not file_path.suffix.endswith(file_type):
                    continue
                if any(skip in str(file_path) for skip in ["node_modules", ".git", "__pycache__"]):
                    continue
                try:
                    content = file_path.read_text(encoding="utf-8")
                    for i, line in enumerate(content.splitlines(), 1):
                        if re.search(pattern, line):
                            results.append(f"{file_path}:{i}: {line.strip()}")
                            if len(results) >= 50:
                                break
                except (UnicodeDecodeError, PermissionError):
                    continue
                if len(results) >= 50:
                    break

            return FileToolResult(
                True,
                "\n".join(results),
                metadata={"matches": len(results)},
            )
        except Exception as e:
            return FileToolResult(False, f"Grep error: {e}")


# ---------------------------------------------------------------------------
# Context manager
# ---------------------------------------------------------------------------

@dataclass
class ContextWindow:
    """Manages the LLM context window budget."""
    max_tokens: int = 128000
    system_prompt_tokens: int = 2000
    reserved_for_response: int = 4000

    def budget_remaining(self, used_tokens: int) -> int:
        return self.max_tokens - self.system_prompt_tokens - self.reserved_for_response - used_tokens

    def estimate_tokens(self, text: str) -> int:
        return len(text) // 4


class ContextManager:
    """Manages what goes into the LLM context."""

    def __init__(self, workspace: str = ".") -> None:
        self.workspace = Path(workspace)
        self.window = ContextWindow()
        self.open_files: list[str] = []
        self.recent_edits: list[str] = []

    def build_system_context(self) -> str:
        """Build the system context with file tree and project info."""
        file_tree = self._get_file_tree(max_depth=2, max_entries=50)
        return f"""You are an expert AI coding assistant.

Workspace: {self.workspace}

File tree:
{file_tree}

You have access to tools to read, edit, and search files.
Always make minimal, targeted changes. Prefer surgical edits over rewriting entire files.
"""

    def build_user_context(self, query: str, relevant_files: list[str] | None = None) -> str:
        """Build user context with query and relevant file contents."""
        parts = [query]

        if relevant_files:
            parts.append("\n\nRelevant files:")
            for file_path in relevant_files:
                try:
                    content = Path(file_path).read_text(encoding="utf-8")
                    # Truncate if too long
                    if len(content) > 10000:
                        content = content[:10000] + "\n... (truncated)"
                    parts.append(f"\n--- {file_path} ---\n{content}")
                except Exception:
                    pass

        return "\n".join(parts)

    def _get_file_tree(self, max_depth: int = 2, max_entries: int = 50) -> str:
        """Generate a file tree representation."""
        skip = {".git", "node_modules", "__pycache__", ".venv", "venv"}
        entries = []
        self._walk_tree(self.workspace, "", max_depth, skip, entries, max_entries)
        return "\n".join(entries)

    def _walk_tree(self, path: Path, prefix: str, depth: int,
                    skip: set[str], entries: list[str], max: int) -> None:
        if depth <= 0 or len(entries) >= max:
            return
        try:
            children = sorted(path.iterdir(), key=lambda x: (x.is_file(), x.name))
        except PermissionError:
            return

        for child in children:
            if child.name in skip or child.name.startswith("."):
                continue
            connector = "├── " if child != children[-1] else "└── "
            entries.append(f"{prefix}{connector}{child.name}")
            if len(entries) >= max:
                return
            if child.is_dir():
                extension = "│   " if child != children[-1] else "    "
                self._walk_tree(child, prefix + extension, depth - 1, skip, entries, max)


# ---------------------------------------------------------------------------
# Codebase indexer (RAG)
# ---------------------------------------------------------------------------

class CodebaseIndex:
    """Index codebase for semantic search (simplified)."""

    def __init__(self, workspace: str = ".") -> None:
        self.workspace = Path(workspace)
        self.index: dict[str, str] = {}  # path -> content summary

    def build_index(self) -> int:
        """Build index of all source files."""
        count = 0
        skip_exts = {".pyc", ".pyo", ".so", ".dylib", ".dll", ".exe", ".bin"}
        skip_dirs = {".git", "node_modules", "__pycache__", ".venv", "venv", "dist", "build"}

        for path in self.workspace.rglob("*"):
            if not path.is_file():
                continue
            if path.suffix in skip_exts:
                continue
            if any(d in path.parts for d in skip_dirs):
                continue
            if path.stat().st_size > 100_000:  # skip large files
                continue

            try:
                content = path.read_text(encoding="utf-8")
                # Store first N lines as summary
                lines = content.splitlines()[:20]
                self.index[str(path.relative_to(self.workspace))] = "\n".join(lines)
                count += 1
            except (UnicodeDecodeError, PermissionError):
                continue

        return count

    def search(self, query: str, max_results: int = 5) -> list[str]:
        """Simple keyword search over indexed files."""
        query_lower = query.lower()
        results = []

        for path, summary in self.index.items():
            # Simple relevance scoring
            score = 0
            if query_lower in path.lower():
                score += 3
            if query_lower in summary.lower():
                score += 2
            for word in query_lower.split():
                if word in summary.lower():
                    score += 1
            if score > 0:
                results.append((score, path))

        results.sort(reverse=True)
        return [path for _, path in results[:max_results]]


# ---------------------------------------------------------------------------
# Coding agent (main orchestrator)
# ---------------------------------------------------------------------------

@dataclass
class AgentStep:
    """One step in the agent's execution."""
    thought: str = ""
    tool: str = ""
    args: dict[str, Any] = field(default_factory=dict)
    result: str = ""


class CodingAgent:
    """
    Main coding agent orchestrator.
    Implements the ReAct loop with code-specific tools.
    """

    def __init__(self, workspace: str = ".") -> None:
        self.workspace = Path(workspace)
        self.context = ContextManager(workspace)
        self.indexer = CodebaseIndex(workspace)
        self.tools = {
            "read_file": FileReadTool(),
            "edit_file": FileEditTool(),
            "glob": GlobTool(),
            "grep": GrepTool(),
        }
        self.steps: list[AgentStep] = []

        # Build index
        n = self.indexer.build_index()
        print(f"Indexed {n} files in {workspace}")

    def run(self, query: str) -> str:
        """Execute the coding agent loop."""
        # Find relevant files
        relevant = self.indexer.search(query)
        print(f"Found {len(relevant)} relevant files")

        # Build context
        system = self.context.build_system_context()
        user_context = self.context.build_user_context(query, relevant)

        # In production, this would call the LLM in a loop.
        # Here we demonstrate the step structure.
        print(f"\nSystem context ({self.context.window.estimate_tokens(system)} tokens est.)")
        print(f"User context ({self.context.window.estimate_tokens(user_context)} tokens est.)")

        # Simulate agent steps
        step1 = AgentStep(
            thought="I need to understand the codebase structure first",
            tool="glob",
            args={"pattern": "**/*.py"},
            result="[simulated glob results]",
        )
        self.steps.append(step1)

        step2 = AgentStep(
            thought="Found the main files. Now I'll read the relevant one.",
            tool="read_file",
            args={"path": relevant[0] if relevant else "main.py", "line_range": "1-50"},
            result="[simulated file content]",
        )
        self.steps.append(step2)

        # Print trace
        print("\n=== Agent Trace ===")
        for i, step in enumerate(self.steps):
            print(f"\nStep {i+1}:")
            print(f"  Thought: {step.thought}")
            print(f"  Action: {step.tool}({json.dumps(step.args)})")
            print(f"  Result: {step.result[:60]}...")

        return f"Completed {len(self.steps)} steps for: {query}"


# ---------------------------------------------------------------------------
# Demo
# ---------------------------------------------------------------------------

def main() -> None:
    # Create a sample project
    sample_dir = Path("/tmp/sample_project")
    sample_dir.mkdir(exist_ok=True)
    (sample_dir / "main.py").write_text(
        '"""Main application."""\n\nfrom fastapi import FastAPI\n\napp = FastAPI()\n\n'
        '@app.get("/")\ndef root():\n    return {"status": "ok"}\n'
    )
    (sample_dir / "models.py").write_text(
        '"""Data models."""\n\nfrom pydantic import BaseModel\n\nclass User(BaseModel):\n'
        '    name: str\n    email: str\n'
    )

    agent = CodingAgent(workspace=str(sample_dir))
    result = agent.run("Add a POST endpoint for creating users")
    print(f"\nResult: {result}")


if __name__ == "__main__":
    main()
```

## Key Insights from Production Systems

### What Makes a Great Coding Agent

1. **Speed matters more than you think**: The difference between 200ms and 2s latency is the difference between "feels like autocomplete" and "feels like a separate tool"
2. **Context is everything**: The agent's output quality is directly proportional to the quality of context it receives
3. **Surgical edits beat full rewrites**: Users trust agents that make small, targeted changes
4. **Diff review is essential**: Users must be able to review and reject changes
5. **Terminal integration is a killer feature**: Being able to run tests and see results closes the loop

### Failure Modes

| Failure | Cause | Mitigation |
|---------|-------|-----------|
| Wrong file edited | Ambiguous file references | Require explicit file paths |
| Infinite edit loop | Agent keeps changing the same thing | Max iteration limit |
| Context overflow | Too many files included | Smart context prioritization |
| Hallucinated APIs | Model doesn't know the library | RAG over documentation |
| Breaking changes | Edit breaks import chain | Run tests after edits |

## Real-World Products

1. **Cursor**: VS Code fork with deep LLM integration, multi-file editing, codebase RAG
2. **Claude Code**: Anthropic's terminal-based coding agent with full tool use
3. **GitHub Copilot Workspace**: Issue-to-PR automation with planning
4. **Windsurf (Codeium)**: Agent-native IDE with "Cascade" multi-step editing
5. **Devin (Cognition)**: Fully autonomous AI software engineer
6. **OpenHands (formerly OpenDevin)**: Open-source autonomous coding agent

---

## 中文摘要

**AI 编程智能体（如 Cursor、Claude Code）**是当前最复杂的智能体系统部署，融合了几乎所有架构模式：RAG（代码库理解）、ReAct（工具循环）、Planning（多文件编辑）、Reflection（自我纠错）和 Memory（会话上下文）。

核心设计决策：
1. **双模型架构**：快速模型（300-500ms）处理自动补全，强大模型（2-5s）处理复杂推理和多文件编辑。
2. **上下文窗口管理**：系统提示 + 文件树 + 活动文件 + RAG 检索的相关文件 + 对话历史 + 工具结果，合理分配 token 预算。
3. **手术式编辑**：不生成整个文件，而是搜索并替换精确文本（search-and-replace），这是最核心的编程智能体操作。

关键洞察：速度比你想象的更重要（200ms vs 2s 是"自动补全感觉"和"独立工具感觉"的区别）；上下文质量直接决定输出质量；diff 审查界面是必要的安全阀。
