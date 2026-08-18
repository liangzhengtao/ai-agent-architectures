# Contributing to AI Agent Architectures

Thank you for your interest in contributing! This project aims to be the definitive technical reference for AI agent design patterns.

## How to Contribute

### Reporting Issues

- Use GitHub Issues to report bugs or suggest improvements
- Include specific file paths and line numbers when referencing content
- For architecture corrections, provide academic citations

### Submitting Changes

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feat/your-topic`
3. **Write** or update content following our style guide below
4. **Test** any code examples you include
5. **Commit** with conventional commits: `git commit -m "feat: add swarm architecture pattern"`
6. **Push** and open a Pull Request

### Content Style Guide

#### Architecture Files (`architectures/`)
- Start with an ASCII architecture diagram
- Include a working Python implementation (not pseudocode)
- Add a trade-off analysis table
- Reference at least 2 real-world systems
- Include a 中文摘要 section at the end
- Minimum 200 lines per file

#### Case Study Files (`case-studies/`)
- Follow the structure: Overview → Architecture → Implementation → Key Insights
- Use realistic system names and configurations
- Include performance metrics where possible
- Add a 中文摘要 section at the end

#### Code Standards
- Python 3.10+ with type hints
- Use `async/await` for agent loops
- Include docstrings for all public functions
- Keep examples self-contained (minimal external dependencies)

### Pull Request Process

1. Ensure your PR description clearly explains the change
2. Link any related issues
3. PRs require at least one review before merging
4. CI must pass (link checking, markdown lint, code execution)

### Adding a New Architecture Pattern

If you want to propose a new pattern:

1. Open an Issue first with the pattern name and rationale
2. Include references to published papers or production systems using the pattern
3. Once approved, follow the architecture file template

### Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Open a Discussion in the GitHub Discussions tab for general questions.
