# A reusable PRD prompt for Codex

Fill in the brief below, then paste everything from “My request” onward into Codex. A rough description is enough to start. One example of a real task someone struggles with is more useful than a long feature list.

## My request

Codex, help me turn this product idea into a set of Markdown product requirements documents (PRD) that I can review with users and hand to a developer. Write for both audiences. Keep all deliverables inside the output folder. This is a documentation task.

### My brief

- **Product and problem** — [Working name, who experiences the problem, and why it matters.]
- **One real workflow** — [Who starts it, what they do today, where it breaks down, and what a successful outcome would look like.]
- **First release** — [What must work on day one? What can wait? Write “undecided” where needed.]
- **Constraints and evidence** — [Devices, operating conditions, deadlines, existing code, interviews, or other source material.]
- **Output folder** — [A dedicated directory, e.g. `planning/library-booking/`.]
- **Past output examples, if available** — [Paths to a previous project's `docs/` and `context/` folders.]

### How to work with me

Use the sections in [my Google Slides PRD template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing) and the organization and level of detail in my past output examples. Derive product facts from **this brief**, my answers, and evidence about **this product**. Treat the deck's workshop, points, and attendance examples as illustrations. If the link is inaccessible, use the section list below.

Interview me before writing the PRD. Ask me **at least 50 distinct, numbered questions** about the whole product. Use the 60 questions below as the default interview. In your first reply, briefly reflect my product idea and ask the first six questions. Wait for my reply before each new batch. Use the names, examples, and decisions from my answers to tailor subsequent questions. If the brief already answers a question or a topic does not apply, replace it with a substantive question about another gap. Count only questions actually put to me.

Accept short answers, “undecided,” and “not applicable.” Keep track of answers by question number across turns. Follow up when ambiguity would change a requirement. After the final batch and my reply, summarize the agreed scope and outstanding decisions, then write the complete document set below. Carry unresolved choices into the draft as open questions.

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

Use `context/project-overview.md` as the PRD entry point. Include the product name, draft version and date, a short scope summary, a glossary where needed, and relative links to the documents below.

| Planning file under `docs/` | What I need to review |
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

Use `context/` for the project record. Put verifiable behavior and its evidence in `current-state.md`, actual technical structure in `architecture.md`, observed conventions in `code-standards.md` and `ui-context.md`, accepted choices and their reasons in `decision-log.md`, and work status in `progress-tracker.md`. If implementation evidence is unavailable, a brief `unverified` entry is sufficient. A finished PRD counts as documentation progress.

### Before handing it back

Walk through the main story from the user's first action to its outcome. Check that the swimlane, permissions, screens, data, manual, and acceptance criteria agree. Give each business rule one primary home and link to it elsewhere. Distinguish confirmed requirements, proposals, open questions, and verified behavior. Where sources conflict, identify the decision I need to make. Finish with the path to the PRD entry point and the open decision that would most affect the first release, if one remains.
