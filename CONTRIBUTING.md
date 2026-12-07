# Contributing to LostDreams

Thank you for your interest in contributing to **LostDreams** projects, engines, and tools.

## Engineering Principles

Before submitting code, please align with our core technical standards:
- **Zero Unnecessary Dependencies:** Keep external packages to an absolute minimum. Favor clean, self-contained implementations.
- **Strong Typing & Explicit Contracts:** Maintain strict type safety, deterministic state transitions, and predictable data structures.
- **Performance & Security First:** Validate all inputs at boundaries, avoid hot-path allocations, and never commit secrets or environment credentials.

## Workflow

1. **Fork & Branch:** Fork the target repository and create a descriptive branch from `main` (`feat/short-description`, `fix/issue-reference`, `perf/optimization-target`).
2. **Focused Commits:** Keep commits atomic and write clear, imperative commit messages (e.g., `Add spatial partitioning for zone collision checks`).
3. **Verify Locally:** Ensure the project builds cleanly and all existing tests pass without warnings.
4. **Pull Request:** Open a Pull Request targeting `main` with a clear explanation of the problem, the architectural approach, and how it was tested.

## Reporting Bugs & Proposing Features

- Search existing issues before opening a new one.
- For bugs, include environment details, reproduction steps, and expected vs. actual behavior.
- For architectural or gameplay proposals, outline the use case and performance trade-offs first.
