# Project Pulse agent team

The work is intended to be coordinated in GitHub Copilot CLI from a Codespace
using the repository's prebuilt custom agents:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates phases, assigns file scopes, and integrates and validates the work without implementing files. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the brief and repository, then defines phases, dependencies, file ownership, risks, and acceptance criteria. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's visual hierarchy, responsive layout, accessibility, and card styling. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the static dashboard and its VS Code launch configuration within the assigned scope. | `.github/agents/coder.agent.md` |

The Orchestrator coordinates the Planner's plan, the Designer's UX direction,
and the Coder's implementation. The custom agent definitions remain
preconfigured under `.github/agents/`.
