# Iteration 2: assessment API

Accept a patient assessment and delegate prediction across the service boundary.

## Requirements

This slice relates to FR-P1, FR-P2. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

OpenAPI defines the HTTP boundary. Controllers delegate to assessment services, which call the
prediction client.

## Models

### Assessment api class

[Editable model](assessment_api_class.mmd)

```mermaid
%% MDD Iteration 2 - Structural model (web layer derived from the API contract)
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    class AssessmentController {
        -AssessmentApiService assessmentApiService
        +submit(AssessmentRequest) ResponseEntity~AssessmentResponse~
    }
    class AssessmentApiService {
        -PredictionClient predictionClient
        +runAssessment(AssessmentRequest) AssessmentResponse
        -detectEmergency(AssessmentRequest) boolean
    }
    class PredictionClient {
        <<interface>>
        +predict(freeText, symptomEntries) PredictionResultDto
    }
    class StubPredictionClient {
        +predict(freeText, symptomEntries) PredictionResultDto
    }
    class AssessmentRequest {
        +UUID patientId
        +String freeText
        +List~SymptomEntryDto~ symptomEntries
        +hasAnySymptomSignal() boolean
    }
    class AssessmentResponse {
        +UUID assessmentId
        +boolean emergencyDetected
        +PredictionResultDto result
    }
    class PredictionResultDto {
        +UUID resultId
        +Instant generatedAt
        +String disclaimer
        +List~DiseasePredictionDto~ predictions
    }
    class DiseasePredictionDto {
        +int rank
        +double probability
        +String diseaseName
        +ExplanationDto explanation
    }

    AssessmentController --> AssessmentApiService : uses
    AssessmentController ..> AssessmentRequest : receives
    AssessmentController ..> AssessmentResponse : returns
    AssessmentApiService --> PredictionClient : delegates prediction
    StubPredictionClient ..|> PredictionClient : realizes
    PredictionClient ..> PredictionResultDto : returns
    AssessmentResponse --> PredictionResultDto : contains
    PredictionResultDto --> DiseasePredictionDto : contains
```

### Assessment api sequence

[Editable model](assessment_api_sequence.mmd)

```mermaid
%% MDD Iteration 2 - Behavioural model: assessment submission across the SOA boundary
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
sequenceDiagram
    actor Patient
    participant C as AssessmentController<br/>(Java backend)
    participant S as AssessmentApiService
    participant PC as PredictionClient<br/>(interface)
    participant Py as Prediction Service<br/>(Python, POST /predict)

    Patient->>C: POST /api/assessments<br/>(AssessmentRequest)
    alt empty payload (no free text, no entries)
        C-->>Patient: 400 Bad Request
    else valid payload
        C->>S: runAssessment(request)
        S->>S: detectEmergency(request)
        S->>PC: predict(freeText, symptomEntries)
        PC->>Py: HTTP POST /predict
        Py-->>PC: PredictionResultDto
        PC-->>S: PredictionResultDto
        S-->>C: AssessmentResponse<br/>(emergencyDetected, result)
        C-->>Patient: 200 OK (AssessmentResponse)
    end
```

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
%% MDD Iteration 2 - Before/after: baseline (declaration-only domain, no web layer)
%% vs refined (web layer + SOA client added this iteration).
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TB
    subgraph BEFORE["Baseline (Iteration 0 / main)"]
        direction TB
        B1["domain skeletons<br/>Assessment, SymptomEntry,<br/>PredictionResult, DiseasePrediction"]
        B2["AssessmentService<br/>(domain-coupled, no HTTP)"]
        B3["(no controller package)"]:::missing
        B4["(no REST endpoint)"]:::missing
        B5["(no prediction-service client)"]:::missing
    end

    subgraph AFTER["Refined (Iteration 2)"]
        direction TB
        A1["AssessmentController<br/>POST /api/assessments"]
        A2["AssessmentApiService<br/>orchestrates: emergency check + predict"]
        A3["PredictionClient (interface)<br/>+ StubPredictionClient"]
        A4["DTOs: AssessmentRequest/Response,<br/>PredictionResultDto, DiseasePredictionDto,<br/>ExplanationDto, SymptomEntryDto"]
        A1 --> A2 --> A3
        A1 -.uses.-> A4
    end

    BEFORE ==>|"add web layer + SOA client,<br/>derive from API contract"| AFTER

    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                           |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Assessment API](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service/assessment) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                                        |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                |

## Validation

Check validation, access rules, persistence, and upstream error mapping. Use the linked source and
current CI results for the latest test status. Model diagrams are not evidence that a deployment was
verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
