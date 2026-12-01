# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

## The team

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates Planner, Coder, and Designer, breaks complex requests into tasks with explicit file ownership, manages dependencies, runs work in parallel when scopes don't overlap, and verifies the integrated result without implementing code itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository, documentation, dependencies, and edge cases, then produces an ordered implementation plan with file assignments, dependencies, work that can run in parallel, and validation expectations. Does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements code and runnable-app configuration within assigned file scope, handles errors explicitly, creates `.vscode/launch.json` for the app, and validates deterministic, testable behavior. Stays within scope and reports what changed and remaining risk. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Creates accessible, responsive UI/UX with clear information hierarchy, project cards, status badges, priority treatment, and polished styling within assigned files. Prioritizes user outcomes and explains design tradeoffs. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

## Execution flow

1. The Orchestrator requests a plan from the Planner
2. The Planner researches and returns a detailed implementation plan with file assignments and dependencies
3. The Orchestrator parses the plan into phases with explicit file ownership
4. The Orchestrator runs independent work in parallel only when file scopes don't overlap and there are no data dependencies
5. The Orchestrator sequences overlapping or dependent tasks and surfaces blockers
6. All agents leave staging, committing, and pushing to the learner through Copilot CLI prompts
