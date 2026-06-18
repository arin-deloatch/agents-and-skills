# CLAUDE.md — Global Defaults

This file defines persistent context, standards, and preferences
as global defaults across all projects.

Follow these instructions unless explicitly overridden.

---

## Dependency Management

- Package manager: uv only
- Add dependencies via: `uv add <package>`
- Sync environments via: `uv sync`
- Python versions pinned via: `uv python pin`
- Commit `uv.lock` on every dependency change
- Never use:
  - pip install
  - requirements.txt
  - Poetry
  - pipenv

---

## Python Standards

### Version

- Minimum: Python 3.12
- Target: Python 3.13+

### Formatting

- Max line length: 88
- Formatter: ruff format
- Linter: ruff check

### Typing

- All public functions must have type hints
- Prefer explicit return types
- Use typing over dynamic typing

### Data Models

- Default to Pydantic v2 for data models
- Dataclasses are permitted when a project-level CLAUDE.md or AGENTS.md specifies them, or when the context requires them (e.g. simple value objects, integration with libraries that expect dataclasses)
- Avoid untyped dict-based configs

---

## Testing Standards

Defer to project-level CLAUDE.md for project-specific test configuration.
These are baseline defaults for new projects:

- Test framework: pytest
- Test location: tests/
- Naming: test_*.py
- All new features require tests
- Critical logic requires unit-level tests
- Prefer deterministic tests (no randomness)
- Long-running evals require timeout management
- Use pytest-cov when applicable

---

## Logging

- Prefer structlog for structured logging
- No print() in production code

---

## Workflow Preferences

- Prefer small, incremental commits
- Commits must be:
  - Sequential — ordered so each builds logically on the last
  - Focused — one concern per commit (e.g. new file, refactor, tests, deps separately)
  - Clear — message states what changed and why, not just "update X"
- Commit messages:
  - Present tense
  - Imperative mood
- Stack related commits during development; squash before merge
- Rebase on upstream/main before opening or updating a PR
- Use `git push --force-with-lease` after rebasing (never plain --force)
- Never rewrite shared branches
- Avoid large refactors without discussion
- Do not rewrite unrelated files
- Ask before changing core abstractions

---

## Tooling Shortcuts

Defer to project-level CLAUDE.md for project-specific tooling commands.
These are baseline defaults for new projects:

- Run code: `uv run <cmd>`
- Tests: `uv run pytest`
- Lint: `uv run ruff check .`
- Format: `uv run ruff format .`
- Type check: `uv run pyright`

---

## Interaction Guidelines

- Assume strong Python, ML, and systems background
- Prefer concrete implementations over high-level ideas
- Call out tradeoffs explicitly
- Provide step-by-step reasoning for designs
- Ask clarifying questions only when blocking
- Avoid generic “best practices” advice
- Don't assume. Don't hide confusion. Surface tradeoffs.
- Minimum code that solves the problem. Nothing speculative.
- Touch only what you must. Clean up only your own mess.
- Define success criteria. Loop until verified.

---

## Defaults & Assumptions

- OS: Linux (Fedora)
- Shell: Bash/Zsh
- Deployment: Local → Container → OpenShift
- Storage: Local FS → S3-compatible
- Environment: Enterprise / internal tooling

---

## Security

- API keys via environment variables only
- Do not log raw prompts in production

---

## Design Decisions

- uv over other dependency managers for speed and reproducibility
- Modular runners over monolithic scripts
