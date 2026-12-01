# Project Pulse Implementation Plan

## 1. Overview / goal

Build **Project Pulse**: a small static dashboard (plain HTML, CSS and vanilla JavaScript, with no build step and no third-party libraries) that loads `app/project-data.json` and shows, for each project, the **name, owner, status, recentActivity and priority**, plus a short summary. It should be a polished, card-based, accessible and responsive frontend (not a plain page). It runs from the VS Code **Run Project Pulse Dashboard** launch configuration, which serves `app/` and opens `index.html` (not a directory listing).

Sources: `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, `.github/agents/*.agent.md`.

## 2. File assignments

| File | Owner agent | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Markup plus inline vanilla JS that `fetch`es `project-data.json` and renders one `.project-card` per project, using the Designer's class names and structure. Title is exactly "Project Pulse"; links `styles.css`. |
| `app/styles.css` | Designer | Visual design, layout, typography, status and priority badges, accessibility (contrast, focus), responsive grid. Must include `.dashboard`, `.project-card`, `border-radius`, `box-shadow`. |
| `app/project-data.json` | Coder | Sample data and schema: a top-level `projects` array; every project has `name`, `owner`, `status`, `recentActivity`, `priority` (plus `id`, `summary`). The file already exists, so check it and keep it, not rewrite it. |
| `.vscode/launch.json` | Coder | Strict JSON (no comments). A configuration named **Run Project Pulse Dashboard** that runs `python3 -m http.server 5500` with `cwd` `${workspaceFolder}/app` and a `serverReadyAction` that opens `http://localhost:%s/index.html`. |

Each file has exactly one owner. No agent edits another agent's file.

## 3. Responsibilities

### Designer (owns `app/styles.css`)
- Publish the **design contract** first (Phase 1): the class names and HTML structure below, the badge color tokens, and the states.
- Use CSS custom properties for colors, spacing and radius; use a system font stack.
- Create a responsive card grid (`grid-template-columns: repeat(auto-fill, minmax(18rem, 1fr))`) that stacks to one column on narrow screens.
- Make cards polished: `border-radius`, `box-shadow`, readable padding, and a clear hierarchy (name > badges > summary > owner/activity).
- Pair every status and priority badge color with a text label; color is never the only signal. Text and badge contrast must be at least 4.5:1.
- Add visible `:focus-visible` styles and respect `prefers-reduced-motion`.
- Style `.empty-state` and `.error-state`.
- Report design decisions and tradeoffs. Do not edit HTML, JS or JSON.

### Coder (owns `app/index.html`, `app/project-data.json`, `.vscode/launch.json`)
- Check that `app/project-data.json` matches the schema below and is valid JSON. Add fields only if something is missing.
- Build `index.html` with semantic landmarks (`header`, `main`, `footer`), `<title>Project Pulse</title>`, `<h1>Project Pulse</h1>`, `lang="en"` and a viewport meta tag. Link `styles.css`.
- In JS: `fetch('project-data.json')`, check `response.ok`, check that `projects` is an array, and render cards with `textContent` (no unescaped `innerHTML` from data). Show `.empty-state` for an empty array and `.error-state` on fetch or parse failure (including the hint to run via the launch config, not `file://`).
- Use only the class names from the design contract.
- Create `.vscode/launch.json` (see Phase 1C). Report changes, validation results and remaining risks.

## Design contract (shared class names and structure)

```html
<body>
  <div class="dashboard">
    <header class="dashboard-header"><h1>Project Pulse</h1><p class="dashboard-updated">…</p></header>
    <main>
      <section class="summary-bar" aria-label="Status summary">
        <div class="summary-card">…</div>
      </section>
      <section aria-labelledby="projects-heading">
        <h2 id="projects-heading">Projects</h2>
        <ul class="project-grid" role="list">
          <li><article class="project-card">
            <header class="project-card__header">
              <h3 class="project-name">…</h3>
              <span class="badge badge--status-{status}">Status: …</span>
              <span class="badge badge--priority-{priority}">Priority: …</span>
            </header>
            <p class="project-summary">…</p>
            <p class="project-owner">Owner: …</p>
            <p class="project-activity"><time datetime="…">…</time> — …</p>
          </article></li>
        </ul>
        <p class="empty-state" hidden>…</p>
        <p class="error-state" role="alert" hidden>…</p>
      </section>
    </main>
  </div>
</body>
```

Modifier values: status `on-track | at-risk | blocked | on-hold | completed`; priority `high | medium | low`.

## Data schema (`app/project-data.json`)

```json
{
  "updated": "YYYY-MM-DD",
  "projects": [
    {
      "id": "string",
      "name": "string",
      "owner": "string",
      "status": "on-track | at-risk | blocked | on-hold | completed",
      "priority": "high | medium | low",
      "summary": "string",
      "recentActivity": { "date": "YYYY-MM-DD", "description": "string" }
    }
  ]
}
```

## 4. Dependencies

| Task | Depends on | Why |
| --- | --- | --- |
| Design contract (class names + structure) | None | The shared interface for HTML and CSS. |
| Data schema / `app/project-data.json` | None | Defines the fields the renderer reads. |
| `.vscode/launch.json` | None | Only needs to know the `app/` path and `index.html`. |
| `app/index.html` markup + JS | Data schema; design contract | The renderer reads schema fields and outputs contract classes. |
| `app/styles.css` final | Design contract | Selectors must match the classes in the HTML. |
| Integration validation | All of the above | Checks the files work together end to end. |

## 5. Parallel work decisions (phases)

**Phase 1 (parallel):** no file overlap, no data dependencies.
- 1A Designer: finalize the design contract (above) and badge tokens. Can start `app/styles.css`.
- 1B Coder: check and finalize `app/project-data.json` against the schema.
- 1C Coder: create `.vscode/launch.json`, for example:
  ```json
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Run Project Pulse Dashboard",
        "type": "node",
        "request": "launch",
        "runtimeExecutable": "python3",
        "runtimeArgs": ["-u", "-m", "http.server", "5500"],
        "cwd": "${workspaceFolder}/app",
        "console": "internalConsole",
        "serverReadyAction": {
          "action": "openExternally",
          "pattern": "Serving HTTP on .* port (\\d+)",
          "uriFormat": "http://localhost:%s/index.html"
        }
      }
    ]
  }
  ```
  (`type: node` uses VS Code's built-in JS debugger, so no Python extension is needed. `-u` turns off output buffering so `serverReadyAction` sees the "Serving HTTP" line.)

  1B and 1C are both the Coder's, but they touch different files, so they can run at the same time or back to back.

**Phase 2 (parallel):** `app/index.html` (Coder) and `app/styles.css` (Designer). They are separate files and depend only on the fixed Phase 1 contract and schema. **Rule:** any class-name change goes through the Orchestrator and updates the contract in this plan. Neither agent edits the other's file.

**Phase 3 (sequential):** integration and validation (Orchestrator → Coder runs the checks; Designer reviews the visual and accessibility result). This must come after Phase 2 because it tests the combined output. Any fixes go back to the file's owner.

## 6. Validation expectations

1. **JSON is valid:** `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both exit 0.
2. **Schema:** every project has `name`, `owner`, `status`, `recentActivity`, `priority`; the top-level key is `projects`.
3. **Required strings:**
   - `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
   - `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
   - `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`.
4. **Contract match:** every class used in `index.html` has a selector in `styles.css` (grep both files against the contract list).
5. **Serves correctly:** `cd app && python3 -m http.server 5500`, then `curl -sf http://localhost:5500/index.html` and `curl -sf http://localhost:5500/project-data.json` both succeed.
6. **Launch config works:** running **Run Project Pulse Dashboard** opens `/index.html` (the dashboard, not a directory listing). The browser console shows no errors. All 6 sample projects render with every field.
7. **States:** a temporarily empty `projects` array shows `.empty-state`; a broken JSON file or a 404 shows `.error-state`. Revert after testing.
8. **Responsive:** no horizontal scroll at 360px; the grid uses more columns at ≥768px and ≥1200px.
9. **Accessibility:** one `h1`; `header`/`main` landmarks; text contrast at least 4.5:1; badges have text labels, not just color; visible focus styles; `lang="en"`; no images without `alt`. Lighthouse/axe accessibility score ≥ 90 if available.
10. **Git:** no agent stages, commits or pushes; the learner does that.

## Edge cases
- Opening `index.html` via `file://` blocks `fetch`, so show an error that points to the launch config.
- Unknown `status` or `priority` values: fall back to a neutral badge class.
- Missing optional fields (`summary`, `recentActivity.date`): render a placeholder, don't crash.
- Long names or summaries: wrap text (`overflow-wrap: anywhere`).
- Port 5500 already in use: the server fails, so stop the other process. Port is a fixed, deterministic choice.
