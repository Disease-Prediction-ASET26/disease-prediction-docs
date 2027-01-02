# Iteration 9b: adaptive follow-up

Ask a bounded sequence of symptom questions when the ranking needs refinement.

## Requirements

This slice relates to FR-P3. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

The prediction service chooses questions from symptom associations. The backend stores confirmed and
denied symptoms and the number of rounds.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iterations 8 and 9)"]
        direction TB
        B1["One-shot /predict: symptoms in, diseases out"]
        B2["A vague description gives low confidence.<br/>There is no way to ask for more"]:::problem
    end
    subgraph AFTER["Refined (Iteration 9b, FR-P3)"]
        direction TB
        A1["The AI asks the most discriminating<br/>symptom as a yes/no question"]
        A2["POST /predict/followup adds the answer<br/>and predicts again (stateless, round limit)"]
        A3["The backend adds a consent-gated endpoint"]
        A4["React runs the loop and shows only<br/>the final result"]
        A1 --> A2 --> A3 --> A4
    end
    BEFORE ==>|"add a yes/no loop across AI, backend and frontend"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Followup class

[Editable model](followup_class.mmd)

```mermaid
classDiagram
    namespace PredictionService_Python {
        class SymptomAssociationIndex {
            +most_discriminating(top, runner_up, asked) str
        }
        class FollowUpService {
            +continue_loop(confirmed, denied, answer) PredictResponse
        }
        class FastAPIApp {
            +POST /predict
            +POST /predict/followup
        }
    }
    namespace Backend_Java {
        class AssessmentController {
            +submitFollowup(FollowupRequest) AssessmentResponse
        }
        class AssessmentApiService {
            +continueAssessment(FollowupRequest) AssessmentResponse
        }
        class PredictionClient {
            +predictFollowUp(confirmed, denied, rounds) PredictionResult
        }
        class ProfileService {
            +requireConsentingPatient() Patient
        }
    }
    namespace Frontend_React {
        class AssessmentPage
        class FollowUpQuestion {
            +yes / no
        }
        class useAssessment {
            +answerFollowUp(present)
        }
        class HttpAssessmentApiClient {
            +submitFollowUp(FollowUpRequest) PredictionResult
        }
    }

    FastAPIApp --> FollowUpService : /predict/followup
    FollowUpService --> SymptomAssociationIndex : pick question
    AssessmentController --> AssessmentApiService
    AssessmentApiService --> ProfileService : consent gate
    AssessmentApiService --> PredictionClient
    PredictionClient --> FastAPIApp : POST /predict/followup
    AssessmentPage --> FollowUpQuestion
    AssessmentPage --> useAssessment
    useAssessment --> HttpAssessmentApiClient
    HttpAssessmentApiClient --> AssessmentController : POST /api/assessments/followup
```

### Followup sequence

[Editable model](followup_sequence.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant FE as Web App (React)
    participant BE as Backend (Spring Boot)
    participant AI as Prediction Service (Python)

    Patient->>FE: Describe symptoms, submit
    FE->>BE: POST /api/assessments
    BE->>BE: requireConsentingPatient()
    BE->>AI: POST /predict
    AI->>AI: Predict. Top disease below threshold?
    AI->>AI: Pick the most discriminating symptom
    AI-->>BE: result + needs_follow_up=true + follow_up
    BE-->>FE: result + needsFollowUp + followUp
    FE-->>Patient: Show the yes/no question

    loop until needsFollowUp = false
        Patient->>FE: Answer yes or no
        FE->>FE: Add the symptom, rounds++
        FE->>BE: POST /api/assessments/followup
        BE->>BE: requireConsentingPatient()
        BE->>AI: POST /predict/followup
        AI->>AI: Add the answer, predict again
        alt confident, or no question, or round limit
            AI-->>BE: result + needs_follow_up=false
            BE-->>FE: final result
            FE-->>Patient: Show the final result
        else still below threshold
            AI-->>BE: result + next follow_up
            BE-->>FE: next question
            FE-->>Patient: Show the next question
        end
    end
```

## Model-to-code mapping

| Area                     | Current source                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Main implementation      | [Adaptive follow-up](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests)                           |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)                |

## Validation

Check question choice, answer validation, repeated answers, persistence, and termination. Use the
linked source and current CI results for the latest test status. Model diagrams are not evidence
that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
