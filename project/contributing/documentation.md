# Documentation standard

Write for a developer who needs to complete a task or a reviewer who needs to understand the
project. Use concise ASE-simplified English: familiar words, active voice, short sentences, and
consistent technical terms.

## Choose the owner

| Content                                                                 | Location                                |
| ----------------------------------------------------------------------- | --------------------------------------- |
| Repository purpose, prerequisites, quick start, and common commands     | That repository's README                |
| Setup, configuration, API details, tests, operations, and teardown      | That repository's docs folder           |
| Shared architecture, product behavior, delivery, and contribution rules | This repository's project folder        |
| Lab requirements, models, research, team information, and evidence      | This repository's organizatorial folder |

Explain a procedure once. Link to it wherever another reader needs it. Keep an overview separate
from a step-by-step procedure or an exact reference.

## Use the same format

A practical repository README uses this order. Omit a section only when it does not apply:

1. Title and a short statement of purpose.
2. **Before you start:** required tools, services, inputs, and important limits.
3. **Quick start:** the shortest complete path to a useful result.
4. **Common commands:** frequent tasks and their commands.
5. **Documentation:** the local guide index and source folders.
6. **Related documentation:** shared explanations and dependent repositories.

A guide starts with its purpose, then the prerequisites, procedure or explanation, expected result,
and relevant limits. Give a clear way to find the next task. A folder with several documents has a
README that acts as its index. Use a table of contents only when it makes a long page easier to use.

## Write clear instructions

- Use sentence case for headings. Expand an acronym at first use on a page.
- Use numbered steps for procedures and bullets for unordered information.
- Put conditions before an action. Say who acts and where commands run.
- Put commands in fenced blocks with a language. Identify required placeholders.
- State destructive effects beside teardown and reset commands.
- Base claims on the checked-in source. Distinguish requirements, lab models, implemented features,
  and measured results.
- Report tests with their actual scope and result. Avoid fixed test counts in general guides,
  unsupported security claims, and unverified deployment claims.

## Link to stable destinations

Use relative links inside a repository. Across repositories, use full GitHub links to the correct
base branch. Prefer repository roots, folders, and READMEs. Link to an individual source file when
the reader needs that exact contract, configuration, or artifact. Use descriptive link text instead
of raw paths or "click here". Fix incoming links whenever content moves.

## Use diagrams with a purpose

Use Mermaid in Markdown when a diagram clarifies a boundary, traffic path, interaction, or
lifecycle. Use `flowchart`, `sequenceDiagram`, or `stateDiagram-v2` for those tasks. Show relevant
boundaries and label protocols or actions. Keep the diagram beside its explanation and check it
against the source. Diagrams that serve as lab artifacts can use their required notation.

When a lab keeps a `.mmd` source and an embedded Mermaid block, update both. Keep image alt text
useful. Retain required modeling files and evidence; remove duplicate plans, abandoned branch
instructions, and unsupported current-state claims.

## Guidance used

These rules apply the task focus and clear language from the
[Google developer style guide](https://developers.google.com/style/highlights) and
[Microsoft Learn writing guide](https://learn.microsoft.com/en-us/contribute/content/style-quick-start).
The separation of explanation, procedures, and reference follows
[Diátaxis](https://diataxis.fr/start-here/). Repository ownership and lab needs determine the folder
structure.
