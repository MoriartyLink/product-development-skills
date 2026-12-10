---
name: prd-discovery
description: Interview a product owner about a product idea or first release, then turn the answers into linked Markdown product requirements documents for user review and developer handoff.
---

# PRD discovery

## Start with the brief

Work from the product idea, one real workflow, first-release priorities, constraints, available evidence, and any past output examples the user shares. A rough description is enough to begin. Establish the output folder before writing files. Keep the deliverables there and limit the work to documentation.

Use the section coverage in the [PRD template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing). If it is unavailable, the bundled document structure provides the section list. Use past projects to guide organization and detail. Ground product facts in this brief, the user's answers, and evidence from this product.

## Conduct the interview

1. Briefly reflect the product idea in your first reply and ask the first six numbered questions. At the start of each cycle, read the current [discovery questions](discovery-questions.md) and use them as the interview guide.
2. Wait for the user's answers before each new batch. Track answers by question number across turns. Accept short answers, “undecided,” and “not applicable.”
3. Tailor later questions to the people, examples, and decisions already mentioned. Replace answered or inapplicable questions with substantive gaps. Follow up when ambiguity would change a requirement.
4. Cover the whole product and ask at least 50 distinct numbered questions. Count only questions actually put to the user. After the user answers the final batch, summarize agreed scope and outstanding decisions, then write the document set. Carry unresolved choices into the draft as open questions.

## Write and review the PRD

Follow the [PRD document structure](#prd-document-structure) to create the linked planning documents and project record. Distinguish confirmed requirements, proposals, open questions, and verified behavior. Give each business rule one primary home and link to it elsewhere.

Walk through the main story from its first action to its outcome, including the consequential exception. Check that the swimlane, permissions, screens, data, manual, and acceptance criteria agree at each step. Surface conflicting sources as decisions for the user. Finish with the path to `context/project-overview.md` and the open decision with the greatest impact on the first release, if one remains.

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
