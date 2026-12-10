---
name: prd-discovery
description: Use this skill to interview someone about a product idea and turn their answers into a full product requirements document (PRD).
---

# How I plan a product

I usually start with a rough idea and one thing someone needs to do. Help me work out the rest by asking questions. By the end, I want a plan I can read, change, and hand to the person building it.

## Start with one real task

Tell me what you think I want to build in a sentence. Use a real example from my brief if I gave you one. Find out who has the problem, what they do today, and what a good first version would let them finish.

If I share an old document, use it to see how I like things organized. Get the facts for this product from me and from evidence I share about it. Use the slide template for the topics to cover. The file lists below also work if the slides are unavailable. [PRD slide template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing)

## Ask me before you write

- Start each cycle with the latest [discovery questions](discovery-questions.md). In your first reply, ask six numbered questions. Wait for my answers before sending the next batch.
- Ask me **at least 50 distinct questions** across the whole product. Count the questions you actually ask me. Keep track of my answers by number.
- Use my answers to shape what comes next. If I already covered something or a question doesn’t fit, ask about a gap. If I say “keep it simple,” ask which step I would remove.
- A short answer is fine. If I say “undecided,” keep the choice open. If I say “doesn’t apply,” move on.
- After I answer the last batch, sum up what belongs in the first version, what can wait, and what I still need to decide. Then write the PRD.

## Give me one place to start reading

Find out where I want the files saved. Keep this work to documentation and put everything in that folder. Start with `context/project-overview.md`. Give me the product name, draft version and date, scope of the first release, and any terms people need to know. Use relative links to each file so I can follow a decision from the overview to the details.

### What I want to build · `docs/`

| File | What I want to find there |
| --- | --- |
| `vision.md` | Who has the problem, how the product could help, what’s in scope, and how we’ll know it helped. Label any suggested target as a proposal. |
| `roadmap.md` | What comes first, what depends on it, and how I’ll know each stage is ready. Use dates I’ve supplied. |
| `goals-tasks-tools.md` | For each part of the product, show the goal, how people do the task today, what changes, and which tools or alternatives they could use. |
| `archetypes.md` | Who uses it, what each person needs, and what they’re allowed to do. Include the devices, connected systems, and working conditions that matter. Flag choices still open. |
| `swimlanes.md` | Walk through one task from start to finish. Show who acts, who takes over next, and what happens if a step fails. A simple table works. |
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

## Check the plan the way someone would use it

Pick one story. Follow the person from their first action to the result, then try a case where something goes wrong. Do the screen, access rule, data, testable outcome, and manual all describe the same thing?

Give each rule one home and link to it elsewhere. Label suggestions as proposals. If we can’t verify how something works today, write `unverified`. If two sources disagree, write down the choice I need to make and link to it from the overview.

Finish by giving me the path to the overview and, if a decision is still open, the one that matters most for the first release.
