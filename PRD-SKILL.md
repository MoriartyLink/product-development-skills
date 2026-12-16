# Writing my PRD

Start with one real task somebody needs to finish. Help me decide what belongs in the first version and write a PRD that a developer can build from. Use this file to find the right notes as we work. The four practices below adapt Claude Academy’s AI Fluency framework to my PRD process. [AI Fluency: Framework and foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations)

## Delegation · Decide who does what

Read my [usual decisions](decision-as-usual.md) and [working context](working-context.md) before the interview. I own the product priorities and trade-offs. You can organize the evidence, propose options, draft stories, and spot gaps. Treat the questions in my working context as open. Use past preferences to guide discovery and my current answers to set requirements.

## Description · Get specific about what I want

Tell me what you think I want to build in a sentence. Use a real example from my brief if I gave you one. Find out who has the problem, what they do today, and what a good first version would let them finish.

If I share an old document, use it to see how I like things organized. Get the facts for this product from me and from evidence I share about it. Use the slide template for the topics to cover. The file lists below also work if the slides are unavailable. [PRD slide template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing)

- Read existing conversation, source files, and confirmed answers before asking questions.
- Use the [discovery questions](discovery-questions.md) as an optional coverage bank. Ask only about critical gaps, in batches of up to six. There is no minimum question count.
- Reuse confirmed answers. Accept “undecided” and “not applicable.” Keep unresolved choices visible and continue independent drafting.
- Keep the smallest useful MVP. Use short requirements and critical exceptions; remove helper paragraphs and editing tips from the deliverable.
- When enough information is available, summarize scope and open decisions, then create the editable HTML and supporting Markdown.

Follow [the reusable prompt](codex-prd-prompt%20v2.md) for the visual document requirements. Use [MVP-PRD-Template.html](MVP-PRD-Template.html) for layout and editing behavior. It is a blank reusable template; fill its placeholders with evidence for the current product. Preserve goal/task/tool cards with task owners, past tools, and system tools. Mark inferred past tools **Assumed**. Use flexible role-based swimlanes with small actions, decisions, handoffs, and critical exception paths.

When I give a vague answer or face two plausible choices, use the [writing micro-skills](micro-skills.md) to turn the answer into a requirement I can check. Use the [PRD document structure](prd-structure.md) for the files, audience, and handoff.

## Discernment · Try the draft against a real case

Read [mistakes to check](mistakes-to-check.md). Walk through one story as the person doing the work, then change one condition. Trace both outcomes through permissions, data, screens, and acceptance criteria. Compare the result with what I actually asked for. If the draft makes the wrong promise, revisit the relevant answer, ask a focused follow-up if needed, and revise the affected documents. Repeat this check as the description gets clearer.

## Diligence · Make the handoff trustworthy

Show what I agreed to, what you proposed, and what evidence supports claims about the current product. Mark behavior without evidence as `unverified`. Identify who owns an unresolved decision. Keep private examples out of reusable notes. Make AI's drafting role and the decisions needing human review clear to the people who will use the PRD. Finish with paths to the HTML and `context/project-overview.md` and the open choice that matters most for the first release.

## Learn from this cycle

Keep product-specific choices in the product’s decision log. If I confirm a lasting preference, update the usual decisions. If a review catches a recurring mistake, update the mistakes list. Put a better interview question in the question bank and a reusable writing technique in the micro-skills file. Revise the existing entry when my preference changes. Carry the lesson forward in words that will make sense on a different product.
