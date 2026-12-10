# PRD skill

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

## Decisions I usually make

- I start with one real task. Who does it, what do they do today, and what would a successful finish look like?
- I decide who can see, change, and approve each item. Two people with the same role may have different assignments.
- I put the most frequent action first. I keep labels, status, and errors that help someone finish it.
- I decide what happens after a correction or cancellation. Some details should update immediately. Others need a history.
- I ask what the user sees while waiting, after success, and when something fails.
- I write down the choice and why I made it. When I change my mind, I update the place where the rule lives.

## Micro-skills I use when writing

- **Turn a preference into a requirement.** When I say something should be easy, ask me to walk through it. Write down the action I expect and what I should see afterward.
- **Find the missing rule.** Take a story that sounds finished and change one detail. What if a different person tries it, or the same person tries twice? Use my answer to tighten the acceptance criteria.
- **Capture a trade-off.** When two options both make sense, write down what each would mean for the user. Record my choice, the reason, and what would make me revisit it.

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

## Mistakes to check next time

| Where I can lose time | What to do next cycle |
| --- | --- |
| I have a clear outcome in mind but leave a key constraint implicit. | State the deliverable, its location, and any hard minimum in the first request. |
| An example carries old product details into a new project. | Say what to borrow from the example, such as its questions or document layout. Supply fresh facts for the new product. |
| I settle the normal flow and discover the exception during development. | Before building, walk through one duplicate, one reversal, and one permission failure. Decide what each person sees afterward. |
| Extra screens and explanations accumulate as features grow. | Walk through the most common task. Remove a step or sentence if it serves no decision. |
| A guide ends up in several files and I have to decide which copy to edit. | Keep one home for each topic. Add a file when it answers a distinct question. |

## What I still want to learn about how I work

- When I have several good ideas, how do I actually choose which one to build first?
- Which preferences can I describe up front, and which do I discover only when I try a first version?
- When I give Codex an example, what do I expect it to copy? Which details do I assume it will ignore?
- Which decisions do I want Codex to make on its own, and when do I want it to ask me?
- When I ask for a change, what triggered it? Did I learn something new, or did the first version miss something I already knew?
- What convinces me a feature is good enough to move on?

## What to carry into my next PRD

At the start of a cycle, read my usual decisions and mistakes. Use them to pick better questions. My answers for the current product decide its requirements.

At the end, look for a moment when I had to correct the plan. If I say a preference should carry forward, or the same lesson keeps coming up, update the relevant decision, micro-skill, or mistake here. Write it in one sentence I can use next time. If my preference changed, revise the old entry. Keep choices specific to this product in its decision log. Put a reusable question that helped settle the issue in the [discovery questions](discovery-questions.md).
