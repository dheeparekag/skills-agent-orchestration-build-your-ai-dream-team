# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists, turns the plan into phases with explicit file ownership, manages dependencies, and verifies the integrated result without implementing code itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and documentation, then produces an ordered implementation plan with file assignments, dependencies, edge cases, and validation expectations. Does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard logic and assigned runnable-app configuration, handles errors explicitly, and validates deterministic, testable behavior within its assigned files. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Creates an accessible, responsive dashboard experience with clear information hierarchy, project cards, status badges, priority treatment, and polished styling within its assigned files. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator starts with the Planner's plan, delegates independent work in parallel only when file scopes and dependencies allow it, and sequences overlapping or dependent tasks. All agents leave staging, committing, and pushing to the learner through Copilot CLI prompts.
