# agents-and-skills

Centralized configuration for Claude agents and skills, enabling reusable, version-controlled definitions of agent behavior, tool usage, and reasoning patterns across projects.

## Important: Adjusting Instructions for Your Model

The agent and skill instructions in this repository are **extremely long and detailed**. They were written with **Claude Opus** in mind, which handles dense, highly specific system prompts well and benefits from the additional context and constraints.

If you are using a different model (Sonnet, Haiku, or a non-Anthropic model), you should **adjust these instructions to fit the model's strengths and context window**:

- **Opus** -- Can handle the full, unabridged instructions as-is. Thrives on detailed constraints, edge-case guidance, and multi-step reasoning directives.
- **Sonnet** -- Consider trimming redundant examples, collapsing similar rules, and shortening verbose sections. Sonnet follows instructions well but benefits from more concise prompts.
- **Haiku** -- Significantly condense instructions. Focus on the core behavioral rules and remove extended examples, nuanced edge-case handling, and lengthy rationale sections. Keep it direct and actionable.
- **Other models** -- Adapt based on the model's context window size and instruction-following capability. Shorter, more structured prompts (bullet points over paragraphs) tend to generalize better.

There is no single "correct" level of detail. Treat these instructions as a starting point and pare them down or expand them based on what works for your setup.
