# Product Development Skills

[![Version](https://img.shields.io/badge/version-0.0.1-2563eb)](MVP-PRD-Template.html) [![Template](https://img.shields.io/badge/template-editable%20HTML-16a34a)](MVP-PRD-Template.html) [![Prompt](https://img.shields.io/badge/prompt-v2.1-7c3aed)](codex-prd-prompt%20v2.md) [![License](https://img.shields.io/badge/license-MIT-6b7280)](LICENSE)

Turn an existing MVP app or a new product idea into a clear product requirements document (PRD). Use any AI agent harness—Claude Code, Codex, or others—with the reusable prompt and blank HTML template to produce an editable PRD, with supporting Markdown documents.

Choose a harness that can read your project files and write HTML and Markdown. The workflow is harness-independent: use the prompts below with your preferred agent. The `codex-prd-prompt v2.md` filename is retained for existing links; its instructions can be used with any harness.

## Choose your starting point

| Starting point | How it works |
| --- | --- |
| **Existing MVP app** | Your agent inspects the project and documents its workflows, screens, data, and rules using implementation evidence. |
| **New product idea** | Brainstorm with your agent to define the problem, users, essential workflows, and smallest useful MVP before generating the PRD. |

### 1. Create a PRD from an existing MVP app

Open your app's project folder and clone this repository into it:

```sh
git clone https://github.com/MoriartyLink/product-development-skills.git
```

Start your preferred harness (Claude Code, Codex, or another agent) in the app's project folder and use this prompt:

```text
Read product-development-skills/codex-prd-prompt v2.md and
product-development-skills/PRD-SKILL.md.

Create a PRD from this existing MVP app. Inspect its code, configuration,
tests, and project notes to understand the users, implemented workflows,
screens, data, permissions, and integrations. Cite the relevant project files.
Distinguish behavior supported by evidence from planned requirements and
unverified behavior. Ask me only about critical gaps.

Fill a copy of product-development-skills/MVP-PRD-Template.html and save it
at docs/MVP-PRD.html. Keep the blank template unchanged and preserve existing
project documents. Create or update supporting Markdown in docs/ and context/.

For each module, show the goal, short tasks, responsible users, past tools,
and system tools. Mark inferred past tools Assumed. Show small swimlane steps,
handoffs, decisions, and critical exceptions. Keep only essential MVP text.
This task is documentation; do not change the app implementation.
```

### 2. Brainstorm an idea into an MVP PRD

Create a folder for your new idea and clone this repository inside it:

```sh
mkdir my-product
cd my-product
git clone https://github.com/MoriartyLink/product-development-skills.git
```

Start your preferred harness in `my-product` and use this prompt:

```text
Read product-development-skills/codex-prd-prompt v2.md and
product-development-skills/PRD-SKILL.md.

Help me brainstorm this idea into a simple MVP PRD:
[Describe your idea, who it helps, the problem, and any constraints.]

Work with me to define the users, their current process, the main workflow,
and the smallest useful first release. Suggest options and explain tradeoffs.
Ask focused questions in small batches, reuse my answers, and separate MVP
scope from later ideas. Record agreed decisions, assumptions, and open questions.

Once the essential scope is clear, fill a copy of
product-development-skills/MVP-PRD-Template.html and save it at docs/MVP-PRD.html.
Keep the blank template unchanged. Create supporting Markdown in docs/ and
context/ as directed by the prompt.

For each module, show the goal, short tasks, responsible users, past tools,
and system tools. Mark inferred past tools Assumed. Show small swimlane steps,
handoffs, decisions, and critical exceptions. Keep only essential MVP text.
Label proposed behavior as planned. Generate the PRD; do not build the app yet.
```

## Review and save your PRD

Both paths produce `docs/MVP-PRD.html` and supporting Markdown. Review the scope, workflows, and open decisions, then open the HTML in a browser. Edit fields or cards and select **Save HTML** to keep your changes. Use **Print / PDF** for a shareable copy.

## Files in this repository

| File | Purpose |
| --- | --- |
| [PRD-SKILL.md](PRD-SKILL.md) | Discovery and review workflow. |
| [codex-prd-prompt v2.md](codex-prd-prompt%20v2.md) | Reusable instructions for any AI agent harness, including Claude Code and Codex. |
| [MVP-PRD-Template.html](MVP-PRD-Template.html) | Blank, editable HTML template, version 0.0.1. |
| [discovery-questions.md](discovery-questions.md) | Optional questions for missing product facts. |
| [prd-structure.md](prd-structure.md) | Structure for the HTML and supporting Markdown. |

## License

This repository is licensed under the [MIT License](LICENSE). You may use and adapt the prompt, skill notes, and HTML template in your own projects, including commercial projects, provided you retain the copyright and license notice in copies or substantial portions. Your completed PRD can use a license of your choice.
