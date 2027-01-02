# Iteration 1: symptom parsing

Map free text to canonical symptoms without treating negated symptoms as active.

## Requirements

This slice relates to FR-P1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Parser protocols separate extraction, negation, and linking. Severity weights use the same symptom
order as the classifier.

## Models

### Parser pipeline class

[Editable model](parser_pipeline_class.mmd)

```mermaid
%% MDD Iteration 1 - Structural model: free-text symptom parsing pipeline (Strategy)
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    class SymptomParser {
        +parse(text) ParseResult
    }
    class EntityExtractor {
        <<interface>>
        +extract(text) ExtractedEntity[]
    }
    class NegationDetector {
        <<interface>>
        +annotate(text, entities) ExtractedEntity[]
    }
    class EntityLinker {
        <<interface>>
        +link(entities) LinkedSymptom[]
    }
    class ParseResult {
        +raw_text
        +feature_vector int[]
        +binary_vector() int[]
        +to_symptom_entries() SymptomEntryDTO[]
    }
    class ExtractedEntity {
        +text
        +is_negated bool
    }
    class LinkedSymptom {
        +canonical_symptom
        +similarity
        +severity_weight int
    }

    SymptomParser --> EntityExtractor : uses
    SymptomParser --> NegationDetector : uses
    SymptomParser --> EntityLinker : uses
    SymptomParser --> ParseResult : produces
    EntityExtractor ..> ExtractedEntity : creates
    EntityLinker ..> LinkedSymptom : creates
    ParseResult ..> SymptomEntryDTO : maps to
```

### Parser pipeline flow

[Editable model](parser_pipeline_flow.mmd)

```mermaid
%% MDD Iteration 1 - Behavioural model: parsing pipeline flow
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart LR
    A[raw free text] --> B[Extractor: find problem entities]
    B --> C[NegationDetector: mark negated]
    C --> D{affirmed?}
    D -->|yes| E[Linker: map to canonical symptom]
    D -->|no| F[kept as negated, excluded from vector]
    E --> G[severity-weighted feature vector]
    G --> H[SymptomEntryDTO list]
```

## Model-to-code mapping

| Area                     | Current source                                                                                                        |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Symptom parsing](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests)                        |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)             |

## Validation

Check extraction, negation, linking, input limits, and vector alignment with model fakes. Use the
linked source and current CI results for the latest test status. Model diagrams are not evidence
that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
