# A reusable PRD prompt for Codex — v2.1

Fill in the brief below, then paste everything from “My request” onward into Codex. A rough description is enough to start. One example of a real task someone struggles with is more useful than a long feature list.

## My request

Codex, help me turn this product idea into a simple MVP product requirements document (PRD) in editable HTML, with supporting Markdown documents that I can review with users and hand to a developer. Write for both audiences. Keep all deliverables inside the output folder. This is a documentation task.

### My brief

- **Product and problem** — [Working name, who experiences the problem, and why it matters.]
- **One real workflow** — [Who starts it, what they do today, where it breaks down, and what a successful outcome would look like.]
- **First release** — [What must work on day one? What can wait? Write “undecided” where needed.]
- **Constraints and evidence** — [Devices, operating conditions, deadlines, existing code, interviews, or other source material.]
- **Output folder** — [A dedicated directory, e.g. `planning/library-booking/`.]
- **HTML reference** — [Default: `MVP-PRD-Template.html`; use its layout and editing behavior. Its Event Pass content is sample content unless this project is Event Pass.]
- **Document version** — [Default: `0.0.1`; show the same version in metadata and at the bottom of the HTML.]
- **Past output examples, if available** — [Paths to a previous project's `docs/` and `context/` folders.]

### How to work with me

Use the sections in [my Google Slides PRD template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing) and the organization and level of detail in my past output examples. Derive product facts from **this brief**, my answers, and evidence about **this product**. Treat the deck's workshop, points, and attendance examples as illustrations. If the link is inaccessible, use the section list below.

Read the existing chat, supplied files, and prior decisions first. Reuse confirmed answers. Ask only about missing information that materially changes MVP scope, permissions, business rules, or workflow outcomes. Ask up to six concise questions per batch. There is no minimum question count. The question bank below is optional coverage guidance, not a mandatory interview.

Accept short answers, “undecided,” and “not applicable.” Continue drafting independent sections while awaiting answers. If enough information is available, proceed directly to the documents. Mark unresolved decisions as **Open decision** and proposed past tools as **Assumed**; never present assumptions as confirmed facts. Do not import product facts from unrelated examples.

### Writing and scope

- Keep the smallest useful MVP based on confirmed requirements. Do not add features to fill template space.
- Use short, concrete text: actions, rules, permissions, outcomes, and critical exceptions.
- Remove helper paragraphs, editing tips, workshop instructions, placeholder screenshots, and repeated explanations from the delivered PRD. Keep meaningful diagram labels, role names, decision labels, and accessible control labels.
- Retain important unknowns without inventing answers. Avoid speculative implementation details and numerical targets.
- Use separate manuals for the roles that actually use the product. Include only prerequisites, actions, outcomes, and recovery steps that matter.

### Goal, task, and tool diagrams

Preserve the visual card layout from the HTML reference; do not replace it with a table. Include a full-cycle overview and one diagram per module.

- Show a short goal at the top, with a horizontal arrow toward it.
- Use yellow task cards in process order. Each task names its responsible user role.
- Under each task, show a yellow **Past tool** card and a blue **System tool** card. “Alternatives” means the tools or methods used before this system, such as paper forms, spreadsheets, email, phone calls, or printed lists.
- Use past tools supported by evidence. If a plausible example is needed but unconfirmed, mark the card **Assumed**. If no sensible inference exists, mark it **Open decision**.
- Cover each relevant user role in each module. Do not invent participant tasks in an organizer-only module. Show automated work in the System swimlane.
- Keep cards editable, text readable, and task-to-tool alignment clear. Preserve task add/remove and highlight controls.

### Swimlanes

Use one full-cycle swimlane and a separate swimlane for each module. Use actual user roles plus System as lanes. Break combined actions into small, concrete steps that together form a complete process: for example, enter details → accept consent → submit → validate → send verification → confirm email.

Use short action labels. Show start/end, handoffs, decisions with named branches, and critical rejection or retry paths. Place each step in the correct lane. Do not force every module into seven fixed steps or the same sequence. Connect arrows to the actual nodes; avoid overlaps and clipped labels. Keep detailed module steps consistent with the overview, requirements, screens, and manuals.

### Discovery interview

**1. Problem, vision, and success**

1. Who feels this problem most often?
2. Walk me through the last time it happened. Where did the difficulty start?
3. How do people handle it today?
4. What does the current workaround cost them in time, effort, money, or missed outcomes?
5. What would one successful use of the product look like from the user's perspective?
6. What evidence would convince you the product improved that outcome?

**2. Users and responsibilities**

7. Which distinct roles take part in delivering that outcome?
8. What is each role trying to accomplish?
9. Who can start using the product, and how do they gain access?
10. Which actions require special permission?
11. Whose records can each role see or change?
12. What happens to ongoing work when someone changes roles or leaves?

**3. Scope, modules, and alternatives**

13. Which capabilities are essential to deliver the first useful release?
14. What is explicitly outside the product's scope?
15. If you had to launch with one fewer capability, which could wait?
16. Which tasks should each module bring together for the user?
17. Which existing tools must people keep using alongside the product?
18. What alternative would users choose if this product did not exist, and why might they prefer it?

**4. Workflows and handoffs**

19. What event starts the most important workflow?
20. What must already be true before someone can start it?
21. Using one realistic example, what steps take it from start to finish?
22. At each handoff, how does the next person know what to do?
23. Which steps should the system perform automatically?
24. Which other workflow has a different trigger, owner, or outcome and needs its own swimlane?

**5. Business rules and acceptance criteria**

25. What states can the main item move through during its lifetime?
26. What conditions allow or block its most important state change?
27. What should happen if someone submits twice or two people act on the same item?
28. When can someone correct, cancel, or reverse a completed action?
29. Give me a valid example a reviewer could use to test the main story. What should they observe?
30. Give me a case that should be rejected. What should the user see, and what should happen to the record?

**6. Screens and navigation**

31. Where should each role land when they open the product?
32. What information does the user need on the main screen to decide their next action?
33. Which tasks need a dedicated screen or another interface?
34. How should someone find an existing item when they have many to choose from?
35. Where should users land after they finish a task or return to unfinished work?
36. What should users see when a screen is empty, loading, or unable to load?

**7. Data and attributes**

37. What records does the product need to keep, and how are they related?
38. For one representative record, what fields are needed and who supplies each one?
39. Which fields are required at creation, and which can be filled in later?
40. What makes a value invalid or a record a duplicate?
41. Which changes need a history showing who changed what and when?
42. What retention, export, or deletion rules apply to these records?

**8. Technical and operating constraints**

43. On which devices and in what physical setting will people use the product?
44. Which languages, accessibility needs, or assistive technologies must it support?
45. What should still work during a service or connectivity interruption?
46. Which external systems exchange data with this product, and which one owns the authoritative copy?
47. What security or privacy obligations affect how the product handles data?
48. At your busiest expected workload, what response time would still let users finish their task?

**9. Roadmap and release decisions**

49. Who should try the first release, and in what setting?
50. Which dependency could prevent that pilot from starting?
51. What milestone or deadline should shape the order of delivery?
52. Which product assumption would be most expensive to discover was wrong after launch?
53. What would the pilot need to demonstrate before you approve a wider release?
54. Which later capability becomes worthwhile only after the first release succeeds?

**10. User manual, support, and evidence**

55. What setup must a first-time user complete before following the main procedure?
56. Which step is a new user most likely to misunderstand?
57. What common mistake should the manual help a user recover from on their own?
58. When recovery needs help, who handles it and what information do they need?
59. Which parts already work today, and what code, test, demo, or observed result can verify them?
60. Which decisions are still open, and who can settle each one?

### What to deliver

Create `MVP-PRD-Template.html` in the output folder using the supplied HTML reference. Include the overview, module diagrams, reference tables, and role-specific manuals. Keep editable fields/cards, horizontal diagram scrolling, navigation, Save HTML, and print support. Preserve changes in the embedded JSON and saved HTML. Display **Version 0.0.1** at the document bottom unless another version is supplied. Do not overwrite a reference file unless requested.

The HTML needs per-task owners and flexible swimlane graph data, not only text changes. Keep embedded data, runtime rendering, and the initial saved markup consistent. New modules must also have usable editable diagrams; do not leave their swimlanes blank. Verify JavaScript parsing and rendering, and inspect the visual layout if browser tools are available. Report any verification limits honestly.


Use `context/project-overview.md` as the PRD entry point. Include the product name, draft version and date, a short scope summary, a glossary where needed, and relative links to the documents below.

| Planning file under `docs/` | What I need to review |
| --- | --- |
| `vision.md` | Problem, proposed solution, affected users, first-release boundaries, and how we will recognize success. Mark any suggested metric or target as proposed. |
| `roadmap.md` | The smallest useful release, later increments, dependencies, and observable exit criteria. Use dates only when supplied. |
| `goals-tasks-tools.md` | Before-and-after workflow, module list, and the user goal, tasks, current tools, proposed tools, and alternatives for each module. |
| `archetypes.md` | User roles, goals, and permissions. For technical archetypes, describe relevant devices, systems, integrations, and operating constraints. Identify choices still open. |
| `swimlanes.md` | Trace the main workflow from trigger to outcome. Show who acts at each step, what the system does, and where work changes hands. Include the consequential exception path. Mirror the HTML swimlane steps in Markdown; the HTML must contain the visual role-based diagram. |
| `user-stories.md` | Give each in-scope story a stable ID, actor, goal, and reason. State acceptance criteria as observable outcomes for the normal path and meaningful failures or permission boundaries. |
| `screens-list.md` and `navigation-list.md` | Map stories to screens, roles, actions, and relevant states. Show where users enter, what they can reach, and where they land after each action. |
| `attributes-list.md` | For data needed by the stories, identify its meaning, who supplies it, requiredness, validation, visibility, and relevant relationships. Flag unresolved rules. |
| `user-manual.md` | Draft short, role-based instructions for the main tasks. Label proposed procedures as planned until verified. |

Use `context/` for the project record. Put verifiable behavior and its evidence in `current-state.md`, actual technical structure in `architecture.md`, observed conventions in `code-standards.md` and `ui-context.md`, accepted choices and their reasons in `decision-log.md`, and work status in `progress-tracker.md`. If implementation evidence is unavailable, a brief `unverified` entry is sufficient. A finished PRD counts as documentation progress.

### Before handing it back

Walk through the main story from the user's first action to its outcome. Check that the swimlane, permissions, screens, data, manual, and acceptance criteria agree. Give each business rule one primary home and link to it elsewhere. Distinguish confirmed requirements, proposals, open questions, and verified behavior. Where sources conflict, identify the decision I need to make. Finish with paths to the HTML and PRD entry point and the open decision that would most affect the first release, if one remains.
