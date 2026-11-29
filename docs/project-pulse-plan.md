# Project Pulse Implementation Plan

## Summary and acceptance criteria

Build a dependency-free static dashboard from `.github/project-pulse-brief.md`.
It must be titled **Project Pulse**, load its stylesheet and JSON data, and
render a visible `.project-card` for every project. Cards show the owner,
status, recent activity, and priority. The responsive layout must have a
`.dashboard` selector, readable hierarchy, accessible markup and status
labels, and polished card styling including `border-radius` and `box-shadow`.
The VS Code launch configuration must serve `app/` and open `index.html`.

## Ordered phases and file ownership

1. **Plan and agree on the UI/data contract — Planner.** Read the brief and
   repository instructions. Define the project fields, page sections, card
   class hooks, error/loading states, and acceptance criteria. This plan is
   saved in `docs/project-pulse-plan.md`.
2. **Design the experience — Designer.** Own `app/styles.css`. Define
   responsive layout, typography, color contrast, status/priority treatments,
   focus visibility, and reduced-motion behavior. Coordinate the class hooks
   with the Coder before implementation.
3. **Implement app and launch — Coder.** Own `app/index.html`,
   `app/project-data.json`, and `.vscode/launch.json`. Use semantic HTML,
   render data from a top-level `projects` array, handle unavailable or invalid
   data visibly, and use safe DOM text insertion. Keep the implementation
   static and dependency-free.
4. **Integrate and validate — Orchestrator.** Review the outputs against the
   brief and agent-team responsibilities, validate both JSON files and the
   repository exercise, and open the dashboard through a local HTTP server.
   Record the outcome and any limitation in `docs/final-handoff.md`.
5. **Document the team — Orchestrator.** Record each agent, configured target
   model, responsibility, and definition path in `docs/agent-team.md`.

## Dependencies and parallel work

The Planner's contract and class hooks precede implementation. Once those are
agreed, Designer can implement the stylesheet in parallel with Coder's HTML,
JSON, and launch configuration because their file scopes do not overlap.
Integration and validation follow both implementation branches. The final
handoff depends on the validation results.

## Data and edge cases

Each project contains `name`, `owner`, `status`, `recentActivity`, and
`priority`. Render the provided values as text rather than HTML. Show a clear
loading message while fetching JSON and a visible error message if it cannot
be loaded or does not contain a valid projects array. Preserve readable
status and priority text so color is never the sole indicator.

## Launch and validation

Create strict JSON in `.vscode/launch.json` with the configuration name
`Run Project Pulse Dashboard`, `cwd` `${workspaceFolder}/app`, command
`python3 -m http.server 5500`, and a ready action that opens
`http://localhost:%s/index.html`.

Run `python3 -m json.tool app/project-data.json`,
`python3 -m json.tool .vscode/launch.json`, and
`bash scripts/validate-exercise.sh`. Start the app using
`python3 -m http.server 5500 --directory app` and request
`http://localhost:5500/index.html` to verify the dashboard page is served
instead of a directory listing.
