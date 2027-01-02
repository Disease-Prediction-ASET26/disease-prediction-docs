# Iteration 9c: red-flag urgency

Return a red-flag response before continuing normal prediction output.

## Requirements

This slice relates to FR-P5, UC2. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

The prediction service owns the active red-flag rules. The backend relays the result and the
frontend selects the urgency view.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iteration 9b)"]
        direction TB
        B1["AI: RedFlagEngine only on /red-flags/check.<br/>/predict returns no red flags"]:::problem
        B2["Backend: its own keyword list (RED_FLAG_PHRASES)<br/>gives a yes/no emergencyDetected"]:::problem
        B3["Frontend: one banner for emergencyDetected.<br/>No difference between ambulance and doctor"]:::problem
        B4["One disease loses its description<br/>(hemorrhoids spelling mismatch)"]:::problem
    end
    subgraph AFTER["Refined (Iteration 9c, FR-P5)"]
        direction TB
        A1["AI: /predict and /predict/followup attach<br/>red_flags + highest_urgency (single source of truth)"]
        A2["Backend: relays redFlags + highestUrgency.<br/>emergencyDetected = highestUrgency == EMERGENCY"]
        A3["Frontend: UrgencyBanner. EMERGENCY = call 112,<br/>URGENT = see a doctor promptly"]
        A4["Knowledge base: 41 / 41 diseases have a<br/>description and precautions (test)"]
        A1 --> A2 --> A3
    end
    BEFORE ==>|"move red-flag detection to the AI and relay the urgency level"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Urgency class

[Editable model](urgency_class.mmd)

```mermaid
classDiagram
    namespace PredictionService_Python {
        class RedFlagEngine {
            +check(active_symptoms) RedFlag[]
            +highest_urgency(active_symptoms) Urgency
        }
        class RedFlagRule {
            +name
            +urgency Urgency
            +message
            +triggers
            +min_matches
        }
        class FastAPIApp {
            +POST /predict
            +POST /predict/followup
            +POST /red-flags/check
        }
        class PredictResponse {
            +red_flags RedFlagItem[]
            +highest_urgency Urgency
        }
        class DiseaseKnowledgeBase {
            +describe(disease)
            +precautions_for(disease)
        }
    }
    namespace Backend_Java {
        class HttpPredictionClient {
            +predict(freeText, entries) PredictionResult
            +predictFollowUp(confirmed, denied, rounds) PredictionResult
        }
        class AssessmentApiService {
            +runAssessment(AssessmentRequest) AssessmentResponse
            +continueAssessment(FollowupRequest) AssessmentResponse
            -isEmergency(result) boolean
        }
        class PredictionResult {
            +redFlags RedFlag[]
            +highestUrgency Urgency
        }
    }
    namespace Frontend_React {
        class AssessmentPage
        class UrgencyBanner {
            +urgency Urgency
            +redFlags RedFlag[]
        }
        class urgencyOf {
            +response AssessmentResponse
        }
        class EmergencyRoute
        class ResultRoute
    }

    RedFlagEngine --> RedFlagRule : evaluates
    FastAPIApp --> RedFlagEngine : every prediction
    FastAPIApp --> DiseaseKnowledgeBase : description, precautions
    FastAPIApp ..> PredictResponse
    HttpPredictionClient --> FastAPIApp : POST /predict
    HttpPredictionClient ..> PredictionResult : relays red flags
    AssessmentApiService --> HttpPredictionClient
    AssessmentApiService ..> PredictionResult : emergencyDetected = EMERGENCY
    AssessmentPage --> UrgencyBanner
    EmergencyRoute --> UrgencyBanner : EMERGENCY
    ResultRoute --> UrgencyBanner : URGENT
    AssessmentPage ..> urgencyOf
```

### Urgency sequence

[Editable model](urgency_sequence.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant FE as Web App (React)
    participant BE as Backend (Spring Boot)
    participant AI as Prediction Service (Python)

    Patient->>FE: Describe or tick symptoms, submit
    FE->>BE: POST /api/assessments
    BE->>BE: requireConsentingPatient()
    BE->>AI: POST /predict
    AI->>AI: Parse symptoms, predict
    AI->>AI: RedFlagEngine.check(active symptoms)
    AI-->>BE: predictions + red_flags + highest_urgency
    BE->>BE: emergencyDetected = (highestUrgency == EMERGENCY)
    BE-->>FE: result.redFlags + result.highestUrgency + emergencyDetected

    alt highestUrgency = EMERGENCY
        FE-->>Patient: Red alert "Call an ambulance (112) now". No prediction is shown
    else highestUrgency = URGENT
        FE-->>Patient: Amber banner "See a doctor promptly", then the result
    else no urgency (or ADVISORY)
        FE-->>Patient: The result and the disclaimer only
    end
```

## Model-to-code mapping

| Area                     | Current source                                                                                                         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Red-flag urgency](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests)                         |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)              |

## Validation

Check rule combinations, negation, urgency precedence, and cross-service response mapping. Use the
linked source and current CI results for the latest test status. Model diagrams are not evidence
that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
