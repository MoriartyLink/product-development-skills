# PRD document structure

Keep every file under the product's designated output folder. Write for the users reviewing the workflow and the developer implementing it.

## Entry point

Use `context/project-overview.md` to introduce the product, draft version and date, first-release scope, and any glossary needed to understand the requirements. Link to every planning document and project record using relative paths such as `../docs/vision.md` and `decision-log.md`.

## Planning documents

| Planning file under `docs/` | Review content |
| --- | --- |
| `vision.md` | Problem, proposed solution, affected users, first-release boundaries, and how we will recognize success. Mark any suggested metric or target as proposed. |
| `roadmap.md` | The smallest useful release, later increments, dependencies, and observable exit criteria. Use dates only when supplied. |
| `goals-tasks-tools.md` | Before-and-after workflow, module list, and the user goal, tasks, current tools, proposed tools, and alternatives for each module. |
| `archetypes.md` | User roles, goals, and permissions. For technical archetypes, describe relevant devices, systems, integrations, and operating constraints. Identify choices still open. |
| `swimlanes.md` | Trace the main workflow from trigger to outcome. Show who acts at each step, what the system does, and where work changes hands. Include the consequential exception path. A role-column table is sufficient. |
| `user-stories.md` | Give each in-scope story a stable ID, actor, goal, and reason. State acceptance criteria as observable outcomes for the normal path and meaningful failures or permission boundaries. |
| `screens-list.md` and `navigation-list.md` | Map stories to screens, roles, actions, and relevant states. Show where users enter, what they can reach, and where they land after each action. |
| `attributes-list.md` | For data needed by the stories, identify its meaning, who supplies it, requiredness, validation, visibility, and relevant relationships. Flag unresolved rules. |
| `user-manual.md` | Draft short, role-based instructions for the main tasks. Label proposed procedures as planned until verified. |

## Project record

| File under `context/` | What to record |
| --- | --- |
| `current-state.md` | Verified behavior and the test, demo, code, or observed result supporting it. |
| `architecture.md` | Actual technical structure evidenced by the implementation. |
| `code-standards.md` | Coding conventions observed in this product's code. |
| `ui-context.md` | Interface patterns observed in this product. |
| `decision-log.md` | Accepted choices and their reasons. |
| `progress-tracker.md` | Status of documentation and implementation work. Count a finished PRD as documentation progress. |

Where implementation evidence is unavailable, use a brief `unverified` entry. Keep proposed behavior in the planning documents. Record unresolved choices as open questions in the relevant document and link to them from the overview.
