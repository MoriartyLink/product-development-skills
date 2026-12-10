---
name: prd-discovery
description: Interview a product owner about a product idea or first release, then turn the answers into linked Markdown product requirements documents for user review and developer handoff.
---

# PRD discovery

## Start with the brief

Work from the product idea, one real workflow, first-release priorities, constraints, available evidence, and any past output examples the user shares. A rough description is enough to begin. Establish the output folder before writing files. Keep the deliverables there and limit the work to documentation.

Use the section coverage in the [PRD template](https://docs.google.com/presentation/d/17RV8TUWnpRKk9Hlz7eUbz0ib7jvVD1l9ei3a_HVzwBI/edit?usp=sharing). If it is unavailable, the bundled document structure provides the section list. Use past projects to guide organization and detail. Treat the template's workshop, points, and attendance examples as illustrations. Ground product facts in this brief, the user's answers, and evidence from this product.

## Conduct the interview

1. Briefly reflect the product idea in your first reply and ask the first six numbered questions. Use the 60-question [interview guide](references/interview-questions.md) as the default.
2. Wait for the user's answers before each new batch. Track answers by question number across turns. Accept short answers, “undecided,” and “not applicable.”
3. Tailor later questions to the people, examples, and decisions already mentioned. Replace answered or inapplicable questions with substantive gaps. Follow up when ambiguity would change a requirement.
4. Cover the whole product and ask at least 50 distinct numbered questions. Count only questions actually put to the user. After the user answers the final batch, summarize agreed scope and outstanding decisions, then write the document set. Carry unresolved choices into the draft as open questions.

## Write and review the PRD

Follow the [PRD document structure](references/prd-document-structure.md) to create the linked planning documents and project record. Distinguish confirmed requirements, proposals, open questions, and verified behavior. Give each business rule one primary home and link to it elsewhere.

Walk through the main story from its first action to its outcome, including the consequential exception. Check that the swimlane, permissions, screens, data, manual, and acceptance criteria agree at each step. Surface conflicting sources as decisions for the user. Finish with the path to `context/project-overview.md` and the open decision with the greatest impact on the first release, if one remains.
