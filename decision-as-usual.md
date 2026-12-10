# Decision as usual

A field guide to the questions that shaped myanSEED and the choices recorded during development. Use the questions when reviewing another product. The answers describe this project and can change with the people, workflow, and constraints of the next one.

The project questions below are reconstructed from selected entries in myanSEED’s `context/decision-log.md`. The dates and entry titles identify the source. The log records team decisions, including implementation choices. It identifies the user's own direction explicitly in cases such as office hosting, profile history, and simpler screens.

## Product and workflow

| Question to ask | Decision made in myanSEED | Decision log entry |
| --- | --- | --- |
| Where will someone actually run the app, and how will a trainee reach it from their phone? | The user chose an office computer running the app with local PostgreSQL. Phones would connect over office Wi-Fi. This established the deployment target. | Nov 25 · Use the local-office architecture direction |
| When a trainee corrects their profile after applying, which details should a coordinator see? | Show current details on the active application and preserve a snapshot of each submission. A coordinator can contact the person today and still review what was submitted earlier. | Nov 25 · Separate current profile data from submission history |
| What does the person opening Attendance usually want to do first? | Open directly on Scan. Give Records its own action for the person reviewing or exporting past check-ins. | Nov 26 · Open attendance directly on Scan |
| Who needs to see a program while it is still a draft? | Admins and assigned trainers need it for preparation. Trainee Explore shows published programs. | Nov 26 · Separate management visibility from trainee publication |
| What does “assigned trainer” allow when two trainers teach different sessions in the same program? | Use session assignment to control a trainer’s session listing, attendance reads, and edits. Sharing a program had allowed one trainer to change another’s session. | Nov 27 · Enforce trainer session-level assignment |
| Can a trainee’s printed attendance card also be their login credential? | Keep attendance identification public enough to show staff. Issue a separate private QR credential for sign-in. Showing a card at check-in should never give the person scanning it access to the trainee’s account. | Nov 26 · Separate login credentials from attendance identity |

## Interface and feedback

| Question to ask | Decision made in myanSEED | Decision log entry |
| --- | --- | --- |
| Which words on the main screen help someone complete the task? | At the user's request, remove descriptive paragraphs. Keep labels, actions, status, validation, and errors so people can act and tell what happened. | Nov 25 · Keep main screens free of helper text |
| How do both sides know a password reset is already waiting? | Show the requester a disabled pending action. Show the admin a count of unresolved requests in Settings. One open request represents the outstanding work. | Nov 27 · Surface pending password-reset requests |
| Which actions can sit in a row menu, and which need a deliberate stop? | Group secondary account actions in a three-dot menu. Ask for confirmation before deleting a program and block deletion when related records need to be preserved. | Nov 27 · Group row actions and protect program deletion |
| When grading is incomplete, what can a trainee see? | Release an individual trainee’s answer comparisons and score after grading. Single-choice answers use the answer key, short text requires admin marks, and ratings stay outside numeric totals. | Nov 27 · Release per-trainee assessment results after grading |
| What decision does the admin need to make from Results? | Provide a program-wide report of submissions and grading. Include ungraded work so the admin can see what still needs attention. | Nov 27 · Make Results a program-wide assessment report |

## Payments and exceptions

| Question to ask | Decision made in myanSEED | Decision log entry |
| --- | --- | --- |
| Exactly when has a trainee earned access to paid training? | Keep the application pending through transfer confirmation. Verify the password, complete payment, and show an invoice with an Open training action. | Dec 1 · Require password confirmation and invoice before paid training access |
| If an admin removes someone who paid, what happens to the money and to a later application? | Removal ends participation. The admin retains the completed payment. A later application starts unpaid. | Dec 1 · Removing a paid participant does not refund payment |
| Where do points come from, and what happens if two requests spend the remaining balance? | Use a finite treasury. Record distribution and debit the treasury together in one transaction. Reject a request that exceeds the remaining balance. | Dec 1 · Bound temporary admin minting with a treasury |

## Decisions about the skills collection

These questions summarize requests from the conversation that produced this collection.

| Question | User direction |
| --- | --- |
| What should the PRD interview cover, and how much discovery is enough? | Cover the whole PRD and ask the user at least 50 questions. The resulting guide supplies 60 questions in batches of six as its default. |
| What should the resulting documents look like? | Use the supplied PRD slide deck for coverage and the earlier project's `docs/` and `context/` directories as examples of the written output. |
| Where does reusable product-development work belong? | Move it into a dedicated `product-development-skills` folder under Documents. Give the material skill-oriented names. |

## Using this record on the next project

Start with one real case. Name the person acting, the record changing, and what the next person should see. Ask what happens if the action fails, repeats, or is reversed. Record the agreed answer, why it was chosen, and an outcome someone can check. If the owner has yet to decide, leave the question open.
