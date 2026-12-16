# Give me one place to start reading

Find out where I want the files saved. Keep this work to documentation and put everything in that folder. Start with `context/project-overview.md`. Give me the product name, draft version and date, scope of the first release, and any terms people need to know. Use relative links to each file so I can follow a decision from the overview to the details.

### What I want to build · `docs/`

| File | What I want to find there |
| --- | --- |
| `vision.md` | Who has the problem, how the product could help, what’s in scope, and how we’ll know it helped. Label any suggested target as a proposal. |
| `roadmap.md` | What comes first, what depends on it, and how I’ll know each stage is ready. Use dates I’ve supplied. |
| `goals-tasks-tools.md` | For each part of the product, show the goal, how people do the task today, what changes, and which tools or alternatives they could use. |
| `archetypes.md` | Who uses it, what each person needs, and what they’re allowed to do. Include the devices, connected systems, and working conditions that matter. Flag choices still open. |
| `swimlanes.md` | Walk through one task from start to finish. Show who acts, who takes over next, and what happens if a step fails. Mirror these steps in Markdown; use visual role-based diagrams in the HTML. |
| `user-stories.md` | Give each story a stable ID. Say who wants to do what, why, and what someone can check to tell it worked. Cover the important failures and access rules. |
| `screens-list.md` | For each story, show which screen serves it, who uses it, what they can do, and what they see while waiting or after an error. |
| `navigation-list.md` | Show where each user starts, which screens they can reach, and where each action takes them. Link back to the story. |
| `attributes-list.md` | For each piece of data, explain what it means, who provides or sees it, when it’s required, what makes it valid, and how it connects to other records. Mark open rules. |
| `user-manual.md` | Give each role short steps for its main tasks. Mark a procedure as planned until someone verifies it. |

### What we know so far · `context/`

| File | What belongs there |
| --- | --- |
| `current-state.md` | What works today and the code, test, or demo that shows it. |
| `architecture.md` | How the parts that already exist fit together. |
| `code-standards.md` | Coding habits visible in the actual code. |
| `ui-context.md` | Screen layouts and controls people can see in the product today. |
| `decision-log.md` | What we decided and why. |
| `progress-tracker.md` | What we’ve finished and what comes next. Count a finished PRD as documentation work. |

### Editable HTML · `MVP-PRD-Template.html`

Use the bundled HTML as a layout reference. Replace Event Pass content with evidence for the current product. Include the overview, full cycle, modules, reference tables, and separate role manuals. Show Version 0.0.1 in metadata and at the bottom unless a different version is requested.

For every module, keep the goal arrow and yellow task cards with user owners. Place yellow Past tool cards and blue System tool cards beneath their tasks. Alternatives are past methods, not extra product features. Mark unconfirmed tools Assumed.

Use actual roles and System as swimlanes. Split combined actions into short steps, preserving decisions and exception paths. Keep diagrams editable and new modules usable. Preserve Save HTML, navigation, scrolling, and print behavior. Update embedded state and saved markup together. Verify parsing and rendering; report any visual checks not performed.
