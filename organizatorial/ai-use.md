# Recorded use of AI tools

This page consolidates the disclosures already recorded in the lab material. Tool names and model
labels describe those recorded sessions. They do not establish that a tool verified the application
or its clinical behavior.

| Work                              | Recorded tool or model         | Recorded use                                                                                                 |
| --------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Requirements and safety scenarios | Google Gemini 3.1 Pro          | Refine the assignment into use cases and privacy requirements.                                               |
| UML and C4 diagrams               | Anthropic Claude Opus          | Draft diagrams from shared actor and domain names.                                                           |
| Design patterns and MDD records   | Kiro IDE, Auto model selection | Explore models, compare implementation choices, and draft traceability notes.                                |
| Data-access aspects               | Kiro IDE, Claude Opus 5.5      | Develop the consent, ownership, and audit implementation with the team.                                      |
| Bonus cache report                | Kiro IDE, Claude Opus 5.5      | Draft the cache design and its reported implementation notes. The current backend base has no cache package. |
| BPMN model                        | Kiro CLI, Auto model selection | Generate BPMN XML and layout from the requested collaboration.                                               |
| Runtime monitors                  | OpenAI Codex                   | Trace backend workflows and implement the report and follow-up monitors.                                     |
| Research review                   | Codex GPT-6 Luna Extra High    | Assist the initial literature search and rough draft. The research report retains its disclosure.            |

## Representative tasks

- Model the assessment flow with patient, system, and doctor participants.
- Trace requirements through a model, implementation, and validation evidence.
- Distinguish framework-provided patterns from patterns written by the team.
- Observe report and follow-up transitions without replacing domain guards.

The original reports record corrections to generated diagrams, including relationship directions,
unsupported model elements, and syntax errors. Review source, model semantics, and measured results
independently of generated prose.
