# Model-driven development

Lab 5, problem 1 records the model-driven development (MDD) slices below. Each record uses the same
order: requirements, architecture, models, model-to-code mapping, validation, and review.

The editable `.mmd` models are embedded beside the text. Baseline comparisons are lab modeling
evidence. They are not a complete current class map. Use the
[current project architecture](../../project/architecture/) for system boundaries.

| Iteration | Slice                                                  |
| --------- | ------------------------------------------------------ |
| 1         | [Symptom parsing](iteration1/)                         |
| 2         | [Assessment API](iteration2/)                          |
| 3         | [Assessment interface](iteration3/)                    |
| 4         | [Client routing](iteration4/)                          |
| 5         | [Users and consent](iteration5/)                       |
| 6         | [Identity and data-access aspects](iteration6/)        |
| 7         | [Assessment persistence](iteration7/)                  |
| 8         | [Prediction HTTP API](iteration8/)                     |
| 9         | [Trained classifier](iteration9/)                      |
| 9b        | [Adaptive follow-up](iteration9b/)                     |
| 9c        | [Red-flag urgency](iteration9c/)                       |
| 12a       | [Role workspaces](iteration12a/)                       |
| 12b       | [Specialty routing and doctor inbox](iteration12b/)    |
| 12c       | [Invitations, verification, and review](iteration12c/) |
| 12d       | [Appointments and doctor schedules](iteration12d/)     |

## Review a slice

1. Read its purpose and linked requirements.
2. Compare the model with the linked implementation folder.
3. Inspect the tests and the current CI result in the owning repository.
4. Read the stated limits. Follow repository guides to reproduce a check.

The [AI-use disclosure](../ai-use.md) records the tools reported for modeling and implementation.
The [model artifacts](../models/) contain the separate EMF and BPMN deliverables.
