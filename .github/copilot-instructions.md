# Copilot Instructions

## Repository purpose

This is a GitHub Skills exercise repository for learning agent orchestration with GitHub Copilot CLI in a Codespace. Learners use the preconfigured agents in `.github/agents/` to produce a small static Project Pulse dashboard.

The exercise is driven by GitHub Actions, not by a package manager or application framework:

- `.github/steps/` contains the learner-facing instructions for each exercise stage.
- `.github/workflows/0-start-exercise.yml` starts the exercise and enables Step 1.
- `.github/workflows/1-step.yml` through `4-step.yml` validate learner commits and advance the exercise issue.
- `scripts/validate-exercise.sh` checks repository structure, configuration syntax, prompt conventions, workflow conventions, and required learner outputs.
- `.github/project-pulse-brief.md` is the product/implementation brief for Project Pulse.
- `.github/outline/...` describes the intended exercise flow and grading behavior.

The Codespace setup lives in `.devcontainer/` and `.vscode/`:

- `postCreate.sh` installs Copilot CLI and creates the initial `docs/agent-team.md` starter.
- `postStart.sh` starts Copilot CLI with `--allow-all --enable-all-github-mcp-tools`.
- `.vscode/tasks.json` opens that terminal automatically in the editor area.

## Build, test, and lint commands

Run the repository-wide exercise validation from the repository root:

```bash
bash scripts/validate-exercise.sh
```

The script is executable, so this is also valid:

```bash
./scripts/validate-exercise.sh
```

There is no application build or package-install step in the template. Use these focused checks when changing one type of file:

```bash
bash -n .devcontainer/postCreate.sh
bash -n .devcontainer/postStart.sh
python3 -m json.tool .devcontainer/devcontainer.json
python3 -m json.tool .vscode/tasks.json
for file in .github/workflows/*.yml; do ruby -e "require 'yaml'; YAML.load_file(ARGV.fetch(0))" "$file"; done
```

For learner dashboard output, validate JSON and preview the app with:

```bash
python3 -m json.tool app/project-data.json
python3 -m json.tool .vscode/launch.json
python3 -m http.server 5500 --directory app
```

The expected preview URL is `http://localhost:5500/index.html`. If learner files are not being checked by the full script, they can be checked directly with the relevant commands above.

## Architecture and learner outputs

The custom-agent team is prebuilt and should normally remain in `.github/agents/`:

- `orchestrator.agent.md` coordinates phases and delegates work; it does not implement files.
- `planner.agent.md` produces implementation plans; it does not write code.
- `designer.agent.md` owns UX, accessibility, information hierarchy, and visual decisions.
- `coder.agent.md` implements assigned code and support configuration.

The exercise's expected learner-created files are:

- `docs/agent-team.md`
- `docs/project-pulse-plan.md`
- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`
- `docs/final-handoff.md`

Do not add these learner output files to the template before the exercise reaches the corresponding step. `scripts/validate-exercise.sh` explicitly verifies that the learner answer files are not tracked in the template.

## Project Pulse conventions

- Use the exact title `Project Pulse`.
- `app/index.html` must link `styles.css` and reference/load `project-data.json`.
- Render visible cards using the `project-card` class.
- Show project `status`, `recentActivity`, and `priority` values in the UI.
- `app/styles.css` must include `.dashboard` and `.project-card` selectors, with polished card styling such as `border-radius` and `box-shadow`.
- `app/project-data.json` must use a top-level `projects` array. Every project should include `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` must be strict JSON with no comments.
- The launch configuration must be named `Run Project Pulse Dashboard`, set `cwd` to `${workspaceFolder}/app`, serve with `python3 -m http.server 5500`, and open `http://localhost:%s/index.html`.

## Agent and workflow conventions

- Delegate with explicit file scopes and dependencies. Run agents in parallel only when their file scopes do not overlap and there is no data dependency.
- Preserve the separation between Orchestrator, Planner, Designer, and Coder responsibilities.
- Do not stage, commit, or push changes from agent definitions or automated implementation prompts unless the learner explicitly asks Copilot CLI to perform git operations.
- Exercise step instructions and workflow keyphrase checks should use the Skills exercise toolkit actions rather than inline shell checks.
- Step workflows skip template initialization pushes and branch-creation pushes.
- New or changed exercise prompts should keep Markdown prompt lines wrapped and use the existing left-aligned `>[!NOTE]`, prompt badge, and `> ```prompt` format.
- Keep `.github/agents/` prebuilt: learners should select and use these agents rather than authoring replacement definitions.
