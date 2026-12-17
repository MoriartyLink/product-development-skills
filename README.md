# Product Development Skills

[![Version](https://img.shields.io/badge/version-0.0.1-2563eb)](MVP-PRD-Template.html) [![Template](https://img.shields.io/badge/template-editable%20HTML-16a34a)](MVP-PRD-Template.html) [![Prompt](https://img.shields.io/badge/prompt-v2.1-7c3aed)](codex-prd-prompt%20v2.md) [![License](https://img.shields.io/badge/license-MIT-6b7280)](LICENSE)

A reusable PRD workflow for existing software projects. Clone this repository into a project, let Codex inspect its code and notes, and fill a **copy** of the blank HTML template. The resulting MVP product requirements document records verified behavior, assumptions, and open decisions in an editable format.

## Use it in an existing project

From the root of your project, clone this repository into a subfolder:

```sh
git clone https://github.com/MoriartyLink/product-development-skills.git
```

Then ask Codex:

```text
Read product-development-skills/codex-prd-prompt v2.md and
product-development-skills/PRD-SKILL.md.

Inspect this project to understand its users, implemented workflows, screens,
data, permissions, and integrations. Use code, configuration, tests, and project
notes as evidence. Distinguish verified behavior from planned requirements.

Create a simple MVP PRD for this project. Fill a copy of
product-development-skills/MVP-PRD-Template.html and save the completed HTML
at docs/MVP-PRD.html. Keep the blank template unchanged. Create the supporting
Markdown documents in docs/ and context/ as directed by the prompt.

For each module, show the goal, short tasks, responsible users, past tools,
and system tools. Mark any inferred past tool Assumed. Make the swimlanes show
small steps, handoffs, decisions, and critical exceptions. Keep only essential
MVP text. Reuse facts already available and ask me only about critical gaps.
```

Review the generated PRD against the project. Open `docs/MVP-PRD.html` in a browser, edit fields or cards, and select **Save HTML** to keep a copy. The template version appears at the bottom of the document.

## Files in this repository

| File | Purpose |
| --- | --- |
| [PRD-SKILL.md](PRD-SKILL.md) | Discovery and review workflow. |
| [codex-prd-prompt v2.md](codex-prd-prompt%20v2.md) | Reusable instructions for Codex. |
| [MVP-PRD-Template.html](MVP-PRD-Template.html) | Blank, editable HTML template, version 0.0.1. |
| [discovery-questions.md](discovery-questions.md) | Optional questions for missing product facts. |
| [prd-structure.md](prd-structure.md) | Structure for the HTML and supporting Markdown. |

## License

This repository is licensed under the [MIT License](LICENSE). You may use and adapt the prompt, skill notes, and HTML template in your own projects, including commercial projects, provided you retain the copyright and license notice in copies or substantial portions. Your completed PRD can use a license of your choice.
