# Design patterns

Lab 4 distinguishes framework patterns from patterns written by the team. The table below identifies
the patterns still present in the source. It does not imply that every teaching-domain class runs in
the HTTP request path.

## Framework patterns

Spring provides dependency injection, shared bean instances, proxies, request dispatch through
`DispatcherServlet`, and application events. These are framework behavior, not patterns implemented
by the team.

## Team patterns

| Member | Pattern                 | Source and purpose                                                                           |
| ------ | ----------------------- | -------------------------------------------------------------------------------------------- |
| Daria  | Builder                 | `AssessmentBuilder` assembles an assessment in steps.                                        |
| Daria  | Composite               | `SymptomComponent`, `SymptomGroup`, and `Symptom` represent a nested checklist.              |
| Carla  | Facade                  | `AssessmentService` offers a single entry point to the teaching-domain assessment subsystem. |
| Carla  | Observer                | `ReportService` notifies `ReportObserver` implementations.                                   |
| Alex R | Chain of Responsibility | `RedFlagHandler`, `ChestPainHandler`, and `BreathingHandler` form a backend domain chain.    |
| Alex P | Strategy                | Python classifier strategies share a feature space and prediction interface.                 |
| Alex P | Factory Method          | Model factories create the selected classifier strategy.                                     |

The earlier Template Method classes are absent from the current backend. The active assessment HTTP
path uses assessment services and the Python prediction service; its red-flag rules are separate
from the backend teaching chain. See [application flows](../../project/flows/) for the runtime
boundary.

## Source and diagrams

- [Backend domain](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/domain)
  and
  [services](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service).
- [Prediction components](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service).
- [Submitted class diagrams](diagrams/patterns/). The backend image retains the original lab model,
  including the removed Template Method example.
- [Recorded AI use](../ai-use.md).
