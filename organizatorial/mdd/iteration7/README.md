# Iteration 7: assessment persistence

Save assessment inputs, follow-up state, and reports for the owning patient.

## Requirements

This slice relates to FR-P3, FR-D1, NFR-1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Stored assessments and reports separate persistence from transport types. The backend owns follow-up
state and encrypts clinical snapshots.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
%% MDD Iteration 7 - Baseline (Iteration 2 analysis classes) vs refined (stored aggregate).
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    direction LR
    namespace Baseline {
        class Assessment {
            <<plain class, Iteration 2>>
            -UUID assessmentId
            -String freeTextDescription
            -List~SymptomEntry~ symptomEntries
            -PredictionResult result
        }
        class Report {
            <<plain class>>
            -ReportStatus status
            -String clinicalNotes
            +send(Doctor)
        }
    }
    namespace Refined {
        class StoredAssessment {
            <<@Entity, encrypted JSON columns>>
            -Patient patient
            -AssessmentStatus status
            -String input
            -String followUpState
            -String result
            -long version
        }
        class StoredReport {
            <<@Entity, status DRAFT for now>>
            -ReportStatus status
            -Doctor doctor
            -String clinicalNotes
        }
    }
    Assessment --> Report
    StoredAssessment *-- StoredReport
```

### Followup persistence sequence

[Editable model](followup_persistence_sequence.mmd)

```mermaid
%% MDD Iteration 7 - Behavioural model: an assessment is stored, then updated by its follow-up
%% answers. The server keeps the follow-up state; the client only sends the answer.
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
sequenceDiagram
    autonumber
    actor P as Patient (web app)
    participant G as Guard aspects (audit, consent, ownership)
    participant S as AssessmentApiService
    participant AI as Prediction service
    participant H as AssessmentHistoryService
    participant DB as PostgreSQL

    P->>G: POST /api/assessments {freeText, symptomEntries}
    G->>S: runAssessment (consent checked)
    S->>AI: POST /predict
    AI-->>S: result (activeSymptoms, needsFollowUp, followUp, redFlags)
    S->>H: create(patient, input, state, result)
    H->>DB: INSERT assessments (encrypted), INSERT reports (DRAFT)
    S-->>P: 200 {assessmentId, result}

    loop while result.needsFollowUp and not EMERGENCY
        P->>G: POST /api/assessments/followup {assessmentId, answer}
        G->>G: consent, then ownership of assessmentId
        alt not the owner, or unknown id
            G-->>P: 404 assessment-not-found (audited as DENIED)
        end
        G->>S: continueAssessment
        S->>H: load(assessmentId)
        alt assessment already COMPLETED
            S-->>P: 409 assessment-completed
        end
        S->>S: apply answer to the stored state
        S->>AI: POST /predict/followup (stored confirmed, denied, rounds)
        AI-->>S: re-ranked result
        S->>H: recordFollowUp(id, version, state, result)
        H->>DB: UPDATE assessments (version checked)
        alt another answer saved first
            S-->>P: 409 assessment-conflict
        end
        S-->>P: 200 {same assessmentId, result}
    end

    P->>G: GET /api/assessments/{id}
    G->>G: ownership of id
    G->>S: getAssessment
    S->>H: load(id)
    H->>DB: SELECT, decrypt
    S-->>P: 200 detail with input, result and report status
```

### Health data class

[Editable model](health_data_class.mmd)

```mermaid
%% MDD Iteration 7 - Structural model: stored assessments, reports and the ownership guard.
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    direction LR

    class StoredAssessment {
        <<@Entity assessments>>
        -UUID id
        -Patient patient
        -AssessmentStatus status
        -int followUpRounds
        -String input "encrypted JSON"
        -String followUpState "encrypted JSON"
        -String result "encrypted JSON"
        -long version
        +recordFollowUp(state, result, completed)
        +isCompleted() boolean
    }
    class StoredReport {
        <<@Entity reports>>
        -UUID id
        -ReportStatus status = DRAFT
        -Doctor doctor
        -String clinicalNotes "encrypted"
        -OffsetDateTime sentAt
    }
    class AssessmentStatus {
        <<enum>>
        IN_PROGRESS
        COMPLETED
    }
    class ReportStatus {
        <<enum>>
        DRAFT
        SENT
        OPENED
        REVIEWED
    }
    class StoredAssessmentRepository {
        <<JpaRepository>>
        +findByPatientIdOrderByCreatedAtDesc(UUID) List
        +findOwnerId(UUID) Optional~UUID~
    }
    class AssessmentHistoryService {
        <<@Service, @Transactional>>
        +create(patient, input, state, result) StoredAssessment
        +load(UUID) StoredAssessment
        +recordFollowUp(UUID, version, state, result) StoredAssessment
        +listFor(patient) List
    }
    class AssessmentSnapshots {
        <<JSON mapping>>
        +write(Object) String
        +readInput(String) AssessmentInput
        +readState(String) FollowUpState
        +readResult(String) PredictionResult
    }
    class AssessmentApiService {
        +runAssessment(AssessmentRequest)
        +continueAssessment(FollowupRequest)
        +listAssessments()
        +getAssessment(UUID)
    }
    class OwnedResource {
        <<annotation>>
        +ResourceType resource
        +String id "SpEL over arguments"
        +boolean optional
    }
    class OwnershipAspect {
        <<@Aspect @Before, order 3>>
    }
    class OwnershipResolver {
        <<interface, Strategy>>
        +resource() ResourceType
        +ownerOf(UUID) Optional~UUID~
    }
    class AssessmentOwnershipResolver
    class ResourceAccessDeniedException {
        <<404 assessment-not-found>>
        +auditReason "not-owner | unknown-resource"
    }

    StoredAssessment "1" *-- "1" StoredReport : report
    StoredAssessment --> AssessmentStatus
    StoredReport --> ReportStatus
    StoredAssessment "0..*" --> "1" Patient : patient
    StoredReport "0..*" --> "0..1" Doctor : doctor
    AssessmentHistoryService --> StoredAssessmentRepository
    AssessmentApiService --> AssessmentHistoryService
    AssessmentApiService --> AssessmentSnapshots
    AssessmentApiService ..> OwnedResource : annotated
    OwnershipAspect ..> OwnedResource : intercepts
    OwnershipAspect --> OwnershipResolver
    AssessmentOwnershipResolver ..|> OwnershipResolver
    AssessmentOwnershipResolver --> StoredAssessmentRepository
    OwnershipAspect ..> ResourceAccessDeniedException : throws
```

### Health data er

[Editable model](health_data_er.mmd)

```mermaid
%% MDD Iteration 7 - Data model (ER) for stored assessments and reports.
%% Created by Flyway V4. Health data is stored as AES-256-GCM ciphertext (FieldEncryptor);
%% only ids, timestamps, statuses and counters are plaintext.
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
erDiagram
    patients ||--o{ assessments : "owns"
    assessments ||--|| reports : "has"
    doctors |o--o{ reports : "receives (Iteration 12)"

    patients {
        uuid user_id PK "from Iteration 5"
    }
    doctors {
        uuid user_id PK "from Iteration 5"
    }
    assessments {
        uuid id PK
        uuid patient_id FK "-> patients.user_id ON DELETE CASCADE"
        varchar status "IN_PROGRESS | COMPLETED"
        int follow_up_rounds "answered follow-up questions"
        text input "encrypted JSON: free text + symptom entries"
        text follow_up_state "encrypted JSON: confirmed, denied, answers"
        text result "encrypted JSON: latest prediction result"
        bigint version "optimistic lock"
        timestamptz created_at "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }
    reports {
        uuid id PK
        uuid assessment_id FK, UK "-> assessments.id ON DELETE CASCADE"
        varchar status "DRAFT | SENT | OPENED | REVIEWED"
        uuid doctor_id FK "-> doctors.user_id ON DELETE SET NULL, null until sent"
        text clinical_notes "encrypted, null until reviewed"
        timestamptz created_at "NOT NULL"
        timestamptz sent_at "null until sent"
    }
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                                   |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Assessment persistence](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service/assessment) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                                                |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                        |

## Validation

Check patient history, access isolation, persisted answers, and report creation. Use the linked
source and current CI results for the latest test status. Model diagrams are not evidence that a
deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
