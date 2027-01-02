# Iteration 3: assessment interface

Collect text or checklist symptoms and display a result or emergency view.

## Requirements

This slice relates to FR-P1, FR-P2, FR-P3, FR-P5. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

API adapters isolate HTTP calls. Components and application hooks manage the assessment interaction.

## Models

### Assessment feature class

[Editable model](assessment_feature_class.mmd)

```mermaid
%% MDD Iteration 3 - Structural model: Patient Web App prediction feature
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    class AssessmentPage {
        -freeText string
        -symptomEntries SymptomEntry[]
        +onAssessmentComplete?(AssessmentResponse)
        +render()
    }
    class SymptomFreeTextInput {
        +value string
        +onChange(text)
    }
    class SymptomChecklist {
        +options SymptomOption[]
        +value SymptomEntry[]
        +onChange(entries)
    }
    class SeveritySelect {
        +value Severity
        +onChange(severity)
    }
    class PredictionResultView {
        +result PredictionResult
    }
    class EmergencyBanner {
        +visible bool
    }
    class useAssessment {
        <<hook / application layer>>
        +submit(AssessmentInput) Promise~AssessmentResponse~
        +status idle|loading|success|error
        +data AssessmentResponse
        +error ValidationError|NetworkError
    }
    class AssessmentApiClient {
        <<interface>>
        +submitAssessment(AssessmentRequest) Promise~AssessmentResponse~
    }
    class HttpAssessmentApiClient {
        -baseUrl VITE_API_BASE_URL
        +submitAssessment(AssessmentRequest) Promise~AssessmentResponse~
    }
    class AssessmentRequest {
        +patientId string|null
        +freeText string
        +symptomEntries SymptomEntry[]
    }
    class AssessmentResponse {
        +assessmentId
        +emergencyDetected bool
        +result PredictionResult
    }

    AssessmentPage --> SymptomFreeTextInput : composes
    AssessmentPage --> SymptomChecklist : composes
    SymptomChecklist --> SeveritySelect : per checked item
    AssessmentPage --> PredictionResultView : composes
    AssessmentPage --> EmergencyBanner : composes
    AssessmentPage --> useAssessment : uses
    useAssessment --> AssessmentApiClient : depends on
    HttpAssessmentApiClient ..|> AssessmentApiClient : realizes
    useAssessment ..> AssessmentRequest : builds
    AssessmentApiClient ..> AssessmentResponse : returns
```

### Assessment feature flow

[Editable model](assessment_feature_flow.mmd)

```mermaid
%% MDD Iteration 3 - Behavioural model: submit flow
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TD
    A[Patient fills free text and/or ticks checklist] --> B{any symptom signal?}
    B -->|no| C[submit disabled + hint message]
    B -->|yes| D[useAssessment.submit builds AssessmentRequest]
    D --> E[AssessmentApiClient.submitAssessment -> POST /api/assessments]
    E -->|200| F{emergencyDetected?}
    E -->|400| G[ValidationError: show validation message]
    E -->|network / 5xx / bad body| H[NetworkError: show retryable error + Try again]
    F -->|true| I[EmergencyBanner role=alert: call 112; predictions not shown - FR-P5 halt]
    F -->|false| J[PredictionResultView: ranked list, probability %, explanation, disclaimer]
```

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
%% MDD Iteration 3 - Baseline vs refined
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TB
    subgraph BEFORE["Baseline (main)"]
        direction TB
        B1["CI workflow (jobs disabled)<br/>+ pre-commit config"]
        B2["C4 container 'Patient Web App (React)'<br/>declared, not realised"]:::missing
        B3["(no application code)"]:::missing
    end

    subgraph AFTER["Refined (Iteration 3)"]
        direction TB
        A1["View: AssessmentPage<br/>SymptomFreeTextInput, SymptomChecklist + SeveritySelect,<br/>PredictionResultView, EmergencyBanner"]
        A2["Application: useAssessment<br/>(status machine, hasAnySymptomSignal)"]
        A3["API: AssessmentApiClient (port)<br/>+ HttpAssessmentApiClient (fetch adapter)"]
        A4["Domain: TS mirrors of backend DTOs<br/>+ curated symptom vocabulary"]
        A5["Tooling: Vite, Vitest + RTL + MSW, ESLint/Prettier"]
        A1 --> A2 --> A3
        A1 -.uses.-> A4
        A3 -.uses.-> A4
    end

    BEFORE ==>|"realise the container,<br/>derive types from the API contract"| AFTER

    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
```

## Model-to-code mapping

| Area                     | Current source                                                                                              |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Assessment interface](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src)                |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs)   |

## Validation

Check form behavior, loading, failures, result rendering, and emergency precedence. Use the linked
source and current CI results for the latest test status. Model diagrams are not evidence that a
deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
