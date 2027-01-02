# Iteration 12b: specialty routing and doctor inbox

Assign a patient-sent report to an eligible specialist and expose the assigned inbox.

## Requirements

This slice relates to FR-P4, FR-D1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Report routing uses specialty, verification, and account status. Doctor services scope reads and
reviews to the assignee.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (before Iteration 12)"]
        direction TB
        B1["AI maps disease -> specialty, but the backend<br/>drops the specialty: it never reaches a report"]:::problem
        B2["Every report is created DRAFT and stays DRAFT.<br/>No routing, no doctor link"]:::problem
        B3["No doctor-facing API. StoredReport, Doctor and<br/>the observer classes are scaffolding only"]:::problem
        B4["One-way: the patient never gets a specialist's reply"]:::problem
    end
    subgraph AFTER["Refined (Iteration 12, FR-P4 + FR-D1)"]
        direction TB
        A1["Backend relays specialty on every prediction"]
        A2["A final assessment routes its report to a verified<br/>doctor whose specialty matches (DRAFT -> SENT)"]
        A3["Doctor inbox API: list, open (-> OPENED),<br/>review with clinical notes (-> REVIEWED)"]
        A4["Two-way: the patient reads the doctor's specialty,<br/>review time and clinical notes back"]
        A1 --> A2 --> A3 --> A4
    end
    BEFORE ==>|"relay specialty, route by it, add the doctor inbox, return notes"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Routing class

[Editable model](routing_class.mmd)

```mermaid
classDiagram
    namespace Backend_Java {
        class AssessmentApiService {
            +runAssessment(AssessmentRequest) AssessmentResponse
            +continueAssessment(FollowupRequest) AssessmentResponse
            +getAssessment(UUID) AssessmentDetail
        }
        class AssessmentHistoryService {
            +create(...) StoredAssessment
            +recordFollowUp(...) StoredAssessment
            +loadWithReport(UUID) StoredAssessment
        }
        class ReportRoutingService {
            +route(StoredAssessment, PredictionResult) void
            -topSpecialty(PredictionResult) String
            -pickDoctor(String) Doctor
        }
        class DoctorInboxService {
            +listReports() DoctorReportSummary[]
            +openReport(UUID) DoctorReportDetail
            +reviewReport(UUID, ReviewReportRequest) DoctorReportDetail
        }
        class StoredReport {
            +status ReportStatus
            +sendTo(Doctor, when) void
            +open() void
            +review(notes, when) void
        }
        class StoredAssessment {
            +report StoredReport
        }
        class Doctor {
            +specialty String
            +verified boolean
        }
        class DoctorRepository {
            +findBySpecialtyAndVerifiedTrue(String) Doctor[]
        }
        class StoredReportRepository {
            +findByDoctorIdOrderByCreatedAtDesc(UUID) StoredReport[]
            +findByIdAndDoctorId(UUID, UUID) StoredReport
        }
    }
    namespace PredictionService_Python {
        class SpecialtyMapper {
            +specialty_for(disease) String
        }
    }

    AssessmentApiService --> AssessmentHistoryService
    AssessmentHistoryService --> ReportRoutingService : route when final
    ReportRoutingService --> DoctorRepository : find verified by specialty
    ReportRoutingService --> StoredReport : sendTo (DRAFT->SENT)
    StoredAssessment --> StoredReport : owns
    StoredReport --> Doctor : routed to
    DoctorInboxService --> StoredReportRepository
    DoctorInboxService --> StoredReport : open / review
    SpecialtyMapper ..> ReportRoutingService : specialty on each prediction
```

### Routing sequence

[Editable model](routing_sequence.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant FE as Web App (React)
    participant BE as Backend (Spring Boot)
    participant AI as Prediction Service (Python)
    participant DB as Database
    actor Doctor

    Patient->>FE: Submit assessment
    FE->>BE: POST /api/assessments
    BE->>AI: POST /predict
    AI->>AI: Predict + map disease -> specialty
    AI-->>BE: predictions (each with specialty)
    BE->>BE: Store assessment + DRAFT report
    alt assessment is final
        BE->>DB: find verified doctor by top specialty
        DB-->>BE: matching doctor (or none)
        alt a doctor matches
            BE->>BE: report.sendTo(doctor) (DRAFT -> SENT)
        else no match
            BE->>BE: report stays DRAFT
        end
    end
    BE-->>FE: AssessmentResponse

    Note over Doctor,BE: Later, the specialist works their inbox
    Doctor->>BE: GET /api/doctor/reports
    BE-->>Doctor: reports routed to them (SENT/OPENED/REVIEWED)
    Doctor->>BE: GET /api/doctor/reports/{id}
    BE->>BE: report.open() (SENT -> OPENED)
    BE-->>Doctor: symptoms + prediction result
    Doctor->>BE: POST /api/doctor/reports/{id}/review (clinical notes)
    BE->>BE: report.review(notes) (-> REVIEWED)
    BE-->>Doctor: REVIEWED

    Note over Patient,BE: The loop closes back to the patient
    Patient->>FE: Open assessment
    FE->>BE: GET /api/assessments/{id}
    BE-->>FE: report.status=REVIEWED, doctorSpecialty, clinicalNotes
    FE-->>Patient: The specialist's response
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Specialty routing and doctor inbox](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                                                 |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                         |

## Validation

Check matching, missing specialists, repeat sends, report access, and review updates. Use the linked
source and current CI results for the latest test status. Model diagrams are not evidence that a
deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
