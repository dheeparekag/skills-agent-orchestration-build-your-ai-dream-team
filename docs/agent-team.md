# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard. The agent definitions live in [`.github/agents/`](../.github/agents/).

## The team

| Agent | Target model | Tools | Responsibility | Agent definition |
| --- | --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | read, agent, memory | Breaks requests into phases, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when file scopes don't overlap and there are no data dependencies, summarizes progress, surfaces blockers, and verifies the integrated result. Coordinates only; does not implement. | [`orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | read, search, web, memory, todo | Researches the repository, docs, dependencies, and edge cases, then returns a plan: summary, ordered steps, file assignments, dependencies, parallel vs. sequential work, edge cases, validation expectations, and open questions. Does not write code and has no edit tool, so its plans are saved by another agent. | [`planner.agent.md`](../.github/agents/planner.agent.md) |
| **Coder** | GPT-5.5 (copilot) | read, edit, search, execute, web, memory, todo | Implements code and logic within its assigned files. For Project Pulse, creates a strict-JSON `.vscode/launch.json` with `cwd` set to `${workspaceFolder}/app` that opens `index.html`. Favors explicit errors and deterministic, testable behavior, validates before reporting, and reports what changed and any remaining risk. Does not touch design-only files unless assigned. | [`coder.agent.md`](../.github/agents/coder.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | read, edit, search, web, memory, todo | Owns UI/UX: usability, accessibility, information hierarchy, and responsive layout. For Project Pulse, builds a polished dashboard with project cards, status badges, clear priority treatment, rounded corners, shadows, and the `.dashboard` / `.project-card` CSS hooks. Explains design tradeoffs. | [`designer.agent.md`](../.github/agents/designer.agent.md) |

## Execution flow

1. The Orchestrator requests a plan from the Planner.
2. The Planner researches the repository and returns a plan with file assignments, dependencies, parallel work decisions, and validation expectations (saved to [`docs/project-pulse-plan.md`](project-pulse-plan.md)).
3. The Orchestrator parses the plan into phases with explicit file ownership.
4. The Orchestrator runs independent work in parallel (for example, the Coder on `app/index.html` and the Designer on `app/styles.css`) only when file scopes don't overlap and there are no data dependencies.
5. The Orchestrator sequences overlapping or dependent tasks, summarizes progress after each phase, and surfaces blockers.
6. The Orchestrator verifies that the integrated dashboard hangs together and reports the outcome.

## Git control

No agent stages, commits, or pushes. The learner controls all git operations through Copilot CLI prompts.
